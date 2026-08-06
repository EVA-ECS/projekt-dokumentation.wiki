# Datenhaltung

> **Status:** Verbindliche Datenbasis für Klassendiagramm, SQL-Migrationen und Implementierung. Diese Seite ist aus der finalisierten [Anforderungsanalyse](Anforderungsanalyse) abgeleitet. Bei Abweichungen ist die Anforderungsanalyse maßgeblich.

## 1. Ziel und verbindliche Architekturentscheidung

Die Datenhaltung muss dauerhafte Chat-Historien, konsistente Raum- und Mitgliedschaftsdaten, Offline-Synchronisation und Ende-zu-Ende-Verschlüsselung gemeinsam unterstützen. Der PoC verwendet ein **verwaltetes Supabase-Projekt**:

- **Supabase Auth** verwaltet Konten, Passwörter, Sitzungen, Token-Refresh und signierte JWTs im geschützten `auth`-Schema.
- **Supabase PostgreSQL** ist die fachliche Source of Truth für Profile, öffentliche Schlüssel, Räume, Mitgliedschaften, verschlüsselte Nachrichten, Nachrichten-Schlüsselumschläge und technische Systembestätigungen.
- **Redis** enthält ausschließlich kurzlebige und rekonstruierbare Laufzeitdaten mit TTL.
- **RabbitMQ** trennt Persistenz und Echtzeit-Zustellung über zwei permanente Queues.
- **Der Client** verwahrt private Schlüssel, Klartext und unverschlüsselte AES-Schlüssel. Diese Daten verlassen das Endgerät nicht.

Keycloak, ein eigener passwortspeichernder Auth Service, zentrale symmetrische Raumschlüssel und Lesebestätigungen (`read_ack`) sind nicht Bestandteil des PoC.

## 2. Verteilung und Aufbewahrung der Daten

| Daten | Speicherort | Aufbewahrung | Verbindliche Regel |
| --- | --- | --- | --- |
| Konten, Passwörter, Sitzungen und Auth-Metadaten | Supabase-`auth`-Schema | Bis zur Kontolöschung gemäß Supabase-Betrieb | Kein selbst entwickelter Dienst liest oder prüft Passwörter beziehungsweise Passwort-Hashes. |
| Chat-Profile | Supabase PostgreSQL, Anwendungsschema | Bis zur Kontolöschung | `user_profile.user_id` referenziert `auth.users.id`. |
| Öffentliche E2EE-Schlüssel und Fingerprints | Supabase PostgreSQL | Bis zur Kontolöschung; referenzierte Schlüsselversionen mindestens so lange wie die zugehörigen Nachrichten | Private Schlüssel werden nicht serverseitig gespeichert. |
| Räume und Mitgliedschaften | Supabase PostgreSQL | Bis zur Raum- beziehungsweise Kontolöschung | Raumzugriffe werden anhand aktiver Mitgliedschaften autorisiert. |
| Verschlüsselte Nachrichten und Nachrichten-Schlüsselumschläge | Supabase PostgreSQL | 30 Tage | Anschließend automatisierte Löschung durch einen täglichen Löschjob. |
| `server_ack` und `delivery_ack` | Supabase PostgreSQL | 30 Tage | `read_ack` ist ausgeschlossen. |
| WebSocket-Tickets | Redis | 30 Sekunden | Einmalig verwendbar und nach erfolgreicher Prüfung sofort zu löschen. |
| Presence und `userId -> gatewayId` | Redis | Operative TTL, immer kürzer als oder höchstens 30 Tage | Bei aktiver Verbindung regelmäßig erneuern; nach Ablauf gilt der Benutzer als offline. |
| Sonstige persistierte Redis-Schlüssel | Redis | Harte maximale TTL von 30 Tagen | Kein fachlicher Datensatz darf ausschließlich in Redis existieren. |
| `storage.queue` und `delivery.queue` | RabbitMQ | Bis zur erfolgreichen Verarbeitung | Permanente, getrennte Consumer-Pfade. |
| `chat_dlq_storage` | RabbitMQ | Höchstens 7 Tage | Danach löschen oder kontrolliert zur Fehleranalyse exportieren. |
| Private Schlüssel, Klartext und unverschlüsselte AES-Schlüssel | Sicherer Client-Speicher | Geräteabhängig | Private Schlüssel liegen nicht exportierbar in IndexedDB; keine Wiederherstellung im Single-Device-PoC. |

