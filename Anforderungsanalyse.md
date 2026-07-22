# Anforderungsanalyse

## 1. Projektziel und Systemgrenzen

Das Projektziel ist ein **verteiltes, persistentes und sicheres Echtzeit-Chat-System mit Ende-zu-Ende-Verschlüsselung (E2EE)**. Mehrere gleichartige Gateway- und Worker-Instanzen sollen Client-Verbindungen und Nachrichtenverarbeitung horizontal skalieren. Die Architektur soll den Ausfall einzelner Anwendungsknoten abfangen, ohne den gesamten Chat-Dienst zu unterbrechen.

Die Anforderungen dieses Dokuments werden zunächst aus der aktuellen [Systemarchitektur](Systemarchitektur) abgeleitet. Sie beschreiben beobachtbares Systemverhalten und notwendige Qualitätsmerkmale. Konkrete Technologieentscheidungen, die in anderen Wiki-Seiten bereits abweichend festgelegt wurden, werden nicht stillschweigend in die Anforderungen übernommen, sondern im Abschnitt [Abgleich und Harmonisierungsvorschlag](#8-abgleich-und-harmonisierungsvorschlag) dokumentiert.

### Systemgrenzen

Zum betrachteten System gehören:

- Frontend beziehungsweise Web-/Mobile-Client;
- Chat-Gateway mit HTTP-API und WebSocket-Verbindungen;
- Auth Service und zustandsbehafteter Session Store;
- User & Directory Service;
- Group & Room Service;
- RabbitMQ als Message Broker;
- Storage- und Delivery-Worker;
- Redis für Sessions, Gateway-Zuordnung und interne Zustände;
- eine persistente Datenbank für Benutzer-, Raum-, Schlüssel- und Nachrichteninformationen;
- Container- und Netzwerkumgebung für den reproduzierbaren Betrieb.

Nicht Bestandteil dieser Version sind Sprach- und Videoanrufe, Dateisynchronisation, föderierte Server-zu-Server-Kommunikation, ein vollständiger Signal-Protokoll-Standard sowie konkrete Zielwerte für Latenz, Durchsatz und Verfügbarkeit. Diese Punkte müssen separat spezifiziert werden, wenn sie Projektumfang werden.

### Anforderungen an die Formulierung

Die Anforderungen verwenden „muss“ für verbindliche Systemanforderungen. Jede Anforderung besitzt:

1. eine eindeutige ID;
2. eine normative Aussage;
3. einen Architekturbezug;
4. ein überprüfbares Akzeptanzkriterium;
5. mindestens eine Quellenreferenz.

Damit orientiert sich die Spezifikation an den Qualitätsmerkmalen und Arbeitsergebnissen der ISO/IEC/IEEE 29148 für Requirements Engineering [ISO/IEC/IEEE 29148:2018](https://www.iso.org/standard/72089.html).

## 2. Funktionale Anforderungen

### FA-01 Echtzeitkommunikation über WebSockets

**Anforderung:** Das System muss zwischen Client und Chat-Gateway eine persistente, bidirektionale WebSocket-Verbindung aufbauen und aufrechterhalten. Über diese Verbindung müssen Chatnachrichten und Statusänderungen in beide Richtungen übertragen werden können.

**Architekturbezug:** Frontend, Chat-Gateway und WebSocket-Schicht.

**Akzeptanzkriterium:** Zwei authentifizierte Clients können gleichzeitig verbunden sein. Eine vom Client A gesendete gültige Nachricht wird ohne wiederholtes Abrufen durch Client B empfangen, sofern B online ist.

**Begründung:** RFC 6455 spezifiziert WebSockets als Protokoll für bidirektionale Kommunikation zwischen Browser und Server, ohne für jede Nachricht mehrere HTTP-Verbindungen aufbauen zu müssen [Fette & Melnikov 2011](https://www.rfc-editor.org/rfc/rfc6455).

### FA-02 Gateway, Reverse Proxy und dynamisches Routing

**Anforderung:** Das System muss eingehende HTTP- und WebSocket-Verbindungen über einen zentralen Einstiegspunkt an verfügbare Chat-Gateway-Instanzen weiterleiten. Mehrere Gateway-Instanzen müssen parallel betrieben werden können.

**Architekturbezug:** Chat-Gateway beziehungsweise der in der Systemarchitektur vorgesehene Reverse Proxy Traefik.

**Akzeptanzkriterium:** Der Client benötigt keine Kenntnis der internen Gateway-Adressen. Werden mehrere Gateway-Instanzen gestartet, können neue Verbindungen auf verfügbare Instanzen verteilt werden.

**Begründung:** Ein vorgeschaltetes Routing reduziert die direkte Kopplung zwischen Client und konkreter Instanz. Traefik dokumentiert Routing und die Weiterleitung von WebSocket-Verbindungen über einen Reverse Proxy [Traefik HTTP Routers](https://doc.traefik.io/traefik/routing/routers/). Die Architektur nutzt diesen Einstiegspunkt zur horizontalen Skalierung; die genaue Trennung zwischen Traefik und Anwendungsgateway ist im Harmonisierungsvorschlag gekennzeichnet.

### FA-03 Authentifizierung und zustandsbehaftete Sessions

**Anforderung:** Das System muss Benutzer über den Auth Service anhand von Benutzername und Passwort authentifizieren. Nach erfolgreicher Authentifizierung muss eine kryptografisch nicht vorhersehbare Sitzungs-ID erzeugt, im Redis Session Store mit der Benutzer-ID verknüpft und mit einer definierten TTL versehen werden.

**Anforderung:** Die Sitzungs-ID muss über ein Cookie mit `HttpOnly`, `Secure` und `SameSite=Strict` übertragen werden. Das Gateway muss bei HTTP-Anfragen und beim Aufbau einer WebSocket-Verbindung die Session validieren und nicht autorisierte Zugriffe ablehnen.

**Architekturbezug:** Auth Service, Redis Session Store und Chat-Gateway.

**Akzeptanzkriterium:** Eine gültige Session erlaubt den Zugriff. Eine fehlende, ungültige oder abgelaufene Session wird abgewiesen. Nach Ablauf der TTL kann die alte Sitzungs-ID nicht weiterverwendet werden.

**Begründung:** OWASP empfiehlt nicht aussagekräftige, zufällige Session-IDs, serverseitige Session-Zuordnung, TLS sowie die Schutzattribute `Secure`, `HttpOnly` und `SameSite` für Session-Cookies [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html). Das Basismodell dieser Anforderungsanalyse verwendet die in der Systemarchitektur beschriebene zustandsbehaftete Session-Architektur und setzt keinen JWT-basierten Login voraus.

### FA-04 Benutzerverzeichnis und Public-Key-Verteilung

**Anforderung:** Der User & Directory Service muss Benutzer-Metadaten verwalten, eine Suche nach registrierten Benutzernamen ermöglichen und den jeweils zugehörigen öffentlichen E2EE-Schlüssel ausliefern.

**Architekturbezug:** User & Directory Service und persistente Datenbank.

**Akzeptanzkriterium:** Ein authentifizierter Client kann einen Benutzer suchen, dessen öffentlichen Schlüssel abrufen und diesen einem Chat-Teilnehmer eindeutig zuordnen.

**Begründung:** Bei asynchronen E2EE-Systemen müssen öffentliche Schlüssel oder Schlüsselmaterial für den initialen Verbindungsaufbau über einen Server abrufbar sein. Die X3DH-Spezifikation beschreibt beispielsweise das Veröffentlichen und Abrufen eines öffentlichen Schlüsselbundes über einen Server [Marlinspike & Perrin 2016](https://signal.org/docs/specifications/x3dh/). Die konkrete Schlüsselzeremonie dieses Projekts bleibt durch die aktuelle Systemarchitektur vereinfacht.

### FA-05 Räume, Mitgliedschaften und Berechtigungen

**Anforderung:** Der Group & Room Service muss Einzel- und Gruppenchats, deren Metadaten, Mitgliedschaften und Berechtigungen verwalten. Nur berechtigte Mitglieder dürfen Raumdaten abrufen oder Nachrichten in einen Raum schreiben.

**Architekturbezug:** Group & Room Service, User & Directory Service und Datenbank.

**Akzeptanzkriterium:** Ein Benutzer kann einen zulässigen Raum verwenden. Ein nicht berechtigter Benutzer kann weder Raumdaten lesen noch eine Nachricht erfolgreich für diesen Raum veröffentlichen.

**Begründung:** Die Raum- und Mitgliedschaftsprüfung bildet die fachliche Autorisierungsschicht neben der kryptografischen Signaturprüfung. Anforderungen müssen funktionale Berechtigung und Sicherheitsanforderung getrennt prüfen; ISO/IEC/IEEE 29148 fordert dafür nachvollziehbare, überprüfbare Anforderungen [ISO/IEC/IEEE 29148:2018](https://www.iso.org/standard/72089.html).

### FA-06 Clientseitige Ende-zu-Ende-Verschlüsselung

**Anforderung:** Das Frontend muss das asymmetrische Benutzer-Schlüsselpaar lokal erzeugen oder sicher verwalten. Der private Schlüssel und der Klartext einer Chatnachricht dürfen das Endgerät nicht verlassen.

**Anforderung:** Für einen Chat muss der Client einen symmetrischen Chat-Schlüssel erzeugen. Dieser Schlüssel muss für jeden berechtigten Teilnehmer mit dessen öffentlichem Schlüssel verschlüsselt und als verschlüsseltes Schlüsselmaterial in den Raum-Metadaten gespeichert werden.

**Architekturbezug:** Frontend, User & Directory Service, Group & Room Service und Datenbank.

**Akzeptanzkriterium:** Gateway, Message Broker, Worker und Datenbank können ausschließlich verschlüsselte Nachrichten weiterleiten oder speichern. Nur ein berechtigter Client mit dem passenden privaten Schlüssel kann den Klartext wiederherstellen.

**Begründung:** Die OWASP-Empfehlungen zu kryptografischer Speicherung betonen die Verschlüsselung am passenden Ort, die Minimierung sensibler gespeicherter Daten und den Schutz der Schlüssel [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html). Die Signal-Spezifikationen zeigen außerdem, dass öffentliche Schlüssel über einen Server verteilt werden können, während die geheimen Schlüssel auf den Endgeräten verbleiben [Signal X3DH](https://signal.org/docs/specifications/x3dh/). Diese Anforderung behauptet ausdrücklich nicht, dass die vereinfachte Projektlösung bereits alle Eigenschaften des Signal-Protokolls wie Forward Secrecy oder Post-Compromise Security erfüllt.

### FA-07 Signaturprüfung und Integrität

**Anforderung:** Der Client muss den verschlüsselten Payload zusammen mit der Raum-ID signieren. Das Gateway oder der Room Service muss die Signatur mit dem im Verzeichnis hinterlegten öffentlichen Schlüssel prüfen, bevor die Nachricht akzeptiert und veröffentlicht wird.

**Akzeptanzkriterium:** Eine gültige Signatur führt zur Annahme der Nachricht. Eine nachträglich veränderte Nachricht, Raum-ID oder Signatur wird abgewiesen und weder gespeichert noch an Empfänger zugestellt.

**Begründung:** Moderne sichere Messaging-Protokolle verbinden Verschlüsselung mit Authentizitäts- und Integritätsschutz. Die formale Analyse des Signal-Protokolls untersucht diese Eigenschaften unter einem Sicherheitsmodell [Cohn-Gordon et al. 2017](https://ora.ox.ac.uk/objects/uuid:b32f4e17-ceae-4c53-a54c-edeca815d827). Für dieses Projekt wird daraus die konkrete, in der Systemarchitektur festgelegte serverseitige Prüfung der vom Client erzeugten Signatur abgeleitet.

### FA-08 Asynchrone Nachrichtenverarbeitung über RabbitMQ

**Anforderung:** Das Chat-Gateway muss eine akzeptierte, verschlüsselte Nachricht an einen RabbitMQ-Exchange veröffentlichen. Der Exchange muss die Nachricht in getrennte Verarbeitungspfade für Persistenz und Zustellung routen:

- `storage.queue` für den Storage Worker;
- `delivery.queue` für den Delivery Worker.

Für private Chats und Gruppenchats müssen deterministische Routing-Schlüssel verwendet werden. Das konkrete Routing-Schema muss vor der Implementierung festgelegt und dokumentiert werden.

**Architekturbezug:** Chat-Gateway, RabbitMQ-Exchange, Storage Worker und Delivery Worker.

**Akzeptanzkriterium:** Eine akzeptierte Nachricht ist in beiden vorgesehenen Verarbeitungspfaden verfügbar. Ein Ausfall eines einzelnen Workers verhindert nicht automatisch die Verarbeitung durch die jeweils andere Queue.

**Begründung:** RabbitMQ beschreibt Publish/Subscribe für die Verteilung einer Nachricht an mehrere Consumer sowie Work Queues und das Competing-Consumers-Muster für die parallele Aufgabenverarbeitung [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials). Eugster et al. systematisieren Publish/Subscribe als lose Kopplung zwischen Publishern und Subscribern [Eugster et al. 2003](https://doi.org/10.1145/857076.857078).

### FA-09 Persistente Speicherung und Fehlerpfad

**Anforderung:** Der Storage Worker muss Nachrichten aus `storage.queue` konsumieren und verschlüsselte Nachrichten, Raumzuordnung, Absenderreferenz und Zeitstempel dauerhaft in der vorgesehenen Datenbank speichern. Die Nachricht darf erst nach erfolgreicher Speicherung bestätigt werden.

**Anforderung:** Wenn die Speicherung fehlschlägt, muss der Storage Worker die Nachricht gemäß der Architektur mit NACK ohne Requeue ablehnen. RabbitMQ muss sie in die konfigurierte Dead-Letter-Queue, insbesondere `storage_failed_queue`, weiterleiten.

**Akzeptanzkriterium:** Ein Neustart der Anwendung löscht erfolgreich gespeicherte Nachrichten nicht. Ein absichtlich ausgelöster Datenbankfehler führt nicht zu einer stillschweigend verworfenen Nachricht, sondern zu einem nachvollziehbaren DLQ-Eintrag.

**Begründung:** RabbitMQ unterscheidet Publisher Confirms und Consumer Acknowledgements. Bei einer Ablehnung ohne Requeue kann eine konfigurierte Dead-Letter-Exchange die Nachricht übernehmen; ohne eine solche Konfiguration könnte sie verworfen werden [RabbitMQ Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms), [RabbitMQ Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx). PostgreSQL beschreibt Write-Ahead Logging als Grundlage dafür, dass bestätigte Transaktionen nach einem Absturz wiederhergestellt werden können [PostgreSQL Reliability and the Write-Ahead Log](https://www.postgresql.org/docs/current/wal-reliability.html).

### FA-10 Echtzeit-Zustellung und Offline-Synchronisation

**Anforderung:** Der Delivery Worker muss Nachrichten aus `delivery.queue` konsumieren, die aktuelle Gateway-Zuordnung des Empfängers prüfen und ein verschlüsseltes Zustellereignis an das zuständige Gateway senden. Das Gateway muss das Ereignis über die aktive WebSocket-Verbindung an den Empfänger weiterleiten.

**Anforderung:** Ist der Empfänger offline oder die kurzfristige Redis-Pub/Sub-Zustellung nicht möglich, muss der Client die verpassten Nachrichten bei der nächsten Session-Initialisierung inkrementell aus der persistenten Historie synchronisieren können. Die Delivery-Queue beziehungsweise Redis Pub/Sub darf nicht die einzige dauerhafte Quelle einer Nachricht sein.

**Akzeptanzkriterium:** Ein Online-Empfänger erhält eine Nachricht über WebSocket. Ein während des Sendens offline geschalteter Empfänger kann dieselbe Nachricht nach der Wiederanmeldung aus der Datenbankhistorie abrufen und lokal entschlüsseln.

**Begründung:** Redis dokumentiert für Pub/Sub ausdrücklich eine At-most-once-Semantik: Ein zum Veröffentlichungszeitpunkt nicht verbundener Subscriber verpasst die Nachricht. Dauerhafte Zustände müssen deshalb in persistenten Schlüsseln oder Streams liegen [Redis Pub/Sub](https://redis.io/docs/latest/develop/use-cases/pub-sub/nodejs/). Diese Eigenschaft begründet die Trennung zwischen kurzfristigem Routing und dauerhafter Nachrichtenpersistenz.

### FA-11 Online- und Offline-Status

**Anforderung:** Das System muss bei erfolgreicher Anmeldung beziehungsweise beim Aufbau und Schließen einer WebSocket-Verbindung Statusereignisse für online und offline erzeugen. Der User & Directory Service muss diese Ereignisse verarbeiten und den sichtbaren Status aktualisieren.

**Akzeptanzkriterium:** Ein berechtigter Benutzer kann den aktuellen Status eines Kontakts abrufen. Ein Verbindungsabbruch führt nach der vorgesehenen Statusverarbeitung zu einem Offline-Zustand.

**Begründung:** Presence ist ein Laufzeitzustand und muss von dauerhaften Chatnachrichten getrennt werden. Redis beschreibt Pub/Sub als flüchtigen Zustellkanal und empfiehlt dauerhafte Zustände in persistenten Datenstrukturen oder Streams abzulegen [Redis Pub/Sub](https://redis.io/docs/latest/develop/use-cases/pub-sub/nodejs/). Die Trennung entspricht der Architektur, in der Redis und Presence-Events für kurzlebige Zustände verwendet werden.

### FA-12 Horizontale Skalierung von Gateway- und Worker-Instanzen

**Anforderung:** Das System muss mehrere Gateway-, Storage-Worker- und Delivery-Worker-Instanzen parallel ausführen können. Mehrere Worker derselben Funktion müssen sich eine Queue nach dem Competing-Consumers-Muster teilen können.

**Akzeptanzkriterium:** Werden zusätzliche Worker gestartet, werden neue Nachrichten weiterhin verarbeitet und auf verfügbare Worker verteilt. Der Ausfall eines einzelnen Workers lässt die übrigen Worker weiterarbeiten.

**Begründung:** RabbitMQ beschreibt Work Queues als Möglichkeit, Aufgaben auf mehrere Worker zu verteilen [RabbitMQ Work Queues](https://www.rabbitmq.com/tutorials/tutorial-two-javascript). Die verteilte Systemliteratur fordert, Fehler möglichst lokal zu behandeln, statt den gesamten Dienst ausfallen zu lassen; die Anforderung begründet daher Skalierung, aber nicht automatisch die Beseitigung jedes infrastrukturellen Single Point of Failure.

### FA-13 Containerisierte Bereitstellung

**Anforderung:** Die für den Systembetrieb notwendigen Anwendungskomponenten und Infrastruktur-Dienste müssen über eine zentrale `docker-compose.yml` reproduzierbar gestartet werden können. Konfigurationen müssen über Umgebungsvariablen oder gleichwertige externe Konfiguration eingebunden werden. Persistente Daten müssen über Volumes oder eine gleichwertige dauerhafte Speicherlösung erhalten bleiben.

**Akzeptanzkriterium:** Ein dokumentierter Compose-Start fährt Gateway, Authentifizierung, User- und Room-Service, Worker, RabbitMQ, Redis und Datenbank in den vorgesehenen Netzwerken hoch. Ein Neustart der Container löscht keine erfolgreich gespeicherten Chatdaten.

**Begründung:** Docker Compose beschreibt Multi-Container-Anwendungen, Netzwerke, Volumes und Konfigurationen deklarativ [Docker Compose](https://docs.docker.com/compose/). Container-Isolation ist dabei eine Maßnahme zur Wartbarkeit und Defense in Depth, aber kein alleiniger Nachweis für E2EE oder Hochverfügbarkeit.

## 3. Nicht-funktionale Anforderungen

### NFA-01 Vertraulichkeit und E2EE-Grenze

Der Serververbund darf keinen Zugriff auf private Schlüssel oder den Klartext von Chatnachrichten benötigen. Gateway, RabbitMQ, Worker und Datenbank müssen mit verschlüsselten Payloads arbeiten. Routing-Metadaten wie Raum- oder Empfängerreferenzen können gemäß der aktuellen Architektur sichtbar bleiben; daraus darf keine vollständige Vertraulichkeit aller Metadaten abgeleitet werden.

**Nachweis:** E2E-Test mit zwei Browser-Clients, Prüfung des gespeicherten Payloads und Negativtest gegen eine serverseitige Klartextverarbeitung.

### NFA-02 Authentizität und Integrität

Das System muss vor der Annahme einer Nachricht die Zugehörigkeit der Signatur zum authentifizierten Sender und zum unveränderten verschlüsselten Payload prüfen. Manipulierte Nachrichten müssen abgewiesen werden.

**Nachweis:** Änderung des Ciphertexts oder der Raum-ID ohne Neuberechnung der Signatur führt zu einer Ablehnung.

### NFA-03 Schutz der Transport- und Session-Sicherheit

Login, HTTP-Kommunikation und WebSocket-Aufbau müssen über TLS geschützt werden. Session-IDs müssen zufällig, serverseitig validiert, zeitlich begrenzt und über geschützte Cookies übertragen werden. Zugangsdaten und Session-IDs dürfen nicht in URLs oder unnötig in Logs erscheinen.

**Nachweis:** Security-Tests mit fehlender TLS-Verbindung, abgelaufener Session, manipuliertem Cookie und ungültiger WebSocket-Authentifizierung.

### NFA-04 Persistenz und Wiederherstellbarkeit

Erfolgreich gespeicherte Nachrichten, Raumdaten und verschlüsseltes Schlüsselmaterial müssen einen Prozessneustart überstehen. Fehler bei der Speicherung dürfen nicht unbemerkt zu Datenverlust führen. Die Wiederherstellung und der Betrieb der DLQ müssen dokumentiert werden.

**Nachweis:** Container- und Datenbankneustart nach erfolgreicher Speicherung sowie absichtlich fehlschlagende Speicherung mit anschließender DLQ-Prüfung.

### NFA-05 Teilweise Ausfallsicherheit

Der Ausfall eines einzelnen Gateway- oder Worker-Knotens darf bei verfügbaren gemeinsam genutzten Infrastrukturkomponenten nicht zum vollständigen Ausfall des Chat-Dienstes führen. Der Client muss eine unterbrochene Verbindung erneut aufbauen können. Nicht zugestellte Nachrichten müssen über die persistente Historie wiederherstellbar sein.

Die aktuelle Architektur definiert keine Hochverfügbarkeitsstrategie für RabbitMQ, Redis, Datenbank, Traefik oder Authentifizierung. Deshalb wird nicht behauptet, dass bereits jeder Single Point of Failure beseitigt ist.

### NFA-06 Horizontale Skalierbarkeit

Gateway-, Storage- und Delivery-Worker müssen unabhängig voneinander vervielfacht werden können. Die Verarbeitung darf nicht an eine lokale In-Memory-Nachrichtenliste einer einzelnen Instanz gebunden sein.

**Nachweis:** Last- und Integrationstest mit mehreren Gateway- und Worker-Instanzen sowie Prüfung der gemeinsamen Queues und der Gateway-Zuordnung.

### NFA-07 Echtzeitverhalten

Die Architektur muss für interaktive Kommunikation ohne wiederholtes Polling ausgelegt sein. Die konkrete zulässige Latenz und der erwartete Durchsatz sind noch als messbare Projektziele festzulegen. Ohne solche Zielwerte wird keine unbelegte Aussage wie „verzögerungsfrei“ oder „perfekt parallelisiert“ verwendet.

**Nachweis:** Definierte Performance-Tests nach Festlegung der Zielwerte.

### NFA-08 Wartbarkeit und Reproduzierbarkeit

Die Komponenten müssen modular voneinander getrennt, über dokumentierte Schnittstellen verbunden und reproduzierbar containerisiert sein. Umgebungsabhängige Konfiguration darf nicht fest in den Quellcode eingebettet werden.

**Nachweis:** Compose-Start in einer sauberen Umgebung, statische Konfigurationsprüfung und unabhängiger Neustart einzelner Worker.

### NFA-09 Datenminimierung und Zugriffstrennung

Das System muss Passwörter und private E2EE-Schlüssel außerhalb der jeweils vorgesehenen Sicherheitsdomäne schützen. Anwendungsservices dürfen nur die Daten und Infrastrukturzugriffe erhalten, die sie für ihre Aufgabe benötigen. Die Container-Netzwerke müssen diese Zugriffstrennung unterstützen.

**Nachweis:** Prüfung der Datenbankfelder, Container-Netzwerke, Service-Credentials und Serverlogs.

### NFA-10 Testbarkeit

Die geschäftskritischen Funktionen für Authentifizierung, Verschlüsselung, Signaturprüfung, Routing, Persistenz und Fehlerbehandlung müssen durch Unit-, Integrations- und End-to-End-Tests abgedeckt werden. Das bestehende Testkonzept nennt eine Zielabdeckung von mindestens 80 Prozent; dieser Wert bleibt ein Qualitätsziel und ist mit einer einheitlichen Coverage-Metrik zu messen.

**Nachweis:** CI-Lauf mit Coverage-Bericht, Testcontainers für RabbitMQ/Redis/Datenbank und E2E-Szenarien mit mindestens zwei Clients.

## 4. Sicherheits- und Datenschutzanforderungen

Die folgenden Regeln konkretisieren die Sicherheitsgrenze der Architektur:

1. Der Private Key darf das Endgerät nicht verlassen.
2. Klartextnachrichten dürfen nicht an Gateway, Broker, Worker oder Datenbank gesendet werden.
3. Der Server darf eine Nachricht nur nach erfolgreicher Session-, Mitgliedschafts- und Signaturprüfung annehmen.
4. Nachrichtensignaturen müssen den verschlüsselten Payload und die Raumzuordnung binden.
5. Session-Cookies müssen `HttpOnly`, `Secure` und `SameSite=Strict` besitzen.
6. TLS muss für externe HTTP- und WebSocket-Kommunikation verwendet werden.
7. Fehlgeschlagene Autorisierung darf keine Information über geschützte Nachrichteninhalte preisgeben.
8. Logs dürfen keine Passwörter, privaten Schlüssel, Klartexte oder vollständigen Session-IDs enthalten.
9. Verschlüsselte Daten müssen von Schlüsselmetadaten und Zugriffsberechtigungen logisch getrennt verwaltet werden.
10. Kryptografische Algorithmen und Parameter müssen vor der Implementierung verbindlich festgelegt und mit einer anerkannten Spezifikation begründet werden. Die aktuelle Architektur nennt AES-GCM sowie RSA-OAEP oder ECC/ECDH nur beispielhaft und liefert noch keine vollständige Protokollspezifikation.

Diese Abgrenzung ist wichtig: TLS schützt den Transportkanal, E2EE schützt die Nachricht auch vor Einsicht durch vermittelnde Server. OWASP beschreibt TLS als Schutz von Vertraulichkeit, Integrität und Serverauthentizität während der Übertragung [OWASP Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html); daraus folgt nicht, dass TLS allein Ende-zu-Ende-Verschlüsselung ersetzt.

## 5. Literaturgestützte Begründung

### 5.1 Requirements Engineering

Die Anforderungen werden mit IDs, Architekturbezug und Akzeptanzkriterien formuliert. Das ermöglicht Prüfung, Änderungsverfolgung und Zuordnung zu Tests. ISO/IEC/IEEE 29148 beschreibt Prozesse, Inhalte und Formate für die Erstellung und Verwaltung von System- und Softwareanforderungen [ISO/IEC/IEEE 29148:2018](https://www.iso.org/standard/72089.html).

### 5.2 Verteilte Systeme und partielle Fehler

Die Architektur verteilt Verbindungen und Nachrichtenverarbeitung auf mehrere Knoten. Der Ausfall eines Knotens soll daher lokal bleiben. Tanenbaum und Van Steen sowie Coulouris et al. behandeln verteilte Systeme, Fehlermodelle, Kommunikation und Skalierbarkeit als eigenständige Entwurfsprobleme. Die daraus abgeleitete Anforderung ist bewusst begrenzt: Mehrere Anwendungsknoten reduzieren die Abhängigkeit von einer einzelnen Instanz, beseitigen aber keinen zentralen Broker, keine einzelne Datenbank und keinen einzelnen Identity Service automatisch.

### 5.3 WebSockets und Echtzeitkommunikation

RFC 6455 definiert eine standardisierte bidirektionale Verbindung mit Handshake und Nachrichtenrahmen über TCP. Dadurch eignet sich WebSocket für die dauerhafte Client-Gateway-Verbindung und reduziert den Bedarf an wiederholten Polling-Anfragen [Fette & Melnikov 2011](https://www.rfc-editor.org/rfc/rfc6455).

### 5.4 Publish/Subscribe und Worker-Skalierung

Publish/Subscribe trennt Publisher und Subscriber und erlaubt die Verteilung eines Ereignisses an mehrere Verarbeitungspfade. Eugster et al. beschreiben die unterschiedlichen Formen und Eigenschaften des Musters [Eugster et al. 2003](https://doi.org/10.1145/857076.857078). RabbitMQ konkretisiert diese Muster mit Exchanges, Bindings, Publish/Subscribe und Work Queues [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials). Daraus folgen die getrennten Storage- und Delivery-Queues sowie die Möglichkeit, mehrere konkurrierende Worker zu betreiben.

### 5.5 Persistenz, Acknowledgements und Fehlerbehandlung

Eine Nachricht gilt für die Persistenz erst dann als verarbeitet, wenn der Storage Worker sie erfolgreich in die Datenbank geschrieben hat. RabbitMQ dokumentiert, dass Consumer-Acknowledgements die Verantwortungsübernahme für eine Nachricht signalisieren und NACK beziehungsweise Reject ohne Requeue zu einer Dead-Letter-Queue führen können, wenn diese konfiguriert ist [RabbitMQ Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms), [RabbitMQ Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx). PostgreSQL beschreibt WAL als Mechanismus zur Wiederherstellung bestätigter Änderungen nach einem Absturz [PostgreSQL WAL Reliability](https://www.postgresql.org/docs/current/wal-reliability.html).

### 5.6 E2EE, Schlüsselverteilung und Signaturen

E2EE setzt voraus, dass nur die Kommunikationsendpunkte über die zur Entschlüsselung notwendigen Geheimnisse verfügen. Die Signal-Spezifikationen dokumentieren öffentliche Schlüsselverteilung, initiale Schlüsselvereinbarung und fortlaufende Schlüsselableitung [Signal X3DH](https://signal.org/docs/specifications/x3dh/), [Signal Double Ratchet](https://signal.org/docs/specifications/doubleratchet/). Formale Analysen untersuchen die Sicherheitsgarantien solcher Messaging-Protokolle [Cohn-Gordon et al. 2017](https://ora.ox.ac.uk/objects/uuid:b32f4e17-ceae-4c53-a54c-edeca815d827), [Alwen, Coretti & Dodis 2019](https://eprint.iacr.org/2018/1037). Das Projekt übernimmt daraus die Anforderungen an clientseitige Geheimnisse, Integrität und authentische Schlüsselzuordnung, behauptet aber nicht, bereits den vollständigen Signal-Protokollumfang umzusetzen.

### 5.7 Sessions, TLS und Datenschutz

OWASP empfiehlt zufällige und serverseitig verwaltete Session-IDs, TLS sowie sichere Cookie-Attribute [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html). TLS schützt den Transportweg, während E2EE die Nachricht vor den vermittelnden Servern schützt [OWASP Transport Layer Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html). Die Anforderungen trennen deshalb Session-Sicherheit, Transportverschlüsselung und Ende-zu-Ende-Verschlüsselung.

## 6. Literatur- und Anforderungs-Traceability

| Aussage beziehungsweise Anforderungsgruppe | Anforderungen | Quelle | Belegfunktion |
|---|---|---|---|
| WebSockets ermöglichen bidirektionale Echtzeitkommunikation | FA-01, NFA-07 | Fette & Melnikov, RFC 6455 | technische Protokollgrundlage |
| Anforderungen müssen eindeutig, prüfbar und nachvollziehbar sein | alle Anforderungen | ISO/IEC/IEEE 29148:2018 | Anforderungen an Spezifikation und Prüfung |
| Publisher und Subscriber können lose gekoppelt werden | FA-08, FA-12 | Eugster et al. 2003 | wissenschaftliche Begründung des Publish/Subscribe-Musters |
| Queues können Aufgaben an mehrere Worker verteilen | FA-08, FA-12 | RabbitMQ Tutorials | technische Umsetzung von Publish/Subscribe und Competing Consumers |
| Acknowledgements und DLQ verhindern stille Fehlerpfade | FA-09, NFA-04 | RabbitMQ Confirms und DLX | Fehler- und Zustellsemantik |
| Pub/Sub ist kein dauerhafter Nachrichtenspeicher | FA-10 | Redis Pub/Sub-Dokumentation | Begründung der Offline-Synchronisation aus der Datenbank |
| Private Schlüssel und sensible Daten müssen geschützt werden | FA-06, NFA-01, NFA-09 | OWASP Cryptographic Storage, Signal X3DH/Double Ratchet | Sicherheits- und Schlüsselanforderungen |
| Nachrichtenauthentizität und Integrität benötigen kryptografische Prüfung | FA-07, NFA-02 | Cohn-Gordon et al. 2017; Alwen et al. 2019 | wissenschaftliche Sicherheitsbegründung |
| Session-IDs und Cookies müssen geschützt werden | FA-03, NFA-03 | OWASP Session Management | Authentifizierungs- und Session-Sicherheit |
| TLS schützt den Transport, ersetzt aber kein E2EE | NFA-01, NFA-03 | OWASP TLS | Abgrenzung der Sicherheitsziele |
| Persistente Transaktionen müssen nach Abstürzen wiederherstellbar sein | FA-09, NFA-04 | PostgreSQL WAL | Begründung der Persistenzanforderung |

## 7. Akzeptanz- und Testszenarien

| ID | Szenario | Erwartetes Ergebnis |
|---|---|---|
| AT-01 | Nutzer meldet sich mit gültigen Zugangsdaten an | Session wird erzeugt, in Redis gespeichert und mit TTL als geschütztes Cookie ausgegeben. |
| AT-02 | Anfrage mit fehlender, manipulierte oder abgelaufener Session | Gateway verweigert den Zugriff. |
| AT-03 | Zwei Nutzer bauen WebSocket-Verbindungen auf | Beide Verbindungen bleiben bidirektional nutzbar und werden einem Gateway zugeordnet. |
| AT-04 | Nutzer A erstellt einen Chat mit Nutzer B | Public Key von B wird abgerufen und verschlüsseltes Schlüsselmaterial wird im Raum gespeichert. |
| AT-05 | Nutzer A sendet gültigen verschlüsselten und signierten Payload | Gateway prüft Mitgliedschaft und Signatur; RabbitMQ erhält die Nachricht. |
| AT-06 | Ciphertext, Raum-ID oder Signatur wird nachträglich verändert | Nachricht wird abgewiesen und nicht gespeichert oder zugestellt. |
| AT-07 | Storage Worker speichert eine gültige Nachricht | Nachricht wird persistent gespeichert und danach bestätigt. |
| AT-08 | Datenbankfehler während der Speicherung | Nachricht wird per NACK abgelehnt und in `storage_failed_queue` weitergeleitet. |
| AT-09 | Empfänger ist online und an einem anderen Gateway verbunden | Delivery Worker findet die Gateway-Zuordnung und stellt den verschlüsselten Payload über Redis und WebSocket zu. |
| AT-10 | Empfänger ist offline | Nachricht bleibt über die persistente Historie verfügbar und wird nach der Wiederanmeldung inkrementell synchronisiert. |
| AT-11 | Gateway- oder Worker-Instanz fällt aus | Andere Instanzen bleiben funktionsfähig; der Client kann die Verbindung wiederaufbauen. |
| AT-12 | Mehrere Worker konsumieren dieselbe Queue | Nachrichten werden verarbeitet, ohne dass ein einzelner Worker der einzige Verarbeitungspunkt ist. |
| AT-13 | Ein Container wird neu gestartet | Persistierte Chatdaten und Raumdaten bleiben erhalten. |
| AT-14 | Zwei Browser-Clients führen einen vollständigen Chatdurchlauf aus | Nachricht wird lokal entschlüsselt; Server und Datenbank enthalten keinen Klartext. |

Die bestehende Zielgröße von mindestens 80 Prozent Statement- und Branch-Coverage aus dem [Testkonzept](Testkonzept) wird als Qualitätsziel weitergeführt. Die dort noch enthaltenen JWT-freien Session-Tests passen zur aktuellen Architektur, müssen aber bei einer späteren Keycloak-Entscheidung angepasst werden. Eine strikte globale Nachrichtenreihenfolge wird hier nicht als erfüllt behauptet, da konkurrierende Worker und die aktuelle Architektur dafür keine eindeutige Garantie definieren.

## 8. Abgleich und Harmonisierungsvorschlag

### 8.1 Abgleich mit den Wiki-Seiten

| Wiki-Seite oder System | Bewertung | Feststellung und Auswirkung |
|---|---|---|
| `Systemarchitektur.md` | überwiegend harmonisch | E2EE, Signaturen, RabbitMQ, Storage-/Delivery-Worker, Offline-Synchronisation, Presence und Worker-Skalierung bilden die Grundlage dieser Anforderungen. Intern bleiben die Rollen von Traefik und Chat-Gateway sowie PostgreSQL/MongoDB uneindeutig. |
| `Technologien-und-Programmiersprachen.md` | teilweise widersprüchlich | Die Seite ersetzt den Auth Service und Redis-Sessions durch Keycloak/OIDC, legt PostgreSQL fest und verwendet Redis nur für Presence/Routing. Diese Entscheidungen widersprechen der aktuellen Systemarchitektur und werden zunächst nur als spätere Harmonisierung behandelt. |
| `Datenhaltung.md` | widersprüchlich | Das Datenmodell enthält `passwort_hash` und einen Klartext-`inhalt`. Beides widerspricht der aktuellen E2EE- und Session-Architektur: Passwörter gehören in den Auth Service, Nachrichten müssen als verschlüsselte Payloads beschrieben werden. |
| `Dockerumgebung.md` | teilweise widersprüchlich | RabbitMQ, Redis, Datenbank und Worker passen grundsätzlich. Keycloak und Traefik fehlen, der Room Service ist nicht vollständig enthalten, und der Auth Service wird als Redis-Session-Komponente beschrieben. Die Netzwerkanforderungen für Delivery Worker, Gateway und Redis müssen präzisiert werden. |
| `Testkonzept.md` | teilweise harmonisch | E2E-E2EE, Queue- und Offline-Szenarien passen. Die Session-Tests passen zum aktuellen Architekturstand, aber nicht zur späteren Keycloak-Variante. Die geforderte Nachrichtenreihenfolge ist durch die Architektur noch nicht abgesichert. |
| `Home.md` | teilweise harmonisch | Verteilte Knoten, WebSockets und Broker passen. Redis, RabbitMQ und Kafka werden jedoch gleichrangig als Broker genannt; die aktuelle Systemarchitektur legt RabbitMQ fest. E2EE und dauerhafte Persistenz fehlen in der Projektzielbeschreibung. |
| `Stakeholder.md` | nicht beitragend in der aktuellen Form | Die Seite beschreibt derzeit eine Literaturrecherche statt Stakeholder und deren Ziele. Sie kann Anforderungen nicht nachvollziehbar begründen, solange Rollen und Interessen fehlen. |
| `UML- und Anforderungsdiagramme.md` | nicht beitragend in der aktuellen Form | Die Seite enthält nur Platzhalter. Anforderungen werden dadurch derzeit weder visualisiert noch geprüft. |
| `Use-Case-Diagramm.md` | teilweise beitragend | Benutzer, Administrator und System sind genannt, die Use Cases sind aber unvollständig und noch nicht auf E2EE, Offline-Synchronisation, Presence und Signaturprüfung abgestimmt. |
| `Probleme-bei-der-Umsetzung.md` | nicht beitragend | Die Seite enthält derzeit keinen verwertbaren Inhalt und dokumentiert weder Risiken noch offene Architekturentscheidungen. |

### 8.2 Systeme, die direkt zum Projektziel beitragen

- **Frontend:** E2EE, Schlüsselverwaltung, Signaturen, lokale Entschlüsselung und WebSocket-Client.
- **Chat-Gateway:** einziger kontrollierter Einstiegspunkt, WebSocket-Verbindungen, Sessionprüfung und Message Publishing.
- **Auth Service und Redis Session Store:** Authentifizierung und widerrufbare Zugriffssitzungen.
- **User & Directory Service:** Benutzerverzeichnis, Public Keys und Presence.
- **Group & Room Service:** Räume, Mitgliedschaften, Berechtigungen und verschlüsselte Raumschlüssel.
- **RabbitMQ:** Entkopplung, Pufferung, getrennte Persistenz- und Zustellpfade und Worker-Skalierung.
- **Storage Worker und Datenbank:** dauerhafte Historie und Offline-Synchronisation.
- **Delivery Worker und Redis Routing:** Zustellung über mehrere Gateway-Instanzen.
- **Container- und Netzwerkumgebung:** reproduzierbarer Betrieb und Zugriffstrennung.

Keiner dieser Bausteine ist im Architekturziel grundsätzlich überflüssig. Nicht beitragend sind vor allem derzeit leere oder veraltete Dokumentationsinhalte sowie doppelte, noch nicht entschiedene Architekturvarianten.

### 8.3 Harmonisierungsvorschlag für die nächste Architekturentscheidung

Die Technologieanalyse enthält eine neuere, in sich konsistentere Zielrichtung. Für eine spätere Teamentscheidung wird vorgeschlagen:

1. **Keycloak/OIDC statt eigener Authentifizierungslogik:** Keycloak übernimmt Benutzerverwaltung, Passwortspeicherung, Login und Sessions; die Services validieren OIDC- beziehungsweise Access-Token. OpenID Connect definiert eine interoperable Identitätsschicht auf OAuth 2.0 [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html).
2. **Traefik getrennt vom Chat-Gateway:** Traefik übernimmt Reverse Proxy, TLS und Load Balancing; das Chat-Gateway bleibt für HTTP-API und WebSocket-Verbindungen verantwortlich.
3. **PostgreSQL als einzige Anwendungsdatenbank:** Die relationale Datenbank speichert Profile, Räume, Mitgliedschaften, Public Keys, verschlüsselte Raumschlüssel und verschlüsselte Nachrichten. Keycloak erhält eine eigene Datenbank oder mindestens ein getrenntes Schema und einen eigenen Datenbankbenutzer.
4. **Redis nur für Laufzeitdaten:** Redis verwaltet Presence, Gateway-Zuordnungen und kurzfristige interne Zustellbefehle, aber nicht die primäre Authentifizierungssession.
5. **Datenmodell korrigieren:** `passwort_hash` wird aus dem Anwendungsdatenmodell entfernt. `inhalt` wird durch verschlüsselte Payload-, Nonce-/Tag-, Signatur- und Schlüsselreferenzen ersetzt, soweit die finale Kryptografie-Spezifikation diese Felder verlangt.
6. **Compose und Tests angleichen:** Keycloak, Traefik, Room Service und die benötigte Keycloak-Datenbank werden ergänzt. Testfälle für eigene Redis-Sessions werden durch OIDC- und Tokenprüfungen ersetzt.
7. **Offene Sicherheits- und Betriebsentscheidungen schließen:** Schlüsselrotation und Identitätsbindung, Wiederholungsstrategie vor der DLQ, DLQ-Wiederherstellung, Nachrichtenreihenfolge sowie Hochverfügbarkeit von RabbitMQ, Redis, Datenbank, Gateway und Identity Provider müssen verbindlich spezifiziert werden.

Diese Punkte sind kein Bestandteil der aktuellen Baseline-Anforderungen, sondern eine begründete Weiterentwicklung. Die Umstellung darf erst erfolgen, wenn die Architektur, Datenhaltung, Dockerumgebung und Testkonzept gemeinsam aktualisiert wurden.

## 9. Offene Entscheidungen und Grenzen der aktuellen Anforderungen

Folgende Punkte sind für eine vollständig messbare und implementierungsreife Spezifikation noch offen:

- konkrete Zielwerte für Latenz, Durchsatz, gleichzeitige Verbindungen und Verfügbarkeit;
- verbindliches Kryptografie- und Schlüsselrotationsprotokoll;
- Authentizitätsprüfung und Rotation öffentlicher Schlüssel;
- genaue RabbitMQ-Routing-Schlüssel und Queue-/Exchange-Deklarationen;
- Retry-, Idempotenz- und DLQ-Wiederherstellungsstrategie;
- Garantie oder Nicht-Garantie einer Nachrichtenreihenfolge;
- Hochverfügbarkeitskonzept für zentrale Infrastrukturkomponenten;
- genaue Schnittstelle für die WebSocket-Authentifizierung;
- Backup-, Lösch- und Aufbewahrungsregeln für verschlüsselte Historien.

Diese offenen Punkte dürfen in einer späteren Implementierung nicht durch stillschweigende Annahmen gelöst werden, weil sie Sicherheits-, Verfügbarkeits- oder Datenverlustfolgen haben können.

## 10. Literaturverzeichnis

Alwen, J., Coretti, S. & Dodis, Y. (2019): *The Double Ratchet: Security Notions, Proofs, and Modularization for the Signal Protocol*. EUROCRYPT 2019. [IACR ePrint 2018/1037](https://eprint.iacr.org/2018/1037).

Cohn-Gordon, K., Cremers, C., Dowling, B., Garratt, L. & Stebila, D. (2017): *A Formal Analysis of the Signal Messaging Protocol*. IEEE European Symposium on Security and Privacy. [Oxford Research Archive](https://ora.ox.ac.uk/objects/uuid:b32f4e17-ceae-4c53-a54c-edeca815d827).

Coulouris, G., Dollimore, J., Kindberg, T. & Blair, G. (2011): *Distributed Systems: Concepts and Design*. 5. Auflage. Addison-Wesley.

Docker (o. J.): *Docker Compose Documentation*. [Dokumentation](https://docs.docker.com/compose/).

Eugster, P. T., Felber, P. A., Guerraoui, R. & Kermarrec, A.-M. (2003): *The Many Faces of Publish/Subscribe*. ACM Computing Surveys, 35(2), 114–131. [DOI: 10.1145/857076.857078](https://doi.org/10.1145/857076.857078).

Fette, I. & Melnikov, A. (2011): *The WebSocket Protocol*. RFC 6455. IETF. [RFC Editor](https://www.rfc-editor.org/rfc/rfc6455).

Traefik (o. J.): *HTTP Routers*. [Traefik Documentation](https://doc.traefik.io/traefik/routing/routers/).

Hohpe, G. & Woolf, B. (2003): *Enterprise Integration Patterns: Designing, Building, and Deploying Messaging Solutions*. Addison-Wesley.

ISO/IEC/IEEE (2018): *ISO/IEC/IEEE 29148:2018 Systems and software engineering — Life cycle processes — Requirements engineering*. [ISO](https://www.iso.org/standard/72089.html).

Marlinspike, M. & Perrin, T. (2016): *The X3DH Key Agreement Protocol*. Signal Specifications. [Signal](https://signal.org/docs/specifications/x3dh/).

OWASP (o. J.): *Cryptographic Storage Cheat Sheet*. [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html).

OWASP (o. J.): *Session Management Cheat Sheet*. [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html).

OWASP (o. J.): *Transport Layer Security Cheat Sheet*. [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html).

OpenID Foundation (2014): *OpenID Connect Core 1.0*. [OpenID](https://openid.net/specs/openid-connect-core-1_0.html).

PostgreSQL (o. J.): *Reliability and the Write-Ahead Log*. [PostgreSQL Documentation](https://www.postgresql.org/docs/current/wal-reliability.html).

RabbitMQ (o. J.): *Consumer Acknowledgements and Publisher Confirms*. [RabbitMQ Documentation](https://www.rabbitmq.com/docs/confirms).

RabbitMQ (o. J.): *Dead Letter Exchanges*. [RabbitMQ Documentation](https://www.rabbitmq.com/docs/dlx).

RabbitMQ (o. J.): *RabbitMQ Tutorials: Work Queues, Publish/Subscribe and Routing*. [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials).

Redis (o. J.): *Pub/Sub with Node-Redis*. [Redis Documentation](https://redis.io/docs/latest/develop/use-cases/pub-sub/nodejs/).

Signal (2025): *The Double Ratchet Algorithm*. Signal Specifications. [Signal](https://signal.org/docs/specifications/doubleratchet/).

Tanenbaum, A. S. & Van Steen, M. (2017): *Distributed Systems: Principles and Paradigms*. 3. Auflage. Pearson.
