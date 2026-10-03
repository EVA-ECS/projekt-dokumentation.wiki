# Testkonzept

## 1. Ziel

Das Testkonzept deckt kritische Funktionen auf mehreren Ebenen ab. Besonders wichtig sind Authentifizierung, Nachrichtenfluss, Persistenz, Routing und E2EE.

**Umsetzungsnachweis vom 03.10.2026:** In Gateway, Delivery-Service, Storage-Service, Contracts, UserService und Frontend wurden insgesamt **239 Unit-Testfälle erfolgreich ausgeführt**. Alle sechs Repositories erfüllen ihre Coverage-Grenzen von mindestens 80 %. C# prüft Lines und Branches; Frontend prüft Statements, Branches, Functions und Lines. Die Feature-Branches sind veröffentlicht. Umfang, Begründungen, KI-Unterstützung, konkrete Ergebnisse und reproduzierbare Befehle stehen auf [Unit-Tests und Coverage](Unit-Tests-und-Coverage).

Der Nachweis betrifft lokale Unit-Tests mit kontrollierten Abhängigkeiten. Vorhandene beziehungsweise geplante Integrations-, Datenbank- und End-to-End-Prüfungen sind getrennt zu bewerten. Eine neue CI-Testpipeline wurde damit nicht hinzugefügt.

## Einheitliche Unit-Testbefehle

Im Root jedes der sechs Repositories auf `feature-Unit-Tests`:

```bash
npm test
npm run test:coverage
npm run test:unit
```

Die ersten beiden Befehle prüfen Tests und Coverage; der dritte führt nur die Unit-Tests aus. Für Frontend müssen zuvor die Lockfile-Abhängigkeiten mit `npm ci` im Ordner `chat-app` installiert werden. C# benötigt Node.js und das .NET-8-SDK; NuGet/ReportGenerator werden vom Runner wiederhergestellt. Details zu den Voraussetzungen und HTML-Berichten enthält der [Umsetzungsnachweis](Unit-Tests-und-Coverage#7-befehle-für-professor-und-entwicklerteam).

## 2. Frontend

Im Frontend existieren:

- TypeScript-Typechecks
- Linting
- Jest-/Expo-Unit- und Komponenten-Tests unter `chat-app/tests/unit`
- Playwright-End-to-End-Tests

Befehle:

```bash
npm run typecheck
npm run lint
npm test
npm run test:e2e
```

## 3. Gateway

Die bisherigen Gateway-Testfälle wurden aus `IntegrationTests` nach `tests/unit` übertragen und erweitert. Die aktuelle Suite verwendet simulierte Abhängigkeiten und einen In-Memory-Webhost; sie benötigt keine echten Infrastruktur-Dienste. Der alte Dateiname `ChatIntegrationTests.cs` ist kein Nachweis eines Live-Integrationstests. Prüfbereiche und weitergehende Integrationsziele sind insbesondere:

- geschützte Endpunkte ohne Token
- JWT-Validierung
- ungültige Chat-Payloads
- Publish nach RabbitMQ
- WebSocket-Verhalten
- History-Fehlerfälle

## 4. Delivery-Service

Der Delivery-Service besitzt Tests für:

- `DeliveryMessageProcessor`
- Worker Pool
- Queue Receiver
- Redis Delivery Router

Zentrale Fragestellung: Wird eine Nachricht nur an den korrekten Zielbenutzer bzw. das zuständige Gateway geroutet?

## 5. Storage-Service

Der Storage-Service enthält Unit- und End-to-End-Tests.

Die Unit-Tests liegen jetzt unter `tests/unit`. Das bestehende Projekt `Storage-Service.Tests` bleibt für Anwendungstests getrennt. Die folgenden Bereiche umfassen beide Testebenen; der erfolgreiche Unit-Testlauf allein beweist keine echte Migration oder einen vollständigen Frontend-to-Delivery-Durchlauf.

Abgedeckt werden unter anderem:

- Mapping von Sender und Empfänger
- Speicherung in Supabase
- Worker Pool
- Datenbankmigrationen
- parallele Erzeugung privater Räume
- Frontend-to-Delivery-Nachrichtenfluss

## 6. Migrationstests

Für die Datenbankmigrationen existieren SQL- und PowerShell-basierte Tests. Dabei wird eine temporäre PostgreSQL-Datenbank genutzt.

Geprüft werden unter anderem:

- Wiederholbarkeit der Migrationen
- Altbestand
- Constraints
- Fremdschlüssel
- Indizes
- RLS-Status
- History-Filter
- Wiederverwendung privater Räume
- parallele erste Nachrichten

## 7. End-to-End-Szenario

Ein vollständiger Anwendungstest sollte mindestens Folgendes prüfen:

1. Benutzer A und B registrieren/anmelden.
2. Public Keys veröffentlichen.
3. WebSocket-Verbindungen herstellen.
4. A verschlüsselt eine Nachricht für B.
5. Gateway publiziert das Event.
6. Storage persistiert es.
7. Delivery routet es an B.
8. B empfängt und entschlüsselt die Nachricht.
9. B lädt den Verlauf neu.
10. Ein unbeteiligter Benutzer C darf die Nachricht nicht lesen.

## 8. Testpriorität

Besonders kritisch sind:

- Authentifizierung und Autorisierung
- Schutz vor Zugriff auf fremde Chat-History
- E2EE-Schlüsselzuordnung
- keine doppelten privaten Räume
- keine verlorenen oder falsch gerouteten Nachrichten
- robustes Verhalten bei RabbitMQ-/Redis-/Supabase-Ausfällen

## 9. UserService und Contracts

UserService prüft Controller, Directory-Verhalten, öffentliche P-256-Schlüssel und den Supabase-HTTP-Client. Die 59 Fälle verwenden Mocks und simulierte HTTP-Antworten. Die vollständige Server-Startlogik bleibt als nicht erreichte Coverage sichtbar.

Contracts prüft mit fünf Fällen JSON-Feldnamen und Serialisierungs-Roundtrips vorhandener Nachrichten, Requests und Responses. Das Erhalten eines Signatur-Datenfelds ist kein Nachweis kryptografischer Signaturverifikation.

Die Dateizuordnung, Ergebnisse, Grenzen und Befehle sind auf [Unit-Tests und Coverage](Unit-Tests-und-Coverage) dokumentiert.