Redis Pub/Sub besitzt At-most-once-Semantik und ist ausschließlich ein Echtzeitpfad. Supabase PostgreSQL bleibt die dauerhafte Quelle für Offline-Synchronisation. RabbitMQ und Redis dürfen nie die einzige Kopie einer bestätigten Nachricht sein.

## 3. Relationales Datenmodell

### 3.1 Modellierungsregeln

- Primärschlüssel und fachliche Identitäten verwenden UUIDs.
- `user_profile.user_id` ist gleichzeitig Primärschlüssel und Fremdschlüssel auf `auth.users.id`.
- Der vom Client erzeugte `timestamp` wird unverändert als Unix-Zeit in Millisekunden (`bigint`) gespeichert.
- Serverseitige Zeitpunkte werden als `timestamptz` in UTC gespeichert.
- Binäre Schlüssel-, IV-, Chiffretext- und Signaturdaten werden nach Base64-Dekodierung als `bytea` persistiert.
- `stored_seq` ist eine monotone Persistenzposition für Keyset-Pagination. Sie ist keine fachliche oder kausale Nachrichtenreihenfolge.
- Jede Nachricht verwendet einen neuen 256-Bit-AES-GCM-Schlüssel. Es gibt keine zentralen oder versionierten Raumschlüssel.

### 3.2 Tabellen und Verantwortlichkeiten

| Tabelle | Zweck und verbindliche Felder |
| --- | --- |
| `user_profile` | `user_id`, `username`, `display_name`, `created_at`, `deleted_at`; `user_id` referenziert `auth.users.id`. |
| `user_public_key` | `key_id`, `user_id`, `purpose`, `algorithm`, `public_key`, `fingerprint`, `status`, `created_at`, `revoked_at`; unterstützt getrennte ECDH- und ECDSA-Schlüsselversionen. |
| `chat_room` | `room_id`, `room_type`, `name`, `created_by`, `created_at`, `deleted_at`; `room_type` ist `private` oder `group`. |
| `room_member` | `membership_id`, `room_id`, `user_id`, `status`, `joined_at`, `left_at`; beschreibt Mitgliedschaft, nicht eine zusätzliche Systemrolle. |
| `message` | `message_id`, `stored_seq`, `room_id`, `sender_id`, `sender_signing_key_id`, `target_type`, `target_id`, `client_timestamp_ms`, `iv`, `ciphertext`, `signature`, `stored_at`, `delete_after`. |
| `message_key_envelope` | `message_id`, `recipient_user_id`, `encrypted_key`, `algorithm`, `created_at`; pro Nachricht und berechtigtem Empfänger genau ein Umschlag des neuen Nachrichtenschlüssels. |
| `system_ack` | `ack_id`, `message_id`, `ack_type`, `recipient_user_id`, `occurred_at`, `delete_after`; `ack_type` ist ausschließlich `server_ack` oder `delivery_ack`. |

`message.target_id` bewahrt den signierten Wert aus dem Nachrichtenvertrag unverändert. Bei privaten Nachrichten bezeichnet er den Empfänger, bei Gruppennachrichten die Gruppe. `message.room_id` ist die relationale Zuordnung für Historie, Mitgliedschaftsprüfung und Abfragen. Das Gateway muss vor der Veröffentlichung sicherstellen, dass `target_id`, `room_id`, Raumtyp und aktive Mitgliedschaften zusammenpassen.

`message_key_envelope` ersetzt die bisherige Tabelle `room_key_envelope`. Ein Umschlag gehört immer zu einer einzelnen Nachricht und einem konkreten Empfänger. Dadurch existiert kein zentraler Raumschlüssel, dessen Verlust oder Offenlegung einen gesamten Raum betreffen würde.

### 3.3 ER-Diagramm

