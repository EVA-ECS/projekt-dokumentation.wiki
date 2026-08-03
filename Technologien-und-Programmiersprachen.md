## 1. Ziel dieser Seite

Diese Seite legt fest, welche Programmiersprachen, Frameworks und Bibliotheken für die einzelnen Komponenten des Echtzeit-Chat-Systems eingesetzt werden sollen. Die Entscheidung orientiert sich nicht an persönlichen Vorlieben oder vorhandenen Teamkenntnissen, sondern an den konkreten Anforderungen des Projekts:

- eine gemeinsame mobile Anwendung für Android und iOS;
- plattformgerechte Unterstützung für sichere lokale Speicherung, Kryptografie und langlebige WebSocket-Verbindungen;
- sichere Prüfung von Supabase-JWTs und ECDSA-Signaturen;
- zuverlässige RabbitMQ-Verarbeitung mit Publisher Confirms, Consumer Acknowledgements und Dead-Letter-Queue;
- transaktionale Speicherung und Idempotenz in PostgreSQL;
- Redis-TTLs, Presence und Pub/Sub;
- horizontale Skalierbarkeit und Containerbetrieb;
- gute Testbarkeit und möglichst geringer Technologie-Wildwuchs.

„Beste Technologie“ bedeutet hier deshalb **beste Gesamteignung für dieses Projekt**. Es geht nicht darum, welche Sprache in einem isolierten Benchmark die höchste Maximalleistung erreicht.

---

## 2. Kurzfassung der Entscheidung

Für den selbst geschriebenen Anwendungscode werden zwei Sprachen eingesetzt:

1. **TypeScript** für die mobile Anwendung auf Basis von **React Native mit Expo**. Dadurch können Android und iOS aus einer gemeinsamen Codebasis entwickelt werden.
2. **C# auf .NET 10 LTS** für alle selbst entwickelten Backenddienste, weil .NET einen sehr guten WebSocket- und HTTP-Stack, einen offiziell von RabbitMQ gepflegten Client sowie ausgereifte PostgreSQL-, Redis-, JWT- und Worker-Bibliotheken bietet.

| Komponente | Sprache bzw. Technologie | Frameworks und Kernbibliotheken |
| --- | --- | --- |
| Mobile Anwendung | TypeScript | React Native, Expo, Expo Router, `@supabase/supabase-js`, `react-native-url-polyfill`, `expo-crypto`, `expo-secure-store`, `expo-sqlite`, `@react-native-async-storage/async-storage`, `@noble/curves`, `@noble/hashes`, globale WebSocket-API, Zod |
| Chat-Gateway | C# / .NET 10 LTS | ASP.NET Core, native WebSockets, `JwtBearer`, `System.Security.Cryptography`, `RabbitMQ.Client`, `StackExchange.Redis` |
| User & Directory Service | C# / .NET 10 LTS | ASP.NET Core Minimal APIs, Entity Framework Core, Npgsql |
| Group & Room Service | C# / .NET 10 LTS | ASP.NET Core Minimal APIs, Entity Framework Core, Npgsql, Policy-based Authorization |
| Storage Worker | C# / .NET 10 LTS | .NET Worker Service, `RabbitMQ.Client`, direktes Npgsql |
| Delivery Service | C# / .NET 10 LTS | .NET Worker Service, `RabbitMQ.Client`, `StackExchange.Redis` |
| Authentifizierung | Managed Supabase Auth | `@supabase/supabase-js` in der universellen Anwendung, Supabase-JWKS und `JwtBearer` im Gateway|
| Datenbank | Managed Supabase PostgreSQL | SQL-Migrationen, Supabase CLI, Npgsql |
| Message Broker | RabbitMQ | AMQP 0-9-1, deklarative Exchange-/Queue-Konfiguration, `RabbitMQ.Client` |
| Laufzeitdaten | Redis | TTL-Schlüssel, Presence, Gateway-Mapping, Pub/Sub, `StackExchange.Redis` |
| Reverse Proxy | Traefik | YAML, Docker-Labels und TLS-Konfiguration |
| Containerumgebung | Docker Compose | Compose-YAML, Dockerfiles, Umgebungsvariablen, Secrets und Health Checks |
| Mobile Builds | Expo Development Builds / EAS Build | Android- und iOS-Entwicklungs-, Test- und Produktionsbuilds |
| Schnittstellenverträge | Sprachneutral | OpenAPI 3.1, AsyncAPI und JSON Schema |
| Tests | TypeScript und C# | Jest, `jest-expo`, React Native Testing Library, Maestro, xUnit, Testcontainers for .NET und k6 |

