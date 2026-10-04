# Unit-Tests und Coverage: Umsetzung und Nachweis

Diese Seite dokumentiert die tatsächlich umgesetzten und ausgeführten Tests auf den sechs Branches `feature-Unit-Tests`. Sie ergänzt das [Testkonzept](Testkonzept) um konkrete Prüfungen, Gründe, Arbeitsweise, Befehle und Ergebnisse.

## 1. Ergebnis und Umfang

In Gateway, Delivery-Service, Storage-Service, Contracts, UserService und Frontend wurden die Unit-Tests zentralisiert und erweitert. Der auf dieser Seite dokumentierte lokale Abschlusslauf vom **03.10.2026** umfasste **239 erfolgreiche Testfälle**, ohne übersprungene Tests. Laut diesem damaligen Projektbericht erfüllten alle sechs Repositories ihre Coverage-Grenzen. Der erneute Lauf vom 04.10.2026 und seine Storage-Zugriffsbeschränkung werden unten separat ausgewiesen.

## Aktueller Nachweisstand vom 04.10.2026

**Integrations- und End-to-End-Tests wurden nicht durchgeführt.** Die Begriffe Unit-/Komponententests und die In-Memory-Startprüfungen beschreiben isolierte Prüfungen, keine echten Infrastrukturtests. Vorhandene Systemtestdateien sind getrennt zu betrachten.

Der Wiederholungslauf auf denselben sechs unten verlinkten Commits bestätigte **218 Tests**: Frontend 101, Gateway 36, UserService 59, Delivery 17, Contracts 5. Diese fünf Läufe beendeten `npm test` erfolgreich und erfüllten die Coverage-Grenzen. Zeilen-/Branchwerte entsprechen der bisherigen Tabelle.

Beim Storage-Service scheiterte der NuGet-Restore für `EVA_ECS.Chat.Contracts` mit HTTP 401 / NU1301. Seine 21 zuvor dokumentierten Fälle wurden **in diesem Lauf nicht ausgeführt**. Die ursprünglichen 239 Fälle bleiben als datierter Projektbericht erhalten; sie werden nicht als Ergebnis dieser Wiederholung ausgegeben. Ein fehlender Paket-Zugriff ist eine Reproduktionsgrenze und kein nachgewiesener fachlicher Testfehler.

## 2. Warum diese Tests?

Das Chat-System besteht aus mehreren Komponenten. Ein Fehler bei Anmeldung, Routing, Speicherung oder Verschlüsselung kann dazu führen, dass Benutzer keine Nachrichten erhalten oder einen falschen Status angezeigt bekommen. Solche Situationen sollen reproduzierbar geprüft werden, ohne für jeden Test das gesamte System zu starten.

Ein Test bereitet eine Situation vor, ruft echten Anwendungscode auf und vergleicht das Ergebnis mit einer Erwartung. Dieses Vorgehen wird häufig als **Arrange, Act, Assert** bezeichnet: vorbereiten, ausführen, prüfen.

Beispiel Storage: Die simulierte Speicherung wird bewusst noch nicht abgeschlossen. Der Test prüft, dass die Nachricht bis dahin nicht an Delivery weitergegeben wird. Erst nachdem die Speicherung erfolgreich beendet wurde, darf die Weitergabe stattfinden. Damit wird eine wichtige Reihenfolge geprüft und nicht nur, ob eine Funktion aufgerufen werden kann.

Die **80-%-Grenze ist ein vereinbartes Projektziel**. Sie ist keine allgemeine Garantie für Fehlerfreiheit und beweist nicht automatisch, dass jede geschäftskritische Situation geprüft wurde. Entscheidend bleiben die konkreten Erwartungen in den Tests und die zusätzlichen Integrations- und End-to-End-Prüfungen.

## 3. Werkzeuge und Struktur

| Bereich | Werkzeug | Aufgabe |
|---|---|---|
| Einheitlicher Einstieg | npm / Node.js | Gleiche Testbefehle in allen sechs Repositories |
| Frontend | Jest 29.7.0 und `jest-expo` 57.0.4 | TypeScript-/JavaScript-Tests in einer Expo-kompatiblen Umgebung |
| Frontend-Komponenten | React Native Testing Library 14.0.1, `test-renderer` 1.2.0 | Komponenten darstellen und Eingaben oder Button-Betätigungen simulieren |
| Frontend-Umgebung | `@react-native/jest-preset` 0.86.2, `fake-indexeddb` 6.2.4 | Zur vorhandenen React-Native-Version passende Testumgebung und Speicherersatz |
| C# | xUnit 2.9.3, Microsoft.NET.Test.Sdk 17.14.1, xunit.runner.visualstudio 3.1.4 | Testfälle unter .NET 8 ausführen |
| C#-Abhängigkeiten | Moq 4.20.72 | Kontrollierte Ersatzobjekte für externe Abhängigkeiten; im Contracts-Testprojekt nicht erforderlich |
| C#-Coverage | Coverlet MSBuild 6.0.4 | Erreichte Zeilen und Verzweigungen messen, Grenzwerte prüfen |
| C#-Berichte | Lokaler ReportGenerator 5.5.11 | Messdaten als Terminalzusammenfassung und HTML darstellen |

Jest testet den Frontend-Code. Die C#-Tests werden von xUnit ausgeführt. npm ist bei C# ein einheitlicher Einstieg: `npm test` startet den Node-Runner, dieser startet `dotnet test`, Coverlet und ReportGenerator. Die C#-Bibliotheken werden über NuGet bereitgestellt, nicht als npm-Module.

