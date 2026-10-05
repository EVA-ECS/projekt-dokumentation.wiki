# Projektidee und Ziele

[Zur Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home)

## Problemstellung

Ein einzelner Chat-Server nimmt alle Verbindungen entgegen, verarbeitet Nachrichten und leitet sie weiter. Wachsende Last kann diesen Server zum Engpass machen. Fällt er aus, verlieren seine Clients ihre Echtzeitverbindung. Die Projektskizze setzt hier an: Mehrere Chat-Knoten sollen gleichzeitig Verbindungen annehmen und über einen Message Broker miteinander kommunizieren. Die Wahl des Knotens soll für die fachliche Kommunikation zwischen den Benutzern keine Rolle spielen.

Die Grundidee verbindet damit drei unterschiedliche Fragestellungen: Wie werden Nachrichten über Prozessgrenzen hinweg ausgetauscht? Wie wird zusätzliche Verarbeitungskapazität bereitgestellt? Und wie verhält sich das System, wenn einzelne Teile ausfallen? Die Aufteilung allein beantwortet die letzten beiden Fragen noch nicht. Dafür sind eine passende Bereitstellung und konkrete Messungen beziehungsweise Ausfallversuche erforderlich.

## Ursprüngliche Ziele

Die folgende Priorisierung stammt aus der eingereichten Projektskizze und den bereitgestellten Screenshots. Sie wird auch dann beibehalten, wenn die Umsetzung inzwischen weitere Funktionen enthält.

| ID | Priorität | Ursprüngliches Ziel | Geeigneter Nachweis |
| --- | --- | --- | --- |
| M-01 | Muss | Mindestens zwei unabhängige Chat-Server-Knoten nehmen WebSocket-Verbindungen an. | Zwei laufende Instanzen; die verbundenen Clients lassen sich jeweils einer anderen Instanz zuordnen. |
| M-02 | Muss | Ein Message Broker ermöglicht Echtzeitkommunikation zwischen den Knoten. | Eine Nachricht eines Clients an Knoten A erreicht einen Client an Knoten B über den Brokerpfad. |
| M-03 | Muss | Server, Broker und Client sind containerisiert und als Docker-Compose-Setup lokal ausführbar. | Dokumentierter Start auf einer vorbereiteten, sauberen Umgebung mit vollständigen Voraussetzungen. |
| K-01 | Kann | Ein vorgeschalteter Load Balancer verteilt eingehende Verbindungen auf aktive Chat-Knoten. | Mehrere neue Verbindungen werden über einen gemeinsamen Einstieg auf mehrere erreichbare Instanzen verteilt. |
| K-02 | Kann | Ein persistenter Verlauf bleibt auch nach Neuladen erhalten; die Skizze nennt hierfür eine verteilte Datenbank. | Nachladen und Entschlüsseln gespeicherter Nachrichten nach Neuladen; die behauptete Datenbanktopologie muss zusätzlich belegt werden. |
| K-03 | Kann | Nach dem Ausfall eines Chat-Knotens arbeitet das System weiter und Clients verbinden sich automatisch neu. | Kontrollierter Knotenausfall bei mindestens zwei Instanzen mit dokumentiertem Wiederverbindungs- und Nachrichtenverhalten. |

Die Skizze nennt Redis, RabbitMQ und Kafka als mögliche Broker. Die Umsetzung verwendet RabbitMQ für den Verarbeitungsfluss und Redis für Anwesenheit und Live-Weiterleitung. Kafka ist kein Bestandteil des aktuellen Systems.

## Konkretisierung der SMART-Zielsetzung

Die ursprüngliche SMART-Formulierung benennt einen verteilten Chat als Gegenstand, automatisierte Tests und manuelle Verbindungsprüfungen als Messinstrumente sowie WebSockets und Docker als etablierte technische Grundlage. Die zeitliche Zielsetzung lautet Ende des Semesters; anschließend sind Releases vorgesehen. Ein konkretes Datum ist aus den bereitgestellten projektbezogenen Unterlagen nicht belastbar abzuleiten.

Für die Bewertung des aktuellen Stands ist vor allem das Kriterium „messbar“ entscheidend. Ein vorhandener Testfall dokumentiert eine Prüfabsicht. Ein ausgeführter Test liefert ein Ergebnis für seine konkrete Umgebung. Ein Unit-Test mit simulierten Abhängigkeiten ersetzt keinen Nachweis über zwei tatsächlich laufende Chat-Knoten. Diese Trennung wird im [Testkapitel](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung) durchgehend verwendet.

## Fachlicher Umfang der Umsetzung

Im Beispiel der Skizze schreiben zwei Benutzer in einen globalen Chatraum. Die aktuelle Oberfläche bietet private Gespräche zwischen jeweils zwei Benutzerkonten. Räume werden intern aus dem Benutzerpaar abgeleitet; eine Oberfläche zum Erstellen von Gruppen oder Verwalten von Mitgliedschaften gehört nicht zum dokumentierten Umfang.

Zusätzlich zur ursprünglichen Skizze sind folgende Funktionen im Code umgesetzt:

- Registrierung, Anmeldung, Sitzungserneuerung und Abmeldung über Supabase Auth und den UserService.
- Auswahl eines Gesprächspartners aus dem Benutzerverzeichnis.
- Browserseitige Ende-zu-Ende-Verschlüsselung privater Nachrichten.
- Asynchrone Speicherung vor der Live-Weiterleitung.
- Seitenweises Nachladen gespeicherter Nachrichten.
- Anzeige unterschiedlicher Sendestatus und automatische Wiederverbindungsversuche.

Diese Erweiterungen erhöhen den fachlichen Umfang. Sie ersetzen weder den Mehrknotennachweis noch einen kontrollierten Ausfallversuch.

## Systemgrenze und Beteiligte

Die Eigenentwicklung umfasst Browser-Frontend, Gateway, UserService, Storage Service, Delivery Service und gemeinsame Nachrichtenverträge. RabbitMQ, Redis, Traefik und nginx sind eingesetzte Infrastrukturkomponenten. Supabase Auth und Supabase PostgreSQL/PostgREST werden als externe Plattformdienste verwendet. Die konkrete Replikation oder Ausfallsicherung dieser Plattform ist nicht durch den Projektquellcode nachgewiesen.

| Beteiligte | Interesse am Projekt | Konsequenz für die Dokumentation |
| --- | --- | --- |
| Chat-Benutzer | Verständliche Bedienung, private Kommunikation, wieder abrufbarer Verlauf | Funktionen, Statusmeldungen und Schlüsselverlust verständlich beschreiben. |
| Projektteam | Gemeinsames Verständnis, reproduzierbarer Start, prüfbare Änderungen | Schnittstellen, Konfiguration und Testbefehle zentral festhalten. |
| Lehrender und Prüfende | Nachvollziehbare Ziele, fachliche Begründung und belegter Stand | Ursprüngliche Ziele mit Ergebnissen und Grenzen abgleichen. |
| Betreiber der Demo | Kontrollierbare Konfiguration und nachvollziehbare Fehler | Zugangsdatenbedarf, Dienstadressen und Betriebsgrenzen dokumentieren. |

**Grundlagen:** Projektskizze, S. 1–3, und die vom Team bereitgestellten Bilder der Aufgabenstellung. Der konkrete Erfüllungsstand steht unter [Projektverlauf und Zielerreichung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Projektverlauf-und-Zielerreichung).
