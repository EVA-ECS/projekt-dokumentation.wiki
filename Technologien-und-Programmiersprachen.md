# Technologien und Programmiersprachen

## 1. Grundentscheidung

Der aktuelle Implementierungsstand verwendet zwei Hauptsprachen:

- **TypeScript** im Frontend
- **C# auf .NET 8** in den Backenddiensten

Damit bleibt der Technologie-Stack überschaubar und die Verantwortlichkeiten sind klar getrennt.

## 2. Frontend

Das Frontend basiert auf **Expo 57** und **React Native**. Durch React Native kann eine gemeinsame Codebasis für Web, Android und iOS verwendet werden. Aktuell spielt die Web-Ausführung eine zentrale Rolle, insbesondere weil die E2EE-Implementierung Web Crypto und IndexedDB verwendet.

Relevante Pakete des aktuellen Stands:

| Paket | Version / Aufgabe |
|---|---|
| Expo | `^57.0.25` |
| React | `19.2.3` |
| React Native | `0.86.2` |
| Expo Router | `~57.0.23` |
| AsyncStorage | `2.2.0` |
| Expo Secure Store | `~57.0.1` |
| Playwright | `1.62.0` für E2E-Tests |
| TypeScript | `~6.0.3` |

Das Routing erfolgt über **Expo Router** mit dateibasierten Routen.

## 3. Backend

Gateway, UserService, Storage-Service und Delivery-Service verwenden **.NET 8**.

### Gateway

- ASP.NET Core Web API
- native WebSockets
- `Microsoft.AspNetCore.Authentication.JwtBearer`
- `MassTransit` und `MassTransit.RabbitMQ`
- `StackExchange.Redis`
- `Yarp.ReverseProxy`
- Swagger / OpenAPI

### UserService

- ASP.NET Core Web API
- JWT Bearer Authentication
- HTTP-Kommunikation mit Supabase Auth / REST API
- `StackExchange.Redis`

### Storage-Service

- .NET Worker Service
- MassTransit + RabbitMQ
- Supabase REST/RPC
- SQL-Migrationen für PostgreSQL

### Delivery-Service

- .NET Worker Service
- MassTransit + RabbitMQ
- Redis für Presence, Routing und Pub/Sub

## 4. Infrastruktur

### RabbitMQ

RabbitMQ entkoppelt Gateway, Storage und Delivery. Das Gateway publiziert Chat-Events. Storage und Delivery können unabhängig davon arbeiten und skaliert werden.

### Redis

Redis übernimmt kurzlebige Laufzeitdaten:

- Online-Presence
- Zuordnung eines Benutzers zu einem Gateway
- Pub/Sub für die Live-Zustellung

### Supabase

Supabase stellt zwei zentrale Funktionen bereit:

1. **Supabase Auth** für Registrierung, Login, Refresh und Logout
2. **PostgreSQL/PostgREST** für Profile, Räume, Raum-Mitglieder, Nachrichten und öffentliche Schlüssel

### Traefik

Traefik ist der äußere Reverse Proxy der Docker-Umgebung. Requests werden an das Chat-Gateway weitergeleitet.

### YARP

Das Gateway verwendet zusätzlich YARP, um bestimmte HTTP-Endpunkte an den UserService weiterzureichen. Dadurch bleibt für das Frontend ein einheitlicher Einstiegspunkt bestehen.

## 5. Begründung der Architektur

Der Stack unterstützt die zentralen Anforderungen des Projekts:

- WebSocket-Kommunikation
- JWT-Prüfung
- asynchrone Event-Verarbeitung
- E2EE
- horizontale Skalierbarkeit
- getrennte Zuständigkeiten der Services
- persistente und kurzlebige Datenhaltung
- Containerbetrieb
- automatisierbare Tests