```mermaid
erDiagram
    AUTH_USERS ||--o| USER_PROFILE : besitzt
    USER_PROFILE ||--o{ USER_PUBLIC_KEY : registriert
    USER_PROFILE ||--o{ CHAT_ROOM : erstellt
    USER_PROFILE ||--o{ ROOM_MEMBER : nimmt_teil
    CHAT_ROOM ||--o{ ROOM_MEMBER : hat
    CHAT_ROOM ||--o{ MESSAGE : enthaelt
    USER_PROFILE ||--o{ MESSAGE : sendet
    USER_PUBLIC_KEY ||--o{ MESSAGE : signiert
    MESSAGE ||--o{ MESSAGE_KEY_ENVELOPE : besitzt
    USER_PROFILE ||--o{ MESSAGE_KEY_ENVELOPE : empfaengt
    MESSAGE ||--o{ SYSTEM_ACK : bestaetigt
    USER_PROFILE ||--o{ SYSTEM_ACK : erhaelt

    AUTH_USERS {
        uuid id PK
    }

    USER_PROFILE {
        uuid user_id PK, FK
        string username UK
        string display_name
        timestamptz created_at
        timestamptz deleted_at
    }

    USER_PUBLIC_KEY {
        uuid key_id PK
        uuid user_id FK
        string purpose
        string algorithm
        bytea public_key
        string fingerprint UK
        string status
        timestamptz created_at
        timestamptz revoked_at
    }

    CHAT_ROOM {
        uuid room_id PK
        string room_type
        string name
        uuid created_by FK
        timestamptz created_at
        timestamptz deleted_at
    }

    ROOM_MEMBER {
        uuid membership_id PK
        uuid room_id FK
        uuid user_id FK
        string status
        timestamptz joined_at
        timestamptz left_at
    }

    MESSAGE {
        uuid message_id PK
        bigint stored_seq UK
        uuid room_id FK
        uuid sender_id FK
        uuid sender_signing_key_id FK
        string target_type
        uuid target_id
        bigint client_timestamp_ms
        bytea iv
        bytea ciphertext
        bytea signature
        timestamptz stored_at
        timestamptz delete_after
    }

    MESSAGE_KEY_ENVELOPE {
        uuid message_id PK, FK
        uuid recipient_user_id PK, FK
        bytea encrypted_key
        string algorithm
        timestamptz created_at
    }

    SYSTEM_ACK {
        uuid ack_id PK
        uuid message_id FK
        string ack_type
        uuid recipient_user_id FK
        timestamptz occurred_at
        timestamptz delete_after
    }
```

Dieses Modell ist die Grundlage für das Klassendiagramm. SQL-Migrationen dürfen technische Details wie konkrete Enum-Typen oder Feldlängen ergänzen, aber keine der dargestellten Entitäten, Beziehungen oder Aufbewahrungsregeln ohne abgestimmte Änderung dieser Seite ersetzen.

## 4. Nachrichten- und Queue-Vertrag

### 4.1 Nachrichtenformat

Der verbindliche Mindestvertrag lautet:

```json
{
  "messageId": "uuid-v4",
  "senderId": "user-123",
  "targetId": "user-456-or-group-789",
  "timestamp": 1782129600000,
  "payload": {
    "encryptedKey": "base64...",
    "iv": "base64...",
    "ciphertext": "base64...",
    "signature": "base64..."
  }
}
```

| JSON-Feld | Relationale Ablage |
| --- | --- |
| `messageId` | `message.message_id`; Idempotenzschlüssel |
| `senderId` | `message.sender_id` |
| `targetId` | `message.target_id`; bei privaten Nachrichten Empfänger, bei Gruppennachrichten Gruppe |
| `timestamp` | `message.client_timestamp_ms`; unverändert als Unix-Millisekundenwert |
| `payload.encryptedKey` | `message_key_envelope.encrypted_key` für den jeweiligen Empfänger |
| `payload.iv` | `message.iv` |
| `payload.ciphertext` | `message.ciphertext` |
| `payload.signature` | `message.signature` |

Die Signatur bindet mindestens `messageId`, `senderId`, `targetId`, `timestamp`, `encryptedKey`, `iv` und `ciphertext` in einer dokumentierten kanonischen Darstellung. Der Vertrag enthält weder Klartext noch private Schlüssel. Für Gruppen werden die empfängerbezogenen verschlüsselten Nachrichtenschlüssel als mehrere `message_key_envelope`-Datensätze derselben `messageId` normalisiert; die genaue Serialisierung mehrerer Umschläge ist im Protokollvertrag festzulegen, ohne das relationale Modell zu verändern.

### 4.2 RabbitMQ-Vertrag und Queue-Trennung

