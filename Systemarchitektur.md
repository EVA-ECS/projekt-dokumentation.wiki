# Systemarchitektur

## 1. Architekturprinzip

EVA ist als verteiltes, ereignisorientiertes System aufgebaut. Das Frontend greift nicht direkt auf interne Worker zu. Der zentrale Einstiegspunkt ist das Gateway.

```mermaid
flowchart LR
    F[Frontend] -->|HTTP / WebSocket| T[Traefik]
    T --> G[Chat-Gateway]
    G -->|YARP| U[UserService]
    G -->|Publish| R[RabbitMQ]
    R --> S[Storage-Service]
    S --> DB[(Supabase PostgreSQL)]
    S -->|delivery_queue| R
    R --> D[Delivery-Service]
    D --> Redis[(Redis)]
    Redis --> G
    G -->|WebSocket| F
    U --> SA[Supabase Auth / REST]
    G -->|History via PostgREST| DB
```

## 2. Frontend

Das Frontend übernimmt:

- Registrierung und Login
- Verwaltung der lokalen Session
- Nutzerliste und Chat-Auswahl
- Erzeugung und Speicherung des privaten E2EE-Schlüssels
- Veröffentlichung des öffentlichen Schlüssels
- Verschlüsselung vor dem Versand
- Entschlüsselung nach dem Empfang
- WebSocket-Verbindung zum Gateway
- Laden des Chatverlaufs

## 3. Chat-Gateway

Das Gateway ist der zentrale externe Backend-Einstiegspunkt.

Verantwortlichkeiten:

- JWT-Validierung gegen die Supabase Authority/JWKS
- HTTP-API für Chat und History
- WebSocket-Endpunkt `/ws`
- Presence-Aktualisierung in Redis
- Veröffentlichung von `ChatMessageEvent` nach RabbitMQ
- Weitergabe von UserService-Endpunkten über YARP
- Empfang von Redis-Delivery-Nachrichten und Weitergabe per WebSocket

Das Gateway läuft intern auf Port `8080`.

## 4. UserService

Der UserService kapselt die benutzerbezogene Kommunikation mit Supabase.

Verantwortlichkeiten:

- Registrierung
- Login
- Token-Refresh
- Logout
- Nutzerverzeichnis
- Public-Key-Verwaltung für E2EE

Der Service wird nicht direkt vom Frontend angesprochen. Das Gateway leitet Requests über YARP weiter.

## 5. Storage-Service

Der Storage-Service konsumiert Chat-Events aus RabbitMQ und persistiert sie in Supabase.

Vor dem Speichern wird für private Chats über die RPC-Funktion `get_or_create_private_room` ein eindeutiger privater Raum für Sender und Empfänger ermittelt oder atomar erzeugt.

Danach wird die Nachricht mit mindestens folgenden Informationen gespeichert:

- `sender_id`
- `receiver_id`
- `room_id`
- verschlüsselter Nachrichteninhalt
- Zeitstempel
- Nachrichten-ID

Erst nach erfolgreicher Verarbeitung wird die Nachricht für den Delivery-Pfad weitergegeben.

## 6. Delivery-Service

Der Delivery-Service ist für die Live-Zustellung zuständig.

Er prüft über Redis, ob der Empfänger online ist und welchem Gateway er zugeordnet ist. Anschließend veröffentlicht er die Nachricht auf dem vorgesehenen Redis-Delivery-Kanal.

Dadurch muss der Delivery-Service keine direkte WebSocket-Verbindung zum Client verwalten.

## 7. Redis

Redis hält flüchtige Zustandsinformationen. Typische Schlüssel und Kanäle sind:

- `presence:<userId>`
- `gateway_for_user:<userId>`
- `gateway:delivery`
- optional gateway-spezifische Delivery-Kanäle

Presence-Einträge besitzen eine TTL und werden über WebSocket-Heartbeats erneuert.

## 8. RabbitMQ

RabbitMQ ist die asynchrone Kopplung zwischen den Services.

Das Gateway publiziert Nachrichten mit dem Routing-Kontext `chat.message.published`. Storage und Delivery arbeiten unabhängig vom WebSocket-Request weiter.

Diese Trennung reduziert direkte Abhängigkeiten und erleichtert Skalierung und Fehlerbehandlung.

## 9. Skalierung

Die Architektur ist für mehrere Gateway-Instanzen vorbereitet. Redis dient dabei als gemeinsame Routing-Ebene. Clients können sich mit unterschiedlichen Gateways verbinden, während der Delivery-Service anhand des Presence-/Gateway-Zustands entscheidet, wohin eine Nachricht zugestellt werden muss.
