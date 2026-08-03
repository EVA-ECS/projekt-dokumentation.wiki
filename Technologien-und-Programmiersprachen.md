# Technologien und Programmiersprachen

<h1>Technologie- und Programmiersprachenentscheidung für das Chat-PoC</h1><h2>Zusammenfassung</h2><p>Eine deutschsprachige Wiki-Seite <code dir="ltr">Technologien-und-Programmiersprachen.md</code> wird erstellt. Sie enthält pro Komponente eine verbindliche Empfehlung, geeignete Bibliotheken, begründete Alternativen und direkt anklickbare Primärquellen.</p><p>Die projektspezifische Zielauswahl lautet:</p><div><div><div>
Komponente | Sprache/Technologie | Kernbibliotheken
-- | -- | --
Webclient | TypeScript, React, Vite | @supabase/supabase-js, native Web Crypto API, native WebSocket API, IndexedDB mit idb
Chat-Gateway | C# auf .NET 10 LTS, ASP.NET Core | native ASP.NET-Core-WebSockets, Microsoft.AspNetCore.Authentication.JwtBearer, RabbitMQ.Client, StackExchange.Redis
User & Directory Service | C# auf .NET 10 LTS, ASP.NET Core Minimal API | EF Core mit Npgsql.EntityFrameworkCore.PostgreSQL
Group & Room Service | C# auf .NET 10 LTS, ASP.NET Core Minimal API | EF Core/Npgsql, Policy-based Authorization
Storage Worker | C# auf .NET 10 LTS, .NET Worker Service | RabbitMQ.Client, direktes Npgsql, PostgreSQL INSERT … ON CONFLICT für Idempotenz
Delivery Service | C# auf .NET 10 LTS, .NET Worker Service | RabbitMQ.Client, StackExchange.Redis Pub/Sub
Authentifizierung | Managed Supabase Auth | Supabase-JWKS; keine eigene Passwortverwaltung
Datenhaltung | Managed Supabase PostgreSQL | SQL-Migrationen, Supabase CLI für lokale Tests
Infrastruktur | Traefik, RabbitMQ, Redis, Docker Compose | keine eigene Anwendungssprache

</div></div></div><p>Damit werden nur zwei Anwendungssprachen eingesetzt: TypeScript dort, wo Browser-APIs erforderlich sind, und C#/.NET für sämtliche Backenddienste. Java bleibt eine technisch starke Alternative, bringt für dieses PoC aber keinen ausreichenden Mehrwert für einen dritten Runtime-Stack. C und C++ werden wegen höherem Implementierungs-, Speicher- und Sicherheitsaufwand nicht empfohlen.</p><h2>Inhalt der Wiki-Seite</h2><ul><li>Jede Komponente wird anhand von Funktionsabdeckung, Bibliotheksreife, Sicherheit, asynchroner Verarbeitung, Containerbetrieb, Testbarkeit und Wartungsaufwand bewertet.</li><li>Für jeden Service werden Aufgabe, Empfehlung, Bibliotheken, Begründung, wichtige Implementierungshinweise und mindestens eine Alternative dokumentiert.</li><li>Eine Vergleichsmatrix bewertet C, C++, C#, Java und TypeScript. Dabei wird ausdrücklich zwischen „technisch möglich“ und „für dieses Projekt sinnvoll“ unterschieden.</li><li>HTTP-Schnittstellen werden mit OpenAPI 3.1 beschrieben; RabbitMQ-, Redis- und WebSocket-Nachrichten erhalten gemeinsame JSON-Schemas beziehungsweise eine AsyncAPI-Beschreibung. So bleiben C#- und TypeScript-Verträge synchron.</li><li>Für WebSockets wird das native RFC-6455-Protokoll verwendet, nicht SignalR oder Socket.IO, damit der festgelegte WebSocket-Ticket- und Nachrichtenvertrag unverändert bleibt.</li><li>Für Datenbankzugriffe verwenden CRUD-Services EF Core; der Storage Worker nutzt bewusst direktes Npgsql, damit Commit, Idempotenz und RabbitMQ-Acknowledgement präzise kontrolliert werden können.</li><li>Bibliotheksversionen werden auf unterstützte Major-Versionen festgelegt, aber nicht als unkontrollierte <code dir="ltr">latest</code>-Abhängigkeiten dokumentiert.</li></ul><h2>Quellenstrategie</h2><p>Alle wesentlichen Aussagen werden unmittelbar mit Primärquellen belegt, insbesondere:</p><ul><li>Microsoft-Dokumentation für <a href="https://dotnet.microsoft.com/en-us/platform/support/policy"><span><span>.NET-Support</span></span></a>, <a href="https://learn.microsoft.com/en-us/aspnet/core/fundamentals/websockets"><span><span>ASP.NET-Core-WebSockets</span></span></a> und <a href="https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication"><span><span>JWT-Validierung</span></span></a>.</li><li>Offizielle RabbitMQ-Dokumentation für den <a href="https://www.rabbitmq.com/client-libraries/dotnet"><span><span>.NET-Client</span></span></a>, Java-Alternativen, Acknowledgements, Publisher Confirms und Dead-Lettering.</li><li>Dokumentationen von <a href="https://www.npgsql.org/doc/basic-usage.html"><span><span>Npgsql</span></span></a> und <a href="https://stackexchange.github.io/StackExchange.Redis/"><span><span>StackExchange.Redis</span></span></a> für PostgreSQL-Transaktionen und Redis Pub/Sub.</li><li>Supabase-Dokumentation für Auth, JWKS, PostgreSQL, JavaScript-/TypeScript-Clients und lokales CLI-Profil.</li><li>W3C/MDN für Web Crypto, <code dir="ltr">CryptoKey</code>, IndexedDB und native WebSockets.</li><li>Offizielle React-, Vite-, Docker-, Traefik-, Redis- und PostgreSQL-Dokumentation.</li><li>Community-Bibliotheken werden klar als solche gekennzeichnet; insbesondere wird nicht behauptet, <code dir="ltr">amqplib</code> sei ein offiziell gepflegter RabbitMQ-Client.</li></ul><h2></h2>Technologie- und Programmiersprachenentscheidung für das Chat-PoC
Zusammenfassung
Eine deutschsprachige Wiki-Seite Technologien-und-Programmiersprachen.md wird erstellt. Sie enthält pro Komponente eine verbindliche Empfehlung, geeignete Bibliotheken, begründete Alternativen und direkt anklickbare Primärquellen.
Die projektspezifische Zielauswahl lautet:
Komponente	Sprache/Technologie	Kernbibliotheken
Webclient	TypeScript, React, Vite	@supabase/supabase-js, native Web Crypto API, native WebSocket API, IndexedDB mit idb
Chat-Gateway	C# auf .NET 10 LTS, ASP.NET Core	native ASP.NET-Core-WebSockets, Microsoft.AspNetCore.Authentication.JwtBearer, RabbitMQ.Client, StackExchange.Redis
User & Directory Service	C# auf .NET 10 LTS, ASP.NET Core Minimal API	EF Core mit Npgsql.EntityFrameworkCore.PostgreSQL
Group & Room Service	C# auf .NET 10 LTS, ASP.NET Core Minimal API	EF Core/Npgsql, Policy-based Authorization
Storage Worker	C# auf .NET 10 LTS, .NET Worker Service	RabbitMQ.Client, direktes Npgsql, PostgreSQL INSERT … ON CONFLICT für Idempotenz
Delivery Service	C# auf .NET 10 LTS, .NET Worker Service	RabbitMQ.Client, StackExchange.Redis Pub/Sub
Authentifizierung	Managed Supabase Auth	Supabase-JWKS; keine eigene Passwortverwaltung
Datenhaltung	Managed Supabase PostgreSQL	SQL-Migrationen, Supabase CLI für lokale Tests
Infrastruktur	Traefik, RabbitMQ, Redis, Docker Compose	keine eigene Anwendungssprache


