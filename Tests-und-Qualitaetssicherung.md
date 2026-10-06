# Tests und Qualitätssicherung

Der aktuelle Stand besitzt zentral abgelegte Unit-Tests für Frontend, Gateway, UserService, Storage und Delivery. Die fünf Anwendungen bieten einheitliche `npm`-Einstiegspunkte; bei den Backend-Repositories startet dieser Wrapper die .NET-Testwerkzeuge. Getrennt davon existieren ein SQL-Migrationstest und zwei umfassendere Anwendungstests, die echte Infrastruktur benötigen.

Diese Seite unterscheidet zwischen **vorhandenem Testcode**, **konfigurierten Qualitätsgrenzen** und **tatsächlich ausgeführten Prüfungen**. Ein vorhandener oder standardmäßig übersprungener Anwendungstest ist kein erfolgreicher Integrationsnachweis.

## Prüfstand vom 5. Oktober 2026

Geprüft wurde das Frontend in Revision `997473027ca2ff89c09d1af6e23185716e34ae60` unter Windows mit Node.js `22.19.0` und npm `10.8.2`. Nach Installation der im Lockfile festgelegten Abhängigkeiten ergab sich:

| Prüfung | Ergebnis |
|---|---|
| `npm --prefix chat-app ci --no-audit --no-fund` | Erfolgreich; Testabhängigkeiten installiert |
| `npm test` im Frontend-Repository | **12 Test-Suites, 101 Tests bestanden**, Prozess-Exitcode `0` |
| Globale Statement-Coverage | **97,69 %** |
| Globale Branch-Coverage | **91,96 %** |
| Globale Function-Coverage | **97,68 %** |
| Globale Line-Coverage | **98,05 %** |
| `npm run typecheck` in `Frontend/chat-app` | Ohne gemeldete Typfehler abgeschlossen |
| `npm run lint` in `Frontend/chat-app` | Erfolgreich, keine gemeldeten Befunde |

Der Jest-Lauf dauerte rund 15 Sekunden und erfüllte alle vier globalen 80-%-Grenzen. Es wurden keine Snapshot-Tests verwendet. Die Coveragewerte stammen aus diesem Lauf und nicht aus älteren Berichten. Die Abhängigkeitsinstallation meldete veraltete indirekte Pakete; ein gesondertes Dependency-Audit war nicht Bestandteil der Prüfung.

| Weitere Testebene | Status dieser Dokumentationsprüfung | Aussagegrenze |
|---|---|---|
| Gateway-, UserService-, Storage- und Delivery-Unit-Tests | Quellcode und Runner geprüft, **nicht ausgeführt** | Im verfügbaren lokalen .NET-Pfad war kein SDK vorhanden; deshalb keine aktuellen Erfolgszahlen oder Coveragewerte |
| SQL-Migrationstest | Quellcode geprüft, **nicht ausgeführt** | Kein temporärer PostgreSQL-Container gestartet |
| Frontend-Playwright-Anwendungstest | Quellcode geprüft, **nicht ausgeführt** | Keine Testkonten/-nachrichten erzeugt und keine Dienste gestoppt |
| Storage-Anwendungstest | Quellcode geprüft, **nicht ausgeführt** | Keine echte Supabase-/RabbitMQ-/Frontend-Testkette gestartet |
| Vollständiger Docker-Build und gemeinsamer Start | **Nicht ausgeführt** | Die dokumentierte lokale Konfiguration ist kein Laufzeitnachweis |

Der anfängliche Frontend-Testaufruf konnte wegen fehlender lokaler Jest-Installation nicht starten. Nach `npm ci` lief derselbe Testeinstieg erfolgreich. Dieser vorbereitende Abhängigkeitsfehler wird nicht als fehlgeschlagener Anwendungstest gezählt.

## Ergänzende Prüfung vom 6. Oktober 2026: Mehrgateway-Betrieb

Die Änderungen in Docker `dd6b375`, Gateway `31b3996` und Delivery `5960dca` wurden anhand der aktuellen `dev`-Stände abgeglichen. Die Docker-README nennt jeweils zwei Gateway-, Storage-, Delivery- und UserService-Container. Compose entfernt die festen Namen dieser Dienste und den direkten Gateway-Hostport; Traefik bildet den Clientzugang. Delivery veröffentlicht ohne Mapping auch bei fehlender Presence auf dem gemeinsamen Redis-Kanal.