- Topic-Exchange: `chat_events`
- Private Nachricht: `msg.private.<empfängerId>`
- Gruppennachricht: `msg.group.<gruppeId>`
- Persistenzpfad: permanente `storage.queue`, Binding `msg.#`
- Zustellpfad: permanente `delivery.queue`, Binding für alle zustellbaren `msg.#`-Ereignisse
- Persistenz-DLQ: `chat_dlq_storage`

`storage.queue` und `delivery.queue` sind getrennte Consumer-Pfade. Storage Worker und Delivery Service dürfen sich nicht dieselbe Queue teilen, da konkurrierende Consumer einer gemeinsamen Queue eine Nachricht nur an einen der beiden Pfade ausliefern würden.

## 5. Integritätsregeln und Indizes

Die Datenbank erzwingt mindestens folgende Regeln:

- `user_profile.user_id` referenziert `auth.users.id`; das Anwendungsschema speichert keine Passwörter.
- `user_profile.username` und `user_public_key.fingerprint` sind eindeutig.
- `user_public_key.purpose` ist auf `key_agreement` und `signing` beschränkt; `status` auf definierte Werte wie `active` und `revoked`.
- Pro `(room_id, user_id)` darf höchstens eine aktive Mitgliedschaft existieren.
- `chat_room.room_type` ist auf `private` und `group` beschränkt.
- `message.message_id` ist eindeutig und dient als Idempotenzschlüssel.
- `message.sender_signing_key_id` referenziert die Schlüsselversion, mit der das Gateway die Signatur geprüft hat.
- Pro `(message_id, recipient_user_id)` existiert höchstens ein Nachrichten-Schlüsselumschlag.
- `system_ack.ack_type` erlaubt ausschließlich `server_ack` und `delivery_ack`.
- Pro `(message_id, ack_type, recipient_user_id)` existiert höchstens eine Systembestätigung.
- `message.delete_after` und `system_ack.delete_after` werden beim Insert auf 30 Tage nach dem maßgeblichen Speicherzeitpunkt gesetzt.
- Nachrichten werden nicht unkontrolliert über Profil- oder Raum-Kaskaden gelöscht. Fachliche Löschung und die 30-Tage-Retention werden über explizite Jobs beziehungsweise Transaktionen umgesetzt.

Mindestens folgende Indizes sind vorgesehen:

```sql
CREATE UNIQUE INDEX uq_room_member_active
    ON room_member (room_id, user_id)
    WHERE left_at IS NULL AND status = 'active';

CREATE INDEX idx_room_member_user
    ON room_member (user_id, room_id);

CREATE INDEX idx_message_room_history
    ON message (room_id, stored_seq DESC);

CREATE INDEX idx_message_room_client_order
    ON message (room_id, client_timestamp_ms, message_id);

CREATE INDEX idx_message_retention
    ON message (delete_after);

CREATE INDEX idx_envelope_recipient
    ON message_key_envelope (recipient_user_id, message_id);

CREATE INDEX idx_ack_retention
    ON system_ack (delete_after);
```

Die Historie wird per Keyset-Pagination geladen:

```sql
SELECT *
FROM message
WHERE room_id = $1 AND stored_seq < $2
ORDER BY stored_seq DESC
LIMIT $3;
```

Das Frontend vereinigt Live- und Historiennachrichten eventual-consistent und sortiert sie pro Raum nach `client_timestamp_ms`; bei identischen Werten dient `message_id` als deterministischer Tie-Breaker. `stored_seq` bleibt ausschließlich der stabile Datenbank-Cursor.

## 6. Persistenz-, Zustell- und Fehlerpfad

