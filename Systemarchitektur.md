# Systemarchitektur

## Einordnung und Komponenten

ECS ist ein verteiltes System aus separat laufenden Prozessen mit serviceorientierter und ereignisorientierter Struktur. Die Zerlegung folgt Benutzerverwaltung, externer Kommunikation, Persistierung und Zustellung. Sie ähnelt einer Microservice-Architektur, erfüllt aber nicht automatisch sämtliche Merkmale unabhängiger fachlicher Microservices: gemeinsame Contracts, gemeinsam genutzte Supabase-Strukturen und abgestimmte Releases erzeugen Kopplung.

```mermaid
flowchart LR
  F[Browser-Frontend]
  T[Traefik Port 80]
  G[Gateway Port 8082 am Host]
  U[UserService]
  B[RabbitMQ]
  S[Storage-Service]
  D[Delivery-Service]
  R[(Redis)]
  A[Supabase Auth]
  DB[(Supabase PostgreSQL / REST)]
  F -->|HTTP und WebSocket: Compose-Standard| G
  F -.->|alternativer Einstieg| T
  T --> G
  G -->|YARP| U
  U --> A
  U -->|Online-Abfrage| R
  G -->|Presence| R
  G -->|Publish| B
  B -->|storage_queue| S
  S -->|RPC und Speicherung| DB
  S -->|Send an delivery_queue| B
  B -->|delivery_queue| D
  D -->|Presence und Pub/Sub| R
  R -->|gateway:delivery| G
  G -->|Benutzer-Token: History| DB
  G -->|WebSocket-Empfang| F
```

Die Grafik zeigt den vorgesehenen aktiven Verarbeitungspfad. Die abweichende Delivery-Konfiguration und zusätzliche alte Broker-Queues sind in [Dockerumgebung](Dockerumgebung) und [Herausforderungen](Probleme-bei-der-Umsetzung) dokumentiert. Das Compose-Frontend adressiert standardmäßig direkt Port 8082; ein zwingender Weg über Traefik wäre eine falsche Beschreibung dieses Stands.

| Komponente | Verantwortung | Bewusst keine Verantwortung |
|---|---|---|
| Frontend | Auth-UI, Session, Nutzerliste, Schlüssel, Ver-/Entschlüsselung, WebSocket und History | Keine Veröffentlichung serverseitiger Secrets |
| Gateway | JWT-Prüfung, Chatvalidierung, Publish, lokale WebSockets, Presence, History und YARP | Keine Entschlüsselung, keine Persistenzbestätigung nach Datenbank-Commit |
| UserService | Supabase Auth, Benutzerverzeichnis, Public-Key-API | Kein eigenes Passwort-Hashing, keine Gruppenverwaltung |
| Storage | Event speichern und anschließend an Delivery senden | Keine Live-WebSocket-Verbindung |
| Delivery | Empfänger-Presence prüfen und Redis-Payload veröffentlichen | Keine dauerhafte Offline-Inbox und keine Lesebestätigung |
| RabbitMQ | Asynchrone Übergabe an Consumer | Keine Chat-History-API |
| Redis | Zeitlich begrenzte Erreichbarkeit und flüchtige Zustellung | Keine maßgebliche dauerhafte Nachrichtenhistorie |
| Supabase | Identität und dauerhafte Daten | Keine Verwaltung privater Browser-Schlüssel |

## Nachrichtenverarbeitung

`ChatManagerService` erzeugt `MessageId` und UTC-Zeitstempel im Gateway. Der Publish-Aufruf erhält einen Timeout von zehn Sekunden. Das Gateway setzt den Routing-Key `chat.message.published`; daraus folgt kein Topic-Exchange namens `chat_events`. Die vorhandene Definition des typbezogenen Exchanges verwendet `fanout`.

Storage konsumiert `ChatMessageEvent` aus `storage_queue`. Der aktive `QueueReceiver` ruft den Message Store direkt auf. `Storage:WorkerCount` steuert Prefetch und Consumer-Parallelität; die zusätzlich vorhandenen Dateien `Worker.cs` und `WorkerPool.cs` sind nicht dieser aktive Verarbeitungspfad.

