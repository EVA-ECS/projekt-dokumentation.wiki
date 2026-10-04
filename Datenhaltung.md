# Datenhaltung und Konsistenz

## Daten und Verantwortlichkeit

| Daten | Ort | Zugriff / Lebensdauer |
|---|---|---|
| Auth-Konten und Sessions | Supabase Auth | UserService vermittelt Auth- und Admin-Aufrufe |
| Öffentlicher E2EE-Schlüssel | Auth-Benutzermetadaten unter `e2ee_public_key` | UserService speichert `key_id`, `public_key`, `updated_at`; keine belegte eigene Schlüsseltabelle |
| Profile, Räume und Mitglieder | PostgreSQL: `profiles`, `rooms`, `room_members` | Voraussetzung für Nachrichten und Raum-RPC |
| Nachrichten | PostgreSQL: `messages` | Storage schreibt; Gateway liest mit Benutzer-Token |
| Presence | Redis `eva-chat:online:<userId>` | TTL, regulär durch Heartbeats erneuert |
| Live-Zustellung | Redis-Kanal `gateway:delivery` | Flüchtiger Pub/Sub-Pfad, keine nachlieferbare History |
| Zwischenverarbeitung | RabbitMQ-Queues | Arbeitsvorrat und Fehlerbehandlung, keine fachliche Verlaufsschnittstelle |
| Privater E2EE-Schlüssel | Browser-IndexedDB `eva-e2ee` | Benutzerbezogene lokale Identität; kein Serverbackup |
| Frontend-Session | Im Web AsyncStorage, auf nativen Plattformen SecureStore | Lokale Tokenverwaltung; keine Aussage über funktionierende native E2EE |

Das vollständige Ausgangsschema einschließlich Profilanlage und produktiver RLS-Policies liegt in den geprüften Repositories nicht als reproduzierbarer Gesamtexport vor. Das vereinfachte Schema in SQL-Tests ist kein Beleg für den aktuellen Supabase-Produktivzustand.

## Nachrichtenmapping

| `ChatMessageEvent` | `messages` | Bedeutung |
|---|---|---|
| `MessageId` | `id` | UUID, im Gateway erzeugt |
| `SenderId` | `sender_id` | authentifizierter Sender |
| `TargetId` | `receiver_id` | Empfänger-UUID; **keine Raum-ID** |
| Ergebnis des Raum-RPC | `room_id` | gemeinsamer privater Raum |
| `Ciphertext` | `content` | serialisiertes verschlüsseltes Envelope |
| `Timestamp` | `created_at` | vom Gateway erzeugter UTC-Zeitpunkt |

Storage ruft `POST messages?on_conflict=id` mit `resolution=ignore-duplicates,return=minimal` auf. Bei passendem Unique-/Primary-Key-Schema verhindert dies einen zusätzlichen Datensatz für dieselbe ID. Erneutes fachliches Senden mit neuer Gateway-ID wird dadurch nicht dedupliziert.

## Private Räume und Migrationen

`public.get_or_create_private_room(p_sender_id uuid, p_target_id uuid)` überprüft die Profile und verwendet einen transaktionalen Advisory Lock für das sortierte Benutzerpaar. Die Funktion sucht einen privaten Raum mit genau diesen zwei Mitgliedern und erzeugt andernfalls Raum und Mitgliedschaften innerhalb ihres Datenbankaufrufs.

Diese Koordination gilt für Aufrufe, die denselben RPC nutzen. Sie bereinigt keine bestehenden doppelten Räume und schützt nicht vor beliebigen anderen Schreibwegen. Der RPC läuft als `SECURITY DEFINER` mit leerem `search_path` und ist für `service_role` freigegeben.

Die vorhandenen Migrationen werden nicht automatisch beim Service-Start ausgeführt:

