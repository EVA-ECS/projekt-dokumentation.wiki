# Testkonzept und Nachweisstand

## Was wurde tatsächlich gemacht?

**Durchgeführt wurden die Unit-Tests der sechs Code-Repositories. Integrations- und End-to-End-Tests wurden im Projekt nicht durchgeführt.** Diese Unterscheidung gilt auch dann, wenn ein Ordner `IntegrationTests` heißt oder Playwright- und Anwendungstestdateien im Repo liegen.

Die als Unit-Suites geführten Tests enthalten teilweise Komponenten- und In-Memory-Startprüfungen. Abhängigkeiten werden kontrolliert ersetzt; es gibt damit keinen Nachweis für den vollständigen Betrieb mit echten RabbitMQ-, Redis- und Supabase-Diensten.

## Zweck und Arbeitsweise

Wir prüfen kritische Logik und Fehlerfälle reproduzierbar. Jeder Fall folgt dem Prinzip **Vorbereiten → Ausführen → Prüfen**. Ein Beispiel: Solange die simulierte Speicherung nicht abgeschlossen ist, darf Storage die Nachricht nicht an Delivery weitergeben. Bei einem Speicherfehler darf die Weitergabe nicht als erfolgreich erscheinen.

Jest/Expo prüft das Frontend, xUnit die C#-Projekte. `npm test` ist der gemeinsame Einstieg pro Repo. Die Codeabdeckung muss die technisch eingestellten 80-%-Grenzen erreichen: bei C# Zeilen und Verzweigungen, im Frontend zusätzlich Anweisungen und Funktionen. Diese Grenze ist ein Projekt-Testziel, kein Beweis für Fehlerfreiheit und keine hier belegte allgemeine Modulvorgabe. Die nachträglich ergänzten Tests werden nicht als durchgehend angewandtes TDD ausgegeben.

## Testebenen sauber trennen

| Ebene | Stand | Was daraus folgt |
|---|---|---|
| Unit-/isolierte Komponenten-Tests | Durchgeführt; Ergebnisse auf der Detailseite | Geprüfte Assertions funktionieren mit kontrollierten Abhängigkeiten |
| Integration mit echter Infrastruktur | Nicht durchgeführt | JWT-Middleware mit echter Identitätsquelle, Broker-Redelivery, Datenbank/RLS und reale Schnittstellen bleiben als Gesamtnachweise offen |
| End-to-End im Browser | Nicht durchgeführt | Versand bis Anzeige, Reload und fremder Zugriff sind nicht durch einen ausgeführten automatisierten Gesamttest belegt |
| SQL-Migrations-/Konkurrenztests | Dateien vorhanden; kein Laufnachweis für diese Prüfung | Kein Nachweis für das tatsächlich eingerichtete Supabase-Schema oder produktive Policies |
| Last-/Ausfall-/Mehrknotentests | Kein vorliegender Laufnachweis | Keine gemessene Leistungs-, Failover- oder Mehrknotengarantie |

Eine Live-Demo oder ein manueller Einzelversuch wird nicht nachträglich als automatisierter End-to-End-Test gezählt.

## Ergebnisse und ihr Datum

| Lauf | Ergebnis | Einordnung |
|---|---|---|
| Im Wiki dokumentierter Abschlusslauf, 03.10.2026 | 239 erfolgreiche Fälle in sechs Repos; Coverage-Grenzen erfüllt | Vorhandener Projektbericht wird erhalten; seine damaligen Reports wurden in dieser Überarbeitung nicht neu erzeugt |
| Erneuter Prüflauf, 04.10.2026, gleiche Test-Commits | 218 erfolgreiche Fälle in fünf Repos; deren Coverage-Grenzen erfüllt | Frontend 101, Gateway 36, UserService 59, Delivery 17, Contracts 5 |
| Storage beim erneuten Prüflauf | Restore abgebrochen: privates Contracts-Paket, HTTP 401 | Keine Storage-Tests ausgeführt; kein Beleg für einen Fehler der Speicherlogik und kein neuer grüner Storage-Lauf |

Die Differenz sind die **21 Storage-Fälle des früheren Berichts**. Es werden weder 239 neu bestätigte Fälle noch 21 fehlgeschlagene Anwendungstests behauptet. Detailwerte, Dateien, Grenzen und Herkunft stehen auf [Unit-Tests und Coverage](Unit-Tests-und-Coverage).

## Reproduktion der Unit-Tests

Den jeweiligen `feature-Unit-Tests`-Stand aus [Quellen](Quellen) verwenden. Gateway und Delivery benötigen Contracts als benachbartes Repo. C# benötigt Node.js und das passende .NET-SDK; Storage zusätzlich Zugriff auf das private NuGet-Paket oder einen geeigneten lokalen Paketcache.

```sh
# Einmal im Frontend-Repo:
npm --prefix chat-app ci

# Im jeweiligen Repo:
npm test

# Alternativ nur die Tests ohne Coverage-Prüfung:
npm run test:unit
```

Testausführung ohne echte Dienste bedeutet nicht, dass auch Paketinstallation ohne Internet oder Berechtigungen auskommt. Das zeigte der Storage-Restore. Die Berichte liegen bei C# unter `tests/coverage/html/index.html`, beim Frontend unter `chat-app/tests/coverage/index.html`.

## Vorhandene, aber nicht ausgeführte Systemtestdateien