Nach erfolgreicher Speicherung sendet Storage an `queue:delivery_queue`. Delivery deaktiviert die automatische Consume-Topologie für seinen Endpunkt, um nicht unmittelbar das ursprüngliche Gateway-Publish zu konsumieren. Delivery verwendet tatsächlich einen eigenen Worker Pool und begrenzt zusätzlich die Consumer-Parallelität.

Beide Consumer konfigurieren drei Wiederholungen mit jeweils fünf Sekunden Abstand. Das bedeutet regulär einen Erstversuch plus bis zu drei Wiederholungen, nicht „insgesamt höchstens drei Versuche“. Ein eigener DLQ-Vertrag `chat_dlq_storage` ist nicht implementiert; die tatsächlich entstandenen MassTransit-Fehlerqueues und ihr Inhalt sind im Betriebsnachweis zu prüfen.

## Presence, Verbindungen und Mehrfachinstanzen

Das Gateway setzt `eva-chat:online:<userId>` mit standardmäßig 60 Sekunden TTL. Das Frontend erneuert den Eintrag ungefähr alle 30 Sekunden. Der Eintrag kann nach Verbindungsende bis zum Ablauf weiterexistieren; Presence ist daher eine Näherung und keine Zustellgarantie.

`WebSocketConnectionRegistry` verwaltet eine Verbindung pro Benutzer **innerhalb einer Gateway-Instanz**. Eine neue Verbindung ersetzt dort die vorherige mit Close-Code `4001`. Dies ist keine verteilte globale Einzelsitzungsgarantie.

Der Delivery-Code kann `gateway_for_user:<userId>` lesen und einen spezifischen Kanal `gateway:delivery:<gatewayId>` wählen. Im untersuchten Gateway wird dieses Mapping jedoch nicht geschrieben; es abonniert nur `gateway:delivery`. Somit besteht eine vorbereitete Routing-Idee, aber kein vollständig implementierter Pfad für gezieltes Routing über mehrere Gateways. Auch die Compose-Datei betreibt nur ein Gateway.

## Fehler- und Verfügbarkeitsmodell

| Ausfall | Erwartbare Wirkung aus dem Code | Grenze / Nachweisbedarf |
|---|---|---|
| Gateway | Aktive WebSockets dieser Instanz brechen ab | Kein redundantes Gateway im Compose |
| RabbitMQ | Neues Publish kann fehlschlagen oder nicht rechtzeitig bestätigt werden | Kein erfolgreicher Versand behaupten; Wiederanlauf gesondert testen |
| Storage/Supabase-Schreibpfad | Nachrichten bleiben zunächst unverarbeitet oder gehen nach Wiederholungen in Fehlerbehandlung | Live-Zustellung folgt erst nach Speicherung |
| Delivery | Persistierte Nachrichten werden nicht unmittelbar live verteilt | History kann später als Nachladepfad dienen |
| Redis | Presence/Nutzerliste und Live-Zustellung sind beeinträchtigt | Speicherung kann bei bereits bestehender Verbindung weiter möglich sein; nicht für alle Einstiegspfade garantiert |
| Supabase Auth | Neue Anmeldung und Refresh beeinträchtigt | Verhalten bestehender Tokens und JWKS-Cache gesondert betrachten |
| History-Datenbankzugriff | Verlauf nicht ladbar | Gateway liefert Fehler statt eines erfundenen leeren Verlaufs |

Die lokale Installation besitzt mehrere einzelne Ausfallpunkte: Gateway, Broker, Redis, Docker-Host sowie die externe Supabase-Abhängigkeit. Container-Neustarts und persistente Volumes sind keine Hochverfügbarkeitslösung. Skalierbarkeit und Ausfallsicherheit bleiben Qualitätsziele mit klar benannten Grenzen.

Belege: [G1](Quellen#g1) bis [G6](Quellen#g6), [S1](Quellen#s1), [D1](Quellen#d1), [D2](Quellen#d2), [C](Quellen#c).

---

[← Anwendungsfälle](Use-Case-Diagramm) · [Übersicht](Home) · [Technologien →](Technologien-und-Programmiersprachen)
