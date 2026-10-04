# Anforderungen und Abgrenzung

## Statusverständnis

**Implementiert** bedeutet hier: Der entsprechende Ablauf ist im untersuchten Quellcode erkennbar. **Nachweis offen** bedeutet: Seine korrekte Wirkung im vollständigen System wurde für diese Überarbeitung nicht durch einen erfolgreichen Lauf bestätigt. Die AT-IDs bezeichnen geplante System-Abnahmefälle im [Testkonzept](Testkonzept), keine bereits bestandenen Tests. Unit-Tests prüfen Teilaspekte; Integrations- und End-to-End-Tests wurden nicht durchgeführt.

## Funktionale Anforderungen

| ID | Anforderung und überprüfbares Ergebnis | Stand | Nachweis |
|---|---|---|---|
| FR-01 | Ein Benutzer kann ein Konto mit E-Mail und Passwort registrieren; Bestätigungsbedarf wird verständlich behandelt | Implementiert, Supabase-Einstellung beachten | AT-01 |
| FR-02 | Ein Benutzer kann sich anmelden und eine Session erhalten; falsche Zugangsdaten liefern keine Session | Implementiert | AT-01, AT-02 |
| FR-03 | Eine gültige Refresh-Session kann erneuert werden; ungültige Refresh-Tokens werden abgewiesen | Implementiert | AT-02 |
| FR-04 | Abmeldung beendet die lokale Nutzung der Session und ruft Supabase Logout auf | Implementiert; Wirkung auf bereits ausgegebene JWTs nicht pauschal behaupten | AT-02 |
| FR-05 | Ein angemeldeter Benutzer sieht andere bestätigte Konten mit Online-Indikator | Implementiert, Redis-abhängig | AT-03 |
| FR-06 | Der Browser erzeugt/lädt eine E2EE-Identität, veröffentlicht den Public Key und kann fremde Public Keys abrufen | Implementiert; kein Recovery | AT-04 |
| FR-07 | Ein gültig authentifizierter Benutzer kann `/ws` öffnen | Implementiert; kein Ticketverfahren | AT-02, AT-05 |
| FR-08 | Ein Benutzer kann einen E2EE-Payload an einen anderen Benutzer senden; Senderabweichung und Selbstversand werden abgewiesen | Implementiert | AT-05, AT-06 |
| FR-09 | Storage speichert das Event mit ID, Sender, Empfänger, Raum, Ciphertext und Zeitpunkt | Implementiert; Betrieb und Schema nachweisen | AT-06, AT-09 |
| FR-10 | Eine gespeicherte Nachricht wird für einen online erkannten Empfänger dem Live-Pfad übergeben | Implementiert; Delivery-Konfiguration derzeit inkonsistent | AT-06, AT-10 |
| FR-11 | Die private History lädt beide Kommunikationsrichtungen mit Cursor-Paginierung | Implementiert; RLS zusätzlich nachweisen | AT-07, AT-08 |
| FR-12 | Die aktive Verbindung erneuert den zeitlich begrenzten Presence-Eintrag | Implementiert; Offline-Anzeige kann bis zum TTL-Ablauf verzögert sein | AT-03, AT-10 |

## Qualitätsanforderungen

| ID | Ziel | Konkretes Prüfkriterium / aktuelle Grenze |
|---|---|---|
| NFR-01 Sicherheit | Geschützte Schnittstellen prüfen JWTs; Nachrichtenklartext entsteht regulär nur im Browser | Negative Auth- und Manipulationstests; kein Nachweis gegen sämtliche Angriffe |
| NFR-02 Zugriffsschutz | Unbeteiligte Benutzer erhalten keine fremden Nachrichten | AT-08 prüft Gateway und direkten Supabase-Zugriff mit Benutzer-Token |
| NFR-03 Skalierbarkeit | Komponenten sollen getrennt erweitert werden können | Horizontale Gateway-Skalierung ist ein Entwurfsziel; im aktuellen Compose nicht umgesetzt/nachgewiesen |
| NFR-04 Verfügbarkeit | Bereits gespeicherte Nachrichten bleiben über die History abrufbar, wenn Live-Zustellung scheitert | AT-10; abhängig von Gateway, Auth und Datenbank; keine Hochverfügbarkeitszusage |
| NFR-05 Wartbarkeit | Zuständigkeiten, Verträge und Abhängigkeiten sind nachvollziehbar | Mehrere Repositories; Contracts-Strategie und veraltete Artefakte sind dokumentierte Restpunkte |
| NFR-06 Testbarkeit | Kritische Funktionen sind automatisiert prüfbar | Reproduzierbare Befehle, Laufberichte und getrennte Aussagen zu Unit-/Integrations-/E2E-Tests |
| NFR-07 Beobachtbarkeit | Betriebszustand und Verarbeitungsfehler lassen sich nachvollziehen | Logs und einfache Health-Endpunkte vorhanden; keine vollständige Abhängigkeitsprüfung oder verteilte Traces |
| NFR-08 Reaktionszeit | Live-Nachrichten werden über WebSocket zugestellt | Messung von Versand bis Anzeige mit p50/p95 und Fehlerrate; aktuell kein gemessener Grenzwert |
| NFR-09 Raumkonsistenz | Gleichzeitiger Erstversand A→B und B→A erzeugt über den vorgesehenen RPC genau einen gemeinsamen privaten Raum | Advisory Lock implementiert; Migration und Konkurrenztest erforderlich |