Die versionierte Compose-Datei wurde mit folgendem Befehl erfolgreich auf Konfigurationsgültigkeit geprüft, ohne lokale Zugangsdaten einzulesen oder Container zu starten:

```powershell
git -C Docker show origin/dev:docker-compose.yaml | docker compose -f - config --no-env-resolution --no-interpolate --quiet
```

Der Befehl wird im Elternverzeichnis der Repositories ausgeführt. Compose meldet lediglich das veraltete, ignorierte Feld `version`. Diese Prüfung belegt keine gültigen Zugangsdaten, erfolgreichen Builds oder Nachrichtenzustellung. Die [Betriebsanleitung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb#6-mehrere-gateways-und-worker-starten) enthält einen manuellen Mehrgateway-Test mit nachgewiesener Clientzuordnung, Nachrichten in beide Richtungen und einem getrennten Ausfallversuch. Er wurde bei dieser Aktualisierung nicht ausgeführt.

Beim Codeabgleich fallen zwei **noch nicht angepasste Unit-Teststellen** auf:

- [Gateway/ChatIntegrationTests.cs](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/tests/unit/ChatIntegrationTests.cs) erzeugt `WebSocketConnectionRegistry` weiterhin ohne Argument. Der neue [Registry-Konstruktor](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/WebSocketConnectionRegistry.cs) benötigt einen Logger. Diese Aufrufe passen nicht mehr zur Signatur.
- [Delivery/RedisDeliveryRouterTests.cs](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/tests/unit/RedisDeliveryRouterTests.cs) erwartet in `MissingPresenceAndMappingMeansOffline` noch einen Abbruch ohne Publish. Der aktuelle Router veröffentlicht in diesem Fall als Broadcast und liefert bei vorhandenen Subscribern `Delivered`.

Diese Befunde stammen aus Quellcodeprüfung, nicht aus einem ausgeführten Testlauf. Die historischen Ergebnisse vom 5. Oktober gelten für den damaligen Versionssatz und belegen keinen erfolgreichen Testlauf der Überarbeitung. Die Testanpassungen gehören in die jeweiligen Servicerepositories; diese Wiki-Aktualisierung ändert keinen Anwendungscode.

## Tests lokal ausführen

### Backend-Repositories

In `Gateway`, `UserService`, `Storage-Service` und `Delivery-Service` gelten jeweils diese Befehle:

```powershell
# Im jeweiligen Repositoryordner:
npm test

# Derselbe Ablauf mit explizitem Namen:
npm run test:coverage

# Tests ohne Coverage und ReportGenerator:
npm run test:unit
```

Vorausgesetzt werden ein .NET-8-SDK sowie Node.js für den Wrapper. Der Coverage-Runner stellt zunächst das lokale .NET-Werkzeug ReportGenerator wieder her und führt danach das Testprojekt `tests/unit/UnitTests.csproj` im Release-Modus mit Coverlet aus. Für den C#-Wrapper selbst ist kein `npm install` erforderlich. NuGet-Zugriff wird dagegen beim ersten Restore benötigt.

Gateway und Delivery benötigen das Contracts-Repository als Nachbarverzeichnis. Storage benötigt Zugriff auf das private Contracts-Paket `1.0.1` oder einen bereits passend gefüllten lokalen Paketcache. Die Aussage „ohne Zugangsdaten testbar“ bezieht sich auf die **Testausführung gegen simulierte Dienste**, nicht auf einen erstmals nötigen privaten Paketdownload. [Gateway-Testanleitung](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/tests/README.md), [Storage-Testanleitung](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/tests/README.md), [Delivery-Testanleitung](https://github.com/EVA-ECS/Delivery-Service/blob/bf6b071e5e5341b51af41427c4296708cb7bc535/tests/README.md), [UserService-Testanleitung](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/tests/README.md).

### Frontend

```powershell
# Im Frontend-Repository:
npm --prefix chat-app ci
npm test
npm run test:unit

# Ergänzende Prüfungen:
npm --prefix chat-app run typecheck
npm --prefix chat-app run lint
```

Der Testeinstieg im Repositoryordner delegiert an `chat-app`. Jest führt ausschließlich die Unit-Tests unter `chat-app/tests/unit` aus; Playwright-Tests werden dabei nicht mit ausgeführt. [Frontend-Testkonfiguration](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/jest.config.cjs), [npm-Einstiegspunkte](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/package.json).

## Coverage und Berichte

| Bereich | Erzwungene Grenze | Messumfang | Berichtspfad im Repository |
|---|---|---|---|
| .NET-Anwendungen | Mindestens 80 % Lines und Branches | Eigene jeweilige Anwendungsassembly; Tests und Abhängigkeiten ausgeschlossen | `tests/coverage/coverage.cobertura.xml`, `coverage.json`, `html/index.html` |
| Frontend | Mindestens 80 % Statements, Branches, Functions und Lines, jeweils global | JavaScript-/TypeScript-Dateien unter `src`, auch nicht importierte Dateien; keine Typdeklarationen | `chat-app/tests/coverage/index.html`, `coverage-summary.json`, LCOV und weitere JSON-Berichte |

Die Backend-Runner prüfen zusätzlich, ob genau die erwartete Assembly gemessen wurde und ob überhaupt Anwendungszeilen erfasst wurden. Sie löschen vor einem Lauf ihren eigenen erzeugten Coverageordner, damit ein fehlgeschlagener Build keinen alten Bericht als aktuellen Nachweis verwenden kann. Soweit ein Bericht erzeugt wurde, wird HTML auch nach einer unterschrittenen Coveragegrenze erstellt; der Prozess bleibt dann trotzdem fehlgeschlagen. [Gateway-Runner als gemeinsames Muster](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/tests/run-coverage.cjs), [Gateway-Coverlet-Konfiguration](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/tests/unit/UnitTests.csproj), [Frontend-Jest-Konfiguration](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/jest.config.cjs).

Die Frontendgrenze gilt global, nicht für jede einzelne Datei. Eine hohe Gesamtabdeckung bedeutet außerdem nicht, dass jede mögliche Dienstkombination, Berechtigung oder Fehlerreihenfolge geprüft wurde. Für verteilte Systeme ergänzen Integrationstests und gezielte Ausfallversuche die Unit-Tests.

## Inhalt der Unit-Tests

| Komponente | Vorhandene Prüfschwerpunkte | Isolation |
|---|---|---|
| Frontend | Anmeldung, Session-Speicherung und Token-Erneuerung; Navigation; Benutzerliste und Chatbedienung; Verschlüsselung und Manipulationserkennung; History-Zusammenführung, Duplikate, Reihenfolge und ungelesene Nachrichten; Sende-Timeouts, Reconnect und ersetzte Tabs | HTTP und WebSocket-Verhalten simuliert; echte Web-Crypto-Primitive und In-Memory-IndexedDB |
| Gateway | History mit Benutzer-Token, beide Nachrichtenrichtungen und Cursor; Authentifizierungsvoraussetzungen; Envelope-/Teilnehmerprüfung; Bestätigung erst nach Publish; Brokerfehler; WebSocket-Registry, Serialisierung konkurrierender Sends und Präsenz-TTL | HTTP-Antworten, Publishing, Redis und WebSockets simuliert; isolierte Host-Konfiguration |
| UserService | Normalisierung und Fehlerabbildung der Auth-Endpunkte; Session-Mapping; Filterung des Benutzerverzeichnisses; Präsenzabfrage; Prüfung und Speicherung öffentlicher Schlüssel | Simulierte Supabase-Antworten und Redis-Zugriffe |
| Storage | Private Raumzuordnung, korrekter Empfänger in beiden Richtungen, ungültige IDs und Selbstnachrichten; keine Weiterleitung vor erfolgreicher Speicherung; Fehler bei Speicherung/Weiterleitung; parallele Worker und Startkonfiguration | Simulierte HTTP-Antworten und Consumer-Abhängigkeiten; keine echte Datenbank |
| Delivery | Routing zum Empfänger, Gateway-Zuordnung und gemeinsamer Kanal; Offline-Fall; Redis-Lese-/Publishfehler; Workerzahl, Rückgabe nach Fehler und Abbruch; Consumer wartet auf Verarbeitung | Simulierter Redis-Zugriff und Verarbeitung; keine echte Queue |

Die Testdateien sind direkt nachprüfbar: [Frontend](https://github.com/EVA-ECS/Frontend/tree/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/tests/unit), [Gateway](https://github.com/EVA-ECS/Gateway/tree/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/tests/unit), [UserService](https://github.com/EVA-ECS/UserService/tree/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/tests/unit), [Storage](https://github.com/EVA-ECS/Storage-Service/tree/0f07b58591af94ddf49db39aa6b65c843871e30b/tests/unit), [Delivery](https://github.com/EVA-ECS/Delivery-Service/tree/bf6b071e5e5341b51af41427c4296708cb7bc535/tests/unit).

Die Frontend-Testumgebung lehnt nicht ausdrücklich simulierte HTTP-Aufrufe ab. Die Verschlüsselung wird mit Node-Web-Crypto tatsächlich ausgeführt; Transport und Plattformumgebung werden dabei trotzdem nachgebildet. Daraus folgt kein vollständiger Nachweis für echte Browser, iOS oder Android. [Testumgebung](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/tests/unit/environment.cjs), [HTTP-Isolation](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/tests/unit/setup.ts).

## Datenbankmigrationen testen

Im Storage-Repository liegt ein eigenständiger PowerShell-Helfer:

```powershell
.\Database\Tests\Run-MigrationTest.ps1
```

Er startet eine neue temporäre PostgreSQL-17-Datenbank im Container und führt die SQL-Tests gegen diese Wegwerf-Datenbank aus. Geprüft werden unter anderem die wiederholte Anwendung der Migrationen, bestehende Nachrichten mit noch leerem Empfänger, Fremdschlüssel und Indizes, die Empfängerpflicht für neue Zeilen sowie die Wiederverwendung bzw. Erstellung eines privaten Raums. Ein Paralleltest lässt zwei erste Nachrichten für dasselbe Benutzerpaar auf die Raumfunktion zugreifen; anschließend muss genau ein privater Raum mit beiden Mitgliedern existieren. [Testhelfer](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Database/Tests/Run-MigrationTest.ps1).

Die Testdatenbank bildet bewusst nur die benötigten Schemaausschnitte ab. Der Test prüft, dass der gesetzte RLS-Status erhalten bleibt; er bestätigt nicht sämtliche Berechtigungsregeln eines echten Supabase-Projekts. Der SQL-Test darf daher nicht als Initialisierungsskript für das reale Projekt verwendet werden. [SQL-Test](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Database/Tests/receiver_id_migration_test.sql).

## Anwendungstests mit echter Infrastruktur

### Frontend-Playwright-Test

`Frontend/chat-app/tests/e2e/private-chat.spec.ts` enthält ein umfassendes Szenario für zwei Chatteilnehmer und ein unbeteiligtes drittes Konto. Der Testcode prüft den Empfang auf beiden Bildschirmen, parallele erste Nachrichten, verschlüsselte Datenbankinhalte, History nach Neuladen, Pagination, Offline-Nachladen und den Ausschluss unbeteiligter Benutzer. Weitere Schritte pausieren Storage, stoppen RabbitMQ bzw. Redis, verändern testweise einen gespeicherten Ciphertext, ersetzen einen Browser-Tab und prüfen das Verhalten bei fehlenden lokalen Schlüsseln. [Testcode](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/tests/e2e/private-chat.spec.ts).

Dieser Test setzt eine eigens vorbereitete Umgebung voraus:

- Freigabe über `EVA_ALLOW_TEST_WRITES=1`.
- `EVA_E2E_ENV_FILE` verweist auf die Supabase-Konfiguration des Testprojekts.
- `EVA_E2E_PROJECT_HOST` bestätigt zusätzlich dessen Hostnamen.
- Das Frontend läuft auf `http://localhost:18081`, Gateway auf `http://localhost:18080`.
- Für die Ausfallversuche werden Container des Projekts `eva-integration` mit den im Testcode festgelegten Namen erwartet.

Der Aufruf lautet in `Frontend/chat-app`:

```powershell
npm run test:e2e
```

Der Test legt echte temporäre Benutzer und Nachrichten an und entfernt seine erfassten Testdaten anschließend. Er ist deshalb kein nebenwirkungsfreier Smoke-Test gegen eine beliebige Umgebung. Die Standard-Compose-Datei passt insbesondere bei Namen und Ports nicht unmittelbar zu diesem Test. Ohne ausdrückliche Aktivierung wird das Szenario übersprungen. [Playwright-Konfiguration](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/playwright.config.ts).

### Storage-Anwendungstest

Das separate C#-Projekt `Storage-Service.Tests` prüft die Kette:

```text
Frontend → Gateway → storage_queue → Storage → Supabase → delivery_queue
```

Es meldet einen Benutzer über das echte Frontend an, pausiert Storage, sendet drei Nachrichten und kontrolliert zunächst die Eingangswarteschlange. Nach dem Storage-Start vergleicht es Datenbankzeilen, private Raumzuordnung, Empfänger-ID und unveränderte Delivery-Events. Außerdem enthält es Assertions zu überlappender Workeraktivität und zur Reihenfolge „speichern vor weiterleiten“. [Testcode](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Storage-Service.Tests/EndToEnd/FrontendToDeliveryTests.cs).

**Bekannte Inkompatibilität zum aktiven Storage-Pfad:** Diese Assertions suchen nach Meldungen wie `[Worker <id>] Speichert Nachricht ...`, `wurde gespeichert` und `an delivery_queue gesendet`. Der aktuelle Consumer verwendet die alten Worker-Klassen nicht und erzeugt andere Protokollmeldungen. Selbst eine passende Testinfrastruktur beseitigt diesen Widerspruch nicht. Vor einer aussagekräftigen Ausführung müssen die Assertions an das aktuelle Verhalten angepasst werden, ohne den Nachweis von Parallelität und Speicherreihenfolge zu verlieren. [Aktiver Consumer](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/QueueReceiver.cs), [Startkonfiguration](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Program.cs).

Der Helfer kann in einer dafür eingerichteten Umgebung so gestartet werden:

```powershell
.\Storage-Service.Tests\Run-E2E.ps1 -ComposeFile "C:\Pfad\zum\eigenen\teststack\compose.yaml" -UseLocalStackConfig
```

Vorausgesetzt werden unter anderem ein bestätigtes Senderkonto, ein Empfängerprofil, bereits angewendete Migrationen, ein eigener Compose-Projektname beginnend mit `eva-storage-e2e` sowie die Dienstnamen `storage`, `gateway` und `rabbitmq`. Die Standardadresse des RabbitMQ-Managements ist hier Port `15673`. Während des Tests darf kein Delivery-Consumer die Zielqueue leeren. Damit unterscheidet sich auch diese Umgebung vom unveränderten gemeinsamen Compose-Aufbau. [Voraussetzungen und Variablen](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Storage-Service.Tests/EndToEnd/README.md).

Die direkte Aktivierung benötigt `E2E_RUN=1` und `E2E_ALLOW_TEST_WRITES=1`; der Helfer setzt diese nach Vorbereitung der Konfiguration. Die drei Testnachrichten und gegebenenfalls ein neuer Raum bleiben zur Kontrolle erhalten. Dieser Test endet an `delivery_queue`: Der Empfang im Browser des Empfängers, dessen Entschlüsselung und eine umfassende Rechteprüfung sind nicht Teil seines Erfolgsnachweises. Ohne Aktivierung wird der Test ausdrücklich übersprungen.

## Automatisierung und nächste Nachweise

In den geprüften Repositoryständen ist keine GitHub-Actions-Testpipeline für die fünf Anwendungen enthalten. Contracts besitzt einen Workflow für Restore, Build, Pack und Veröffentlichung des NuGet-Pakets. Dieser Workflow führt keine Anwendungstests aus und ist daher keine projektweite Qualitätskontrolle. [Contracts-Publish-Workflow](https://github.com/EVA-ECS/Contracts/blob/73b95e3b9ae4843b12c1712708baaa3b954e3e6b/.github/workflows/publish.yml).

Für eine nachvollziehbare Modulabnahme bieten sich folgende zusätzliche Nachweise an:

1. Die vier .NET-Unit-Suites in einer Umgebung mit SDK und benötigtem Paketrestore ausführen und die aktuellen Coverageberichte sichern.
2. Den SQL-Migrationstest protokollieren und ein vollständiges versioniertes Supabase-Basisschema einschließlich RLS bereitstellen.
3. Den gemeinsamen Stack mit abgestimmter Konfiguration bauen und danach den Frontend-Anwendungstest in seiner eigenen Testumgebung ausführen.
4. Testbefehle und Coveragegrenzen in eine gemeinsame CI-Prüfung übernehmen; integrierte Tests benötigen weiterhin eigene Infrastruktur und Testzugänge.
5. Für Wiederholungen und Ausfälle gezielt die Lücke zwischen erfolgreichem Datenbankschreiben und Queue-Weiterleitung prüfen. Unit-Coverage allein belegt keine genau einmalige Verarbeitung oder garantierte Live-Zustellung.

[Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb) · [Konfiguration](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Konfiguration) · [Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home)
