# Testkonzept

## 1. Ziel

Das Testkonzept deckt kritische Funktionen auf mehreren Ebenen ab. Besonders wichtig sind Authentifizierung, Nachrichtenfluss, Persistenz, Routing und E2EE.

## 2. Frontend

Im Frontend existieren:

- TypeScript-Typechecks
- Linting
- funktionale Tests
- Playwright-End-to-End-Tests

Befehle:

```bash
npm run typecheck
npm run lint
npm test
npm run test:e2e
```

## 3. Gateway

Das Gateway enthält Integrationstests. Zu testen sind insbesondere:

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
