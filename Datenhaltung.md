# Datenhaltung

[Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home) · [Systemarchitektur](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Systemarchitektur) · [API und Kommunikation](https://github.com/EVA-ECS/projekt-dokumentation/wiki/API-und-Kommunikation)

EVA-ECS unterscheidet dauerhafte Fachdaten von flüchtigem Verbindungszustand. Supabase hält Authentifizierungsdaten und die PostgreSQL-Daten für private Gespräche. RabbitMQ puffert die asynchrone Verarbeitung. Redis hält Presence-Informationen mit Ablaufzeit und vermittelt Live-Ereignisse. Die tatsächlichen WebSocket-Objekte bleiben im Speicher der Gateway-Instanz.

Die Beschreibung basiert auf den am **5. Oktober 2026** geprüften Zugriffen und SQL-Dateien. Im Repository liegt kein vollständiger Export des produktiven Basisschemas einschließlich aller RLS-Policies und Trigger vor. Das folgende Modell beschreibt deshalb die von der Anwendung verwendeten Strukturen. Es bestätigt weder den gegenwärtigen Zustand einer entfernten Datenbank noch die dort bereits ausgeführten Migrationen.

## Datenarten und Zuständigkeit

| Daten | Speicherort | Schreibender beziehungsweise verwaltender Bestandteil | Zugriff im Chat |
|---|---|---|---|
| Auth-Benutzer und Sitzungen | Supabase Auth | Supabase über die Auth-API des UserService | JWT-Identität und Sitzungsverwaltung |
| Öffentliche E2EE-Schlüssel | `user_metadata.e2ee_public_key` des Auth-Benutzers | UserService über die Supabase-Admin-API | Veröffentlichung des eigenen und Abruf fremder öffentlicher Schlüssel |
| Profile | PostgreSQL-Tabelle `profiles` | Erzeugungsmechanismus im Basisschema nicht vollständig dokumentiert | Referenz für Teilnehmer und Prüfung vor Raumermittlung |
| Räume und Mitgliedschaften | `rooms`, `room_members` | Storage über die Datenbankfunktion `get_or_create_private_room` | Zuordnung eines privaten Gesprächs zu zwei Profilen |
| Verschlüsselte Nachrichten | `messages` | Storage über PostgREST | Gateway liest den autorisierten Verlauf. |
| Presence | Redis-Schlüssel mit TTL | Gateway | UserService zeigt den Status; Delivery entscheidet über den Live-Versuch. |
| WebSocket-Verbindungen | Prozessspeicher des Gateways | Gateway | Lokale Zuordnung von Nutzer-ID zu Socket |
| Ausstehende Verarbeitung | RabbitMQ-Queues | MassTransit in Gateway, Storage und Delivery | Zeitliche Entkopplung der Schritte |

Private Schlüssel werden über die hier beschriebenen Backend-Schnittstellen nicht übertragen. Wie der Browser diese Schlüssel verwaltet und welche Folgen ein Gerätewechsel hat, erläutert [Sicherheit und E2EE](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Sicherheit-und-E2EE).

## Relationales Modell

Das fachliche Modell verbindet eine Nachricht mit einem Raum, einem Sender und einem ausdrücklich gespeicherten Empfänger. Für private Gespräche ermittelt der Storage-Service einen Raum mit genau zwei Mitgliedern. Das `TargetId` des Ereignisses ist dabei eine Nutzer-ID; es wird als `receiver_id` gespeichert und nicht als `room_id` verwendet.

```mermaid
erDiagram
    PROFILES ||--o{ ROOM_MEMBERS : "ist Mitglied"
    ROOMS ||--o{ ROOM_MEMBERS : "enthaelt"
    ROOMS ||--o{ MESSAGES : "ordnet zu"
    PROFILES ||--o{ MESSAGES : "sendet"
    PROFILES ||--o{ MESSAGES : "empfaengt"
    PROFILES ||--o{ ROOMS : "erstellt"
    PROFILES {
        uuid id
    }
    ROOMS {
        uuid id
        text name
        boolean is_group
        uuid created_by
        timestamptz created_at
    }
    ROOM_MEMBERS {
        uuid room_id
        uuid user_id
    }
    MESSAGES {
        uuid id
        uuid room_id
        uuid sender_id
        uuid receiver_id
        text content
        timestamptz created_at
    }
```

Das Diagramm stellt die fachlichen Beziehungen dar, keinen vollständigen DDL-Export. Zusätzliche Felder oder Constraints des Supabase-Projekts sind daraus nicht ableitbar. Die SQL-Tests legen ein vereinfachtes Schema mit diesen Kernelementen an; dieses Testschema ersetzt keinen Nachweis der produktiven Schema- und Rechtekonfiguration.

### Abbildung des Ereignisses auf eine Nachricht

| Datenbankfeld | Herkunft | Bedeutung |
|---|---|---|
| `id` | `ChatMessageEvent.MessageId` | Vom Gateway erzeugte Nachrichten-ID; Konfliktschlüssel für wiederholte Inserts |
| `room_id` | Antwort der Raumfunktion | Gemeinsamer privater Raum der beiden Profile |
| `sender_id` | `ChatMessageEvent.SenderId` | Im Gateway aus der JWT-Identität bestimmter Absender |
| `receiver_id` | `ChatMessageEvent.TargetId` | Expliziter Empfänger der Nachricht |
| `content` | `ChatMessageEvent.Ciphertext` | Unveränderter String des verschlüsselten Envelopes |
| `created_at` | `ChatMessageEvent.Timestamp` | Vom Gateway erzeugter Zeitstempel; keine neue Speicherzeit |

Das Backend benötigt keinen Nachrichtenklartext für Speicherung oder Routing. Sichtbar bleiben dennoch die beteiligten Identitäten, Raumzuordnung, Zeitpunkte, Schlüsselkennungen im Envelope sowie Umfang und Anzahl der Nachrichten. Verschlüsselter Inhalt bedeutet daher keine Verbergung sämtlicher Kommunikationsmetadaten.

Quellgrundlage: [Storage-Service/SupabaseChatMessageStore.cs](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/SupabaseChatMessageStore.cs) und [Database/Tests/receiver_id_migration_test.sql](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Database/Tests/receiver_id_migration_test.sql).

## Einen privaten Raum sicher ermitteln

Storage ruft `POST /rest/v1/rpc/get_or_create_private_room` mit `p_sender_id` und `p_target_id` auf. Die SQL-Funktion prüft, dass beide IDs vorhanden und verschieden sind und zu existierenden Profilen gehören. Anschließend bildet sie aus dem ungeordneten Benutzerpaar einen einheitlichen Lock-Schlüssel. A→B und B→A verwenden damit denselben transaktionsgebundenen Advisory Lock.

Unter diesem Lock sucht die Funktion einen Raum mit `is_group = false`, in dem beide Profile und insgesamt genau zwei Mitgliedschaften vorhanden sind. Falls mehrere passende Räume bereits existieren, wählt sie den nach Erstellungszeit und ID ersten Raum. Findet sie keinen, legt sie einen Raum und beide Mitgliedschaften an. Die Schritte innerhalb des Funktionsaufrufs gehören zur Datenbanktransaktion.

Der Lock verhindert konkurrierende doppelte Neuanlagen durch Aufrufe dieser Funktion für dasselbe Benutzerpaar. Er führt bestehende Duplikate nicht zusammen und schützt keine anderen Schreibwege, die denselben Lock nicht verwenden. Ein unabhängiger datenbankweiter Unique-Constraint für das ungeordnete Benutzerpaar ist in der Funktion nicht enthalten.

Die Funktion ist `SECURITY DEFINER`, setzt einen leeren `search_path` und verwendet explizit qualifizierte Tabellen. Ausführungsrechte werden für `PUBLIC`, `anon` und `authenticated` entzogen und für `service_role` erteilt. Der Storage-Service benötigt dafür seinen Backend-Schlüssel. Ein Browser soll diesen privilegierten Schreibweg nicht unmittelbar aufrufen.

Der Raum-RPC und das anschließende Nachrichteninsert sind zwei getrennte HTTP-Aufrufe. Gelingt die Raumanlage und scheitert danach das Insert, kann zunächst ein Raum ohne die neue Nachricht bestehen bleiben. Ein erneuter Versuch kann denselben Raum wiederverwenden. Quellgrundlage: [20260911_get_or_create_private_room.sql](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Database/Migrations/20260911_get_or_create_private_room.sql).

## Speicherung und Wiederholungen

Für den Insert sendet Storage einen POST an `messages?on_conflict=id` mit `Prefer: resolution=ignore-duplicates,return=minimal`. Eine bereits vorhandene Nachrichten-ID soll dadurch keinen zweiten Datensatz erzeugen. Voraussetzung ist das erwartete eindeutige Datenbankschema für `id`. Der Service liest den Datensatz danach nicht zurück und prüft bei einem Konflikt nicht, ob alle vorhandenen Inhalte mit dem erneut angelieferten Event übereinstimmen.

Erst nach einer erfolgreichen HTTP-Antwort sendet der Consumer das Event an `delivery_queue`. Die Datenbankspeicherung ist nicht mit diesem Broker-Send in einer gemeinsamen Transaktion verbunden. Wiederholte Verarbeitung kann deshalb denselben Event mehrfach in Richtung Live-Zustellung weitergeben, obwohl die Datenbank nur eine Zeile enthält. Diese Grenze der Idempotenz ist in [Systemarchitektur](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Systemarchitektur) mit Fehlerfällen erläutert.

Die Kombination aus Speicherung und History ermöglicht das spätere Nachladen einer bereits gespeicherten Nachricht, wenn der Empfänger während des Live-Versuchs offline war. Sie enthält keinen automatisch verwalteten Status „noch nicht zugestellt“ und keinen Replay-Cursor pro Empfänger. Der Verlauf ist die vorhandene Leseschnittstelle, kein persistiertes Zustellprotokoll.

## History und Zugriffsschutz

Das Gateway liest den Verlauf über Supabase/PostgREST. Hierfür verwendet es den Publishable Key als API-Schlüssel und das **Access-Token des anfragenden Nutzers** als Bearer-Token. Es verwendet für diesen Lesepfad nicht den privilegierten Backend-Schlüssel des Storage-Service.

Zusätzlich zum Nutzer-Token baut der History-Store einen ausdrücklichen Teilnehmerfilter auf. Für den anfragenden Nutzer A und den Gesprächspartner B werden nur die beiden Richtungen A→B und B→A berücksichtigt. Ein Join auf `rooms` beschränkt das Ergebnis auf `is_group = false`. Filter und Cursor werden aus geprüften UUIDs sowie einem validierten Cursor erzeugt. So kann der Aufrufer nicht beliebig andere Absenderpaare in die Abfrage einsetzen.

Die Datenbankabfrage sortiert absteigend nach `created_at` und `id`, lädt eine zusätzliche Zeile zur Erkennung der nächsten Seite und gibt die gewählte Seite aufsteigend zurück. Die Cursor-API ist in [API und Kommunikation](https://github.com/EVA-ECS/projekt-dokumentation/wiki/API-und-Kommunikation) beschrieben. Alte Nachrichten ohne `receiver_id` erfüllen den Teilnehmerfilter nicht und erscheinen daher nicht automatisch in diesem privaten Verlauf.

Die Datenbank muss passende Row-Level-Security-Regeln besitzen, damit Zugriffsrechte auch unabhängig vom Gateway-Filter korrekt durchgesetzt werden. Konkrete aktive RLS-Policies sind in den geprüften Backend-Dateien nicht vollständig enthalten. Aus dem Vorhandensein eines Nutzer-Tokens oder dem aktivierten RLS-Schalter im SQL-Test folgt deshalb noch kein nachgewiesener Schutz aller produktiven Zugriffe. Zu prüfen sind insbesondere: A und B dürfen ihren gemeinsamen Verlauf lesen; ein angemeldeter Nutzer C darf diese Nachrichten weder über die Anwendung noch direkt mit seinem Nutzer-Token über die Daten-API lesen.

Quellgrundlage: [Gateway/Services/SupabaseChatHistoryStore.cs](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/Services/SupabaseChatHistoryStore.cs) und [Gateway/Program.cs](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/Program.cs). Die Abgrenzung zwischen vorhandenen Tests und ausgeführten Nachweisen steht in [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung).

## Vorhandene Migrationen und Altbestand

| Datei | Änderung | Grenze beziehungsweise Voraussetzung |
|---|---|---|
| `20260905_add_receiver_id.sql` | Ergänzt `receiver_id` als UUID, einen Fremdschlüssel auf `profiles(id)` und zwei History-Indizes. | Bestehende Tabellen werden vorausgesetzt; das Feld bleibt zunächst nullable. |
| `20260906_require_receiver_id_for_new_messages.sql` | Ergänzt `CHECK (receiver_id IS NOT NULL) NOT VALID`. | Neue und geänderte Zeilen müssen einen Empfänger besitzen; bestehende ungeprüfte NULL-Zeilen können verbleiben. |
| `20260911_get_or_create_private_room.sql` | Definiert die private Raumfunktion und ihre Ausführungsrechte. | Erwartet `profiles`, `rooms`, `room_members` und die Supabase-Rollen. |
| `Backfill/review_receiver_ids.sql` | Liefert einen prüfbaren Ansatz zur Ergänzung ausgewählter alter Empfängerwerte. | Freigabeliste ist leer; das Skript endet standardmäßig mit `ROLLBACK`. |

Für einen neuen Aufbau müssen das Basisschema, das Empfängerfeld und die Raumfunktion bereitstehen, bevor der aktuelle Storage-Service Nachrichten verarbeitet. Bei der Aktualisierung eines bestehenden Systems kann das Empfängerfeld zunächst nullable ergänzt werden. Die Anforderung eines Empfängers darf erst greifen, wenn alle aktiven Writer diesen setzen. Die Dateien werden nicht automatisch beim Start des Services ausgeführt.

Der `NOT VALID`-Check ist kein ausschließlich auf private Nachrichten beschränkter Check. Er verlangt für alle neuen beziehungsweise geänderten Zeilen in `messages` einen Empfänger. Ein möglicherweise vorhandenes `is_group` im Raumdatenmodell belegt daher keine implementierte Gruppenchat-Funktion. Der aktive Nachrichtenvertrag und die Raumfunktion unterstützen private Gespräche.

Das Backfill-Skript setzt nicht pauschal den heutigen zweiten Raumnutzer als historischen Empfänger. Es berücksichtigt nur ausdrücklich freigegebene Räume. Vor einer Ergänzung muss feststehen, dass die beiden Mitglieder auch zum Versandzeitpunkt die maßgeblichen Teilnehmer waren. Gruppen, geänderte Mitgliedschaften und mehrdeutige Altbestände lassen sich daraus nicht sicher rekonstruieren.

Die beiden zusätzlichen Indizes verwenden `room_id` als führendes Feld und enthalten anschließend Sender-/Empfänger-IDs, Zeit und Nachrichten-ID. Ihre tatsächliche Wirkung auf den History-Join und den beidseitigen Teilnehmerfilter muss mit realistischem Datenbestand und einem Abfrageplan geprüft werden. Das bloße Vorhandensein dieser Indizes belegt keinen gemessenen Performancegewinn.

Quellgrundlage: [Migration zum Empfängerfeld](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Database/Migrations/20260905_add_receiver_id.sql), [Migration zur Empfängerpflicht](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Database/Migrations/20260906_require_receiver_id_for_new_messages.sql) und [Backfill-Probelauf](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Database/Backfill/review_receiver_ids.sql).

## Öffentliche Schlüssel und Benutzerverzeichnis

Der UserService speichert öffentliche Schlüssel über die Supabase-Admin-Users-API in `user_metadata.e2ee_public_key`. Diese Struktur enthält `key_id`, `public_key` und `updated_at`. Eine eigene öffentliche PostgreSQL-Schlüsseltabelle ist im aktiven Code nicht vorgesehen. Bei einem erneuten Upload wird der aktuelle veröffentlichte Schlüssel aktualisiert; ein versioniertes serverseitiges Archiv alter Schlüssel ist an dieser Stelle nicht implementiert.

Vor Speicherung und nach Abruf kontrolliert der UserService das SPKI-Format und die Kurve P-256. Beim Lesen prüft er zusätzlich, ob der gespeicherte Fingerprint zu den Schlüsselbytes passt. Diese Prüfungen verhindern ungeeignete Schlüsselstrukturen; sie sind keine unabhängige Bestätigung der Identität eines Kommunikationspartners außerhalb des Auth- und Schlüsselverzeichnisses.

Das Benutzerverzeichnis lädt bestätigte Auth-Nutzer über die Admin-API in Seiten von bis zu 1000 Einträgen. Es entfernt den anfragenden Nutzer, ergänzt die Redis-Presence und liefert die E-Mail-Adresse als `displayName`. Jeder für diese Route authentifizierte Nutzer kann damit die E-Mail-basierten Anzeigenamen der anderen bestätigten Nutzer erhalten. Es gibt im aktuellen Verzeichnis keine zusätzliche Kontaktfreigabe. Quellgrundlage: [SupabaseAuthClient.cs](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Services/SupabaseAuthClient.cs) und [UserDirectoryService.cs](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Services/UserDirectoryService.cs).

## Kurzlebiger Zustand in Redis

| Name im vorgesehenen gemeinsamen Betrieb | Inhalt beziehungsweise Zweck | Lebensdauer |
|---|---|---|
| `eva-chat:online:<userId>` | Wert `1`: vom Gateway erneuerte Anwesenheit | Standardmäßig 60 Sekunden ab letztem Setzen |
| `gateway:delivery` | Gemeinsamer Pub/Sub-Kanal für eingehende Chat-Events | Veröffentlichung wird nicht als History gespeichert. |
| `gateway_for_user:<userId>` | Vom Delivery-Router unterstützte Zuordnung zu einer Gateway-ID | Gateway-Schreib- und Lösch-Lifecycle aktuell nicht implementiert |
| `gateway:delivery:<gatewayId>` | Im Delivery-Router vorbereiteter Instanzkanal | Vom aktuellen Gateway nicht instanzbezogen abonniert |

Presence wird beim Verbindungsaufbau und bei Heartbeats erneuert. Ein Disconnect entfernt den lokalen Socket, lässt den Redis-Schlüssel aber bis zu seinem Ablauf bestehen. Nach Redis-Ausfall oder TTL-Ablauf ist Presence kein dauerhafter Benutzerzustand. Auch Pub/Sub ersetzt weder `messages` noch RabbitMQ.

Für einen konsistenten Betrieb müssen alle Beteiligten denselben Presence-Präfix verwenden. Der UserService verwendet `eva-chat:online:` fest im Code; Gateway und Delivery besitzen hierfür Optionen. Die eingecheckte Delivery-JSON-Konfiguration setzt allerdings `presence:` und überschreibt damit den passenden Options-Standard. Dieser aktuelle Konfigurationskonflikt und die erforderlichen Verbindungswerte sind in [Konfiguration](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Konfiguration) behandelt. Quellgrundlage: [RedisUserPresenceStore.cs](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/Services/RedisUserPresenceStore.cs), [Delivery-Service/appsettings.json](https://github.com/EVA-ECS/Delivery-Service/blob/bf6b071e5e5341b51af41427c4296708cb7bc535/appsettings.json) und [RedisDeliveryRouter.cs](https://github.com/EVA-ECS/Delivery-Service/blob/bf6b071e5e5341b51af41427c4296708cb7bc535/Routing/RedisDeliveryRouter.cs).