Damit werden nur zwei Anwendungssprachen eingesetzt: TypeScript dort, wo Browser-APIs erforderlich sind, und C#/.NET für sämtliche Backenddienste. Java bleibt eine technisch starke Alternative, bringt für dieses PoC aber keinen ausreichenden Mehrwert für einen dritten Runtime-Stack. C und C++ werden wegen höherem Implementierungs-, Speicher- und Sicherheitsaufwand nicht empfohlen.
Inhalt der Wiki-Seite
Jede Komponente wird anhand von Funktionsabdeckung, Bibliotheksreife, Sicherheit, asynchroner Verarbeitung, Containerbetrieb, Testbarkeit und Wartungsaufwand bewertet.
Für jeden Service werden Aufgabe, Empfehlung, Bibliotheken, Begründung, wichtige Implementierungshinweise und mindestens eine Alternative dokumentiert.
Eine Vergleichsmatrix bewertet C, C++, C#, Java und TypeScript. Dabei wird ausdrücklich zwischen „technisch möglich“ und „für dieses Projekt sinnvoll“ unterschieden.
HTTP-Schnittstellen werden mit OpenAPI 3.1 beschrieben; RabbitMQ-, Redis- und WebSocket-Nachrichten erhalten gemeinsame JSON-Schemas beziehungsweise eine AsyncAPI-Beschreibung. So bleiben C#- und TypeScript-Verträge synchron.
Für WebSockets wird das native RFC-6455-Protokoll verwendet, nicht SignalR oder Socket.IO, damit der festgelegte WebSocket-Ticket- und Nachrichtenvertrag unverändert bleibt.
Für Datenbankzugriffe verwenden CRUD-Services EF Core; der Storage Worker nutzt bewusst direktes Npgsql, damit Commit, Idempotenz und RabbitMQ-Acknowledgement präzise kontrolliert werden können.
Bibliotheksversionen werden auf unterstützte Major-Versionen festgelegt, aber nicht als unkontrollierte latest-Abhängigkeiten dokumentiert.
Quellenstrategie
Alle wesentlichen Aussagen werden unmittelbar mit Primärquellen belegt, insbesondere:
Microsoft-Dokumentation für [.NET-Support](https://dotnet.microsoft.com/en-us/platform/support/policy), [ASP.NET-Core-WebSockets](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/websockets) und [JWT-Validierung](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication).
Offizielle RabbitMQ-Dokumentation für den [.NET-Client](https://www.rabbitmq.com/client-libraries/dotnet), Java-Alternativen, Acknowledgements, Publisher Confirms und Dead-Lettering.
Dokumentationen von [Npgsql](https://www.npgsql.org/doc/basic-usage.html) und [StackExchange.Redis](https://stackexchange.github.io/StackExchange.Redis/) für PostgreSQL-Transaktionen und Redis Pub/Sub.
Supabase-Dokumentation für Auth, JWKS, PostgreSQL, JavaScript-/TypeScript-Clients und lokales CLI-Profil.
W3C/MDN für Web Crypto, CryptoKey, IndexedDB und native WebSockets.
Offizielle React-, Vite-, Docker-, Traefik-, Redis- und PostgreSQL-Dokumentation.
Community-Bibliotheken werden klar als solche gekennzeichnet; insbesondere wird nicht behauptet, amqplib sei ein offiziell gepflegter RabbitMQ-Client.