Messbare Grenzwerte für Latenz, Durchsatz oder Verfügbarkeit wurden in den geprüften Artefakten nicht belegt. Sie werden nicht nachträglich als erreichte Eigenschaften erfunden. Für einen begrenzten Lasttest sind Hardware, Nutzerzahl, Nachrichtengröße, Laufdauer und Messmethode anzugeben.

## Bewusste Abgrenzung und Änderung gegenüber der Skizze

Der untersuchte Funktionsumfang wird als **privater 1:1-Chat in einer einzelnen Gateway-Instanz** beschrieben. Nicht implementiert oder nicht durch den aktuellen Stand gedeckt sind:

- globaler Chatraum, Gruppenchat und fachliche Mitgliedschaftsverwaltung;
- Group & Room Service oder Ticket-Service als lauffähiger Bestandteil;
- kurzlebige Einweg-Tickets für den WebSocket-Handshake;
- ECDSA-Nachrichtensignaturen, Schlüsselumschläge pro Empfänger oder ein neuer symmetrischer Schlüssel je Nachricht;
- `server_ack`, `delivery_ack`, `read_ack` als durchgehendes Bestätigungsprotokoll;
- Multi-Device-E2EE, Schlüsselwiederherstellung, Forward Secrecy und Post-Compromise Security;
- automatische Multi-Gateway-Verteilung, Failover und produktive Hochverfügbarkeit;
- eine zugesicherte Ende-zu-Ende-Exactly-once-Verarbeitung.

Diese Abgrenzung beschreibt den Ist-Stand, ersetzt aber keine Abstimmung mit der Betreuung über die ursprünglichen Projektziele. Insbesondere dürfen ursprüngliche Muss-Ziele nicht durch eine neue Beschreibung stillschweigend entfallen.

## Soll-Ist-Abgleich mit der ursprünglichen Projektskizze

| Skizzenziel | Ursprüngliche Priorität | Befund vom 04.10.2026 |
|---|---|---|
| M1: mindestens zwei unabhängige Chat-Server mit WebSocket-Verbindungen | Muss, [P](Quellen#p) S. 2 | Im Standard-Compose nur ein Gateway; Mehrinstanznachweis fehlt |
| M2: Broker synchronisiert Nachrichten zwischen diesen Knoten | Muss, [P](Quellen#p) S. 2 | Broker und Verarbeitungskette vorhanden; Kommunikation zwischen zwei Chat-Knoten nicht nachgewiesen |
| M3: Server, Broker und Client containerisiert, einfach per Compose startbar | Muss, [P](Quellen#p) S. 2 | Dockerfiles/Compose vorhanden; sauberer Startlauf und Delivery-Konfigurationskorrektur noch offen |
| K1: Load Balancer verteilt auf aktive Chat-Knoten | Kann, [P](Quellen#p) S. 2 | Traefik konfiguriert, aber nur ein Gateway; Standard-Frontend nutzt direkten Zugriff |
| K2: persistenter Verlauf in verteilter Datenbank | Kann, [P](Quellen#p) S. 2 | Speicherung und History implementiert; Datenbankreplikation und Live-Betrieb nicht geprüft |
| K3: Weiterbetrieb und automatische Neuverbindung bei Knotenausfall | Kann, [P](Quellen#p) S. 2 | Client-Reconnect vorhanden; störungsfreier Weiterbetrieb bei Ausfall des einzigen Gateways nicht gegeben |

Die Skizze nennt außerdem einen globalen Chatraum als Anwendungsszenario, automatisierte und manuelle Mehrknotenprüfungen sowie abschließende Releases. Ein privater E2EE-Chat ist eine inhaltliche Weiterentwicklung, aber kein Ersatznachweis für M1 und M2. Für diese beiden Ziele ist ein gezielter Testaufbau oder eine ausdrücklich dokumentierte Umfangsänderung erforderlich; eine entsprechende Betreuungsfreigabe liegt in den geprüften Quellen nicht vor.

Belege: [G](Quellen#g), [U](Quellen#u), [S](Quellen#s), [D](Quellen#d), [F](Quellen#f), [C](Quellen#c), [P](Quellen#p).

---

[← Stakeholder](Stakeholder) · [Übersicht](Home) · [Anwendungsfälle →](Use-Case-Diagramm)
