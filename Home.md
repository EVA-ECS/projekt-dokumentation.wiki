# ECS – Verteiltes Echtzeit-Chat-System

## Überblick

**ECS** ist ein verteiltes Echtzeit-Chat-System mit Ende-zu-Ende-Verschlüsselung, JWT-basierter Authentifizierung, persistenter Nachrichtenhaltung und horizontal skalierbarer Backend-Architektur.

Das System ist in mehrere klar abgegrenzte Komponenten aufgeteilt. Clients kommunizieren ausschließlich mit dem Gateway. Nachrichten werden vom Gateway als Events über RabbitMQ veröffentlicht. Der Storage-Service persistiert sie in Supabase/PostgreSQL, während der Delivery-Service die Live-Zustellung über Redis an das zuständige Gateway organisiert. Das Frontend entschlüsselt Nachrichten ausschließlich auf dem Endgerät.

## Projektziele

- Echtzeitkommunikation über WebSockets
- Ende-zu-Ende-Verschlüsselung privater Nachrichten
- Sichere Authentifizierung über Supabase Auth und JWT
- Entkopplung der Backend-Komponenten durch RabbitMQ
- Persistente Nachrichtenhaltung in Supabase/PostgreSQL
- Presence- und Routing-Informationen über Redis
- Containerisierter Betrieb mit Docker Compose
- Reverse Proxy und Routing über Traefik und YARP
- Gute Testbarkeit durch Unit-, Integrations- und End-to-End-Tests
- Erweiterbarkeit für mehrere Gateway-Instanzen

## Systemkomponenten

| Komponente | Aufgabe | Technologie |
|---|---|---|
| Frontend | Anmeldung, Nutzerliste, Chat-UI, E2EE, WebSocket-Verbindung | Expo 57, React Native, TypeScript |
| Chat-Gateway | Einstiegspunkt, JWT-Prüfung, WebSocket, Publish, History | ASP.NET Core / .NET 8 |
| UserService | Registrierung, Login, Logout, Nutzerverzeichnis, Public Keys | ASP.NET Core / .NET 8 |
| RabbitMQ | Event Broker für Chat-Nachrichten | RabbitMQ |
| Storage-Service | Persistiert Chat-Events und erzeugt private Räume | .NET Worker / .NET 8 |
| Delivery-Service | Live-Routing der Nachrichten zum Gateway | .NET Worker / .NET 8 |
| Redis | Presence, Gateway-Routing, Pub/Sub | Redis 7 |
| Supabase | Authentifizierung und PostgreSQL-Datenhaltung | Supabase |
| Traefik | Externer Reverse Proxy | Traefik 3.7.1 |

## Aktueller Nachrichtenfluss

```mermaid
sequenceDiagram
    participant C1 as Client A
    participant G as Gateway
    participant R as RabbitMQ
    participant S as Storage-Service
    participant DB as Supabase/PostgreSQL
    participant D as Delivery-Service
    participant Redis
    participant C2 as Client B

    C1->>C1: Nachricht clientseitig verschlüsseln
    C1->>G: WebSocket chat.message.send
    G->>G: JWT + Payload prüfen
    G->>R: ChatMessageEvent publish
    G-->>C1: status=published
    R->>S: Event konsumieren
    S->>DB: privaten Raum ermitteln + Nachricht speichern
    S->>R: Event an delivery_queue
    R->>D: Zustellevent
    D->>Redis: Ziel-Gateway bestimmen + Nachricht publishen
    Redis->>G: gateway:delivery
    G->>C2: WebSocket Event
    C2->>C2: Nachricht lokal entschlüsseln
```

`published` bestätigt nur, dass das Gateway das Event erfolgreich an RabbitMQ übergeben hat. Es bestätigt noch nicht, dass die Nachricht bereits gespeichert oder auf dem Empfängergerät angezeigt wurde.

## Wiki-Inhalt

- [Stakeholder](Stakeholder)
- [Anforderungsanalyse](Anforderungsanalyse)
- [Technologien und Programmiersprachen](Technologien-und-Programmiersprachen)
- [Systemarchitektur](Systemarchitektur)
- [API und Kommunikation](API-und-Kommunikation)
- [Sicherheit und E2EE](Sicherheit-und-E2EE)
- [Datenhaltung](Datenhaltung)
- [Dockerumgebung](Dockerumgebung)
- [Testkonzept](Testkonzept)
- [Unit-Tests und Coverage: Umsetzung, Befehle und Nachweise](Unit-Tests-und-Coverage)
- [UML und Anforderungsdiagramme](UML-und-Anforderungsdiagramme)
- [Use-Case-Diagramm](Use-Case-Diagramm)
- [Probleme bei der Umsetzung](Probleme-bei-der-Umsetzung)
- [Zugänge und Konfiguration](Zugaenge-und-Konfiguration)
- [Quellen](Quellen)

## Repositories

Das Projekt ist auf mehrere Repositories aufgeteilt:

- `Frontend`
- `Gateway`
- `UserService`
- `Storage-Service`
- `Delivery-Service`
- `Docker`
- `projekt-dokumentation`

## Wichtiger Sicherheitsgrundsatz

Zugangsdaten, Supabase-Secret-Keys, GitHub-Tokens und Passwörter gehören niemals in das öffentliche Wiki oder in Git. Im Wiki werden nur Variablennamen und Konfigurationsbeispiele ohne echte Secrets dokumentiert.