### C#-Repositories

```text
Repository/
  package.json
  package-lock.json
  .config/dotnet-tools.json
  tests/
    README.md
    run-coverage.cjs
    unit/
      UnitTests.csproj
      ...Tests.cs
    coverage/                 # erzeugt, nicht in Git
      coverage.cobertura.xml
      coverage.json
      html/index.html
```

### Frontend

```text
Frontend/
  package.json                # leitet Testbefehle an chat-app weiter
  package-lock.json
  chat-app/
    package.json
    package-lock.json
    jest.config.cjs
    tests/
      README.md
      unit/
        ...test.ts / ...test.tsx
        setup.ts
        environment.cjs
        style-mock.cjs
      e2e/                    # separate Playwright-Tests
      coverage/index.html     # erzeugt, nicht in Git
```

Testcode, Testwerkzeuge und Berichte werden aus den betreffenden C#-Produktionsausgaben ausgeschlossen. Die Abhängigkeiten werden über Lockfiles beziehungsweise die .NET-Toolkonfiguration festgelegt. `node_modules`, `bin`, `obj` und erzeugte Coverage-Berichte werden nicht als Teil dieser Umsetzung committed.

## 4. Wie wurde gearbeitet?

1. **Bestand prüfen:** Repository-Zustände, vorhandene Tests, Branches, Projektverweise und Schnittstellen lesen. Die vorhandenen Gateway-, Delivery-, Storage- und Frontend-Fälle als Ausgangspunkt erhalten.
2. **Arbeit isolieren:** Gateway, Delivery-Service, Storage-Service und Contracts von aktualisiertem `origin/dev` aus auf `feature-Unit-Tests` bearbeiten. UserService verwendet den bereits vorhandenen Branch. Für Frontend wurde ein separater Git-Worktree von `origin/dev` angelegt, damit Konflikte und andere Änderungen im ursprünglichen Checkout erhalten bleiben.
3. **Tests zentralisieren:** Bestehende Tests nach `tests/unit` verschieben, Projektverweise und Build-Ausschlüsse anpassen. Alte Orte erst nach erfolgreicher Migration entfernen.
4. **Fehlende Szenarien ergänzen:** Erfolg, ungültige Eingaben, externe Fehler, Abbruch, parallele Verarbeitung und verspätete Antworten passend zum echten Anwendungscode prüfen.
5. **Abhängigkeiten kontrollieren:** Redis, Broker, HTTP und WebSocket durch Mocks, Stubs oder simulierte Antworten ersetzen. Verschlüsselung im dafür vorgesehenen Frontend-Test mit echter Web Crypto ausführen.
6. **Coverage vollständig messen:** Auch nicht erreichte Anwendungsdateien berücksichtigen. Weitere sinnvolle Fälle ergänzen, bis alle Repository-Grenzen erfüllt sind. Die Produktionslogik wurde dafür nicht verändert.
7. **Weitere Prüfungen ausführen:** C#-Builds und relevante Publish-Ausgaben sowie Frontend-Typecheck, Linting und Web-Export prüfen. Bestehende Anwendungstests getrennt halten.
8. **Veröffentlichen:** Nach Freigabe jeweils einen Test-Commit erstellen, die sechs Feature-Branches pushen und die Commit-IDs auf GitHub verifizieren.

Es wurden keine Anwendungsfunktionen geändert und keine Laufzeit-Paketversionen gezielt für die Tests umgestellt. Angepasst wurden Testcode, Testabhängigkeiten, Konfiguration, Ausschlüsse und Dokumentation. Diese Arbeit ist eine nachträgliche Erweiterung der Tests für vorhandenen Code; sie wird nicht als durchgehend nachgewiesener TDD-Prozess dargestellt.

### Vorhandene Tests und Herkunft der Konfiguration