1. Der Client erzeugt `messageId`, einen Unix-Timestamp in Millisekunden und einen neuen 256-Bit-AES-GCM-Schlüssel, verschlüsselt die Nachricht und erstellt die empfängerbezogenen Schlüsselumschläge.
2. Das Chat-Gateway prüft Supabase-JWT beziehungsweise WebSocket-Ticket, aktive Mitgliedschaft, Nachrichtenformat und ECDSA-Signatur.
3. Das Gateway veröffentlicht die akzeptierte Nachricht persistent am Exchange `chat_events` und verwendet Publisher Confirms.
4. RabbitMQ stellt dasselbe Ereignis unabhängig in `storage.queue` und `delivery.queue` bereit.
5. Der Storage Worker konsumiert `storage.queue`, normalisiert Nachricht und Schlüsselumschläge und schreibt sie in einer kurzen PostgreSQL-Transaktion.
6. Ein erneuter Zustellversuch wird über `message_id` idempotent behandelt. Bereits vollständig gespeicherte Nachrichten erzeugen keinen zweiten fachlichen Datensatz.
7. Erst nach erfolgreichem Commit bestätigt der Storage Worker die RabbitMQ-Nachricht. Danach wird ein `server_ack` erzeugt. Für eine durch `server_ack` bestätigte Persistenz gilt im PoC RPO 0.
8. Bei einem Datenbank- oder Worker-Fehler erfolgen insgesamt höchstens drei Verarbeitungsversuche. Danach wird die Nachricht nach `chat_dlq_storage` verschoben und dort höchstens sieben Tage aufbewahrt.
9. Der Delivery Service konsumiert ausschließlich `delivery.queue`, ermittelt `userId -> gatewayId` in Redis und veröffentlicht den Zustellauftrag über den internen Pub/Sub-Kanal des zuständigen Gateways.
10. Nach erfolgreicher Zustellung an den Empfänger-Client darf ein `delivery_ack` erzeugt werden. Eine Lesebestätigung wird weder erzeugt noch gespeichert.
11. Ist der Empfänger offline oder fehlt die Gateway-Zuordnung, bleibt die Nachricht in Supabase PostgreSQL verfügbar und wird später über den `stored_seq`-Cursor nachgeladen.

Ein RabbitMQ Publisher Confirm bestätigt nur die Annahme durch den Broker. Es ist kein Datenbank-Commit und darf daher nicht als `server_ack` an den Client weitergegeben werden.

## 7. Redis-Daten und TTL-Regeln

| Schlüssel/Kanal | Inhalt | TTL beziehungsweise Semantik |
| --- | --- | --- |
| `ws_ticket:<ticket>` | Benutzer-ID und einmaliger WebSocket-Verbindungsnachweis | Exakt 30 Sekunden; bei erfolgreicher Verwendung sofort atomar lesen und löschen |
| `presence:<userId>` | aktueller Presence-Status und Ablaufzeit | Kurze operative TTL; durch Heartbeat erneuern; niemals länger als 30 Tage |
| `gateway_for_user:<userId>` | zuständige Gateway-ID | Operative TTL; bei Verbindung und Heartbeat erneuern; beim Disconnect löschen; niemals länger als 30 Tage |
| interner Gateway-Pub/Sub-Kanal | flüchtiger Zustellauftrag | Keine Speicherung; At-most-once |

Für gespeicherte Redis-Schlüssel gilt ausnahmslos eine TTL. Die allgemeine Obergrenze von 30 Tagen ersetzt nicht die kürzeren Sicherheits- und Betriebs-TTLs. Nach Ablauf eines Presence- oder Gateway-Schlüssels wird der Benutzer als offline behandelt; die Nachricht bleibt über PostgreSQL nachladbar.

## 8. Löschung, Backups und Wiederherstellung

### 8.1 Automatisierte Löschung

Ein mindestens täglich ausgeführter, idempotenter Löschjob entfernt in kleinen Batches:

1. `system_ack`-Datensätze mit `delete_after <= now()`;
2. `message_key_envelope`-Datensätze der abgelaufenen Nachrichten;
3. `message`-Datensätze mit `delete_after <= now()`.

Benutzer-, Raum- und Mitgliedschaftsdaten bleiben bis zur fachlichen Konten- beziehungsweise Raumlöschung erhalten. Öffentliche Schlüsselversionen dürfen nicht gelöscht werden, solange noch Nachrichten oder Signaturreferenzen auf sie zeigen. Löschvorgänge müssen protokolliert werden, ohne Nachrichteninhalt, Schlüsselmaterial oder vollständige Tokens in Logs aufzunehmen.

### 8.2 Backups

Der PoC verwendet die Backups des gewählten Supabase-Managed-Tarifs. Das tatsächlich verfügbare Wiederherstellungsfenster wird im Betrieb dokumentiert und regelmäßig durch einen Restore-Test geprüft. Eine Löschung aus der aktiven Datenbank entfernt Daten nicht rückwirkend aus bereits erstellten Backups; diese verschwinden erst mit Ablauf des tarifabhängigen Backup-Fensters.

Das lokale Supabase-CLI-Profil dient Entwicklung, Migrationen und Integrationstests. Es ist kein produktives Self-Hosting und ersetzt keine verwalteten Backups.

## 9. Sicherheit, Zugriffstrennung und Migrationen

