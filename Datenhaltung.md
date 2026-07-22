# Datenhaltung

## 1. Ziel und Architekturentscheidung

Die Datenhaltung muss drei Anforderungen gleichzeitig erfüllen: dauerhafte Chat-Historien, konsistente Raum- und Berechtigungsdaten sowie den Schutz der Ende-zu-Ende-verschlüsselten Kommunikation. Als **zentrale Anwendungsdatenbank wird PostgreSQL** eingesetzt. Die Entscheidung entspricht der aktuellen Technologieauswahl und der vorhandenen Docker-Compose-Konfiguration mit PostgreSQL 18.

Diese Seite folgt bewusst der neueren Zielarchitektur aus [Technologien und Programmiersprachen](Technologien-und-Programmiersprachen): Keycloak/OIDC für die Identität, PostgreSQL für fachliche Daten und Redis nur für Laufzeitdaten. Die älteren Beschreibungen eines eigenen Auth Service mit Redis-Sessions sind in Systemarchitektur, Dockerumgebung und Testkonzept noch nicht vollständig angepasst. Diese Abweichung wird daher nicht verschwiegen, sondern in den [offenen Entscheidungen](#11-offene-entscheidungen) festgehalten.

PostgreSQL ist die fachliche **Source of Truth** für Profile, Räume, Mitgliedschaften, öffentliche Schlüssel, verschlüsselte Raumschlüssel und verschlüsselte Nachrichten. Redis und RabbitMQ ergänzen diese Datenbank, ersetzen sie aber nicht:

- **PostgreSQL** speichert dauerhafte und relationale Anwendungsdaten.
- **Keycloak mit eigener PostgreSQL-Datenbank oder eigenem Schema** verwaltet Identitäten, Passwörter und Anmeldesitzungen.
- **Redis** speichert kurzlebige Laufzeitdaten wie Presence und Gateway-Zuordnungen.
- **RabbitMQ** puffert und verteilt Arbeitsaufträge für Speicherung und Zustellung.
- **Der Client** verwahrt private Schlüssel, entschlüsselte Raumschlüssel und Klartextnachrichten. Diese Daten dürfen den Client nicht unverschlüsselt verlassen.

Damit werden die älteren Alternativen `PostgreSQL / MongoDB`, ein selbst gespeicherter `passwort_hash` und ein Klartextfeld `inhalt` verworfen. PostgreSQL unterstützt die benötigten Viele-zu-viele-Beziehungen mit Primär-, Eindeutigkeits- und Fremdschlüssel-Constraints und bietet Transaktionen für zusammengehörige Änderungen [Q1, Q2].

## 2. Verteilung der Daten auf die Speichersysteme

| Daten | Speicherort | Dauerhaft? | Rolle |
|---|---|---:|---|
| Benutzerkonto, Passwort, Login-Sitzung, Rollen | Keycloak-Datenbank | Ja | Identität und Authentifizierung; nicht Bestandteil des Anwendungsschemas |
| Chat-Profil und Keycloak-Referenz | PostgreSQL | Ja | Zuordnung der externen Identität zu den Chat-Daten |
| Öffentliche E2EE-Schlüssel und Fingerprints | PostgreSQL | Ja | Schlüsselverzeichnis und Prüfung historischer Signaturen |
| Räume, Mitgliedschaften und Berechtigungen | PostgreSQL | Ja | Autorisierung und fachliche Konsistenz |
| Für Teilnehmer verschlüsselte Raumschlüssel | PostgreSQL | Ja | Schlüsselumschläge (*key envelopes*); kein privater Schlüssel |
| Chiffretext, Nonce/IV, Authentifizierungs-Tag, Signatur und Metadaten | PostgreSQL | Ja | Persistente Chat-Historie und Offline-Synchronisation |
| Zustell- und Lesebestätigungen | PostgreSQL | Optional, dauerhaft | Synchronisation zwischen mehreren Geräten und Anzeige des Status |
| Online-Status und `user_id → gateway_id` | Redis mit TTL | Nein, rekonstruierbar | Schnelles Routing zu einer aktiven WebSocket-Verbindung |
| `storage.queue`, `delivery.queue`, Retry- und Dead-Letter-Nachrichten | RabbitMQ | Bis zur Verarbeitung | Entkopplung, Lastpufferung und Fehlerbehandlung |
| Private E2EE-Schlüssel, Klartext und entschlüsselte Raumschlüssel | Sicherer Speicher des Clients | Geräteabhängig | Verlassen das Endgerät nicht unverschlüsselt |

Redis Pub/Sub besitzt eine **At-most-once-Semantik**: Ist ein Gateway nicht verbunden, geht der Zustellbefehl verloren. Deshalb wird eine Chatnachricht immer aus PostgreSQL nachladbar gehalten; Redis darf nie die einzige Kopie sein [Q7]. Auch die aktivierte Redis-AOF-Persistenz verbessert nur die Wiederanlaufzeit des Laufzeitspeichers und macht Redis nicht zur Chat-Historie [Q8].

## 3. Logisches Datenmodell

### 3.1 Entitäten

| Tabelle | Zweck und zentrale Felder |
|---|---|
| `user_profile` | Interne `user_id`, eindeutiger OIDC-`sub` aus Keycloak, Benutzername, Anzeigename und Zeitstempel. Es werden **keine Passwörter** gespeichert. |
| `user_public_key` | Versionierte öffentliche Schlüssel mit Algorithmus, Fingerprint, Status und Gültigkeitszeitraum. Alte Schlüssel bleiben für die Prüfung historischer Signaturen erhalten. |
| `chat_room` | Einzel- oder Gruppenchat, optionaler Name, Ersteller und Erstellungszeit. |
| `room_member` | Viele-zu-viele-Zuordnung zwischen Profil und Raum einschließlich Rolle, Beitritts- und Austrittszeit. |
| `room_key_envelope` | Eine Version des symmetrischen Raumschlüssels, für jeden berechtigten Teilnehmer separat mit dessen öffentlichem Schlüssel verschlüsselt. |
| `message` | Clientseitig erzeugte Nachrichten-ID, Raum, Absender, Schlüsselversion, Chiffretext, Nonce, Authentifizierungs-Tag, Signatur sowie Client- und Serverzeit. |
| `message_receipt` | Optionaler Zustell- oder Lesestatus je Empfänger. Die Kombination aus Nachricht, Empfänger und Status ist eindeutig. |

Der OIDC-`sub` wird als Zeichenkette gespeichert, weil er eine vom Identity Provider vergebene externe Kennung ist. Zwischen der Anwendungsdatenbank und einer getrennten Keycloak-Datenbank besteht bewusst kein technischer Fremdschlüssel. Die Konsistenz dieser Zuordnung wird über den validierten Token und den User-Directory-Service hergestellt. Keycloak unterstützt eine eigene Datenbank beziehungsweise ein konfigurierbares Datenbankschema [Q9].

### 3.2 ER-Diagramm

```mermaid
erDiagram
    USER_PROFILE ||--o{ USER_PUBLIC_KEY : besitzt
    USER_PROFILE ||--o{ ROOM_MEMBER : nimmt_teil
    CHAT_ROOM ||--o{ ROOM_MEMBER : hat
    USER_PROFILE ||--o{ CHAT_ROOM : erstellt
    CHAT_ROOM ||--o{ ROOM_KEY_ENVELOPE : verwaltet
    USER_PROFILE ||--o{ ROOM_KEY_ENVELOPE : empfaengt
    CHAT_ROOM ||--o{ MESSAGE : enthaelt
    USER_PROFILE ||--o{ MESSAGE : sendet
    USER_PUBLIC_KEY ||--o{ MESSAGE : signiert
    MESSAGE ||--o{ MESSAGE_RECEIPT : hat
    USER_PROFILE ||--o{ MESSAGE_RECEIPT : bestaetigt

    USER_PROFILE {
        uuid user_id PK
        string keycloak_subject UK
        string username UK
        string display_name
        timestamptz created_at
        timestamptz deleted_at
    }

    USER_PUBLIC_KEY {
        uuid key_id PK
        uuid user_id FK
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
    }

    ROOM_MEMBER {
        uuid membership_id PK
        uuid room_id FK
        uuid user_id FK
        string role
        timestamptz joined_at
        timestamptz left_at
    }

    ROOM_KEY_ENVELOPE {
        uuid envelope_id PK
        uuid room_id FK
        uuid recipient_user_id FK
        int key_version
        bytea encrypted_room_key
        string algorithm
        timestamptz created_at
    }

    MESSAGE {
        uuid message_id PK
        bigint stored_seq UK
        uuid room_id FK
        uuid sender_id FK
        uuid sender_key_id FK
        int key_version
        bytea ciphertext
        bytea nonce
        bytea auth_tag
        bytea signature
        timestamptz client_created_at
        timestamptz stored_at
    }

    MESSAGE_RECEIPT {
        uuid receipt_id PK
        uuid message_id FK
        uuid recipient_user_id FK
        string status
        timestamptz occurred_at
    }
```

Das Diagramm beschreibt ein logisches Zielschema. Exakte Feldlängen, Kryptografiealgorithmen und Löschregeln werden in versionierten SQL-Migrationen festgelegt. `bytea` eignet sich für binäre Chiffretexte, Signaturen und Schlüsselmaterial; alle fachlichen Zeitangaben werden als `timestamptz` in UTC gespeichert.

## 4. Integritätsregeln und Indizes

Die wichtigsten Regeln sollen in PostgreSQL und nicht ausschließlich im Anwendungscode erzwungen werden:

- Jede Tabelle besitzt einen Primärschlüssel.
- `user_profile.keycloak_subject`, `user_profile.username` und `user_public_key.fingerprint` sind eindeutig.
- Pro Raum und Benutzer darf nur eine aktive Mitgliedschaft existieren.
- Ein Schlüsselumschlag ist pro `(room_id, key_version, recipient_user_id)` eindeutig.
- `message.message_id` ist eindeutig und dient gleichzeitig als Idempotenzschlüssel.
- `message.sender_key_id` referenziert genau die öffentliche Schlüsselversion, mit der die Signatur geprüft wurde.
- `room_type`, Rollen, Schlüsselstatus und Receipt-Status werden durch `CHECK`-Constraints auf erlaubte Werte beschränkt.
- Das Löschen eines Raums oder Profils erfolgt nicht unkontrolliert über Kaskaden. Die Aufbewahrungs- und Anonymisierungsregeln müssen vor der Implementierung festgelegt werden.

Für die typischen Abfragen sind mindestens folgende Indizes vorgesehen:

```sql
CREATE INDEX idx_message_room_history
    ON message (room_id, stored_seq DESC);

CREATE INDEX idx_room_member_user
    ON room_member (user_id, room_id);

CREATE INDEX idx_key_envelope_recipient
    ON room_key_envelope (recipient_user_id, room_id, key_version);

CREATE INDEX idx_receipt_recipient_status
    ON message_receipt (recipient_user_id, status, occurred_at DESC);
```

Die Historie wird per **Keyset-Pagination** und nicht mit immer größer werdendem `OFFSET` geladen. `stored_seq` ist eine von PostgreSQL vergebene, monotone Persistenzposition und ermöglicht einen stabilen Cursor:

```sql
SELECT *
FROM message
WHERE room_id = $1 AND stored_seq < $2
ORDER BY stored_seq DESC
LIMIT $3;
```

`stored_seq` definiert die Reihenfolge der erfolgreichen Speicherung, nicht zwingend die tatsächliche zeitliche Reihenfolge des Tippens oder Sendens. Die fachliche Garantie für Nachrichtenreihenfolge bleibt eine offene Architekturentscheidung. Mehrspaltige B-Tree-Indizes sind besonders wirksam, wenn die führenden Spalten den Abfragebedingungen entsprechen [Q3]. Eine zeitbasierte Partitionierung der großen `message`-Tabelle wird erst eingeführt, wenn Messwerte und Datenvolumen sie rechtfertigen; voreilige Partitionierung erhöht die Komplexität [Q4].

## 5. Persistenzpfad und Idempotenz

Der Speicherpfad einer Nachricht ist wie folgt definiert:

1. Der Client erzeugt eine eindeutige `message_id`, verschlüsselt den Inhalt und signiert mindestens Raum-ID, Nachrichten-ID und Chiffretext.
2. Das Chat-Gateway validiert Identität, Mitgliedschaft, Signatur und Nachrichtenformat.
3. Das Gateway veröffentlicht die Nachricht persistent am RabbitMQ-Exchange und verwendet Publisher Confirms. Ein Broker-Confirm bedeutet nur, dass RabbitMQ die Nachricht angenommen hat; er bestätigt noch keine Speicherung in PostgreSQL.
4. Der Storage Worker konsumiert `storage.queue` mit manuellem Acknowledgement.
5. Der Worker führt den Insert in einer kurzen Datenbanktransaktion aus. Ein wiederholter Zustellversuch wird durch `message_id` und `INSERT ... ON CONFLICT DO NOTHING` idempotent behandelt.
6. Erst **nach erfolgreichem Commit** bestätigt der Worker die RabbitMQ-Nachricht mit ACK.
7. Bei einem nicht behebbaren Datenbank- oder Validierungsfehler verwendet der Worker gemäß aktueller Architektur NACK mit `requeue=false`. Eine konfigurierte Dead-Letter-Exchange leitet die Nachricht in `storage_failed_queue` weiter.
8. Der Delivery Worker verarbeitet seinen Pfad unabhängig. Ist der Empfänger offline, lädt der Client die fehlenden Nachrichten später anhand von `stored_seq` aus PostgreSQL nach.

RabbitMQ kann Nachrichten nach Verbindungsabbrüchen erneut zustellen. Die Dokumentation fordert deshalb idempotente Consumer [Q5]. Consumer Acknowledgements, Publisher Confirms und eine Dead-Letter-Exchange reduzieren Datenverlust, schaffen jedoch keine verteilte ACID-Transaktion zwischen RabbitMQ und PostgreSQL [Q5, Q6].

Da Speicherung und Echtzeit-Zustellung parallel laufen, darf die Benutzeroberfläche eine Nachricht erst nach einer Persistenzbestätigung als dauerhaft gespeichert anzeigen. Andernfalls könnte eine Nachricht bereits zugestellt worden sein, obwohl ihre Speicherung in der DLQ gelandet ist. Das konkrete `message.persisted`-Bestätigungsereignis muss mit dem Nachrichtenprotokoll abgestimmt werden.

## 6. Konsistenz- und Fehlermodell

| Bereich | Garantie und Konsequenz |
|---|---|
| PostgreSQL-Transaktion | Änderungen wie Raum, erste Mitglieder und Schlüsselumschläge werden gemeinsam committed oder gemeinsam zurückgerollt. Für konkurrierende fachliche Änderungen kann eine höhere Isolation oder explizite Sperre nötig sein [Q2]. |
| RabbitMQ → Storage Worker | At-least-once-Verarbeitung wird angestrebt; doppelte Zustellungen sind möglich und werden über `message_id` neutralisiert. |
| Redis Pub/Sub | At-most-once; nur Optimierung der Online-Zustellung, niemals dauerhafte Quelle [Q7]. |
| Offline-Synchronisation | PostgreSQL ist maßgeblich. Der Client lädt ab seinem letzten `stored_seq`-Cursor nach. |
| E2EE | Der Server kann Chiffretext und Signatur speichern und weiterleiten, aber den Nachrichteninhalt nicht entschlüsseln. |

Die Standard-Isolation `READ COMMITTED` genügt für einfache, idempotente Nachrichten-Inserts. Änderungen mit konkurrierenden Mitgliedschaften oder Schlüsselrotationen müssen als klar begrenzte Transaktion entworfen und bei Serialisierungsfehlern wiederholbar sein. Lange Transaktionen werden vermieden, da sie Sperren, Verbindungspools und Wartungsprozesse belasten.

## 7. Sicherheit und Datenschutz

### Ende-zu-Ende-Verschlüsselung

In PostgreSQL werden ausschließlich verschlüsselte Nachrichten gespeichert. Zum gespeicherten Datensatz gehören Chiffretext, Nonce beziehungsweise IV, Authentifizierungs-Tag, Algorithmus-/Protokollversion, Signatur und die Referenz auf den verwendeten öffentlichen Schlüssel. **Nicht gespeichert werden Klartext, private Benutzer-Schlüssel oder unverschlüsselte Raumschlüssel.** Die Speicherung versionierter Schlüsselumschläge erlaubt eine spätere Rotation, ohne geheime Schlüssel auf den Server zu übertragen. Die genaue Kryptografie bleibt Teil der separaten Protokollspezifikation; das Projekt behauptet damit nicht, das vollständige Signal-Protokoll zu implementieren [Q10, Q11].

### Trennung von Identitäts- und Anwendungsdaten

Keycloak verwaltet Passwörter, Login-Sitzungen und Identity-Provider-Rollen in einer eigenen Datenbank oder mindestens in einem eigenen Schema mit eigenem Datenbankbenutzer. Das Chat-Anwendungsschema speichert nur den OIDC-`sub` als externe Referenz. Der Storage Worker erhält ausschließlich die für Nachrichten benötigten Rechte; Migrationen werden mit einem getrennten Schema-Owner ausgeführt. Datenbankverbindungen, Backups und WAL-Archive müssen zusätzlich transport- beziehungsweise datenträgerverschlüsselt sein.

### Datenminimierung

E2EE schützt den Nachrichteninhalt, nicht automatisch Metadaten wie Teilnehmer, Raumzuordnung, Zeitstempel, IP-Logs oder Aktivitätsmuster. Deshalb werden nur fachlich erforderliche Metadaten gespeichert und Payloads, Tokens sowie Schlüsselmaterial nicht in Anwendungslogs geschrieben. OWASP empfiehlt, sensible Informationen nach Möglichkeit gar nicht erst zu speichern und kryptografische Schlüssel von den verschlüsselten Daten zu trennen [Q11]. Die Grundsätze der Zweckbindung, Datenminimierung und Speicherbegrenzung sowie angemessene Sicherheits- und Wiederherstellungsmaßnahmen müssen in einem Lösch- und Betriebskonzept konkretisiert werden [Q12].

## 8. Backup, Wiederherstellung und Hochverfügbarkeit

Ein Docker-Volume schützt vor dem normalen Neuerstellen eines Containers, ist aber **kein Backup**. Bei Verlust des Hosts, Fehlbedienung oder Beschädigung des Volumes können sonst alle Daten verloren gehen.

Für die Entwicklung genügt ein automatisierter logischer Dump mit verschlüsselter Kopie außerhalb des Docker-Hosts. Für einen produktionsnahen Betrieb sind vorgesehen:

- regelmäßige PostgreSQL-Basisbackups;
- kontinuierliche Archivierung der WAL-Dateien für Point-in-Time Recovery;
- getrennte Sicherung der Anwendungs- und Keycloak-Datenbank;
- Verschlüsselung der Backups und restriktive Zugriffsrechte;
- definierte Aufbewahrungsfristen;
- regelmäßige, dokumentierte Restore-Tests;
- Überwachung des letzten erfolgreichen Backups und des WAL-Archivs.

PostgreSQL beschreibt SQL-Dumps, Dateisystem-Backups und kontinuierliche Archivierung als unterschiedliche Sicherungsstrategien. WAL-Archivierung ermöglicht die Wiederherstellung auf einen bestimmten Zeitpunkt [Q13, Q14]. Vor dem Betrieb müssen RPO (maximal akzeptabler Datenverlust) und RTO (maximal akzeptable Wiederherstellungszeit) festgelegt werden.

Die aktuelle Compose-Umgebung besitzt je **eine** PostgreSQL-, Redis- und RabbitMQ-Instanz. Volumes und automatische Neustarts erhöhen die Wiederanlauffähigkeit, beseitigen aber keine Single Points of Failure. Echte Hochverfügbarkeit benötigt später Replikation, automatisches Failover, mehrere Broker-/Keycloak-Instanzen und Backups außerhalb des Hosts. Diese Erweiterung darf erst nach Last- und Ausfalltests erfolgen.

## 9. Migrationen und Betrieb

Das Schema wird ausschließlich durch versionierte SQL-Migrationen verändert. Migrationen werden in Git gespeichert, in CI gegen eine leere sowie eine aktualisierte Testdatenbank geprüft und genau einmal vor dem Start inkompatibler Services ausgeführt. Automatische Schema-Synchronisation aus ORM-Modellen ist in Produktion nicht vorgesehen.

Wichtige Betriebsmetriken sind:

- Datenbankverbindungen und Auslastung des Connection Pools;
- Transaktions- und Abfragezeiten;
- Größe und Wachstum der `message`-Tabelle und ihrer Indizes;
- Anzahl wartender Nachrichten in `storage.queue` und `storage_failed_queue`;
- Rate von NACKs, Redeliveries und Idempotenzkonflikten;
- Alter des letzten erfolgreichen Backups und Ergebnis des letzten Restore-Tests;
- Redis-Speicher, abgelaufene Presence-Schlüssel und Pub/Sub-Fehler.

## 10. Prüfkriterien

Die Datenhaltung gilt für den Projektumfang als funktionsfähig, wenn folgende Tests reproduzierbar erfolgreich sind:

1. Eine gespeicherte verschlüsselte Nachricht ist nach Neustart aller Anwendungscontainer weiterhin abrufbar.
2. Dieselbe RabbitMQ-Nachricht kann zweimal zugestellt werden, erzeugt aber nur einen `message`-Datensatz.
3. Ein ACK erfolgt erst nach dem Datenbank-Commit.
4. Ein erzwungener Datenbankfehler erzeugt einen nachvollziehbaren Eintrag in `storage_failed_queue` und keine falsche Persistenzbestätigung.
5. Ein offline geschalteter Client kann verpasste Nachrichten anhand seines Cursors vollständig nachladen.
6. Ein nicht berechtigter Benutzer kann weder Raumhistorie noch Schlüsselumschläge abrufen.
7. In Datenbank, Broker und Logs sind kein Klartext, kein Passwort und kein privater E2EE-Schlüssel auffindbar.
8. Ein Backup kann in einer leeren Umgebung wiederhergestellt und fachlich geprüft werden.

## 11. Offene Entscheidungen

Vor der Implementierung müssen folgende Punkte teamweit festgelegt und anschließend auch in Systemarchitektur, Dockerumgebung, Anforderungsanalyse und Testkonzept harmonisiert werden:

- endgültige Bestätigung von Keycloak/OIDC anstelle des älteren eigenen Auth-Service-/Redis-Session-Modells;
- konkretes E2EE-Protokoll, Schlüsselbindung, Schlüsselrotation und Wiederherstellung bei Geräteverlust;
- fachliche Garantie für Nachrichtenreihenfolge;
- begrenzte Retry-Strategie vor der Dead-Letter-Queue und Prozess zur DLQ-Wiederverarbeitung;
- Bedeutung und Aufbewahrung von Zustell- und Lesebestätigungen;
- Löschung, Anonymisierung und Aufbewahrungsdauer von Profilen, Metadaten und Chiffretexten;
- RPO, RTO und Zielverfügbarkeit;
- Zeitpunkt, ab dem Replikation oder Partitionierung tatsächlich erforderlich ist.

## Literatur

- **[L1]** M. Kleppmann und C. Riccomini, *Designing Data-Intensive Applications: The Big Ideas Behind Reliable, Scalable, and Maintainable Systems*, 2. Aufl., O'Reilly Media, 2026. <https://www.oreilly.com/library/view/designing-data-intensive-applications/9781098119058/>
- **[L2]** P. T. Eugster, P. A. Felber, R. Guerraoui und A.-M. Kermarrec, „The Many Faces of Publish/Subscribe“, *ACM Computing Surveys*, Bd. 35, Nr. 2, S. 114–131, 2003. <https://doi.org/10.1145/857076.857078>
- **[L3]** E. A. Brewer, „CAP Twelve Years Later: How the Rules Have Changed“, *Computer*, Bd. 45, Nr. 2, S. 23–29, 2012. <https://doi.org/10.1109/MC.2012.37>
- **[L4]** M. Marlinspike und T. Perrin, *The X3DH Key Agreement Protocol*, Revision 1, 2016. <https://signal.org/docs/specifications/x3dh/>

## Technische Quellen und weiterführende Ressourcen

- **[Q1]** PostgreSQL Global Development Group, *Constraints*, PostgreSQL 18. <https://www.postgresql.org/docs/18/ddl-constraints.html>
- **[Q2]** PostgreSQL Global Development Group, *Transaction Isolation*, PostgreSQL 18. <https://www.postgresql.org/docs/18/transaction-iso.html>
- **[Q3]** PostgreSQL Global Development Group, *Multicolumn Indexes*, PostgreSQL 18. <https://www.postgresql.org/docs/18/indexes-multicolumn.html>
- **[Q4]** PostgreSQL Global Development Group, *Table Partitioning*, PostgreSQL 18. <https://www.postgresql.org/docs/18/ddl-partitioning.html>
- **[Q5]** RabbitMQ, *Consumer Acknowledgements and Publisher Confirms*. <https://www.rabbitmq.com/docs/confirms>
- **[Q6]** RabbitMQ, *Dead Letter Exchanges*. <https://www.rabbitmq.com/docs/dlx>
- **[Q7]** Redis, *Redis Pub/Sub – Delivery Semantics*. <https://redis.io/docs/latest/develop/pubsub/>
- **[Q8]** Redis, *Redis Persistence*. <https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/>
- **[Q9]** Keycloak, *Configuring the Database*. <https://www.keycloak.org/server/db>
- **[Q10]** Signal, *The X3DH Key Agreement Protocol*. <https://signal.org/docs/specifications/x3dh/>
- **[Q11]** OWASP, *Cryptographic Storage Cheat Sheet*. <https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html>
- **[Q12]** Europäische Union, *Verordnung (EU) 2016/679*, insbesondere Art. 5 und Art. 32. <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- **[Q13]** PostgreSQL Global Development Group, *Backup and Restore*, PostgreSQL 18. <https://www.postgresql.org/docs/18/backup.html>
- **[Q14]** PostgreSQL Global Development Group, *Continuous Archiving and Point-in-Time Recovery*, PostgreSQL 18. <https://www.postgresql.org/docs/18/continuous-archiving.html>

Alle Onlinequellen wurden zuletzt am 22. Juli 2026 abgerufen.