- Gateway: Die bisherigen **13 Testfälle** aus `IntegrationTests` wurden erhalten und erweitert. Trotz des alten Namens und der Datei `ChatIntegrationTests.cs` läuft die neue Suite mit kontrollierten Abhängigkeiten ohne echte Infrastruktur.
- Delivery-Service: Die bisherigen **15 Tests** aus `Delivery-Service.Tests` wurden erhalten und erweitert.
- Storage-Service: Die bisherigen **sieben Unit-Tests** aus `Storage-Service.Tests/Unit` wurden erhalten und erweitert. End-to-End- und Support-Dateien bleiben im bisherigen Anwendungs-Testprojekt.
- Frontend: Die ursprünglichen **sechs Chat-/Verschlüsselungsfälle** wurden von Nodes Test-Runner zu Jest übertragen. Robins API-, Speicher-, Authentifizierungs- und UI-Tests aus `origin/festure/tests` wurden an die aktuellen Schnittstellen angepasst und erweitert. Der ungewöhnliche Branchname ist der tatsächliche Name im Repository.
- Die gemeinsame Ordner- und Runner-Struktur wurde für EVA geschrieben. Es wurde keine fertige Anwendungsvorlage übernommen. Grundlage sind vorhandener Projektcode und die offiziellen Werkzeugdokumentationen, insbesondere [Expo/Jest](https://docs.expo.dev/develop/unit-testing/), [Jest-Konfiguration](https://jestjs.io/docs/29.7/configuration) und [Coverlet MSBuild](https://github.com/coverlet-coverage/coverlet/blob/master/Documentation/MSBuildIntegration.md).

## 5. Was wird je Repository geprüft?

Die Tabellen beschreiben die Prüfbereiche des dokumentierten Abschlusslaufs vom 03.10.2026; die abweichende Wiederholung steht im aktuellen Nachweisstand. Eine Testmethode kann mehrere Erwartungen enthalten; parametrisierte Varianten zählen als getrennte Testfälle.

### 5.1 Gateway — 36 erfolgreiche Testfälle

| Testdatei | Prüfungen | Zweck |
|---|---|---|
| `ChatIntegrationTests.cs` | History mit Benutzer-Token, beiden Gesprächsrichtungen und Cursor; ungültige Seitengrößen und Cursor; fehlende Anmeldung; Datenbankfehler und Timeout; korrekter WebSocket-Empfänger; Ersatz einer alten Verbindung; parallele Socket-Sends; Publish-Bestätigung und Brokerfehler; HTTP-/WebSocket-Payloads, Absenderzuordnung, fehlerhaftes JSON und Heartbeats | Fremde oder ungültige Nachrichten verhindern; Fehler nicht als leeren Verlauf oder Versand-Erfolg ausgeben; Status und Routing korrekt halten |
| `InfrastructureTests.cs` | Redis-Presence mit Schlüssel und TTL; Abbruch; unverändertes Ciphertext und Routing-Key beim Publish; ungültige Redis-Delivery-Daten und Socket-Fehler | Online-Informationen korrekt verwalten; verschlüsselte Daten richtig weitergeben; nach einem Fehler weitere Zustellungen verarbeiten |
| `StartupTests.cs` | Echte Startkonfiguration mit In-Memory-Webhost und ersetzter Infrastruktur; registrierte Dienste, Optionen und Authentifizierungskonfiguration | Zusammensetzung der Anwendung prüfen, ohne echte Broker-/Redis-Verbindungen oder echte Anmeldedaten zu benötigen |

Die Gateway-Prüfungen sind kein Nachweis eines vollständigen JWT-Signaturtests gegen ein echtes Supabase-Projekt und kein Live-RabbitMQ-Integrationstest.

### 5.2 Delivery-Service — 17 erfolgreiche Testfälle

| Testdatei | Prüfungen | Zweck |
|---|---|---|
| `DeliveryMessageProcessorTests.cs` | Gültige Nachricht, Offline-Empfänger, ungültige Nachricht und Routing-/Redis-Fehler | Nur gültige Nachrichten routen; offline korrekt einordnen; Infrastrukturfehler weitergeben |
| `DeliveryWorkerPoolTests.cs` | Konfigurierte Zahl paralleler Worker, Rückgabe eines Workers nach Fehler und Abbruch laufender Arbeit | Nebenläufigkeit begrenzen und den Pool nach Fehlern weiter benutzbar halten |
| `QueueReceiverTests.cs` | Consumer wartet auf Verarbeitung und beendet sich nur bei Erfolg erfolgreich | Fehler nicht als erfolgreiche Verarbeitung behandeln |
| `RedisDeliveryRouterTests.cs` | Gateway-Zuordnung, Presence-Fallback, offline, Redis-Lese-/Publish-Fehler und kein Subscriber | Nachricht dem richtigen Gateway zuordnen und fehlende Live-Zustellung erkennen |
| `RedisGatewayStoreTests.cs` | Fehlende/vorhandene Redis-Werte, Publish auf literalem Channel und Abbruch | Zugriff auf den Routing-Speicher korrekt umsetzen |
| `StartupTests.cs` | Dienste, Optionen und Broker-Topologie ohne Start echter Infrastruktur | Konfiguration und Registrierung prüfen |

Ein Offline-Ergebnis beweist keine spätere automatische Zustellung nach Wiederanmeldung. Dauerhafte Speicherung und Nachladen des Verlaufs müssen in eigenen Szenarien bewertet werden.

### 5.3 Storage-Service — 21 Fälle im Bericht vom 03.10.2026

| Testdatei | Prüfungen | Zweck |
|---|---|---|
| `ReceiverMappingTests.cs` | Richtiger Empfänger in beiden Richtungen, ungültiger Empfänger und Nachricht an sich selbst | Falsche Zuordnung vor dem HTTP-Zugriff verhindern |
| `SupabaseChatMessageStoreTests.cs` | Privaten Raum ermitteln/erzeugen und Nachricht speichern; Raum- und HTTP-Fehler; leere, null oder mehrdeutige Raumantwort; ungültige IDs | Nur mit eindeutigen und gültigen Daten speichern; Fehler weitergeben |
| `WorkerPoolTests.cs` | Drei Nachrichten werden parallel gespeichert | Vorgesehene parallele Verarbeitung prüfen |
| `QueueReceiverTests.cs` | Erst vollständig speichern, dann an Delivery weitergeben; bei Speicherfehler nicht weitergeben; Fehler der Weitergabe weitergeben | Reihenfolge und Fehlerverhalten an der Persistenz-/Delivery-Grenze absichern |
| `StartupTests.cs` | Ungültige URL, fehlender Secret-Key-Platzhalter und ungültige Workerzahl; gültige Dienstkonfiguration ohne Infrastrukturstart | Fehlerhafte Konfiguration früh erkennen |

Die HTTP-Antworten sind simuliert. Die Unit-Tests beweisen keine echte PostgreSQL-Persistenz, RabbitMQ-Acknowledgements, Redelivery oder DLQ-Verarbeitung. Das vorhandene Projekt `Storage-Service.Tests` bleibt für Anwendungstests getrennt.

### 5.4 Contracts — fünf erfolgreiche Testfälle

Die Datei `SerializationTests.cs` prüft **Serialisierung und Deserialisierung**: Ein Objekt wird in JSON umgewandelt und anschließend wieder als Objekt eingelesen.

| Prüffall | Zweck |
|---|---|
| Privates `ChatMessageEvent`: IDs, Teilnehmer, UTC-Zeitstempel, Ciphertext und JSON-Feldnamen | Den Nachrichtenvertrag beim Datenaustausch erhalten |
| Publish-Event, Send-Request und verschlüsselter Payload; im Send-Request kein frei vorgegebener `senderId` | Felder und erwartete Form des Vertrags prüfen |
| Raum-Anfrage mit verschlüsselten Schlüsseln je Teilnehmer und Standardwerten | Schlüsseldaten und Raumangaben erhalten |
| Benutzer-, History- und Status-Antworten | Angaben beim JSON-Roundtrip erhalten |
| Raumdetails und Teilnehmerdaten | Metadaten und Teilnehmerschlüssel erhalten |

Ein Feld namens `Signature` wird hier als Datenfeld auf Erhaltung geprüft. Damit wird keine kryptografische Signaturverifikation nachgewiesen. Die Tests vorhandener Raum-DTOs beweisen ebenfalls keine vollständig implementierte Gruppenchat-Funktion.

### 5.5 UserService — 59 erfolgreiche Testfälle

| Testdatei | Anzahl | Prüfungen und Zweck |
|---|---:|---|
| `ControllerTests.cs` | 26 | Registrierung und Login normalisieren E-Mail und erhalten Passwort; Refresh gibt Token weiter; passende Statuscodes bei Fehlern, keine internen Fehlerdetails; Abbruch; Logout mit/ohne Bearer-Token; Benutzerkennung für Directory/Key-Publish; Schlüssel-Erfolg, ungültiger oder fehlender Schlüssel; einfache Health-Antwort |
| `UserDirectoryTests.cs` | 9 | Eigenen Benutzer aus Kontaktliste entfernen, Namen sortieren und Presence übernehmen; gültigen P-256-Public-Key speichern/lesen; Base64url, SHA-256-Fingerabdruck und Zeitstempel prüfen; leere, zu lange, falsch codierte oder falsche Kurve sowie angehängte Bytes ablehnen; beschädigte gespeicherte Angaben erkennen |
| `SupabaseAuthClientTests.cs` | 24 | HTTP-Anfragen und Header für Login/Refresh/Registrierung; Session-Daten und Ablaufzeit; unvollständige Antworten und HTTP-Fehler; ggf. automatisch erzeugte Sitzung abmelden; bestätigte Benutzer seitenweise lesen, filtern und deduplizieren; Public Keys mit korrekten Metadaten speichern/lesen; Benutzerkennung in URL codieren |

Beispiel: Aus ` ALICE@EXAMPLE.TEST ` muss vor der Weitergabe `alice@example.test` werden, während das Passwort unverändert bleibt. Ein anderer Test prüft, dass ein ungültiger öffentlicher Schlüssel vor dem Speichern abgelehnt wird.

Die Controller werden direkt aufgerufen. Der vollständige Webserverstart und die JWT-Prüfung der HTTP-Middleware werden dadurch nicht getestet. `Program.cs` bleibt in der Coverage enthalten und weist im dokumentierten Lauf 0 % auf; 87 der 95 nicht erreichten UserService-Zeilen gehören zur Startlogik.

### 5.6 Frontend — 101 erfolgreiche Testfälle in zwölf Testdateien

| Testdateien | Prüfungen | Zweck |
|---|---|---|
| `sign-in.test.tsx`, `register.test.tsx` | Leere Felder, E-Mail-Normalisierung, Passwortbestätigung, Navigation zwischen Formularen, Erfolg und Fehler, Eingaben nach Registrierungsfehler erhalten | Formulare verständlich und kontrolliert bedienen |
| `auth-context.test.tsx`, `auth-lifecycle.test.tsx` | Login/Logout, Session wiederherstellen, Token erneuern, gleichzeitige Erneuerungen zusammenfassen, ungültige Anmeldung entfernen, vorübergehende Fehler behandeln, verspätete Ergebnisse nach Entfernen einer Komponente ignorieren | Konsistenten Anmeldestatus erhalten |
| `session-storage.test.ts` | Web-/Native-Speicherweg, speichern/laden/löschen, ungültige Form und beschädigtes JSON | Beschädigte Daten nicht als gültige Anmeldung verwenden |
| `api-client.test.ts`, `api-failures.test.ts` | Methoden, Daten und Authorization-Header; Refresh/Public Keys; History-Cursor; HTTP-Fehler und Antworten ohne JSON/Inhalt | Frontend-Anfragen und Fehlerverarbeitung korrekt halten |
| `chat.test.ts` | Echter E2EE-Roundtrip mit Web Crypto; Sender und Empfänger lesen Nachricht; gespeicherte Schlüssel wiederverwenden; Manipulation, falsche Schlüssel/Teilnehmer und ungültige Container erkennen; doppelte Nachrichten, Status, Reihenfolge und Ungelesen-Zustand zusammenführen | Verschlüsselung und Zusammenführung der Nachrichten prüfen |
| `private-chat.test.tsx` | Simulierter WebSocket, Heartbeats, Anmeldung, Crypto-Fehler, Live-Nachrichten, ungelesene Nachrichten, History-Seiten und Fehler, Bestätigungen, 15-Sekunden-Timeout, Wiederverbindung ohne automatische Wiederholung, andere Anmeldung, verspätete History nach Kontowechsel | Chat-Verbindung und Nachrichtenstatus kontrolliert verwalten |
| `chat-workspace.test.tsx` | Kontakte, Online-/Offline-Angaben, Auswahl, Entwürfe, Senden, Mehrfachbetätigung, Enter-Sonderfälle, schmale Ansicht, Ungelesen-Zähler, Status, History, Fehler, Login-Rückmeldung und Logout | Sichtbare Bedienabläufe gegen Fehler und Textverlust absichern |
| `navigation.test.tsx`, `app-active.test.tsx` | Passende Seiten für Ladezustand/Anmeldung; Ladeanzeige; grundlegende Theme-Werte; Browser-Fokus/Sichtbarkeit und Native-AppState; Listener entfernen | Seitenwahl und Aktivitätszustand korrekt behandeln |

Beispiel: Bei fehlgeschlagenem Senden bleibt der Entwurf erhalten. Tippt der Benutzer bereits den nächsten Text, darf eine später eintreffende Erfolgsantwort des vorherigen Versands diesen neuen Text nicht löschen.

Beispiel Verschlüsselung: `Hallo geheim!` wird verschlüsselt; der Klartext darf nicht im Nachrichtenpaket stehen. Empfänger und Absender können ihn wieder entschlüsseln. Veränderte verschlüsselte Daten werden zurückgewiesen. Dabei ist Web Crypto echt; Schlüsselverzeichnis und IndexedDB-Umgebung werden kontrolliert simuliert. In den Chat-Hook-/UI-Tests werden die Verschlüsselungsfunktionen dagegen teilweise gemockt, um die übrige Logik isoliert zu prüfen.

Die Komponenten-Tests sind keine visuelle Abnahme auf echten Geräten. Insbesondere Scrollen, Bildschirmtastatur, tatsächliche Darstellung und das Zusammenspiel aller echten Dienste bleiben zusätzliche Browser-/Geräte-/E2E-Prüfungen.

## 6. Ergebnisse und veröffentlichte Stände

Die Zahlen wurden im Wiki als Ergebnis des lokalen Coverage-Prüflaufs vor Veröffentlichung am 03.10.2026 dokumentiert. Diese historische Tabelle wird nicht mit dem Wiederholungslauf vom 04.10.2026 vermischt. Coverlet-, Jest- und HTML-Anzeigen können unterschiedlich viele Nachkommastellen zeigen. Die Prozentwerte sind Repository-Gesamtwerte, keine Mindestwerte für jede einzelne Datei.

| Repository | Erfolgreiche Fälle | Lines | Branches | Commit mit Tests |
|---|---:|---:|---:|---|
| Gateway | 36 | 93,39 % | 85,36 % | [80f6234](https://github.com/EVA-ECS/Gateway/commit/80f6234ccc61993fa5a1e204c5f20db1d44dc3d8) |
| Delivery-Service | 17 | 90,61 % | 84,78 % | [701ecd5](https://github.com/EVA-ECS/Delivery-Service/commit/701ecd5ce4d416e1d2395f11fd472d04d7b2683c) |
| Storage-Service | 21 | 99,33 % | 86,66 % | [8c005ce](https://github.com/EVA-ECS/Storage-Service/commit/8c005ce20bb98a386c6114b661d2d8436c32fa44) |
| Contracts | 5 | 100 % | nicht anwendbar: 0 Branches | [a407ad1](https://github.com/EVA-ECS/Contracts/commit/a407ad1f1901395fad6264cc8f59a0e1a1e2052c) |
| UserService | 59 | 88,32 % | 91,93 % | [00daf3d](https://github.com/EVA-ECS/UserService/commit/00daf3dec7efe918419434261305c2d2fe4d7c3d) |
| Frontend | 101 | 98,05 % | 91,96 % | [26a346b](https://github.com/EVA-ECS/Frontend/commit/26a346bde300f05855e3cc9d7f3fd2865e6bcee1) |
| **Summe** | **239** | je Repository geprüft | je Repository geprüft | alle auf `feature-Unit-Tests` |

Frontend zusätzlich: **97,69 % Statements** und **97,68 % Functions**. Contracts hat keine ausführbaren Verzweigungen; der von Coverlet verwendete Wert 100 % ist dort keine Aussage über geprüfte Entscheidungswege.

Zusätzlich erfolgreich geprüft wurden die relevanten C#-Builds, Release-Publish-Ausgaben von Gateway, Delivery-Service, Storage-Service und UserService ohne neue Testwerkzeuge in der Produktionsausgabe, der Build des separaten Storage-Anwendungs-Testprojekts sowie Frontend-Typecheck, Linting und Web-Export. Der Build des Anwendungstestprojekts bedeutet nicht, dass dessen Live-Szenario ausgeführt wurde.

Die Vorbereitung benötigte Netzwerkzugriff für GitHub, NuGet beziehungsweise npm. Bei der abschließenden Prüfung wurden Gateway und Delivery nach einem nicht erfolgreichen Lauf in der eingeschränkten Ausführungsumgebung erneut ausgeführt. Gewertet werden ausschließlich die danach erfolgreichen Läufe mit neu erzeugten Reports; alte Reports werden nicht als Nachweis eines fehlgeschlagenen Laufs verwendet.

## 7. Befehle für Professor und Entwicklerteam

### Voraussetzungen

- Git und Zugriff auf die Projekt-Repositories.
- Node.js ab 22.13 und npm; diese Mindestversion passt zum vorhandenen Expo SDK 57.
- Für C# das .NET-8-SDK, nicht nur die .NET-Runtime.
- Beim ersten Lauf Netzwerkzugriff auf die Paketquellen; danach hängt die Wiederherstellung vom lokalen Paketcache ab.
- Gateway und Delivery brauchen das Contracts-Repository als Nachbarordner, da sie einen Projektverweis darauf haben.
- Storage verwendet das bestehende NuGet-Paket `EVA_ECS.Chat.Contracts` 1.0.1 aus dem GitHub-Paketfeed. Für eine Erstinstallation können Paket-Leserechte und die in `nuget.config` vorgesehenen Umgebungsvariablen `GITHUB_USER` und `GITHUB_TOKEN` nötig sein. Werte werden ausschließlich lokal und vertraulich eingerichtet; siehe [Zugänge und Konfiguration](Zugaenge-und-Konfiguration). Das ist Paketinstallation und keine echte Supabase-/Redis-/RabbitMQ-Anmeldung für den Test.

Es sind keine echten Chat-Konten, Supabase-Service-Schlüssel, laufenden Docker-Container oder laufenden Backend-Dienste für die Unit-Testfälle erforderlich.

### Neue, separate Arbeitskopien holen

Die folgenden PowerShell-Befehle werden in einem **neuen, leeren Arbeitsordner** ausgeführt. Dadurch muss keine bestehende Arbeitskopie mit eigenen Änderungen auf einen anderen Branch gewechselt werden.

```powershell
git clone --branch feature-Unit-Tests https://github.com/EVA-ECS/Contracts.git
git clone --branch feature-Unit-Tests https://github.com/EVA-ECS/Gateway.git
git clone --branch feature-Unit-Tests https://github.com/EVA-ECS/Delivery-Service.git
git clone --branch feature-Unit-Tests https://github.com/EVA-ECS/Storage-Service.git
git clone --branch feature-Unit-Tests https://github.com/EVA-ECS/UserService.git
git clone --branch feature-Unit-Tests https://github.com/EVA-ECS/Frontend.git
```

Diese Befehle verwenden den jeweils aktuellen Feature-Branch. Für exakt den dokumentierten Stand kann nach dem Klonen im betreffenden Repository `git checkout <Commit-ID-aus-Abschnitt-6>` verwendet werden. Das ergibt eine Arbeitskopie auf genau diesem Commit, ohne einen Branch zu verändern.

### C#-Beispiel: UserService mit Coverage ausführen

```powershell
Set-Location .\UserService
npm test
if ($LASTEXITCODE -ne 0) { throw 'UserService-Tests oder Coverage-Prüfung fehlgeschlagen.' }
Start-Process .\tests\coverage\html\index.html
```

Der Befehl startet xUnit, misst Coverage, prüft mindestens 80 % Lines und Branches und erzeugt den HTML-Bericht. C# benötigt für diesen Runner keine npm-Abhängigkeiten; NuGet und das lokale ReportGenerator-Tool werden vom Runner wiederhergestellt. Derselbe `npm test`-Befehl gilt im Root von Gateway, Delivery-Service, Storage-Service und Contracts.

### Frontend mit Coverage ausführen

Vom gemeinsamen Arbeitsordner der geklonten Repositories aus:

```powershell
Set-Location .\Frontend\chat-app
npm ci
if ($LASTEXITCODE -ne 0) { throw 'Installation der Frontend-Abhängigkeiten fehlgeschlagen.' }
npm test
if ($LASTEXITCODE -ne 0) { throw 'Frontend-Tests oder Coverage-Prüfung fehlgeschlagen.' }
Start-Process .\tests\coverage\index.html
```

`npm ci` installiert die im Lockfile festgelegten Abhängigkeiten. npm-Testbefehle funktionieren anschließend auch aus dem Frontend-Repository-Root; sie werden an `chat-app` weitergeleitet. Der Pfad der Berichte bleibt `chat-app/tests/coverage`.

### Einheitliche Befehle in allen sechs Repositories

| Befehl | Bedeutung |
|---|---|
| `npm test` | Unit-Tests, Coverage, Grenzwertprüfung und Berichte |
| `npm run test:coverage` | Derselbe Coverage-Lauf |
| `npm run test:unit` | Unit-Tests ohne Coverage-Messung und ohne Coverage-Grenzwertprüfung |

Zum Ausführen aller sechs Coverage-Suites nach der Frontend-Installation, wieder im gemeinsamen Arbeitsordner:

```powershell
$testRepositories = @('Contracts', 'Gateway', 'Delivery-Service', 'Storage-Service', 'UserService', 'Frontend')
$failedRepositories = @()
foreach ($repository in $testRepositories) {
    Push-Location $repository
    try {
        Write-Host "Testlauf: $repository"
        npm test
        if ($LASTEXITCODE -ne 0) { $failedRepositories += $repository }
    } finally {
        Pop-Location
    }
}
if ($failedRepositories.Count -gt 0) {
    throw ('Fehlgeschlagene Testläufe: ' + ($failedRepositories -join ', '))
}
```

Der Ablauf prüft alle Repositories und meldet am Ende die fehlgeschlagenen Läufe. Er startet keine Docker-Umgebung und verändert keinen Anwendungscode.

### Weitere Frontend-Prüfungen

Im Ordner `Frontend/chat-app`:

```powershell
npm run typecheck
npm run lint
npx expo export --platform web
```

Diese drei Prüfungen wurden laut ursprünglichem Bericht vom 03.10.2026 durchgeführt; sie wurden bei der Wiki-Überarbeitung nicht erneut ausgeführt. Ein erfolgreicher Web-Export beweist, dass der Web-Build erzeugt werden kann; er ersetzt keinen echten Browser-Bedientest.

Die vorhandenen Playwright-Tests werden separat mit `npm run test:e2e` ausgeführt und benötigen ihre eigene konfigurierte Anwendungsumgebung. Sie sind nicht Bestandteil der 101 Jest-Fälle und wurden in diesem Unit-Test-Prüflauf nicht als Live-Nachweis ausgeführt.

## 8. Was bedeutet der Coverage-Bericht?

**Bestandene Tests** bedeuten, dass die im Test formulierten Erwartungen erfüllt wurden. **Coverage** bedeutet, welcher Anwendungscode während des Laufs ausgeführt wurde. Beides ergänzt sich; eine hohe Abdeckung allein beweist keine vollständige fachliche Korrektheit.

| Kennzahl | Einfache Erklärung |
|---|---|
| Lines | Erreichte ausführbare Zeilen geteilt durch alle messbaren ausführbaren Zeilen |
| Branches | Erreichte Ausgänge von Entscheidungen geteilt durch alle messbaren Entscheidungsausgänge |
| Statements | Erreichte einzelne Anweisungen; mehrere Anweisungen können in einer Zeile stehen |
| Functions | Mindestens einmal aufgerufene Funktionen geteilt durch alle erfassten Funktionen |

### UserService: `tests/coverage/html/index.html`

- 719 von 814 ausführbaren Zeilen wurden erreicht; 95 nicht. Das HTML zeigt 88,3 %, die Coverlet-Daten 88,32 %.
- 114 von 124 Branch-Ausgängen wurden erreicht; zehn nicht. Das HTML zeigt 91,9 %.
- Die 1.426 gesamten Dateizeilen umfassen auch nicht ausführbare Zeilen; sie sind nicht der Nenner der Line-Coverage.
- `Program` hat 0 %, weil der vollständige Anwendungsstart in diesen Tests nicht ausgeführt wird. Diese Lücke wird nicht aus dem Bericht entfernt.
- Eine Klasse kann 100 % Lines und weniger als 100 % Branches haben: Jede Zeile wurde erreicht, aber nicht jeder Entscheidungsausgang.
- In der Übersicht erscheinen Klassen und in den Detailseiten ihr Quellcode. Grün bedeutet erreicht, rot nicht erreicht. Rot bedeutet nicht automatisch einen fehlgeschlagenen Test.
- `Risk Hotspots` markieren komplexe beziehungsweise unzureichend abgedeckte Methoden. `Cyclomatic complexity` beschreibt Entscheidungswege; der CRAP Score kombiniert Komplexität und Coverage. Ein Score ist keine Fehleranzahl und kein Prozentwert. Die kostenpflichtige Method-Coverage-Anzeige ist für die vereinbarte Line-/Branch-Prüfung nicht erforderlich.

Die Zählweise der Gesamtzeilen kann zwischen Dateiübersicht und Klassentabelle abweichen, wenn mehrere Klassen in derselben Datei liegen. Das erklärt ReportGenerator in den [Berechnungsdetails](https://github.com/danielpalme/ReportGenerator/wiki/Calculation-details). Die [ursprüngliche Erklärung des CRAP Scores](https://testing.googleblog.com/2011/02/) erläutert die Risikokennzahl.

### Frontend: `chat-app/tests/coverage/index.html`

| Kennzahl | Erreicht / insgesamt | Prozent |
|---|---:|---:|
| Statements | 719 / 736 | 97,69 % |
| Branches | 492 / 535 | 91,96 % |
| Functions | 169 / 173 | 97,68 % |
| Lines | 654 / 667 | 98,05 % |

Die Ansicht `All files` ist der Gesamtwert. Durch Anklicken eines Ordners und einer Datei wird die Detailansicht geöffnet. Nicht erreichte Zeilen/Anweisungen sind markiert; gelbe Branch-Markierungen weisen auf nicht ausgeführte Entscheidungsausgänge hin. Angaben wie `3x` zählen Ausführungen.

Beispiel: `sign-in.tsx` hat 100 % Lines, aber 70 % Branches. Alle Zeilen wurden erreicht, aber nicht jede Variante der enthaltenen Entscheidungen. Die Gesamtgrenze wird dennoch eingehalten; sie ist nicht pro Datei konfiguriert.

### Messumfang und Verhalten bei Fehlern

- C#: Gemessen wird die jeweilige Anwendungsassembly, inklusive nicht erreichter Klassen und Startcode. Testassembly und Abhängigkeiten sind ausgeschlossen.
- Frontend: Gemessen werden alle JavaScript-/TypeScript-Anwendungsdateien unter `src`, auch wenn kein Test sie importiert. Typdeklarationen, Tests, Abhängigkeiten und generierte Dateien sind ausgeschlossen.
- C#: Mindestens 80 % Lines und Branches. Frontend: Mindestens 80 % Statements, Branches, Functions und Lines. Jede dieser Metriken muss die jeweilige Repository-Grenze erreichen; es gibt keinen gemeinsamen Durchschnitt, der ein schwaches Repository ausgleicht.
- Wenn ein Test oder eine Grenze fehlschlägt, endet der Befehl mit einem Fehlerstatus. Verfügbare neue Reports werden auch bei unterschrittener Grenze erhalten und als HTML ausgegeben.
- Der C#-Runner entfernt vor dem Lauf nur seine generierten Coverage-Ausgaben. Ein fehlender Report oder eine Messung ohne Anwendungszeilen gilt als Fehler; ein alter Report darf einen fehlgeschlagenen Build nicht verdecken.
- Reports sind erzeugte lokale Dateien und werden nicht committed. Für die Bewertung werden sie mit den oben genannten Befehlen neu erzeugt. Beim Weitergeben einer HTML-Ausgabe sollte der gesamte jeweilige HTML-Berichtsordner inklusive Unterseiten und Formatdateien kopiert werden.

## 9. Was ist noch offen?

Die folgenden Punkte wurden mit dieser Umsetzung nicht als abgeschlossen nachgewiesen:

1. Durchgängiger Chat mit echten Gateway-, RabbitMQ-, Redis-, Storage-, Delivery- und Supabase-Diensten.
2. Vollständige JWT-Signatur-/Issuer-/Ablaufprüfung an der laufenden HTTP-/WebSocket-Schnittstelle; die Unit-Tests prüfen ausgewählte Claims-, Header- und Konfigurationsfälle.
3. Echte Geräte, Browserdarstellung, Bildschirmtastatur und Scrollverhalten.
4. Datenbankmigrationen, echte Parallelität in PostgreSQL, Broker-Retries, DLQ, Wiederanlauf und Last-/Ausfalltests.
5. Weitere sinnvolle Fälle für die verbliebenen Coverage-Lücken, insbesondere UserService-Startlogik und einzelne Frontend-Verzweigungen.
6. Einbindung dieser sechs Unit-Testbefehle und ihrer Reports in eine CI-Pipeline. Die Coverage-Grenze ist bereits lokal technisch wirksam. Mit dieser Änderung wurde keine Test-/Coverage-Pipeline hinzugefügt. Der vorhandene Contracts-Workflow veröffentlicht Pakete und ist kein Nachweis eines automatischen Unit-Testlaufs.

## 10. Transparenz: Unterstützung durch ChatGPT/Codex

Die Testumsetzung erfolgte **mit Unterstützung von ChatGPT/Codex**. Siar gab Umfang, Branches, Ordnerstruktur, Coverage-Ziel und den Schutz der bestehenden Anwendungslogik vor. Die KI unterstützte die Bestandsaufnahme, das Lesen der Schnittstellen, die Planung, das Erstellen und Anpassen der Tests, die Konfiguration sowie die Ausführung und Auswertung der automatisierten Prüfungen. Diese Dokumentation wurde ebenfalls mit KI-Unterstützung erstellt.

Die Testfälle wurden an den tatsächlichen Code und die vorhandenen Tests angepasst. KI-generierter Code wird dabei nicht allein aufgrund seiner Herkunft als korrekt bewertet: Die Nachweise sind die ausführbaren Assertions, die erfolgreichen Test-/Buildläufe, die erzeugten Reports und die verlinkten Git-Commits. Eine zusätzliche fachliche Prüfung durch das Team bleibt möglich; die Projektverantwortung liegt beim Team. Es wird keine unabhängige vollständige manuelle Prüfung sämtlicher Testzeilen behauptet.

Der verwendete Arbeitsauftrag lässt sich **sinngemäß und gekürzt** so wiedergeben:

> Zentralisiere die Unit-Tests der sechs Repositories unter tests/unit. Erhalte bestehende Tests und ergänze fehlende Fälle. Nutze Jest/Expo für Frontend und xUnit/Coverlet für C#. Stelle npm test, npm run test:coverage und npm run test:unit bereit. Messe auch ungetestete Anwendungsdateien und erzwinge mindestens 80 % je Repository. Erzeuge Terminal- und HTML-Berichte, teste ohne Docker oder echte Service-Zugangsdaten und ändere das Anwendungsverhalten nicht. Arbeite auf feature-Unit-Tests und schütze die bestehenden Frontend-Konflikte.

Dies ist eine Zusammenfassung des Arbeitsauftrags, kein wörtliches vollständiges Chatprotokoll. Commit und Push wurden anschließend ausdrücklich freigegeben.


## 11. Quellen und ausführbarer Nachweis

Die verlinkten Commits in Abschnitt 6 sind die maßgeblichen Projektquellen für die beschriebenen Testfälle. Die README-Dateien unter `tests` enthalten die repositorybezogenen Hinweise. Werkzeuggrundlagen:

- [Expo: Unit testing with Jest](https://docs.expo.dev/develop/unit-testing/) — Preset und Testumgebung.
- [Expo SDK 57](https://docs.expo.dev/versions/v57.0.0/) — Zuordnung von Expo-, React-Native- und Node-Versionen.
- [Jest 29.7: Configuration](https://jestjs.io/docs/29.7/configuration) — Messumfang, Reporter und Coverage-Grenzen.
- [Coverlet: MSBuild Integration](https://github.com/coverlet-coverage/coverlet/blob/master/Documentation/MSBuildIntegration.md) — C#-Messung und Threshold-Konfiguration.
- [ReportGenerator: Calculation details](https://github.com/danielpalme/ReportGenerator/wiki/Calculation-details) — Bedeutung und Berechnung der Berichtskennzahlen.

Diese Quellen erklären die Werkzeuge. Die verlinkten Commits und Laufberichte belegen die beschriebenen Unit-Prüfungen; sie ersetzen keinen Integrations- oder End-to-End-Nachweis.

---

[← Testkonzept und Nachweisstand](Testkonzept) · [Übersicht](Home) · [Herausforderungen →](Probleme-bei-der-Umsetzung)