Playwright liegt unter `Frontend/chat-app/tests/e2e`. Das Szenario erwartet eine eigene Testumgebung, andere Ports und Containerbezeichnungen als das Standard-Compose sowie explizit freigegebene Testdatenzugriffe. Es wird nicht durch `npm test` ausgeführt.

Der ältere Test unter `Storage-Service.Tests/EndToEnd` endet am Delivery-Queue-Pfad und enthält Erwartungen an frühere Klartext-/Logformate. Er benötigt Anpassung und ist kein Nachweis für die Anzeige im Empfängerbrowser. Datenbank-Testskripte unter `Database/Tests` müssen ebenso separat ausgeführt und protokolliert werden.

## Geplante System-Abnahmefälle – alle noch offen

Die folgenden Fälle beschreiben die fehlenden Systemnachweise. Unit-Tests decken Teilaspekte ab, erfüllen aber nicht automatisch den vollständigen Abnahmefall.

| ID | Testablauf | Erwartetes / zu protokollierendes Ergebnis |
|---|---|---|
| AT-01 | Konto registrieren, Bestätigungsfall behandeln, korrekt/falsch anmelden | Nur gültige Anmeldung liefert Session; Fehler bleibt verständlich |
| AT-02 | Fehlendes, manipuliertes, abgelaufenes JWT; Refresh und Logout; WebSocket-Handshake | Geschützte HTTP-/Handshake-Aufrufe werden korrekt abgewiesen; Verhalten bereits offener Sockets gesondert dokumentieren |
| AT-03 | Drei Konten laden; Verbindung und Heartbeat herstellen; Heartbeats beenden | Eigenes Konto fehlt in Liste; Online-Anzeige folgt TTL und UI-Aktualisierung, keine sofortige Offline-Garantie |
| AT-04 | Schlüssel erzeugen, wiederverwenden, fremden Schlüssel manipulieren; neues Browserprofil | Gültige Identität bleibt verwendbar; Manipulation/fehlender privater Schlüssel liefert Fehler; kein stiller Ersatz durch normales Frontend |
| AT-05 | Gültiger Versand, fremde Sender-ID, Selbstversand, ungültiges JSON/Envelope, Größenrandfälle | Nur zulässige Anfragen werden publiziert; `requestId` ist Korrelation, kein Deduplikationsversprechen |
| AT-06 | Zwei Benutzer senden, Storage kurz pausieren und wieder fortsetzen | `published` darf vor Speicherung erscheinen; keine reguläre Live-Zustellung vor Storage; anschließend korrekter Empfänger und Ciphertext in DB |
| AT-07 | Eigene/empfangene History, mehr als 50 Nachrichten, gleiche Zeitstempel, Reload | Jede gespeicherte ID genau einmal sichtbar, stabile Paginierung und Anzeige; keine erfundene leere History bei Fehler |
| AT-08 | A↔B kommunizieren; C liest über Gateway und Supabase REST mit seinem Token | C sieht keine A/B-Datensätze; Gatewayfilter und tatsächliche RLS-Regeln werden getrennt geprüft |
| AT-09 | A→B und B→A gleichzeitig als Erstkontakt; identisches Event erneut konsumieren | Ein privater Raum über RPC; pro identischer MessageId ein Datensatz; mögliche wiederholte Zustellevents dokumentieren |
| AT-10 | Empfänger offline; Redis, Delivery, Broker und Gateway einzeln unterbrechen | Auswirkungen und Wiederanlauf je Ausfall dokumentiert; bereits gespeicherte Nachrichten später über History lesbar, soweit abhängige Dienste verfügbar |
| AT-11 | Zwei Tabs desselben Kontos am selben Gateway | Alter Tab erhält `4001` und verbindet nicht endlos neu; nur die neue lokale Verbindung ist aktiv |
| AT-12 | Zwei Gateways in getrenntem Testaufbau; je ein Client pro Gateway; Nachricht in beide Richtungen | Nachweis für Skizzen-M1/M2; Instanzzuordnung belegen. Ein Zwei-Browser-Test an einem Gateway reicht nicht |
| AT-13 | Eine der zwei Testinstanzen stoppen, verbliebene Instanz und Reconnect beobachten | Tatsächliche Unterbrechung/Weiterbetrieb protokollieren; Kann-Ziel K3 nicht ohne Nachweis erfüllen |
| AT-14 | Frische Umgebung aus festgelegten Revisionen starten | Abhängigkeiten, Schema, Konfiguration und Demo funktionieren ohne verborgenes Wissen; M3-Nachweis |

## Dokumentation künftiger Ergebnisse

Jeder Lauf benötigt Datum, Repo-Commits, Runtime, Testumgebung ohne Geheimwerte, Befehl/Test-ID, Erwartung, Beobachtung und Status. Erlaubte Statuswerte sind **bestanden, fehlgeschlagen, übersprungen und nicht ausgeführt**. Ein übersprungener Test ist kein bestandener Test. Coverage und Echtzeit-Latenz messen unterschiedliche Dinge.

Die Priorisierung der fehlenden Prüfungen steht auf [Offene Punkte](Offene-Punkte-und-Empfehlungen); die praktische Einschränkung wird unter [Herausforderungen](Probleme-bei-der-Umsetzung) reflektiert.

---

[← Zugänge und Konfiguration](Zugaenge-und-Konfiguration) · [Übersicht](Home) · [Unit-Tests und Coverage →](Unit-Tests-und-Coverage)
