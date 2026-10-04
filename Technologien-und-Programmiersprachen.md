# Technologien und Programmiersprachen

| Bereich | Deklarierter Stand | Zweck und Einschränkung |
|---|---|---|
| Frontend | TypeScript `~6.0.3`, Expo `^57.0.25`, React `19.2.3`, React Native `0.86.2`, Expo Router `~57.0.23` | Gemeinsame UI-Codebasis; Chat-E2EE benötigt im aktuellen Code Browser-Web-Crypto und IndexedDB |
| Backend | C# / .NET 8 | ASP.NET Core für Gateway/UserService, Worker-Projekte für Storage/Delivery |
| Messaging | MassTransit `8.3.6`, RabbitMQ-Transport | Veröffentlichung, Consumer, begrenzte Wiederholungen und direkte Sendung an Delivery |
| Routing | YARP `2.3.0`, Traefik-Image `v3.7.1` | YARP für UserService-Routen; Traefik als zusätzlicher äußerer Einstieg |
| Flüchtige Daten | Redis-Image `7-alpine`, StackExchange.Redis | Presence und Live-Pub/Sub |
| Daten/Identität | Supabase Auth, PostgreSQL/PostgREST | Externe Kontenverwaltung, private Räume und Nachrichten |
| Frontendtests | Jest `29.7.0`, `jest-expo` `57.0.4`, React Native Testing Library `14.0.1`, `fake-indexeddb` `6.2.4` | Unit-/Komponententests; separate Playwright-Dateien vorhanden, E2E nicht durchgeführt |
| Backendtests | xUnit `2.9.3`, Coverlet `6.0.4`, ReportGenerator `5.5.11` | Tests unter `tests/unit`; `npm test` startet den .NET-Runner und die Coverage-Prüfung |

Die Werte stammen aus Projektdateien und Image-Tags. Versionsbereiche und bewegliche Tags sind keine exakte Reproduktion eines ausgeführten Builds. Insbesondere ist `rabbitmq:management-alpine` keine festgeschriebene RabbitMQ-Version. Für die Abgabe müssen tatsächlich verwendete SDK-, Paket- und Image-Versionen protokolliert werden.

React Native als Basis beweist keine funktionierende native E2EE-Ausführung auf Android oder iOS. Der belastbar beschreibbare Zielclient ist derzeit der Browser.

Die gemeinsamen Verträge sind auf zwei Wegen eingebunden: Gateway und Delivery verwenden `ProjectReference`, Storage das NuGet-Paket `EVA_ECS.Chat.Contracts` in Version `1.0.1`. Diese Mischung ist dokumentations- und testrelevant. Der aktive Fünf-Felder-Vertrag ist in den untersuchten Contracts-Quellständen strukturell gleich; ein Bruch wird daraus nicht automatisch abgeleitet.

Belege: Projekt-/Paketdateien in [G](Quellen#g), [S](Quellen#s), [D](Quellen#d), [F](Quellen#f), [K](Quellen#k) und Compose [C](Quellen#c).

Die einheitlichen Testbefehle gehören zu `feature-Unit-Tests`; sie sind nicht allein durch das Vorhandensein der Branches bereits in jeden `dev`-Checkout übernommen. Siehe [Unit-Tests und Coverage](Unit-Tests-und-Coverage).

---

[← Systemarchitektur](Systemarchitektur) · [Übersicht](Home) · [Nachrichtenfluss →](Nachrichtenfluss)