1. Das Ausgangsschema und die Profilanlage müssen vorhanden und nachvollziehbar sein.
2. `20260905_add_receiver_id.sql` ergänzt die Empfänger-ID, Fremdschlüssel und Indizes.
3. `20260911_get_or_create_private_room.sql` muss **vor Start des aktuellen Storage-Codes** bereitstehen, weil dieser den RPC unmittelbar aufruft.
4. Alle Writer müssen `receiver_id` liefern.
5. `20260906_require_receiver_id_for_new_messages.sql` führt `CHECK(receiver_id IS NOT NULL) NOT VALID` ein. Neue/geänderte Zeilen müssen den Check erfüllen; ungeprüfte Altzeilen können zunächst NULL enthalten.

Die Reihenfolge beschreibt die Abhängigkeiten eines neuen beziehungsweise aktualisierten Stands und darf nicht blind anhand der Dateidaten sortiert werden. Altbestand wird separat mit `Database/Backfill/review_receiver_ids.sql` geprüft. Aktuelle Mitgliedschaft ist allein kein sicherer Beleg für den ursprünglichen Empfänger einer alten Nachricht.

## Verlauf, Reihenfolge und Konsistenz

Der History-Leseweg filtert explizit beide Richtungen A→B und B→A sowie `rooms.is_group=false`. Er verwendet den Benutzer-Access-Token und den Publishable Key, nicht den serverseitigen Secret Key. Zusätzlich müssen in Supabase die richtigen RLS-Policies tatsächlich eingerichtet sein. Deren Wirkung ist mit einem dritten Konto über Gateway **und direkten Datenbank-API-Zugriff** zu testen.

Die Datenbankabfrage ordnet nach `created_at DESC, id DESC` und liest ein zusätzliches Element zur Cursorbestimmung. Die Antwortseite wird für die Anzeige umgedreht. Das Frontend führt History und Live-Ereignisse nach ID zusammen und sortiert nach Zeitstempel plus ID. Das ergibt eine deterministische Anzeige bei gleichen Zeitstempeln, aber keine globale kausale Reihenfolge. Mehrere Gateway-Uhren wären zudem keine gemeinsame perfekte Uhr.

## Zustellsemantik und Transaktionsgrenzen

Raum-RPC, Nachrichteninsert und RabbitMQ-Send sind getrennte Operationen. Es gibt keine implementierte gemeinsame Transaktion zwischen Datenbank und Broker und keine konfigurierte transaktionale Outbox. Gelingt das Insert, aber die Weiterleitung scheitert, bleibt die Nachricht gespeichert. Ein Retry kann sie erneut weiterleiten; nach ausgeschöpften Versuchen kann die Live-Zustellung ausbleiben. Ein erfolgreicher Send mit anschließend verlorenem Consumer-Ack kann ebenfalls Wiederholung auslösen.

Redis Pub/Sub bietet für seine Zustellung an Subscriber At-most-once-Semantik und keine dauerhafte Nachlieferung bei Verbindungsunterbrechung. Seine Subscriber-Zahl bestätigt keine Anzeige im Browser. Der gespeicherte Verlauf ist der Nachladepfad. Daraus folgt keine pauschale Eventually-consistent- oder Exactly-once-Garantie für das Gesamtsystem. [Redis-Dokumentation](https://redis.io/docs/latest/develop/pubsub/)

Eine Outbox könnte die DB-/Broker-Grenze künftig robuster gestalten. Sie ist ein Ausblick, kein vorhandenes Merkmal und keine vorgeschlagene Pflichtimplementierung für den jetzigen Abschluss. [MassTransit-Outbox](https://masstransit.massient.com/concepts/outbox)

Belege: [S1](Quellen#s1)–[S3](Quellen#s3), [G4](Quellen#g4), [U2](Quellen#u2), [F1](Quellen#f1), [F2](Quellen#f2).

---

[← API und Kommunikation](API-und-Kommunikation) · [Übersicht](Home) · [Authentifizierung und E2EE →](Sicherheit-und-E2EE)
