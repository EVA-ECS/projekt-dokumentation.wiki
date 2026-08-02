# Anforderungsanalyse

> **Status:** Fachliche Baseline für die nachfolgenden Wiki-Seiten. Die offenen Architektur- und Betriebsentscheidungen in [Abschnitt 9](#9-offene-entscheidungen-und-implementierungsgrenzen) müssen vor der Implementierung durch das Projektteam bestätigt werden.

Dieses Dokument beschreibt die fachlichen und qualitativen Anforderungen an das verteilte Echtzeit-Chat-System. Es dient als gemeinsame Grundlage für Systemarchitektur, Datenhaltung, Technologieauswahl, Containerumgebung, Use Cases, UML-Diagramme und Testkonzept.

Die Anforderungen werden technologieunabhängig formuliert, soweit dies möglich ist. Wo im Wiki bereits eine konsistente Architekturentscheidung vorliegt, wird sie als verbindliche Baseline übernommen. Für diese Revision gilt die neuere Zielrichtung aus [Technologien und Programmiersprachen](Technologien-und-Programmiersprachen) und [Datenhaltung](Datenhaltung): Keycloak mit OpenID Connect für die Identität, PostgreSQL für fachliche Anwendungsdaten, Redis für kurzlebige Laufzeitdaten und RabbitMQ für die asynchrone Nachrichtenverarbeitung. Die noch nicht angepassten Wiki-Seiten sind in [Abschnitt 8](#8-abgleich-mit-den-übrigen-wiki-seiten) ausgewiesen.

## 1. Projektziel und Systemgrenzen

### 1.1 Projektziel

Ziel ist ein verteiltes, persistentes und sicheres Echtzeit-Chat-System mit clientseitiger Ende-zu-Ende-Verschlüsselung (E2EE). Mehrere Gateway- und Worker-Instanzen sollen Client-Verbindungen und Nachrichtenverarbeitung horizontal skalieren können. Der Ausfall eines einzelnen Anwendungsknotens soll den gesamten Chat-Dienst nicht unterbrechen, sofern die gemeinsam genutzte Infrastruktur verfügbar bleibt.

Das System soll:

- authentifizierte Einzel- und Gruppenchats ermöglichen;
- Nachrichten ohne wiederholtes Polling in Echtzeit zustellen;
- Nachrichten und Raumdaten dauerhaft speichern;
- Offline-Synchronisation aus der persistenten Historie ermöglichen;
- private Schlüssel und Klartextnachrichten auf den Endgeräten belassen;
- die Verarbeitung über mehrere Gateway- und Worker-Instanzen verteilen;
- reproduzierbar und mit klarer Zugriffstrennung betrieben werden können.

### 1.2 Systemgrenze

| Bestandteil | Aufgabe innerhalb des Systems |
|---|---|
| Webclient beziehungsweise Mobile Client | Benutzeroberfläche, lokale Schlüsselverwaltung, Verschlüsselung, Entschlüsselung, Signierung und WebSocket-Kommunikation |
| Traefik | Öffentlicher Einstiegspunkt, TLS-Terminierung, Reverse Proxy und Load Balancing für die Gateway-Instanzen |
| Chat-Gateway | HTTP-API, WebSocket-Verbindungen, Tokenprüfung, fachliche Vorprüfung und Veröffentlichung akzeptierter Nachrichten an RabbitMQ |
| Keycloak | Identity Provider für Anmeldung, Benutzeridentität, Passwörter, Rollen und Sitzungsverwaltung über OpenID Connect |
| User & Directory Service | Chat-Profile, Benutzersuche und Verwaltung der öffentlichen E2EE-Schlüssel |
| Group & Room Service | Räume, Mitgliedschaften, Rollen, Berechtigungen und Zuordnung der Chat-Teilnehmer |
| RabbitMQ | Topic-Exchange `chat_events`, permanente Persistenz-Queue, temporäre Gateway-Bindings sowie Pufferung und Fehlerbehandlung |
| Storage Worker | Validierte Nachrichten aus `storage.queue` übernehmen und in PostgreSQL persistieren |
| PostgreSQL-Anwendungsdatenbank | Fachliche Source of Truth für Profile, Räume, Mitgliedschaften, Schlüsselumschläge und verschlüsselte Nachrichten |
| Keycloak-Datenbank beziehungsweise getrenntes Schema | Dauerhafte Identitäts- und Authentifizierungsdaten; nicht Teil des Anwendungsschemas |
| Redis | Presence und kurzlebige Einmal-Tickets für die WebSocket-Authentifizierung |
| Docker-Compose- und Netzwerkumgebung | Reproduzierbarer Betrieb, Persistenz über Volumes und Zugriffstrennung zwischen Komponenten |

Traefik und Chat-Gateway sind in dieser Baseline getrennte Komponenten. Das Gateway ist für die Anwendungsschnittstellen und WebSockets zuständig; Traefik übernimmt den vorgeschalteten Netzwerkzugang. Ein eigener, passwortspeichernder Auth Service und Redis als primärer Authentifizierungs-Session-Store gehören nicht zur Zielbaseline.

Für die Zustellung bindet sich jedes Gateway temporär an die Routing-Schlüssel der aktuell verbundenen Benutzer beziehungsweise Gruppen. Der bisher in einigen Wiki-Seiten beschriebene Delivery Worker mit Redis-Gateway-Routing gehört nicht zum PoC-Zielpfad und muss dort entfernt oder ausdrücklich als spätere Alternative gekennzeichnet werden.

### 1.3 Nicht Bestandteil dieser Version

Nicht Bestandteil des aktuellen Projektumfangs sind:

- Sprach- und Videoanrufe;
- Dateisynchronisation und Dateispeicher;
- föderierte Server-zu-Server-Kommunikation;
- ein vollständiger Signal-Protokollstandard einschließlich aller Eigenschaften wie Forward Secrecy und Post-Compromise Security;
- konkrete Zielwerte für Latenz, Durchsatz, gleichzeitige Verbindungen und Verfügbarkeit;
- ein vollständiges Administrations- oder Moderationskonzept;
- Multi-Device-E2EE und Schlüsselwiederherstellung. Der PoC verwendet strikt ein Gerät pro Benutzer. Wird der Browser-Speicher gelöscht oder das Gerät verloren, sind die alten verschlüsselten Chats nicht wiederherstellbar; der Benutzer benötigt ein neues Schlüsselpaar.

Die zuletzt genannten Punkte sind entweder bewusst außerhalb des MVP-Umfangs oder als offene Entscheidungen in Abschnitt 9 zu behandeln. Sie dürfen nicht stillschweigend durch die Implementierung festgelegt werden.

### 1.4 Anforderungen an die Formulierung

Eine verbindliche Anforderung verwendet das Verb **muss** und besitzt:

1. eine eindeutige ID;
2. eine normative Aussage;
3. einen Architektur- oder Komponentenbezug;
4. ein überprüfbares Akzeptanzkriterium;
5. eine fachliche oder technische Begründung.

Diese Struktur orientiert sich an den Qualitätsmerkmalen der ISO/IEC/IEEE 29148 für Requirements Engineering [R1].

## 2. Funktionale Anforderungen

### FA-01 Echtzeitkommunikation über WebSockets

**Anforderung:** Das System muss zwischen einem authentifizierten Client und dem Chat-Gateway eine persistente, bidirektionale WebSocket-Verbindung aufbauen und aufrechterhalten. Über diese Verbindung müssen verschlüsselte Chatnachrichten und Presence-relevante Statusänderungen übertragen werden können.

**Architekturbezug:** Client, Traefik, Chat-Gateway und WebSocket-Schicht.

**Akzeptanzkriterium:** Zwei authentifizierte Clients können gleichzeitig verbunden sein. Eine gültige Nachricht von Client A wird ohne wiederholtes Abrufen an den online verbundenen Client B weitergeleitet.

**Begründung:** RFC 6455 spezifiziert WebSockets als bidirektionales Kommunikationsprotokoll zwischen Client und Server [R2].

### FA-02 Zentraler Einstiegspunkt und dynamisches Routing

**Anforderung:** Das System muss eingehende HTTP- und WebSocket-Verbindungen über Traefik an verfügbare Chat-Gateway-Instanzen weiterleiten. Mehrere Gateway-Instanzen müssen parallel betrieben werden können, ohne dass der Client interne Adressen kennen muss.

**Architekturbezug:** Traefik und Chat-Gateway.

**Akzeptanzkriterium:** Der Client verwendet ausschließlich den öffentlichen Einstiegspunkt. Werden mehrere Gateway-Instanzen gestartet, können neue Verbindungen auf verfügbare Instanzen verteilt werden.

**Begründung:** Reverse Proxy und Router reduzieren die direkte Kopplung zwischen Client und konkreter Anwendungsknoteninstanz [R3].

### FA-03 Authentifizierung und Identitätszuordnung

**Anforderung:** Das System muss Benutzer über Keycloak und OpenID Connect authentifizieren. Ein browserbasierter öffentlicher Client muss den OAuth-2.0-Authorization-Code-Flow mit PKCE verwenden und darf kein dauerhaftes Client-Geheimnis enthalten. Das Chat-Gateway muss die von Keycloak ausgestellte Identität und die Gültigkeit des Zugriffstokens vor geschützten HTTP- und WebSocket-Operationen prüfen.

Für den Aufbau einer WebSocket-Verbindung muss der Client zunächst per HTTP-POST auf `/api/ws-ticket` ein kurzlebiges Ticket anfordern. Das Gateway muss dabei das OIDC-Zugriffstoken prüfen, ein kryptografisch zufälliges Ticket erzeugen, es in Redis mit einer TTL von 30 Sekunden speichern und dem Client zurückgeben. Beim WebSocket-Handshake darf nur dieses Ticket als URL-Parameter verwendet werden. Das Gateway muss das Ticket nach erfolgreicher Prüfung sofort löschen und darf ein bereits verwendetes oder abgelaufenes Ticket nicht akzeptieren.

**Architekturbezug:** Client, Keycloak, Traefik, Chat-Gateway und User & Directory Service.

**Akzeptanzkriterium:** Eine gültige Identität ermöglicht eine autorisierte Anfrage. Ein fehlendes, ungültiges oder abgelaufenes Token wird abgewiesen. Ein gültiges WebSocket-Ticket kann genau einmal innerhalb von 30 Sekunden verwendet werden. Im Anwendungsschema und in den selbst entwickelten Services werden keine Passwörter gespeichert.

**Begründung:** OpenID Connect definiert eine standardisierte Identitätsschicht über OAuth 2.0 [R4]. Die Trennung von Identity Provider und Anwendungsschema entspricht der Datenhaltungsentscheidung für Keycloak [R5].

### FA-04 Benutzerverzeichnis und Public-Key-Verteilung

**Anforderung:** Der User & Directory Service muss Chat-Profile verwalten, eine Suche nach registrierten Benutzernamen ermöglichen und die gültige Version des öffentlichen E2EE-Schlüssels eines Benutzers ausliefern. Öffentliche Schlüssel müssen mit einer eindeutigen Identität, einem Fingerprint und einem Status beziehungsweise Gültigkeitszeitraum verknüpft werden.

**Architekturbezug:** User & Directory Service und PostgreSQL.

**Akzeptanzkriterium:** Ein authentifizierter Client kann einen Benutzer suchen, dessen öffentlichen Schlüssel abrufen und diesen eindeutig einem Chat-Teilnehmer zuordnen. Ein ungültiger oder widerrufener Schlüssel wird nicht als aktueller Schlüssel ausgegeben.

**Begründung:** Asynchrone E2EE-Kommunikation benötigt eine Möglichkeit, öffentliches Schlüsselmaterial vor dem Nachrichtenaustausch abzurufen [R7].

### FA-05 Räume, Mitgliedschaften und Berechtigungen

**Anforderung:** Der Group & Room Service muss Einzel- und Gruppenräume, Raum-Metadaten, Mitgliedschaften und Rollen verwalten. Nur berechtigte Mitglieder dürfen Raumdaten, für sie bestimmte Schlüsselumschläge oder die Nachrichtenhistorie abrufen beziehungsweise Nachrichten in einem Raum veröffentlichen.

**Architekturbezug:** Group & Room Service, User & Directory Service und PostgreSQL.

**Akzeptanzkriterium:** Ein berechtigtes Mitglied kann einen zulässigen Raum verwenden. Ein nicht berechtigter Benutzer kann weder Raumdaten noch Schlüsselumschläge oder Nachrichtenhistorie lesen und keine Nachricht für den Raum veröffentlichen.

**Begründung:** Fachliche Mitgliedschafts- und Berechtigungsprüfung ergänzt die kryptografische Signaturprüfung und muss unabhängig von ihr überprüfbar sein [R1].

### FA-06 Clientseitige Ende-zu-Ende-Verschlüsselung

**Anforderung:** Der Client muss die hybride Verschlüsselung mit der Web Crypto API ausführen. Für jede Nachricht muss der Client einen neuen 256-Bit-AES-GCM-Schlüssel erzeugen, den Nachrichtentext damit verschlüsseln und den AES-Schlüssel mit dem öffentlichen Schlüssel jedes berechtigten Empfängers verschlüsseln. Der Client muss Nachrichten vor dem Verlassen des Endgeräts verschlüsseln.

Der PoC verwendet ein Single-Device-Modell. Das asymmetrische Schlüsselpaar muss im Browser mit `generateKey()` erzeugt und der private Schlüssel als nicht exportierbarer Schlüssel in IndexedDB gespeichert werden. Der öffentliche Schlüssel wird im Benutzerverzeichnis registriert. Eine Wiederherstellung privater Schlüssel oder eine Entschlüsselung alter Nachrichten nach Verlust des Browser-Speichers ist nicht vorgesehen.

Als zulässige Web-Crypto-Profile gelten RSA-OAEP mit 2048 Bit oder eine auf `secp256r1` basierende ECDH-Schlüsselableitung für die asymmetrische Schlüsselverarbeitung sowie RSA-PSS oder ECDSA für Signaturen. AES-GCM mit 256 Bit und ein neuer symmetrischer Schlüssel pro Nachricht sind verbindlich. Die Auswahl einer einzigen Profilkombination und die genaue Kodierung bleiben als letzte Kryptografieentscheidung in Abschnitt 9 dokumentiert.

**Architekturbezug:** Client, User & Directory Service, Group & Room Service und PostgreSQL.

**Akzeptanzkriterium:** Gateway, RabbitMQ, Worker und Datenbanken können ausschließlich verschlüsselte Payloads verarbeiten. Private Schlüssel, Klartextnachrichten und unverschlüsselte AES-Schlüssel verlassen den Client nicht. Ein berechtigter Client kann eine für ihn bestimmte Nachricht lokal entschlüsseln.

**Begründung:** Die Ende-zu-Ende-Grenze und der Schutz kryptografischer Schlüssel entsprechen den OWASP-Empfehlungen und den grundlegenden Prinzipien der Signal-Spezifikationen [R6, R7]. Die Web Crypto API stellt die benötigten Operationen im Browser bereit; der PoC übernimmt bewusst nicht den vollständigen Signal-Protokollumfang.

### FA-07 Signaturprüfung und Integrität

**Anforderung:** Der Client muss mindestens `messageId`, `senderId`, `targetId`, `timestamp`, den verschlüsselten AES-Schlüssel, den IV und den Ciphertext in einer digitalen Signatur binden. Das Chat-Gateway muss die Signatur mit dem für den authentifizierten Sender gültigen öffentlichen Schlüssel prüfen, bevor die Nachricht an RabbitMQ veröffentlicht wird.

**Architekturbezug:** Client, User & Directory Service, Chat-Gateway und Group & Room Service.

**Akzeptanzkriterium:** Eine gültige Signatur führt zur Annahme der Nachricht. Eine Änderung eines signierten Feldes oder der Signatur führt zur Ablehnung; die Nachricht wird weder gespeichert noch zugestellt.

**Begründung:** Signaturen ergänzen die Verschlüsselung um Authentizität und Integrität. Die Signaturbindung muss die fachliche Raumzuordnung einschließen [R8]. Die kanonische Bytekodierung und die vollständige Liste der signierten Metadaten sind in der Kryptografieentscheidung festzulegen.

### FA-08 Asynchrone Nachrichtenverarbeitung über RabbitMQ

**Anforderung:** Das Chat-Gateway muss eine akzeptierte verschlüsselte Nachricht an den Topic-Exchange `chat_events` veröffentlichen. Für private Nachrichten muss der Routing-Schlüssel dem Muster `msg.private.<empfängerId>` und für Gruppennachrichten dem Muster `msg.group.<gruppeId>` folgen.

Der Storage Worker muss eine permanente Queue `storage.queue` besitzen, die auf `msg.#` gebunden ist und jede Nachricht zur Persistenz erhält. Gateways müssen für aktuell verbundene Benutzer beziehungsweise Gruppen temporäre Queues oder Bindings an die jeweils benötigten Routing-Schlüssel anlegen. Ein separater Delivery Worker und eine permanente `delivery.queue` sind im PoC nicht erforderlich.

**Architekturbezug:** Chat-Gateway, RabbitMQ, Storage Worker und die temporären Gateway-Queues.

**Akzeptanzkriterium:** Eine akzeptierte Nachricht wird in `storage.queue` zur Persistenz bereitgestellt und bei einem online verbundenen passenden Gateway über dessen temporäres Binding zugestellt. Der Persistenzpfad bleibt unabhängig davon bestehen, ob ein passendes Gateway-Binding existiert.

**Begründung:** RabbitMQ unterstützt Topic-Routing, Publish/Subscribe und konkurrierende Consumer. Der zentrale Topic-Exchange entkoppelt Client, Gateway und Storage Worker; temporäre Gateway-Bindings bilden den Echtzeit-Zustellpfad [R9].

### FA-09 Persistente Speicherung, Idempotenz und Fehlerpfad

**Anforderung:** Der Storage Worker muss Nachrichten aus `storage.queue` in PostgreSQL speichern. Der JSON-Vertrag muss mindestens `messageId`, `senderId`, `targetId`, `timestamp`, `payload.encryptedKey`, `payload.iv`, `payload.ciphertext` und `payload.signature` enthalten. Die Nachrichten-ID muss als Idempotenzschlüssel dienen. Eine RabbitMQ-Nachricht darf erst nach erfolgreichem Datenbank-Commit bestätigt werden.

Bei einem Datenbank- oder Worker-Fehler muss der Persistenzpfad höchstens drei Verarbeitungsversuche durchführen. Nach dem dritten fehlgeschlagenen Versuch darf die Nachricht nicht still verworfen werden, sondern muss in die Dead-Letter-Queue `chat_dlq_storage` weitergeleitet werden.

**Architekturbezug:** Storage Worker, RabbitMQ und PostgreSQL.

**Akzeptanzkriterium:** Ein wiederholter Zustellversuch erzeugt höchstens einen Datensatz für dieselbe Nachrichten-ID. Ein Datenbankfehler führt nicht zu einer falschen Persistenzbestätigung. Nach drei fehlgeschlagenen Versuchen liegt die Nachricht nachvollziehbar in `chat_dlq_storage`.

**Begründung:** Consumer-Acknowledgements, Publisher Confirms, idempotente Consumer und Dead-Letter-Exchanges bilden die technische Grundlage des Fehlerpfads [R10]. PostgreSQL unterstützt die Wiederherstellung bestätigter Transaktionen über Write-Ahead Logging [R12].

### FA-10 Echtzeit-Zustellung und Offline-Synchronisation

**Anforderung:** Ein Chat-Gateway muss für jeden aktuell verbundenen Benutzer beziehungsweise jede aktuell verbundene Gruppe ein temporäres Binding an die passenden Routing-Schlüssel des Topic-Exchanges `chat_events` unterhalten. Ein passendes Gateway muss den verschlüsselten Payload über die aktive WebSocket-Verbindung an den Empfänger weiterleiten.

Ist der Empfänger offline oder existiert kein passendes Gateway-Binding, muss der Client die verpassten Nachrichten nach der nächsten erfolgreichen Anmeldung aus der persistenten PostgreSQL-Historie nachladen können. Temporäre Gateway-Queues dürfen nicht die einzige dauerhafte Kopie einer Nachricht sein.

**Architekturbezug:** RabbitMQ, temporäre Gateway-Queues, Chat-Gateway, WebSocket und PostgreSQL.

**Akzeptanzkriterium:** Ein online verbundener Empfänger erhält die Nachricht über WebSocket. Ein während des Sendens offline geschalteter Empfänger kann dieselbe Nachricht nach der Wiederanmeldung aus PostgreSQL nachladen und lokal entschlüsseln.

**Begründung:** Temporäre Queues und Bindings bilden den Echtzeitpfad; die PostgreSQL-Historie bildet unabhängig davon die dauerhafte Quelle für Offline-Synchronisation.

### FA-11 Online- und Offline-Status

**Anforderung:** Das System muss beim erfolgreichen Aufbau und beim Beenden einer authentifizierten Verbindung Presence-Ereignisse verarbeiten. Der aktuelle Status eines Benutzers muss mit einer TTL-gestützten Laufzeitinformation in Redis verwaltet und über den User & Directory Service für berechtigte Benutzer abrufbar gemacht werden.

**Architekturbezug:** Client, Chat-Gateway, Redis und User & Directory Service.

**Akzeptanzkriterium:** Ein berechtigter Benutzer kann den aktuellen Status eines Kontakts abrufen. Wird eine Verbindung beendet oder läuft ihre Presence-TTL ab, wird der Benutzer nach der vorgesehenen Statusverarbeitung als offline behandelt.

**Begründung:** Presence ist ein rekonstruierbarer Laufzeitzustand und muss von der dauerhaften Nachrichtenhistorie getrennt bleiben [R11].

### FA-12 Horizontale Skalierung und begrenzte Ausfallsicherheit

**Anforderung:** Das System muss mehrere Chat-Gateway- und Storage-Worker-Instanzen parallel ausführen können. Mehrere Storage Worker müssen sich `storage.queue` nach dem Competing-Consumers-Muster teilen können. Die Verarbeitung darf nicht von einer lokalen In-Memory-Nachrichtenliste einer einzelnen Instanz abhängen.

**Akzeptanzkriterium:** Werden zusätzliche Worker gestartet, werden neue Nachrichten weiterhin verarbeitet und auf verfügbare Worker verteilt. Der Ausfall einer einzelnen Gateway- oder Worker-Instanz führt bei verfügbarer geteilter Infrastruktur nicht zum vollständigen Ausfall des Chat-Dienstes.

**Begründung:** Work Queues und konkurrierende Consumer erlauben die Verteilung von Aufgaben auf mehrere Instanzen [R9]. Die Anforderung beseitigt nicht automatisch Single Points of Failure in RabbitMQ, Redis, PostgreSQL, Traefik oder Keycloak.

### FA-13 Containerisierte und reproduzierbare Bereitstellung

**Anforderung:** Die für den Projektumfang erforderlichen Komponenten müssen über eine zentrale Docker-Compose-Konfiguration reproduzierbar gestartet werden können. Die Umgebung muss mindestens Traefik, Chat-Gateway, Keycloak einschließlich persistenter Datenbankanbindung, User Directory Service, Group & Room Service, Storage Worker, RabbitMQ, Redis und die PostgreSQL-Anwendungsdatenbank berücksichtigen. Ein separater Delivery Worker ist für den PoC nicht erforderlich.

Konfigurationen und Zugangsdaten müssen über externe Konfiguration beziehungsweise Umgebungsvariablen eingebunden werden. Persistente Daten müssen über Volumes oder eine gleichwertige dauerhafte Speicherlösung erhalten bleiben. Die Netzwerke müssen den Zugriff zwischen öffentlichen, internen und datenhaltigen Komponenten trennen.

**Akzeptanzkriterium:** Ein dokumentierter Compose-Start fährt die Baseline-Komponenten in den vorgesehenen Netzwerken hoch. Ein Neustart der Anwendungskomponenten löscht keine erfolgreich gespeicherten Chatdaten.

**Begründung:** Docker Compose unterstützt deklarative Multi-Container-Anwendungen, Netzwerke, Volumes und externe Konfiguration [R13].

## 3. Nicht-funktionale Anforderungen

### NFA-01 Vertraulichkeit und E2EE-Grenze

Der Serververbund darf keinen privaten Schlüssel und keinen Klartext einer Chatnachricht benötigen. Gateway, Message Broker, Worker und Datenbanken müssen mit verschlüsselten Payloads arbeiten. Raum-, Empfänger- und Zeitmetadaten können für Routing und Persistenz sichtbar sein; E2EE wird daher nicht als vollständige Metadatenvertraulichkeit verstanden.

**Nachweis:** End-to-End-Test mit mindestens zwei Clients, Prüfung der gespeicherten Datensätze und Negativtest gegen eine serverseitige Klartextverarbeitung.

### NFA-02 Authentizität und Integrität

Das System muss vor der Veröffentlichung einer Nachricht die Identität des Senders, seine Raum-Berechtigung und die kryptografische Integrität des signierten Payloads prüfen. Manipulierte Nachrichten müssen deterministisch abgewiesen werden.

**Nachweis:** Änderung von Nachrichten-ID, Raum-ID, Ciphertext oder Signatur führt zu einer Ablehnung und zu keiner Speicherung oder Zustellung.

### NFA-03 Transport- und Identitätssicherheit

Externe HTTP- und WebSocket-Kommunikation muss über TLS erfolgen. OIDC-Zugriffstokens müssen serverseitig validiert, zeitlich begrenzt und gegen unnötige Offenlegung geschützt werden. OIDC-Zugriffstokens, Zugangsdaten, private Schlüssel und Klartextnachrichten dürfen weder in URLs noch in Anwendungslogs erscheinen. Das kurzlebige WebSocket-Ticket ist die einzige zulässige URL-Information beim WebSocket-Handshake und muss zufällig, 30 Sekunden gültig und einmalig verwendbar sein.

**Nachweis:** Security-Tests mit fehlendem, abgelaufenem oder manipuliertem Token, ungültiger WebSocket-Authentifizierung, nicht geschütztem Transport und Log-Prüfung.

### NFA-04 Persistenz und Wiederherstellbarkeit

Erfolgreich gespeicherte Nachrichten, Raumdaten und verschlüsseltes Schlüsselmaterial müssen einen Prozessneustart überstehen. Fehler bei der Speicherung dürfen nicht unbemerkt zu Datenverlust oder einer falschen Erfolgsmeldung führen. Backup, Restore und DLQ-Wiederverarbeitung müssen dokumentiert und testbar sein.

**Nachweis:** Neustart von Anwendung und Datenbank nach erfolgreicher Speicherung, absichtlich fehlschlagende Speicherung, Prüfung der DLQ und Wiederherstellung eines Backups in einer leeren Umgebung.

### NFA-05 Teilweise Ausfallsicherheit

Der Ausfall eines einzelnen Gateway- oder Worker-Knotens darf bei verfügbarer geteilter Infrastruktur nicht zum vollständigen Ausfall des Chat-Dienstes führen. Ein Client muss eine unterbrochene Verbindung erneut aufbauen können. Nicht zugestellte Nachrichten müssen über die persistente Historie wiederherstellbar sein.

Für RabbitMQ, Redis, PostgreSQL, Traefik und Keycloak wird in dieser Baseline noch keine Hochverfügbarkeitsgarantie behauptet.

### NFA-06 Horizontale Skalierbarkeit

Gateway- und Storage-Worker müssen unabhängig voneinander vervielfacht werden können. Temporäre Gateway-Bindings dürfen an die jeweilige Gateway-Instanz gebunden sein; die dauerhafte Nachrichtenverarbeitung darf nicht an eine einzelne Prozessinstanz gebunden sein.

**Nachweis:** Last- und Integrationstest mit mehreren Gateway- und Storage-Worker-Instanzen sowie Prüfung der gemeinsamen Persistenz-Queue und temporären Gateway-Bindings.

### NFA-07 Echtzeitverhalten

Die Architektur muss interaktive Kommunikation ohne wiederholtes Polling ermöglichen. Verbindliche Zielwerte für Latenz, Durchsatz und gleichzeitige Verbindungen werden erst nach Festlegung der Projektziele als messbare Qualitätsziele aufgenommen. Ohne solche Zielwerte werden keine Aussagen wie „verzögerungsfrei“ oder „perfekt parallelisiert“ getroffen.

**Nachweis:** Performance-Test gegen die noch festzulegenden Zielwerte.

### NFA-08 Wartbarkeit und Reproduzierbarkeit

Die Komponenten müssen modular getrennt, über dokumentierte Schnittstellen verbunden und reproduzierbar containerisiert sein. Umgebungsabhängige Konfiguration darf nicht fest im Quellcode eingebettet werden. Datenbankschema und Schnittstellenänderungen müssen versioniert und nachvollziehbar sein.

**Nachweis:** Compose-Start in einer sauberen Umgebung, statische Konfigurationsprüfung, Migrationstest und unabhängiger Neustart einzelner Worker.

### NFA-09 Datenminimierung und Zugriffstrennung

Das System muss Identitätsdaten, fachliche Anwendungsdaten und Laufzeitdaten logisch trennen. Passwörter müssen ausschließlich durch Keycloak verwaltet werden; private E2EE-Schlüssel dürfen nicht serverseitig gespeichert werden. Services dürfen nur die Datenbank- und Netzwerkzugriffe erhalten, die sie für ihre Aufgabe benötigen. Logs dürfen keine sensiblen Payloads enthalten.

**Nachweis:** Prüfung von Datenbankfeldern, Rollen und Credentials, Container-Netzwerken sowie Serverlogs [R6, R15].

### NFA-10 Testbarkeit und Qualitätsziel

Die geschäftskritischen Funktionen für Identität, Verschlüsselung, Signaturprüfung, Berechtigungen, Routing, Persistenz und Fehlerbehandlung müssen durch Unit-, Integrations- und End-to-End-Tests abgedeckt werden. Das Testkonzept definiert dafür als Projektqualitätsziel mindestens 80 Prozent Statement- und Branch-Coverage, gemessen mit einer einheitlichen Coverage-Metrik.

**Nachweis:** CI-Lauf mit Coverage-Bericht, Integrationstests mit RabbitMQ, Redis, PostgreSQL und Keycloak sowie E2E-Szenarien mit mindestens zwei Clients.

## 4. Sicherheits- und Datenschutzanforderungen

Die folgenden Regeln konkretisieren die Sicherheitsgrenze der Baseline:

1. Private E2EE-Schlüssel dürfen das Endgerät nicht verlassen.
2. Klartextnachrichten dürfen nicht an Traefik, Gateway, Broker, Worker oder Datenbank gesendet werden.
3. Passwörter dürfen nicht im Anwendungsschema gespeichert werden; die Identitätsverwaltung liegt bei Keycloak.
4. Eine Nachricht darf nur nach erfolgreicher Token-, Mitgliedschafts- und Signaturprüfung veröffentlicht werden.
5. Signaturen müssen mindestens `messageId`, `senderId`, `targetId`, `timestamp`, den verschlüsselten AES-Schlüssel, den IV und den Ciphertext binden.
6. TLS muss für externe HTTP- und WebSocket-Kommunikation verwendet werden.
7. Fehlgeschlagene Autorisierung darf keine Information über geschützte Nachrichteninhalte preisgeben.
8. Logs dürfen keine Passwörter, privaten Schlüssel, Klartexte oder vollständigen Zugriffstokens enthalten.
9. Verschlüsselte Daten, Schlüsselmetadaten und Zugriffsberechtigungen müssen logisch getrennt verwaltet werden.
10. Für den PoC gelten Web Crypto API, AES-GCM mit 256 Bit und das Single-Device-Modell. Die konkrete Kombination aus RSA-OAEP beziehungsweise ECDH sowie RSA-PSS beziehungsweise ECDSA muss vor der Implementierung verbindlich ausgewählt und dokumentiert werden.

TLS schützt den Transportkanal, ersetzt aber keine Ende-zu-Ende-Verschlüsselung. E2EE schützt den Nachrichteninhalt auch vor vermittelnden Servern; sie schützt nicht automatisch alle Metadaten [R6, R14].

## 5. Daten- und Schnittstellenbaseline

### 5.1 Logische Datenobjekte

Die nachfolgenden logischen Objekte bilden die gemeinsame Grundlage für [Datenhaltung](Datenhaltung), Services und Diagramme:

| Objekt | Mindestinhalt | Autoritative Ablage |
|---|---|---|
| Benutzerprofil | interne `user_id`, Keycloak-Referenz, Benutzername, Anzeigename, Zeitstempel | PostgreSQL |
| Öffentlicher Schlüssel | `key_id`, Benutzerbezug, Algorithmus beziehungsweise Protokollversion, Schlüsselmaterial, Fingerprint, Status, Gültigkeitsdaten | PostgreSQL |
| Raum | `room_id`, Raumtyp, Name, Ersteller, Zeitstempel | PostgreSQL |
| Mitgliedschaft | Raum, Benutzer, Rolle, Beitritts- und Austrittszeit | PostgreSQL |
| Nachrichten-Schlüsselumschlag | `messageId`, Empfänger beziehungsweise Ziel, verschlüsselter AES-Schlüssel, Verfahren und Zeitstempel | PostgreSQL |
| Nachricht | `messageId`, `senderId`, `targetId`, `timestamp`, verschlüsselter AES-Schlüssel, IV, Ciphertext und Signatur | PostgreSQL |
| Zustell- oder Lesestatus | Nachricht, Empfänger, Status, Zeitstempel | optional PostgreSQL; Umfang noch zu entscheiden |
| Presence | Benutzer, Status und Ablaufzeit | Redis mit TTL |
| WebSocket-Ticket | zufälliges Einmal-Ticket, Benutzerreferenz und Ablaufzeit | Redis mit TTL |

Die Datenhaltung speichert keine Passwörter, privaten Schlüssel, Klartexte oder unverschlüsselten AES-Schlüssel. Das Datenformat muss den verschlüsselten AES-Schlüssel zusammen mit IV und Ciphertext enthalten. `stored_seq` kann als Cursor für die Historienabfrage verwendet werden; es bezeichnet die Reihenfolge erfolgreicher Speicherung und ist keine Garantie für eine globale fachliche Nachrichtenreihenfolge.

### 5.2 Nachrichten- und Queue-Vertrag

Der verbindliche PoC-Vertrag verwendet den Topic-Exchange `chat_events` und folgende Routing-Schlüssel:

- `msg.private.<empfängerId>` für private Nachrichten;
- `msg.group.<gruppeId>` für Gruppennachrichten;
- `storage.queue` als permanente Queue mit Binding auf `msg.#`;
- temporäre Gateway-Queues oder Bindings für aktuell verbundene Benutzer beziehungsweise Gruppen;
- `chat_dlq_storage` als Dead-Letter-Queue nach drei fehlgeschlagenen Persistenzversuchen.

Der Nachrichtenkörper verwendet mindestens folgende JSON-Struktur:

```json
{
  "messageId": "uuid-v4",
  "senderId": "user-123",
  "targetId": "user-456-or-group-789",
  "timestamp": "2026-07-23T12:00:00Z",
  "payload": {
    "encryptedKey": "base64...",
    "iv": "base64...",
    "ciphertext": "base64...",
    "signature": "base64..."
  }
}
```

`targetId` bezeichnet bei privaten Nachrichten den Empfänger und bei Gruppennachrichten die Gruppe. Der Vertrag darf keinen Klartext und keine privaten Schlüssel enthalten. Die Signatur muss die für die Integritätsprüfung relevanten Felder in einer dokumentierten kanonischen Darstellung binden.

## 6. Literaturgestützte Begründung und Traceability

| Begründung | Zugeordnete Anforderungen | Quelle |
|---|---|---|
| Anforderungen müssen eindeutig, prüfbar und nachvollziehbar sein. | alle FA und NFA | [R1] |
| WebSockets ermöglichen bidirektionale Echtzeitkommunikation. | FA-01, NFA-07 | [R2] |
| Reverse Proxy und Router entkoppeln öffentliche Zugriffe von Gateway-Instanzen. | FA-02, FA-12, FA-13 | [R3] |
| OpenID Connect standardisiert die Übertragung einer Benutzeridentität. | FA-03, NFA-03 | [R4] |
| Identity-Datenbank und Anwendungsdatenbank werden getrennt betrieben. | FA-03, FA-13, NFA-09 | [R5] |
| Schlüssel müssen geschützt und sensible Daten minimiert werden. | FA-04, FA-06, NFA-01, NFA-09 | [R6] |
| Öffentliche Schlüssel können für asynchrone E2EE-Kommunikation verteilt werden. | FA-04, FA-06 | [R7] |
| Signaturen sichern Authentizität und Integrität des Nachrichteninhalts. | FA-07, NFA-02 | [R8] |
| Publish/Subscribe, Routing und konkurrierende Consumer entkoppeln Verarbeitungspfade. | FA-08, FA-12 | [R9] |
| Acknowledgements, Idempotenz und Dead-Letter-Queues begrenzen Fehlerfolgen. | FA-09, NFA-04 | [R10] |
| Kurzlebige Routing- und Ticketdaten dürfen nicht die dauerhafte Nachrichtenquelle ersetzen. | FA-03, FA-10, FA-11 | [R11] |
| WAL unterstützt die Wiederherstellung bestätigter PostgreSQL-Transaktionen. | FA-09, NFA-04 | [R12] |
| Docker Compose beschreibt reproduzierbare Multi-Container-Umgebungen. | FA-13, NFA-08 | [R13] |
| TLS schützt den Transportkanal, ersetzt aber kein E2EE. | NFA-01, NFA-03 | [R14] |
| Datenminimierung, Zweckbindung und angemessene Schutzmaßnahmen sind Datenschutzgrundsätze. | NFA-09 | [R15] |
| Web Crypto API und aktuelle Kryptografie-Leitlinien unterstützen AES-GCM, RSA-OAEP, RSA-PSS, ECDH und ECDSA, wählen aber keine projektspezifische Suite aus. | FA-06, FA-07, O-01 | [R16, R17, R18, R19] |
| RabbitMQ bewahrt Reihenfolge nur unter bestimmten Queue-, Producer- und Consumer-Bedingungen; verteilte Systeme benötigen für fachliche Ordnung eine explizite Semantik. | FA-08, FA-10, O-02 | [R20, R21] |
| RPO und RTO sind organisations- und geschäftsabhängige Wiederherstellungsziele. | NFA-04, NFA-05, O-03 | [R22] |
| Read Receipts besitzen neben ihrem Nutzwert auch Datenschutz- und Belastungsrisiken. | O-06 | [R23, R24] |

## 7. Akzeptanz- und Testszenarien

| ID | Szenario | Erwartetes Ergebnis | Bezug |
|---|---|---|---|
| AT-01 | Benutzer meldet sich über Keycloak an. | Der Client erhält eine gültige OIDC-Identität; das Gateway akzeptiert ein gültiges Token. | FA-03, NFA-03 |
| AT-02 | Anfrage mit fehlendem, manipuliertem oder abgelaufenem Token. | Das Gateway verweigert den Zugriff; es werden keine geschützten Daten preisgegeben. | FA-03, NFA-03 |
| AT-03 | Zwei Benutzer bauen WebSocket-Verbindungen auf. | Beide Clients fordern zunächst ein OIDC-validiertes Ticket an. Jedes Ticket kann genau einmal innerhalb von 30 Sekunden verwendet werden; beide Verbindungen sind bidirektional nutzbar. | FA-01, FA-03 |
| AT-04 | Benutzer A ruft den öffentlichen Schlüssel von Benutzer B ab und erstellt einen Raum. | Der Schlüssel ist eindeutig zugeordnet; die Mitgliedschaft wird gespeichert. Beim Senden einer Nachricht wird der neue AES-Schlüssel für das Ziel verschlüsselt. | FA-04, FA-05, FA-06 |
| AT-05 | Benutzer A sendet einen gültigen verschlüsselten und signierten Payload. | Mitgliedschaft und Signatur werden geprüft; RabbitMQ erhält die Nachricht. | FA-05, FA-07, FA-08 |
| AT-06 | Ein signiertes Nachrichtenfeld oder die Signatur wird manipuliert. | Die Nachricht wird abgewiesen, weder gespeichert noch zugestellt. | FA-07, NFA-02 |
| AT-07 | Storage Worker verarbeitet eine gültige Nachricht. | PostgreSQL enthält genau einen Datensatz; die RabbitMQ-Nachricht wird erst nach dem Commit bestätigt. | FA-09, NFA-04 |
| AT-08 | Eine Nachricht wird doppelt zugestellt. | Die Idempotenzprüfung verhindert einen doppelten fachlichen Datensatz. | FA-09 |
| AT-09 | Ein nicht behebbarer Speicherfehler tritt auf. | Es gibt keine falsche Persistenzbestätigung; nach drei fehlgeschlagenen Versuchen wird die Nachricht nachvollziehbar in `chat_dlq_storage` abgelegt. | FA-09, NFA-04 |
| AT-10 | Empfänger ist online und an einem anderen Gateway verbunden. | Das passende Gateway besitzt ein temporäres Binding auf den Routing-Schlüssel; der verschlüsselte Payload wird über WebSocket zugestellt. | FA-08, FA-10, FA-12 |
| AT-11 | Empfänger ist offline. | Die Nachricht bleibt in PostgreSQL verfügbar und wird nach der nächsten Anmeldung inkrementell nachgeladen. | FA-10, NFA-01 |
| AT-12 | Eine Gateway- oder Worker-Instanz fällt aus. | Andere Anwendungsknoten bleiben bei verfügbarer geteilter Infrastruktur funktionsfähig; der Client kann neu verbinden. | FA-12, NFA-05 |
| AT-13 | Ein Container wird neu gestartet. | Persistierte Raum- und Chatdaten bleiben erhalten. | FA-09, FA-13, NFA-04 |
| AT-14 | Zwei Clients führen einen vollständigen Chatdurchlauf aus. | Die Nachricht wird nur auf den Clients entschlüsselt; Server, Broker, Worker und Datenbank enthalten keinen Klartext. Der private Schlüssel bleibt als nicht exportierbarer Schlüssel im Browser-Speicher. | FA-06, NFA-01 |
| AT-15 | Ein Backup wird in einer leeren Umgebung wiederhergestellt. | Die fachlich erforderlichen Raum- und verschlüsselten Nachrichtendaten sind wieder verfügbar. | NFA-04 |
| AT-16 | Die CI-Pipeline führt die Tests aus. | Unit-, Integrations- und E2E-Tests laufen reproduzierbar; das definierte Coverage-Ziel wird berichtet. | NFA-10 |
| AT-17 | Der Browser-Speicher eines Benutzers wird gelöscht. | Der alte private Schlüssel ist nicht wiederherstellbar; der Benutzer muss ein neues Schlüsselpaar registrieren. | FA-06 |

Eine strikte globale Nachrichtenreihenfolge wird durch diese Anforderungen nicht garantiert. Falls das Projekt eine Reihenfolge benötigt, muss sie als eigene fachliche Garantie mit einem Verfahren und einem Testkriterium ergänzt werden.

## 8. Abgleich mit den übrigen Wiki-Seiten

Die folgende Bewertung bezieht sich auf den Stand nach dem letzten Commit `83a2a78` („Updated Datenhaltung (markdown)“). Die Anforderungen verwenden die neuere Keycloak/PostgreSQL-Zielrichtung als Baseline, damit nicht zwei konkurrierende Architekturvarianten gleichzeitig als Grundlage dienen.

| Wiki-Seite | Status | Abgleich und notwendige Folge |
|---|---|---|
| `Technologien-und-Programmiersprachen.md` | weitgehend synchron | Keycloak/OIDC, Traefik, RabbitMQ, Redis für Laufzeitdaten, PostgreSQL und clientseitige E2EE entsprechen dieser Baseline. WebSocket-Tickets, Web Crypto API und konkrete Algorithmen müssen ergänzt werden. |
| `Datenhaltung.md` | nicht synchron | PostgreSQL als Source of Truth passt, aber das Datenmodell beschreibt noch Gateway-Zuordnungen, Redis-Pub/Sub, Raumschlüssel und andere Felder statt des neuen Single-Device-Nachrichtenvertrags. `chat_events`, `storage.queue`, `chat_dlq_storage` und drei Retries müssen übernommen werden. |
| `Systemarchitektur.md` | nicht synchron | Die Seite beschreibt weiterhin einen eigenen Auth Service, Redis-Sessions, PostgreSQL/MongoDB als Alternative und einen Delivery Worker. Sie muss auf Keycloak/OIDC, WebSocket-Tickets, getrennte Traefik-/Gateway-Rollen, direkte Gateway-Bindings und PostgreSQL aktualisiert werden. |
| `Dockerumgebung.md` | nicht synchron | Keycloak, dessen Datenbankanbindung, Traefik und der Group & Room Service fehlen oder sind nicht passend integriert. Der Auth Service und der Delivery Worker müssen aus dem PoC-Pfad entfernt; Redis-Tickets und die temporären Gateway-Bindings müssen ergänzt werden. |
| `Testkonzept.md` | nicht synchron | Die Tests beziehen sich noch auf eigene Redis-Sessions und JWT-freie Authentifizierung. Sie müssen OIDC-Ticket-Tests, Web Crypto/E2EE, drei Persistenzversuche mit DLQ und temporäre Gateway-Bindings aufnehmen. |
| `Home.md` | teilweise synchron | Ziel und WebSockets passen grundsätzlich. RabbitMQ muss als verbindlicher Broker genannt werden; Redis und Kafka dürfen nicht gleichrangig als Alternativen erscheinen. E2EE, dauerhafte Persistenz und die getrennte Keycloak-Rolle sollten ergänzt werden. |
| `Stakeholder.md` | nicht beitragend | Die Seite enthält derzeit eine Literaturrecherche, aber keine Stakeholder, Ziele, Konflikte oder Prioritäten. Damit fehlt eine belastbare Quelle für fachliche Prioritäten. |
| `Use‐Case‐Diagramm.md` | nicht synchron | Die Seite enthält nur allgemeine Platzhalter. Anmeldung, Schlüsselverwaltung, Raumverwaltung, Nachricht senden, Offline-Synchronisation, Presence und Administration müssen an die Baseline angepasst werden. |
| `UML‐-und-Anforderungsdiagramme.md` | nicht beitragend | Die Seite enthält nur eine Liste geplanter Diagramme und Platzhalter. Die Diagramme müssen nach der Bestätigung der Komponenten- und Schnittstellennamen aus dieser Baseline erstellt werden. |
| `Probleme-bei-der-Umsetzung.md` | nicht beitragend | Die Datei enthält noch keinen verwertbaren Inhalt. Offene Entscheidungen, Risiken und Abweichungen sollten dort nach der Teamentscheidung dokumentiert werden. |

### 8.1 Ergebnis des Abgleichs

Die Anforderungen sind als **fachliche Baseline** strukturell geschlossen und können als Referenz für die Überarbeitung der übrigen Seiten dienen. Die übrige Dokumentation ist jedoch noch nicht synchronisiert. Besonders `Systemarchitektur.md`, `Dockerumgebung.md` und `Testkonzept.md` dürfen in ihrem aktuellen Zustand nicht als direkte Implementierungsvorlage verwendet werden.

Die empfohlene Reihenfolge für die weitere Dokumentation lautet:

1. Baseline und offene Entscheidungen aus Abschnitt 9 durch das Team bestätigen.
2. `Systemarchitektur.md` und `Dockerumgebung.md` auf diese Baseline umstellen.
3. `Testkonzept.md` und die Akzeptanztests auf OIDC-Tickets, Web Crypto, Offline-Synchronisation, drei Retries mit DLQ und temporäre Gateway-Bindings abstimmen.
4. Stakeholder, Use Cases sowie UML- und Anforderungsdiagramme aus der bestätigten Baseline ableiten.
5. Erst danach Implementierung, Migrationen und konkrete Infrastrukturkonfiguration beginnen.

## 9. Offene Entscheidungen und Implementierungsgrenzen

### 9.1 Durch das Team bestätigte PoC-Entscheidungen

Die folgenden Entscheidungen wurden für den PoC bestätigt und sind Bestandteil dieser Baseline:

| Thema | Bestätigte Entscheidung |
|---|---|
| Identität | Keycloak als offizieller Container; Anmeldung über OAuth-2.0-Authorization-Code-Flow mit PKCE und OpenID Connect; kein eigener Auth Service |
| E2EE-Modell | Hybride Verschlüsselung im Client über die Web Crypto API; AES-GCM mit 256 Bit und neuer AES-Schlüssel pro Nachricht |
| Schlüsselverwaltung | Ein Gerät pro Benutzer; privater Schlüssel nicht exportierbar in IndexedDB; keine Wiederherstellung nach Browser- oder Geräteverlust |
| WebSocket-Authentifizierung | HTTP-POST auf `/api/ws-ticket`, OIDC-Prüfung im Gateway, zufälliges Redis-Ticket mit 30 Sekunden TTL, sofortige Löschung nach einmaliger Verwendung |
| Messaging | Topic-Exchange `chat_events`; `msg.private.<empfängerId>` und `msg.group.<gruppeId>`; permanente `storage.queue` mit Binding `msg.#`; temporäre Gateway-Bindings |
| Persistenzfehler | Höchstens drei Verarbeitungsversuche; danach Weiterleitung an `chat_dlq_storage` |
| Delivery Worker | Für den PoC nicht erforderlich; die Echtzeit-Zustellung erfolgt über temporäre Gateway-Bindings direkt aus RabbitMQ |

### 9.2 Verbleibende Entscheidungen

Für eine vollständig implementierungsreife Spezifikation bleiben folgende Punkte offen:

| ID | Offene Frage | Warum die Entscheidung benötigt wird |
|---|---|---|
| O-01 | Welche konkrete Kryptografie-Profilkombination wird verwendet: RSA-OAEP 2048 mit RSA-PSS oder ECDH `secp256r1` mit ECDSA? | Beide Familien wurden als zulässig genannt; eine Implementierung muss genau eine Kombination, ihre Web-Crypto-Parameter und die kanonische JSON-Signaturkodierung verwenden. |
| O-02 | Welche Reihenfolgegarantie gilt: keine, Reihenfolge pro Raum, Reihenfolge pro Sender oder globale Reihenfolge? | RabbitMQ-Worker und parallele Gateways garantieren nicht automatisch eine fachliche Reihenfolge. |
| O-03 | Welche Zielwerte gelten für Latenz, Durchsatz, gleichzeitige Verbindungen, RPO, RTO und Verfügbarkeit? | Erst damit werden NFA-04, NFA-05, NFA-06 und NFA-07 messbar und sinnvoll testbar. |
| O-04 | Welche Daten werden wie lange aufbewahrt, gelöscht oder anonymisiert; wie werden Backups und WAL-Archive behandelt? | E2EE schützt den Inhalt, löst aber nicht die rechtlichen und betrieblichen Fragen zu Metadaten und Speicherbegrenzung. |
| O-05 | Welche Administrations- und Moderationsfunktionen gehören zum Projektumfang? | Der aktuelle Use-Case-Entwurf nennt einen Administrator, die Anforderungen definieren aber noch keine administrativen Rechte oder Einsichtsmöglichkeiten. |
| O-06 | Sind Zustell- und Lesebestätigungen Teil des MVP? | `Datenhaltung.md` sieht sie optional vor; ihre Entscheidung beeinflusst Datenmodell, Events, Datenschutz und Tests. |

### 9.3 Recherchierte Entscheidungsgrundlagen und PoC-Empfehlungen

Die Recherche grenzt die offenen Fragen ein, ersetzt aber nicht die Bestätigung durch das Team.

#### O-01: Kryptografie-Profil

Die Web Crypto API stellt die benötigten Primitive bereit, versteht sich aber ausdrücklich als technische Schnittstelle und nicht als Auswahlberatung für Anwendungen [R16]. Die W3C-Leitlinien empfehlen authentifizierte Verschlüsselung wie AES-GCM und nennen RSA-PSS beziehungsweise ECDSA als geeignete Signaturverfahren [R17]. NIST standardisiert AES-GCM sowie Verfahren für elliptische Diffie-Hellman-Schlüsselvereinbarung [R18, R19].

Für den PoC wird daher folgende Profilkombination empfohlen:

- AES-GCM mit 256 Bit für den Nachrichteninhalt;
- RSA-OAEP mit 2048 Bit zum Verschlüsseln des pro Nachricht erzeugten AES-Schlüssels;
- RSA-PSS mit SHA-256 für Signaturen;
- getrennte RSA-Schlüsselpaare für Verschlüsselung und Signatur;
- eine kanonische JSON-Darstellung, bevor signiert wird.

Diese Empfehlung ist eine pragmatische PoC-Entscheidung, keine Aussage, dass RSA allgemein sicherer oder besser als ECC ist. Sie bildet den beschriebenen Schlüsselumschlag direkt ab und vermeidet eine zusätzliche ECDH-/KDF-/Key-Wrapping-Spezifikation. Das Team muss diese Profilkombination oder alternativ ECDH `secp256r1` mit ECDSA ausdrücklich bestätigen.

#### O-02: Nachrichtenreihenfolge

RabbitMQ kann die FIFO-Reihenfolge innerhalb einer einzelnen Queue und eines einzelnen Publishing-Kontexts bewahren. Mehrere Producer, mehrere Consumer, negative Acknowledgements und Redeliveries können die effektive Reihenfolge jedoch verändern [R20]. Lamport zeigt, dass verteilte Systeme zunächst nur eine partielle Ereignisordnung besitzen; eine fachliche totale oder kausale Ordnung muss zusätzlich definiert und implementiert werden [R21].

Für den PoC wird empfohlen, keine globale oder kausale Reihenfolge zu garantieren. Die Historie kann nach der serverseitigen Persistenzposition `stored_seq` angezeigt werden; diese Position beschreibt die Speicherreihenfolge und nicht zwingend die Reihenfolge des Sendens. Falls eine verbindliche Reihenfolge pro Raum erforderlich ist, muss das Team eine zusätzliche per-Room-Sequenznummer und das Verhalten bei konkurrierenden Nachrichten festlegen.

#### O-03: RPO, RTO und Verfügbarkeit

RTO bezeichnet die maximal akzeptierte Zeit bis zur Wiederherstellung eines Dienstes; RPO bezeichnet den maximal akzeptierten Zeitraum an Daten, dessen Verlust akzeptiert wird [R22]. Die Werte ergeben sich nicht aus der Chat-Technologie, sondern aus dem erwarteten Projektumfang, der Betriebsumgebung und der akzeptierten Ausfallfolge.

Für einen lokalen akademischen PoC sollte das Team deshalb zwischen zwei Ebenen unterscheiden: Einerseits kann für erfolgreich in PostgreSQL bestätigte Nachrichten der Erhalt nach einem Containerneustart als Pflichtkriterium gelten. Andererseits müssen konkrete Zeitwerte für Backup-Restore und vollständige Dienstwiederherstellung separat als Testziel beschlossen werden.

#### O-04: Aufbewahrung und Löschung

Die DSGVO verlangt unter anderem Zweckbindung, Datenminimierung und Speicherbegrenzung sowie angemessene Maßnahmen für Vertraulichkeit, Integrität, Verfügbarkeit und Wiederherstellung [R15]. Daraus folgt jedoch keine einheitliche Aufbewahrungsdauer für euer Projekt.

Als PoC-Empfehlung sollte ausschließlich synthetische Testdaten verwendet werden. Für reale personenbezogene Daten müssen Aufbewahrungsdauer, Löschung aus PostgreSQL, Umgang mit Backups und WAL-Archiven sowie die Behandlung alter Chiffretexte durch das Team beziehungsweise die verantwortliche Stelle festgelegt werden.

#### O-05: Administration und Moderation

Aus der E2EE-Grenze folgt eine klare technische Empfehlung: Administratoren dürfen Infrastruktur, Benutzerkonten und Betriebszustände verwalten, aber keinen Nachrichtenklartext aus dem Server abrufen. Ob darüber hinaus Benutzerverwaltung, Sperrung, Raumverwaltung oder Moderation zum PoC gehören, ist eine Produktentscheidung und nicht aus der Fachliteratur ableitbar.

Für den aktuellen PoC wird empfohlen, Administration und Moderation auf die Konfiguration und den Betriebszustand zu begrenzen und keine serverseitige Inhaltsmoderation zu versprechen.

#### O-06: Zustell- und Lesebestätigungen

Untersuchungen zu Read Receipts zeigen neben dem Informationsnutzen auch Gefühle von Druck, Überwachung und Vermeidungsverhalten [R23, R24]. Die Forschung spricht daher für eine datenschutzbewusste Gestaltung, entscheidet aber nicht, ob die Funktion in euer MVP gehört.

Für den PoC wird empfohlen, Zustell- und Lesebestätigungen zunächst aus dem MVP auszuschließen. Falls das Team sie aufnimmt, sollten sie optional, transparent und getrennt voneinander aktiviert werden.

## 10. Informationen, die aus dem Repository ableitbar sind

Ohne weitere fachliche Rückfrage können folgende Punkte als Dokumentations- und Konsistenzarbeit umgesetzt werden:

- die Komponentenrollen und Datenflüsse gemäß der Baseline in Architektur- und Docker-Dokumentation übertragen;
- die alten Auth-Service-/Redis-Session- und Delivery-Worker-Aussagen in Systemarchitektur, Dockerumgebung und Testkonzept entfernen oder als historische Variante kennzeichnen;
- RabbitMQ als verbindlichen Broker und PostgreSQL als Anwendungsdatenbank in `Home.md` und den Folgekapiteln vereinheitlichen;
- den bestätigten `chat_events`-Vertrag, die temporären Gateway-Bindings und `chat_dlq_storage` in Architektur, Datenhaltung und Tests übertragen;
- die bestätigte WebSocket-Ticket-Logik und das Single-Device-Modell in den Sicherheits- und Clientabschnitten dokumentieren;
- Use Cases, UML-Diagramme, Schnittstellentabellen und Testfälle aus den IDs FA/NFA/AT ableiten;
- Datenmodell, Queue-Vertrag und Akzeptanztests auf identische Begriffe und Feldnamen prüfen;
- Markdown-Struktur, interne Links, Tabellen, Quellenangaben und Zeichencodierung prüfen;
- konkrete Vorschläge für Routing-Key-Namen, Testdaten und Dokumentationsvorlagen vorbereiten, solange sie als Vorschlag und nicht als Teamentscheidung gekennzeichnet bleiben.

Diese Arbeiten ersetzen keine Entscheidung über Sicherheitsgarantien, Produktumfang, Zielwerte oder rechtliche Aufbewahrungspflichten.

## 11. Literaturverzeichnis

- **[R1]** ISO/IEC/IEEE (2018): *ISO/IEC/IEEE 29148:2018 Systems and software engineering – Life cycle processes – Requirements engineering*. [ISO](https://www.iso.org/standard/72089.html).
- **[R2]** Fette, I. & Melnikov, A. (2011): *The WebSocket Protocol*. RFC 6455. [RFC Editor](https://www.rfc-editor.org/rfc/rfc6455).
- **[R3]** Traefik (o. J.): *HTTP Routers*. [Traefik Documentation](https://doc.traefik.io/traefik/routing/routers/).
- **[R4]** OpenID Foundation (2014): *OpenID Connect Core 1.0*. [OpenID](https://openid.net/specs/openid-connect-core-1_0.html).
- **[R5]** Keycloak (o. J.): *Configuring the Database*. [Keycloak Documentation](https://www.keycloak.org/server/db).
- **[R6]** OWASP (o. J.): *Cryptographic Storage Cheat Sheet*. [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html).
- **[R7]** Marlinspike, M. & Perrin, T. (2016): *The X3DH Key Agreement Protocol*. [Signal Specifications](https://signal.org/docs/specifications/x3dh/).
- **[R8]** Cohn-Gordon, K., Cremers, C., Dowling, B., Garratt, L. & Stebila, D. (2017): *A Formal Analysis of the Signal Messaging Protocol*. [Oxford Research Archive](https://ora.ox.ac.uk/objects/uuid:b32f4e17-ceae-4c53-a54c-edeca815d827).
- **[R9]** RabbitMQ (o. J.): *RabbitMQ Tutorials: Work Queues, Publish/Subscribe and Routing*. [RabbitMQ Documentation](https://www.rabbitmq.com/tutorials).
- **[R10]** RabbitMQ (o. J.): *Consumer Acknowledgements and Publisher Confirms* sowie *Dead Letter Exchanges*. [Confirms](https://www.rabbitmq.com/docs/confirms), [DLX](https://www.rabbitmq.com/docs/dlx).
- **[R11]** Redis (o. J.): *Pub/Sub*. [Redis Documentation](https://redis.io/docs/latest/develop/pubsub/).
- **[R12]** PostgreSQL (o. J.): *Reliability and the Write-Ahead Log*. [PostgreSQL Documentation](https://www.postgresql.org/docs/current/wal-reliability.html).
- **[R13]** Docker (o. J.): *Docker Compose Documentation*. [Docker Documentation](https://docs.docker.com/compose/).
- **[R14]** OWASP (o. J.): *Transport Layer Security Cheat Sheet*. [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html).
- **[R15]** Europäische Union (2016): *Verordnung (EU) 2016/679*, insbesondere Art. 5 und Art. 32. [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj).
- **[R16]** W3C (2025): *Web Cryptography Level 2*. [W3C Recommendation](https://www.w3.org/TR/WebCryptoAPI/).
- **[R17]** W3C (2025): *Cryptography Usage in Web Standards*. [W3C Security Guidelines](https://www.w3.org/TR/security-guidelines-cryptography/).
- **[R18]** Dworkin, M. (2007): *Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC*. NIST SP 800-38D. [NIST](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-38d.pdf).
- **[R19]** Barker, E., Chen, L., Roginsky, A., Vassilev, A. & Davis, R. (2018): *Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography*. NIST SP 800-56A Rev. 3. [NIST](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final).
- **[R20]** RabbitMQ (o. J.): *Queues – Message Ordering*. [RabbitMQ Documentation](https://www.rabbitmq.com/docs/4.2/queues).
- **[R21]** Lamport, L. (1978): *Time, Clocks, and the Ordering of Events in a Distributed System*. Communications of the ACM, 21(7), 558–565. [DOI](https://doi.org/10.1145/359545.359563).
- **[R22]** NIST (2010): *Contingency Planning Guide for Federal Information Systems*. SP 800-34 Rev. 1. [NIST](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-34r1.pdf).
- **[R23]** Lynden, J. & Rasmussen, T. (2017): *Exploring the impact of read receipts in Mobile Instant Messaging*. [Tidsskrift for Medier, Erkendelse og Formidling](https://tidsskrift.dk/mef-journal/article/view/28781).
- **[R24]** Hoyle, R., Das, S., Kapadia, A., Lee, A. J. & Vaniea, K. (2017): *Was my message read?: Privacy and Signaling on Facebook Messenger*. CHI 2017. [University of Edinburgh Research Explorer](https://www.research.ed.ac.uk/en/publications/was-my-message-read-privacy-and-signaling-on-facebook-messenger/).
