# Technologien und Programmiersprachen

> **Status:** Technische Empfehlung für die Umsetzung des Proof of Concept (PoC)  
> **Stand:** 03. August 2026  
> **Grundlage:** Finalisierte Anforderungsanalyse mit Supabase Auth, Supabase PostgreSQL, RabbitMQ, Redis, Traefik, clientseitiger E2EE und Docker Compose

## 1. Ziel dieser Seite

Diese Seite legt fest, welche Programmiersprachen, Frameworks und Bibliotheken für die einzelnen Komponenten des Echtzeit-Chat-Systems eingesetzt werden sollen. Die Entscheidung orientiert sich nicht an persönlichen Vorlieben oder vorhandenen Teamkenntnissen, sondern an den konkreten Anforderungen des Projekts:

- native Browserunterstützung für Web Crypto, IndexedDB und WebSockets;
- sichere Prüfung von Supabase-JWTs und ECDSA-Signaturen;
- langlebige WebSocket-Verbindungen;
- zuverlässige RabbitMQ-Verarbeitung mit Publisher Confirms, Consumer Acknowledgements und Dead-Letter-Queue;
- transaktionale Speicherung und Idempotenz in PostgreSQL;
- Redis-TTLs, Presence und Pub/Sub;
- horizontale Skalierbarkeit und Containerbetrieb;
- gute Testbarkeit und möglichst geringer Technologie-Wildwuchs.

„Beste Technologie“ bedeutet hier deshalb **beste Gesamteignung für dieses Projekt**. Es geht nicht darum, welche Sprache in einem isolierten Benchmark die höchste Maximalleistung erreicht.

---

## 2. Kurzfassung der Entscheidung

Für den selbst geschriebenen Anwendungscode werden zwei Sprachen eingesetzt:

1. **TypeScript** für den Webclient, weil der Client direkt auf Browser-APIs zugreifen muss.
2. **C# auf .NET 10 LTS** für alle selbst entwickelten Backenddienste, weil .NET einen sehr guten WebSocket- und HTTP-Stack, einen offiziell von RabbitMQ gepflegten Client sowie ausgereifte PostgreSQL-, Redis-, JWT- und Worker-Bibliotheken bietet.

| Komponente | Sprache bzw. Technologie | Frameworks und Kernbibliotheken |
| --- | --- | --- |
| Webclient | TypeScript | React, Vite, `@supabase/supabase-js`, Web Crypto API, native WebSocket API, IndexedDB, `idb`, Zod |
| Chat-Gateway | C# / .NET 10 LTS | ASP.NET Core, native WebSockets, `JwtBearer`, `System.Security.Cryptography`, `RabbitMQ.Client`, `StackExchange.Redis` |
| User & Directory Service | C# / .NET 10 LTS | ASP.NET Core Minimal APIs, Entity Framework Core, Npgsql |
| Group & Room Service | C# / .NET 10 LTS | ASP.NET Core Minimal APIs, Entity Framework Core, Npgsql, Policy-based Authorization |
| Storage Worker | C# / .NET 10 LTS | .NET Worker Service, `RabbitMQ.Client`, direktes Npgsql |
| Delivery Service | C# / .NET 10 LTS | .NET Worker Service, `RabbitMQ.Client`, `StackExchange.Redis` |
| Authentifizierung | Managed Supabase Auth | `supabase-js` im Browser, Supabase-JWKS und `JwtBearer` im Gateway |
| Datenbank | Managed Supabase PostgreSQL | SQL-Migrationen, Supabase CLI, Npgsql |
| Message Broker | RabbitMQ | AMQP 0-9-1, deklarative Exchange-/Queue-Konfiguration, `RabbitMQ.Client` |
| Laufzeitdaten | Redis | TTL-Schlüssel, Presence, Gateway-Mapping, Pub/Sub, `StackExchange.Redis` |
| Reverse Proxy | Traefik | YAML, Docker-Labels und TLS-Konfiguration |
| Containerumgebung | Docker Compose | Compose-YAML, Dockerfiles, Umgebungsvariablen, Secrets und Health Checks |
| Schnittstellenverträge | Sprachneutral | OpenAPI 3.1, AsyncAPI und JSON Schema |
| Tests | TypeScript und C# | Vitest, Playwright, xUnit, Testcontainers for .NET und k6 |

---

## 3. Warum bei der Infrastruktur keine Anwendungssprache steht

Traefik, RabbitMQ, Redis, Supabase und Docker sind fertige Produkte. Wir entwickeln diese Produkte nicht selbst weiter, sondern installieren, konfigurieren und verwenden sie über ihre vorgesehenen Protokolle.

Beispiele:

- RabbitMQ ist intern hauptsächlich in Erlang geschrieben. Unsere Services sprechen aber über AMQP mit RabbitMQ. Wir benötigen deshalb kein Erlang.
- Redis ist intern überwiegend in C geschrieben. Unsere Services verwenden das Redis-Protokoll über `StackExchange.Redis`. Wir benötigen deshalb kein C.
- Traefik ist in Go geschrieben. Wir konfigurieren nur Router, Services, Middleware und TLS. Wir benötigen deshalb kein Go.
- Docker Compose ist ein Werkzeug, das eine YAML-Beschreibung verarbeitet. Die eigentliche Chatlogik wird nicht in YAML geschrieben.
- Supabase Auth besteht intern aus mehreren Plattformkomponenten. Da es sich um einen Managed Service handelt, integrieren wir lediglich seine HTTP-, JWT- und JWKS-Schnittstellen.

In der Infrastruktur verwenden wir daher vor allem **Konfigurations- und Beschreibungssprachen**:

| Format | Verwendung |
| --- | --- |
| YAML | Docker Compose, Traefik und CI-Konfiguration |
| Dockerfile | reproduzierbare Container-Images |
| JSON | RabbitMQ-Definitionen sowie Nachrichtenbeispiele |
| SQL | PostgreSQL-Schema, Constraints, Indizes, Migrationen und Löschjobs |
| TOML | lokales Supabase-CLI-Profil |
| Umgebungsvariablen und Secrets | Verbindungsdaten und umgebungsspezifische Konfiguration |

Diese Formate gehören zum Projektstack, sind aber keine zusätzliche Sprache für die fachliche Anwendungslogik.

---

## 4. Webclient

### 4.1 Auswahl

Der Webclient wird mit **TypeScript**, **React** und **Vite** umgesetzt.

### 4.2 Kerntechnologien

| Technologie | Aufgabe |
| --- | --- |
| TypeScript | statische Typprüfung für UI, Nachrichtenverträge und Kryptografie-Metadaten |
| React | komponentenbasierte Chatoberfläche und Zustandsdarstellung |
| Vite | Entwicklungsserver und optimierter Produktionsbuild |
| `@supabase/supabase-js` | Registrierung, Anmeldung, Sitzung und Token-Refresh |
| Web Crypto API | ECDH, ECDSA, HKDF, AES-GCM und sichere Zufallswerte |
| IndexedDB | dauerhafte lokale Ablage nicht exportierbarer `CryptoKey`-Objekte |
| `idb` | kleiner Promise-basierter Wrapper um die IndexedDB-API |
| native WebSocket API | Verbindung zum Chat-Gateway nach Einlösen des Tickets |
| Zod | Laufzeitvalidierung empfangener HTTP- und WebSocket-Daten |
