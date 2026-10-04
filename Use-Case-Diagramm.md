# Anwendungsfälle

## Systemgrenze und Akteure

Der Benutzer interagiert mit dem Browser-Frontend. Gateway, UserService, Worker, RabbitMQ und Redis gehören zur internen Realisierung. Supabase Auth ist ein externer Identitätsdienst; Supabase PostgreSQL ist eine externe Datenhaltungsabhängigkeit. Infrastrukturkomponenten sind keine zusätzlichen Benutzerrollen.

Die folgende Darstellung ist eine fachliche Übersicht in Mermaid, kein normatives UML-Use-Case-Diagramm. Die Tabellen definieren Ziele und Ergebnisse; zeitliche Abhängigkeiten stehen in den Sequenzdiagrammen.

```mermaid
flowchart LR
  B[Benutzer]
  A[Supabase Auth]
  subgraph EVA[Chat-Anwendung]
    U1([UC-01 Konto registrieren])
    U2([UC-02 Anmelden und Session beenden])
    U3([UC-03 Private Unterhaltung öffnen])
    U4([UC-04 Nachricht senden])
    U5([UC-05 Nachricht empfangen])
    U6([UC-06 Verlauf laden])
  end
  B --- U1
  B --- U2
  B --- U3
  B --- U4
  B --- U5
  B --- U6
  A --- U1
  A --- U2
```

## Fachliche Abläufe

| ID / Ziel | Voraussetzung und Standardablauf | Ergebnis / Fehlerfall | Anforderungen |
|---|---|---|---|
| UC-01 Konto registrieren | Benutzer übermittelt E-Mail und Passwort; UserService ruft Supabase Auth auf | Konto angelegt; gegebenenfalls E-Mail-Bestätigung erforderlich; Fehler wird angezeigt | FR-01 |
| UC-02 Anmelden und Session beenden | Benutzer meldet sich an; Session wird lokal verwaltet und bei Bedarf erneuert; Abmeldung ruft Logout auf | Geschützte Nutzung mit gültiger Session; falsche oder abgelaufene Berechtigung wird nicht akzeptiert | FR-02 bis FR-04, FR-07 |
| UC-03 Private Unterhaltung öffnen | Angemeldeter Benutzer wählt ein anderes bestätigtes Konto; Frontend lädt Schlüssel und Verlauf | Unterhaltung bereit; bei fehlendem/unpassendem Schlüssel verständlicher Fehler; kein manueller Raumbeitritt | FR-05, FR-06, FR-11 |
| UC-04 Nachricht senden | Session und lokale E2EE-Identität vorhanden; Public Key des Empfängers verfügbar; Frontend verschlüsselt und sendet | Zunächst `sending`, nach Gateway-Antwort `published`; bei Timeout `unconfirmed`; Speicherung noch nicht bestätigt | FR-06 bis FR-09 |
| UC-05 Nachricht empfangen | Empfänger besitzt passende Identität und aktive WebSocket-Verbindung; gespeichertes Event erreicht Live-Pfad | Browser prüft und entschlüsselt; nicht lesbarer Payload wird als Fehler angezeigt | FR-06, FR-07, FR-10, FR-12 |
| UC-06 Verlauf laden | Angemeldeter Benutzer öffnet/aktualisiert eine Unterhaltung oder lädt ältere Einträge | Eigene und empfangene Ciphertexte werden lokal entschlüsselt und zusammengeführt; fremde Inhalte werden nicht ausgegeben | FR-11, NFR-02 |

Schlüsselerzeugung, Heartbeats und Token-Refresh sind technische Teilabläufe. Sie werden nicht als manuell auszulösende Benutzeraktionen dargestellt. Der private Raum entsteht im Storage-Pfad bei der ersten Nachricht; seine Existenz bedeutet keine implementierte Gruppenverwaltung.

Nach Verlust des Browser-Schlüssels ist die normale Weiterverwendung dieser Identität blockiert. Die Anwendung ersetzt den veröffentlichten Schlüssel nicht automatisch. Ein vermeintlicher „Recovery-Ablauf“ ist daher kein implementierter Use Case.

Belege: [F](Quellen#f), [U](Quellen#u), [G](Quellen#g), [S](Quellen#s).

---

[← Anforderungen und Soll-Ist-Abgleich](Anforderungsanalyse) · [Übersicht](Home) · [Systemarchitektur →](Systemarchitektur)