- Auf allen Anwendungstabellen wird Row Level Security aktiviert, sofern sie über die Supabase Data API erreichbar sind.
- RLS-Policies verwenden die authentifizierte Supabase-Identität und aktive `room_member`-Datensätze. Ein Benutzer darf nur das eigene Profil, zulässige Raumdaten, für ihn bestimmte Schlüsselumschläge und Nachrichten berechtigter Räume lesen.
- Der Browser enthält nur den veröffentlichbaren Supabase-Schlüssel, niemals `service_role`- oder andere Secret-Schlüssel.
- Storage Worker und Delivery Service erhalten getrennte Minimalrechte. Der Storage Worker darf Nachrichten persistieren, der Delivery Service benötigt keinen allgemeinen Schreibzugriff auf fachliche Tabellen.
- Migrationen laufen mit einer getrennten Owner-Rolle und werden ausschließlich als versionierte SQL-Dateien in Git verwaltet.
- Logs enthalten keine Klartexte, Passwörter, privaten Schlüssel, vollständigen JWTs oder Base64-Payloads.
- Verschlüsselte Payloads und dafür vorgesehene Redis-Daten werden at rest geschützt; externe Verbindungen verwenden TLS.

## 10. Verbindliche Prüfkriterien

Die Datenhaltung ist implementierungskonform, wenn folgende Tests reproduzierbar erfolgreich sind:

1. `user_profile.user_id` kann nur für eine vorhandene `auth.users.id` angelegt werden; das Anwendungsschema enthält kein Passwortfeld.
2. Eine gültige Nachricht wird mit ihrem unveränderten `messageId`, `senderId`, `targetId`, Unix-Millisekunden-Timestamp, IV, Ciphertext, Signatur und den empfängerbezogenen Schlüsselumschlägen gespeichert.
3. Dieselbe RabbitMQ-Nachricht kann mehrfach zugestellt werden, erzeugt aber nur einen `message`-Datensatz und pro Empfänger höchstens einen Schlüsselumschlag.
4. Der Storage Worker bestätigt `storage.queue` erst nach erfolgreichem Datenbank-Commit; `server_ack` entsteht erst danach.
5. Nach drei fehlgeschlagenen Persistenzversuchen liegt die Nachricht in `chat_dlq_storage`; nach spätestens sieben Tagen wird sie gelöscht oder kontrolliert exportiert.
6. Der Delivery Service verarbeitet `delivery.queue` unabhängig vom Storage Worker. Ein Ausfall des Live-Pfads verhindert nicht die spätere Offline-Synchronisation.
7. Ein WebSocket-Ticket ist genau einmal und höchstens 30 Sekunden verwendbar.
8. Nach Ablauf der Presence- oder Gateway-TTL wird ein Benutzer als offline behandelt; die Chat-Historie bleibt in PostgreSQL verfügbar.
9. Es werden ausschließlich `server_ack` und `delivery_ack` akzeptiert. Ein `read_ack` verletzt den Datenbank- und Event-Vertrag.
10. Der tägliche Löschjob entfernt Nachrichten, Schlüsselumschläge und Systembestätigungen nach 30 Tagen, nicht aber weiterhin benötigte Profil-, Raum-, Mitgliedschafts- oder Public-Key-Daten.
11. Nicht berechtigte Benutzer können weder Raumhistorie noch fremde Schlüsselumschläge abrufen.
12. Datenbank, Broker, Redis und Logs enthalten keinen Klartext, kein Passwort, keinen privaten E2EE-Schlüssel und keinen unverschlüsselten AES-Schlüssel.
13. Ein Restore innerhalb des verfügbaren Supabase-Backup-Fensters stellt die fachlich erforderlichen Raum- und verschlüsselten Nachrichtendaten wieder her.

## 11. Quellen

- [Finalisierte Anforderungsanalyse](Anforderungsanalyse), insbesondere FA-03 bis FA-11 sowie Abschnitte 5 und 9.
- [Supabase Auth Architecture](https://supabase.com/docs/guides/auth/architecture)
- [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Supabase Database Backups](https://supabase.com/docs/guides/platform/backups)
- [PostgreSQL Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html)
- [RabbitMQ Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms)
- [RabbitMQ Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx)
- [Redis Pub/Sub Delivery Semantics](https://redis.io/docs/latest/develop/pubsub/)
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