---

## 3. Warum bei der Infrastruktur keine Anwendungssprache steht

Traefik, RabbitMQ, Redis, Supabase und Docker sind fertige Produkte. Wir entwickeln diese Produkte nicht selbst weiter, sondern installieren, konfigurieren und verwenden sie über ihre vorgesehenen Protokolle.

Beispiele:

- RabbitMQ ist intern hauptsächlich in Erlang geschrieben. Unsere Services sprechen aber über AMQP mit RabbitMQ. Wir benötigen deshalb kein Erlang.
- Redis ist intern überwiegend in C geschrieben. Unsere Services verwenden das Redis-Protokoll über `StackExchange.Redis`. Wir benötigen deshalb kein C.
- Traefik ist in Go geschrieben. Wir konfigurieren nur Router, Services, Middleware und TLS. Wir benötigen deshalb kein Go.
- Docker Compose ist ein Werkzeug, das eine YAML-Beschreibung verarbeitet. Die eigentliche Chatlogik wird nicht in YAML geschrieben.
- Supabase Auth besteht intern aus mehreren Plattformkomponenten. Da es sich um einen Managed Service handelt, integrieren wir lediglich seine HTTP-, JWT- und JWKS-Schnittstellen.
- Expo und EAS stellen Entwicklungs- und Build-Werkzeuge bereit. Die fachliche Logik der mobilen Anwendung wird weiterhin in TypeScript geschrieben.

In der Infrastruktur verwenden wir daher vor allem **Konfigurations- und Beschreibungssprachen**:

| Format | Verwendung |
| --- | --- |
| YAML | Docker Compose, Traefik, Maestro und CI-Konfiguration |
| Dockerfile | reproduzierbare Container-Images |
| JSON | Expo-App-Konfiguration, RabbitMQ-Definitionen sowie Nachrichtenbeispiele |
| SQL | PostgreSQL-Schema, Constraints, Indizes, Migrationen und Löschjobs |
| TOML | lokales Supabase-CLI-Profil |
| Umgebungsvariablen und Secrets | Verbindungsdaten und umgebungsspezifische Konfiguration |

Diese Formate gehören zum Projektstack, sind aber keine zusätzliche Sprache für die fachliche Anwendungslogik.

---

## 4. Mobile Anwendung mit React Native und Expo

### 4.1 Auswahl

Die mobile Anwendung wird mit **TypeScript**, **React Native** und **Expo** umgesetzt. Sie verwendet eine gemeinsame Codebasis für Android und iOS. Expo übernimmt den Entwicklungsworkflow sowie die Erstellung von Entwicklungs-, Test- und Produktionsbuilds.

Für ein produktionsnahes Projekt werden **Expo Development Builds** verwendet. Expo Go kann für erste Prototypen hilfreich sein, ist aber nicht die verbindliche Laufzeitumgebung des Projekts.

### 4.2 Kerntechnologien

| Technologie | Aufgabe |
| --- | --- |
| TypeScript | statische Typprüfung für Benutzeroberfläche, Nachrichtenverträge und Kryptografie-Metadaten |
| React Native | native, komponentenbasierte Chatoberfläche für Android und iOS |
| Expo | Entwicklungsworkflow, Zugriff auf unterstützte Gerätefunktionen und Projektkonfiguration |
| Expo Router | dateibasierte Navigation zwischen Anmeldung, Chatliste, Chatraum, Gruppen und Einstellungen |
| Expo Development Builds / EAS Build | reproduzierbare Entwicklungs-, Test- und Produktionsbuilds für Android und iOS |
| `@supabase/supabase-js` | Registrierung, Anmeldung, Sitzung und Token-Refresh |
| `react-native-url-polyfill` | URL-Unterstützung für Bibliotheken, die Browser-kompatible URL-APIs erwarten |
| `@react-native-async-storage/async-storage` | persistenter Speicher für den von Supabase verwalteten Sitzungszustand |
| `expo-secure-store` | verschlüsselte lokale Ablage kleiner sensibler Werte, insbesondere privaten Schlüsselmaterials |
| `expo-sqlite` | lokale, strukturierte Speicherung von Chat-Metadaten, Nachrichten-Cache und Offline-Zustand |
| `expo-crypto` | kryptografisch sichere Zufallswerte, Hashfunktionen sowie AES-GCM-Ver- und Entschlüsselung |
| `@noble/curves` | ECDH-Schlüsselaustausch und ECDSA-Signaturen in TypeScript |