# Anforderungsanalyse

> **Status:** Finalisierte fachliche PoC-Baseline. Die fachlichen Architektur- und Betriebsentscheidungen sind in Abschnitt 9 festgelegt; verbleibende Punkte sind technische Ausarbeitungen ohne offenen Produktumfang.

Dieses Dokument beschreibt die fachlichen und qualitativen Anforderungen an das verteilte Echtzeit-Chat-System. Es dient als gemeinsame Grundlage für die nachfolgenden Wiki-Seiten, ohne deren aktuellen Bearbeitungsstand als abgeschlossen vorauszusetzen.

Als einzige vollständig freigegebene Wiki-Quelle wird in dieser Revision [Systemarchitektur](Systemarchitektur) behandelt. `Technologien-und-Programmiersprachen.md`, `Datenhaltung.md`, `Dockerumgebung.md`, `Testkonzept.md`, `Home.md`, `Stakeholder.md`, `Use‐Case‐Diagramm.md`, `UML‐-und-Anforderungsdiagramme.md` und `Probleme-bei-der-Umsetzung.md` gelten dagegen als unvollständige Arbeitsstände. Inhalte aus diesen Seiten werden daher nicht wegen ihres bloßen Vorhandenseins als verbindlich übernommen.

Zusätzlich sind ausdrücklich vom Team bestätigte Entscheidungen dokumentiert. Dazu gehören insbesondere Supabase Auth und Supabase PostgreSQL, das Single-Device-E2EE-Modell, der WebSocket-Ticket-Ablauf, der Group & Room Service, der Delivery Service sowie der RabbitMQ-Vertrag. Diese Entscheidungen sind als Teamentscheidungen gekennzeichnet und dürfen nicht mit einer Fertigstellung der jeweiligen Wiki-Seite verwechselt werden. Abweichungen zwischen der fertigen Architekturquelle und späteren Teamentscheidungen werden in [Abschnitt 8](#8-quellenlage-und-abgleich-mit-den-übrigen-wiki-seiten) offen ausgewiesen.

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
| --- | --- |
| Webclient beziehungsweise Mobile Client | Benutzeroberfläche, lokale Schlüsselverwaltung, Verschlüsselung, Entschlüsselung, Signierung und WebSocket-Kommunikation |
| Traefik | Öffentlicher Einstiegspunkt, TLS-Terminierung, Reverse Proxy und Load Balancing für die Gateway-Instanzen |
| Chat-Gateway | HTTP-API, WebSocket-Verbindungen, Tokenprüfung, fachliche Vorprüfung und Veröffentlichung akzeptierter Nachrichten an RabbitMQ |
| Supabase Auth | Verwalteter Auth Service für Registrierung, Anmeldung, Passwörter, Sitzungen, Token-Refresh und Ausgabe signierter JWTs |
| User & Directory Service | Chat-Profile, Benutzersuche und Verwaltung der öffentlichen E2EE-Schlüssel |
| Group & Room Service | Räume, Mitgliedschaften, Zugriffsberechtigungen und Zuordnung der Chat-Teilnehmer |
| RabbitMQ | Topic-Exchange `chat_events`, permanente Queues `storage.queue` und `delivery.queue` sowie Pufferung und Fehlerbehandlung |
| Storage Worker | Validierte Nachrichten aus `storage.queue` übernehmen und in Supabase PostgreSQL persistieren |
| Delivery Service | Nachrichten aus `delivery.queue` übernehmen, den zuständigen Gateway-Knoten über Redis ermitteln und die Zustellung auslösen |
| Supabase PostgreSQL | Fachliche Source of Truth für Profile, Räume, Mitgliedschaften, Schlüsselumschläge und verschlüsselte Nachrichten sowie verwaltetes `auth`-Schema für Supabase Auth |
| Redis | Presence, kurzlebige Einmal-Tickets, Zuordnung verbundener Nutzer zu Gateway-Instanzen und interne Zustellkanäle |
| Docker-Compose- und Netzwerkumgebung | Reproduzierbarer Betrieb, Persistenz über Volumes und Zugriffstrennung zwischen Komponenten |

Traefik und Chat-Gateway sind in dieser Baseline getrennte Komponenten. Das Gateway ist für die Anwendungsschnittstellen und WebSockets zuständig; Traefik übernimmt den vorgeschalteten Netzwerkzugang. Supabase Auth ersetzt Keycloak und einen selbst entwickelten, passwortspeichernden Auth Service. Das Frontend verwendet die Supabase-Auth-API; das Gateway prüft die von Supabase ausgestellten JWTs. Kein eigener Dienst darf Passwörter oder Passwort-Hashes direkt aus `auth.users` abfragen. Ein optionaler interner Auth-/Identity-Adapter darf ausschließlich Tokenvalidierung, Profilzuordnung und administrative Aufrufe über die vorgesehenen Supabase-Schnittstellen kapseln.

Für die Zustellung konsumiert der Delivery Service die permanente `delivery.queue`. Er ermittelt über Redis, an welcher Gateway-Instanz ein Empfänger verbunden ist, und sendet den Zustellauftrag über einen internen Redis-Pub/Sub-Kanal an dieses Gateway. Der Group & Room Service bleibt für Räume, Mitgliedschaften und Berechtigungsprüfungen zuständig.

### 1.3 Rollenmodell

Der Projektumfang kennt genau zwei Rollen:

| Rolle | Verantwortungsbereich |
| --- | --- |
| Nutzer | Anmeldung, Verwaltung des eigenen Profils und öffentlichen Schlüssels, Suche nach anderen Nutzern sowie Nutzung von Einzel- und Gruppenchats einschließlich Senden, Empfangen und Offline-Synchronisation. |
| Administrator | Administrative Systemrolle für Infrastruktur- und Identitätsmanagement. Der Administrator erhält keinen Zugriff auf private Schlüssel oder Nachrichtenklartexte; Moderation ist ausgeschlossen. |

Eine zusätzliche Rolle wie Moderator, Raumadministrator oder Infrastrukturadministrator wird im PoC nicht eingeführt. Serverseitige Inhaltsmoderation ist wegen der E2EE-Grenze nicht Bestandteil dieses Umfangs. Das aktuelle [Use-Case-Diagramm](Use‐Case‐Diagramm) ist unvollständig und wird später aus diesem Rollenmodell und den Anforderungen abgeleitet; sein aktueller Inhalt ist keine abgeschlossene Quelle.

### 1.4 Nicht Bestandteil dieser Version

Nicht Bestandteil des aktuellen Projektumfangs sind:

- Sprach- und Videoanrufe;
- Dateisynchronisation und Dateispeicher;
- föderierte Server-zu-Server-Kommunikation;
- ein vollständiger Signal-Protokollstandard einschließlich aller Eigenschaften wie Forward Secrecy und Post-Compromise Security;
- produktive SLA-Zusagen für Latenz, Durchsatz, gleichzeitige Verbindungen und Verfügbarkeit; die festgelegten Werte in Abschnitt 9 gelten ausschließlich als PoC-Ziele;
- zusätzliche Rollen sowie serverseitige Inhaltsmoderation;
- Multi-Device-E2EE und Schlüsselwiederherstellung. Der PoC verwendet strikt ein Gerät pro Benutzer. Wird der Browser-Speicher gelöscht oder das Gerät verloren, sind die alten verschlüsselten Chats nicht wiederherstellbar; der Benutzer benötigt ein neues Schlüsselpaar.

Die zuletzt genannten Punkte sind bewusst außerhalb des MVP-Umfangs oder als technische Ausarbeitungen in Abschnitt 9 dokumentiert. Sie dürfen nicht stillschweigend durch die Implementierung zu neuen fachlichen Anforderungen werden.

### 1.5 Anforderungen an die Formulierung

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

**Anforderung:** Das System muss Benutzer über Supabase Auth registrieren und authentifizieren. Supabase Auth muss Passwörter, Sitzungen, Token-Refresh und die Ausgabe signierter Zugriffstokens verwalten. Ein browserbasierter Client darf nur den veröffentlichbaren Supabase-Schlüssel verwenden und niemals einen Secret- oder `service_role`-Schlüssel enthalten. Das Chat-Gateway muss Signatur, Aussteller, Zielgruppe und Ablaufzeit des Supabase-JWTs über die Supabase-JWKS beziehungsweise die vorgesehene Auth-API prüfen, bevor es geschützte HTTP- und WebSocket-Operationen zulässt.

Für den Aufbau einer WebSocket-Verbindung muss der Client zunächst per HTTP-POST auf `/api/ws-ticket` ein kurzlebiges Ticket anfordern. Das Gateway muss dabei das Supabase-Zugriffstoken prüfen, ein kryptografisch zufälliges Ticket erzeugen, es in Redis mit einer TTL von 30 Sekunden speichern und dem Client zurückgeben. Beim WebSocket-Handshake darf nur dieses Ticket als URL-Parameter verwendet werden. Das Gateway muss das Ticket nach erfolgreicher Prüfung sofort löschen und darf ein bereits verwendetes oder abgelaufenes Ticket nicht akzeptieren.

**Architekturbezug:** Client, Supabase Auth, Traefik, Chat-Gateway und User & Directory Service.

**Akzeptanzkriterium:** Eine gültige Supabase-Identität ermöglicht eine autorisierte Anfrage. Ein fehlendes, ungültiges oder abgelaufenes Token wird abgewiesen. Ein gültiges WebSocket-Ticket kann genau einmal innerhalb von 30 Sekunden verwendet werden. Im Anwendungsschema und in den selbst entwickelten Services werden keine Passwörter gespeichert oder geprüft.

**Begründung:** Supabase Auth stellt einen verwalteten Auth-API-Server bereit, der JWTs ausstellt, validiert und erneuert und dabei das geschützte `auth`-Schema verwendet [R4]. Supabase veröffentlicht für asymmetrisch signierte Tokens eine JWKS-Schnittstelle zur serverseitigen Verifikation [R5].

### FA-04 Benutzerverzeichnis und Public-Key-Verteilung

**Anforderung:** Der User & Directory Service muss Chat-Profile verwalten, eine Suche nach registrierten Benutzernamen ermöglichen und die gültige Version des öffentlichen E2EE-Schlüssels eines Benutzers ausliefern. Öffentliche Schlüssel müssen mit einer eindeutigen Identität, einem Fingerprint und einem Status beziehungsweise Gültigkeitszeitraum verknüpft werden.

**Architekturbezug:** User & Directory Service und Supabase PostgreSQL.

**Akzeptanzkriterium:** Ein authentifizierter Client kann einen Benutzer suchen, dessen öffentlichen Schlüssel abrufen und diesen eindeutig einem Chat-Teilnehmer zuordnen. Ein ungültiger oder widerrufener Schlüssel wird nicht als aktueller Schlüssel ausgegeben.

**Begründung:** Asynchrone E2EE-Kommunikation benötigt eine Möglichkeit, öffentliches Schlüsselmaterial vor dem Nachrichtenaustausch abzurufen [R7].

### FA-05 Räume, Mitgliedschaften und Berechtigungen

**Anforderung:** Der Group & Room Service muss Einzel- und Gruppenräume, Raum-Metadaten, Mitgliedschaften und Zugriffsberechtigungen verwalten. Diese fachlichen Mitgliedschaftsrechte sind keine zusätzlichen Systemrollen. Nur berechtigte Mitglieder dürfen Raumdaten, für sie bestimmte Schlüsselumschläge oder die Nachrichtenhistorie abrufen beziehungsweise Nachrichten in einem Raum veröffentlichen.

**Architekturbezug:** Group & Room Service, User & Directory Service und Supabase PostgreSQL.

**Akzeptanzkriterium:** Ein berechtigtes Mitglied kann einen zulässigen Raum verwenden. Ein nicht berechtigter Benutzer kann weder Raumdaten noch Schlüsselumschläge oder Nachrichtenhistorie lesen und keine Nachricht für den Raum veröffentlichen.

**Begründung:** Fachliche Mitgliedschafts- und Berechtigungsprüfung ergänzt die kryptografische Signaturprüfung und muss unabhängig von ihr überprüfbar sein [R1].

### FA-06 Clientseitige Ende-zu-Ende-Verschlüsselung

**Anforderung:** Der Client muss die hybride Verschlüsselung mit der Web Crypto API ausführen. Für jede Nachricht muss der Client einen neuen 256-Bit-AES-GCM-Schlüssel erzeugen, den Nachrichtentext damit verschlüsseln und den AES-Schlüssel mit dem öffentlichen Schlüssel jedes berechtigten Empfängers verschlüsseln. Der Client muss Nachrichten vor dem Verlassen des Endgeräts verschlüsseln.

Der PoC verwendet ein Single-Device-Modell. Das asymmetrische Schlüsselpaar muss im Browser mit `generateKey()` erzeugt und der private Schlüssel als nicht exportierbarer Schlüssel in IndexedDB gespeichert werden. Der öffentliche Schlüssel wird im Benutzerverzeichnis registriert. Eine Wiederherstellung privater Schlüssel oder eine Entschlüsselung alter Nachrichten nach Verlust des Browser-Speichers ist nicht vorgesehen.

Als verbindliches Web-Crypto-Profil verwendet der PoC ECDH auf `secp256r1` für die asymmetrische Schlüsselvereinbarung und ECDSA auf `secp256r1` für digitale Signaturen. Für jede Nachricht wird weiterhin ein neuer 256-Bit-AES-GCM-Schlüssel erzeugt. Die genaue Schlüsselableitung beziehungsweise das Umschließen dieses AES-Schlüssels, die Trennung der ECDH- und ECDSA-Schlüsselpaare sowie die kanonische Bytekodierung werden im Protokollvertrag festgelegt; sie ändern die vom Team getroffene Algorithmusauswahl nicht.

**Architekturbezug:** Client, User & Directory Service, Group & Room Service und Supabase PostgreSQL.

**Akzeptanzkriterium:** Gateway, RabbitMQ, Worker und Datenbanken können ausschließlich verschlüsselte Payloads verarbeiten. Private Schlüssel, Klartextnachrichten und unverschlüsselte AES-Schlüssel verlassen den Client nicht. Ein berechtigter Client kann eine für ihn bestimmte Nachricht lokal entschlüsseln.

**Begründung:** Die Ende-zu-Ende-Grenze und der Schutz kryptografischer Schlüssel entsprechen den OWASP-Empfehlungen und den grundlegenden Prinzipien der Signal-Spezifikationen [R6, R7]. Die Web Crypto API stellt die benötigten Operationen im Browser bereit; der PoC übernimmt bewusst nicht den vollständigen Signal-Protokollumfang.

### FA-07 Signaturprüfung und Integrität

**Anforderung:** Der Client muss mindestens `messageId`, `senderId`, `targetId`, den vom Absender erzeugten Unix-Timestamp in Millisekunden, den verschlüsselten AES-Schlüssel, den IV und den Ciphertext in einer digitalen Signatur binden. Das Chat-Gateway muss die ECDSA-Signatur mit dem für den authentifizierten Sender gültigen öffentlichen Schlüssel prüfen, bevor die Nachricht an RabbitMQ veröffentlicht wird.

**Architekturbezug:** Client, User & Directory Service, Chat-Gateway und Group & Room Service.

**Akzeptanzkriterium:** Eine gültige Signatur führt zur Annahme der Nachricht. Eine Änderung eines signierten Feldes oder der Signatur führt zur Ablehnung; die Nachricht wird weder gespeichert noch zugestellt.

**Begründung:** Signaturen ergänzen die Verschlüsselung um Authentizität und Integrität. Die Signaturbindung muss die fachliche Raumzuordnung einschließen [R8]. Die kanonische Bytekodierung und die vollständige Liste der signierten Metadaten sind in der Kryptografieentscheidung festzulegen.

### FA-08 Asynchrone Nachrichtenverarbeitung über RabbitMQ

**Anforderung:** Das Chat-Gateway muss eine akzeptierte verschlüsselte Nachricht an den Topic-Exchange `chat_events` veröffentlichen. Für private Nachrichten muss der Routing-Schlüssel dem Muster `msg.private.<empfängerId>` und für Gruppennachrichten dem Muster `msg.group.<gruppeId>` folgen.

Der Storage Worker muss eine permanente Queue `storage.queue` besitzen, die auf `msg.#` gebunden ist und jede Nachricht zur Persistenz erhält. Der Delivery Service muss eine permanente `delivery.queue` besitzen, die ebenfalls die für die Zustellung benötigten Nachrichten erhält. Storage und Delivery müssen als getrennte Consumer-Pfade betrieben werden.

**Architekturbezug:** Chat-Gateway, RabbitMQ, Storage Worker und Delivery Service.

**Akzeptanzkriterium:** Eine akzeptierte Nachricht wird in `storage.queue` zur Persistenz und in `delivery.queue` zur Echtzeit-Zustellung bereitgestellt. Der Persistenzpfad bleibt unabhängig davon bestehen, ob der Empfänger online ist oder einem Gateway zugeordnet werden kann.

**Begründung:** RabbitMQ unterstützt Topic-Routing, Publish/Subscribe und konkurrierende Consumer. Der zentrale Topic-Exchange entkoppelt Client, Gateway, Storage Worker und Delivery Service; getrennte Queues bilden den Persistenz- und Echtzeitpfad [R9].

### FA-09 Persistente Speicherung, Idempotenz und Fehlerpfad

**Anforderung:** Der Storage Worker muss Nachrichten aus `storage.queue` in Supabase PostgreSQL speichern. Der JSON-Vertrag muss mindestens `messageId`, `senderId`, `targetId`, `timestamp`, `payload.encryptedKey`, `payload.iv`, `payload.ciphertext` und `payload.signature` enthalten. Die Nachrichten-ID muss als Idempotenzschlüssel dienen. Eine RabbitMQ-Nachricht darf erst nach erfolgreichem Datenbank-Commit bestätigt werden.

Bei einem Datenbank- oder Worker-Fehler muss der Persistenzpfad höchstens drei Verarbeitungsversuche durchführen. Nach dem dritten fehlgeschlagenen Versuch darf die Nachricht nicht still verworfen werden, sondern muss in die Dead-Letter-Queue `chat_dlq_storage` weitergeleitet werden.

Nach erfolgreichem Datenbank-Commit muss der Server eine `server_ack`-Bestätigung gemäß dem Nachrichtenvertrag erzeugen. Diese Bestätigung darf nicht vor einer erfolgreichen Persistenzbestätigung an den Absender übermittelt werden.

**Architekturbezug:** Storage Worker, RabbitMQ und Supabase PostgreSQL.

**Akzeptanzkriterium:** Ein wiederholter Zustellversuch erzeugt höchstens einen Datensatz für dieselbe Nachrichten-ID. Ein Datenbankfehler führt nicht zu einer falschen Persistenzbestätigung. Nach drei fehlgeschlagenen Versuchen liegt die Nachricht nachvollziehbar in `chat_dlq_storage`.

**Begründung:** Consumer-Acknowledgements, Publisher Confirms, idempotente Consumer und Dead-Letter-Exchanges bilden die technische Grundlage des Fehlerpfads [R10]. PostgreSQL unterstützt die Wiederherstellung bestätigter Transaktionen über Write-Ahead Logging [R12].

### FA-10 Echtzeit-Zustellung und Offline-Synchronisation

**Anforderung:** Der Delivery Service muss Nachrichten aus `delivery.queue` konsumieren. Er muss anhand der Zielidentität in Redis ermitteln, ob und an welcher Chat-Gateway-Instanz der Empfänger verbunden ist. Für einen online verbundenen Empfänger muss der Delivery Service den verschlüsselten Payload über einen internen Redis-Pub/Sub-Kanal an die zuständige Gateway-Instanz übergeben; das Gateway leitet ihn über die aktive WebSocket-Verbindung weiter.

Ist der Empfänger offline oder existiert keine gültige Gateway-Zuordnung, muss der Client die verpassten Nachrichten nach der nächsten erfolgreichen Anmeldung aus der persistenten Supabase-PostgreSQL-Historie nachladen können. `delivery.queue`, Redis und Redis Pub/Sub dürfen nicht die einzige dauerhafte Kopie einer Nachricht sein.

Für jeden Raum muss das Frontend eine eventual-consistent Reihenfolge herstellen. Der Absender-Client erzeugt beim Senden den Unix-Timestamp in Millisekunden. RabbitMQ und der Storage Worker müssen diesen Wert unverändert weiterleiten beziehungsweise speichern. Das Frontend sortiert Live-Nachrichten und Nachrichten aus der Historie primär nach diesem Client-Timestamp. Eine globale serverseitige oder kausale Reihenfolge sowie Vector Clocks sind für den MVP nicht Bestandteil des Umfangs. Bei identischen Zeitstempeln darf `messageId` als deterministischer technischer Tie-Breaker verwendet werden.

Das System darf ausschließlich technische Bestätigungen erzeugen: Ein `server_ack` bestätigt die erfolgreiche serverseitige Annahme beziehungsweise Persistenz nach dem definierten Protokoll, ein `delivery_ack` die Zustellung an den Empfänger-Client. Ein `read_ack` beziehungsweise eine Lesebestätigung wird weder erzeugt noch gespeichert.

**Architekturbezug:** RabbitMQ, Delivery Service, Redis, Chat-Gateway, WebSocket und Supabase PostgreSQL.

**Akzeptanzkriterium:** Ein online verbundener Empfänger wird über Redis der richtigen Gateway-Instanz zugeordnet, erhält die Nachricht über WebSocket und es wird höchstens eine `delivery_ack`-Bestätigung erzeugt. Ein während des Sendens offline geschalteter Empfänger kann dieselbe Nachricht nach der Wiederanmeldung aus Supabase PostgreSQL nachladen und lokal entschlüsseln. Es wird keine Lesebestätigung erzeugt.

**Begründung:** `delivery.queue`, Delivery Service und Redis-Gateway-Routing bilden den Echtzeitpfad; die Supabase-PostgreSQL-Historie bildet unabhängig davon die dauerhafte Quelle für Offline-Synchronisation.

### FA-11 Online- und Offline-Status

**Anforderung:** Das System muss beim erfolgreichen Aufbau und beim Beenden einer authentifizierten Verbindung Presence-Ereignisse verarbeiten. Der aktuelle Status eines Benutzers muss mit einer TTL-gestützten Laufzeitinformation in Redis verwaltet und über den User & Directory Service für berechtigte Benutzer abrufbar gemacht werden.

**Architekturbezug:** Client, Chat-Gateway, Redis und User & Directory Service.

**Akzeptanzkriterium:** Ein berechtigter Benutzer kann den aktuellen Status eines Kontakts abrufen. Wird eine Verbindung beendet oder läuft ihre Presence-TTL ab, wird der Benutzer nach der vorgesehenen Statusverarbeitung als offline behandelt.

**Begründung:** Presence ist ein rekonstruierbarer Laufzeitzustand und muss von der dauerhaften Nachrichtenhistorie getrennt bleiben [R11].

### FA-12 Horizontale Skalierung und begrenzte Ausfallsicherheit

**Anforderung:** Das System muss mehrere Chat-Gateway-, Storage-Worker- und Delivery-Service-Instanzen parallel ausführen können. Mehrere Storage Worker müssen sich `storage.queue` und mehrere Delivery-Service-Instanzen `delivery.queue` nach dem Competing-Consumers-Muster teilen können. Die Verarbeitung darf nicht von einer lokalen In-Memory-Nachrichtenliste einer einzelnen Instanz abhängen.

**Akzeptanzkriterium:** Werden zusätzliche Storage- oder Delivery-Worker gestartet, werden neue Nachrichten weiterhin verarbeitet und auf verfügbare Worker verteilt. Der Ausfall einer einzelnen Gateway- oder Worker-Instanz führt bei verfügbarer geteilter Infrastruktur nicht zum vollständigen Ausfall des Chat-Dienstes.

**Begründung:** Work Queues und konkurrierende Consumer erlauben die Verteilung von Aufgaben auf mehrere Instanzen [R9]. Die Anforderung beseitigt nicht automatisch Single Points of Failure in RabbitMQ, Redis, Supabase PostgreSQL, Supabase Auth oder Traefik.

### FA-13 Containerisierte und reproduzierbare Bereitstellung

**Anforderung:** Die selbst betriebenen Komponenten des Projektumfangs müssen über eine zentrale Docker-Compose-Konfiguration reproduzierbar gestartet werden können. Die Umgebung muss mindestens Traefik, Chat-Gateway, User & Directory Service, Group & Room Service, Storage Worker, Delivery Service, RabbitMQ und Redis berücksichtigen. Supabase Auth und Supabase PostgreSQL müssen gemäß dem festgelegten Managed-Supabase-Betriebsmodell angebunden werden; für lokale Integrationstests darf ein dokumentiertes Supabase-Entwicklungsprofil verwendet werden.

Konfigurationen und Zugangsdaten müssen über externe Konfiguration beziehungsweise Umgebungsvariablen eingebunden werden. Persistente Daten müssen über Volumes oder eine gleichwertige dauerhafte Speicherlösung erhalten bleiben. Die Netzwerke müssen den Zugriff zwischen öffentlichen, internen und datenhaltigen Komponenten trennen.

**Akzeptanzkriterium:** Ein dokumentierter Compose-Start fährt die selbst betriebenen Baseline-Komponenten in den vorgesehenen Netzwerken hoch und verbindet sie über externe Konfiguration mit dem vorgesehenen Supabase-Projekt beziehungsweise Entwicklungsprofil. Ein Neustart der Anwendungskomponenten löscht keine erfolgreich gespeicherten Chatdaten.

**Begründung:** Docker Compose unterstützt deklarative Multi-Container-Anwendungen, Netzwerke, Volumes und externe Konfiguration [R13].

## 3. Nicht-funktionale Anforderungen

### NFA-01 Vertraulichkeit und E2EE-Grenze

Der Serververbund darf keinen privaten Schlüssel und keinen Klartext einer Chatnachricht benötigen. Gateway, Message Broker, Worker und Datenbanken müssen mit verschlüsselten Payloads arbeiten. Raum-, Empfänger- und Zeitmetadaten können für Routing und Persistenz sichtbar sein; E2EE wird daher nicht als vollständige Metadatenvertraulichkeit verstanden.

Persistierte verschlüsselte Payloads und dafür vorgesehene Redis-Daten müssen zusätzlich gegen unbefugtes Lesen at rest geschützt werden. Die technische Umsetzung dieses Schutzes muss für die Docker-Compose-Umgebung dokumentiert werden.

**Nachweis:** End-to-End-Test mit mindestens zwei Clients, Prüfung der gespeicherten Datensätze und Negativtest gegen eine serverseitige Klartextverarbeitung.

### NFA-02 Authentizität und Integrität

Das System muss vor der Veröffentlichung einer Nachricht die Identität des Senders, seine Raum-Berechtigung und die kryptografische Integrität des signierten Payloads prüfen. Manipulierte Nachrichten müssen deterministisch abgewiesen werden.

**Nachweis:** Änderung von Nachrichten-ID, Raum-ID, Ciphertext oder Signatur führt zu einer Ablehnung und zu keiner Speicherung oder Zustellung.

### NFA-03 Transport- und Identitätssicherheit

Externe HTTP- und WebSocket-Kommunikation muss über TLS erfolgen. Supabase-Zugriffstokens müssen serverseitig validiert, zeitlich begrenzt und gegen unnötige Offenlegung geschützt werden. Zugriffstokens, Zugangsdaten, private Schlüssel und Klartextnachrichten dürfen weder in URLs noch in Anwendungslogs erscheinen. Das kurzlebige WebSocket-Ticket ist die einzige zulässige URL-Information beim WebSocket-Handshake und muss zufällig, 30 Sekunden gültig und einmalig verwendbar sein.

**Nachweis:** Security-Tests mit fehlendem, abgelaufenem oder manipuliertem Token, ungültiger WebSocket-Authentifizierung, nicht geschütztem Transport und Log-Prüfung.

### NFA-04 Persistenz und Wiederherstellbarkeit

Erfolgreich gespeicherte Nachrichten, Raumdaten und verschlüsseltes Schlüsselmaterial müssen einen Prozessneustart überstehen. Fehler bei der Speicherung dürfen nicht unbemerkt zu Datenverlust oder einer falschen Erfolgsmeldung führen. Backup, Restore und DLQ-Wiederverarbeitung müssen dokumentiert und testbar sein.

**Nachweis:** Neustart von Anwendung und Datenbank nach erfolgreicher Speicherung, absichtlich fehlschlagende Speicherung, Prüfung der DLQ und Wiederherstellung eines Backups in einer leeren Umgebung.

### NFA-05 Teilweise Ausfallsicherheit

Der Ausfall eines einzelnen Gateway- oder Worker-Knotens darf bei verfügbarer geteilter Infrastruktur nicht zum vollständigen Ausfall des Chat-Dienstes führen. Ein Client muss eine unterbrochene Verbindung erneut aufbauen können. Nicht zugestellte Nachrichten müssen über die persistente Historie wiederherstellbar sein.

Für RabbitMQ, Redis, Traefik und die verwendeten Supabase-Dienste wird in dieser Baseline noch keine Hochverfügbarkeitsgarantie behauptet.

### NFA-06 Horizontale Skalierbarkeit

Gateway-, Storage-Worker- und Delivery-Service-Instanzen müssen unabhängig voneinander vervielfacht werden können. Gateway-Zuordnungen in Redis dürfen an die jeweilige Gateway-Instanz gebunden sein; die dauerhafte Nachrichtenverarbeitung und die Delivery-Queue dürfen nicht an eine einzelne Prozessinstanz gebunden sein.

**Nachweis:** Last- und Integrationstest mit mehreren Gateway-, Storage-Worker- und Delivery-Service-Instanzen sowie Prüfung von `storage.queue`, `delivery.queue`, Redis-Gateway-Zuordnung und gemeinsamer Persistenz.

### NFA-07 Echtzeitverhalten

Die Architektur muss interaktive Kommunikation ohne wiederholtes Polling ermöglichen. Für die lokale Docker-Compose-PoC-Umgebung gelten folgende messbare Zielwerte: mindestens 50 gleichzeitig verbundene Clients, mindestens 20 akzeptierte Nachrichten pro Sekunde und eine Ende-zu-Ende-Live-Zustellung mit höchstens 1 Sekunde p95-Latenz unter dieser Last. Nach einem Neustart der Anwendungskomponenten muss der Dienst innerhalb von höchstens 5 Minuten wieder verfügbar sein. Für Nachrichten, die durch `server_ack` als erfolgreich persistiert bestätigt wurden, gilt ein RPO von 0; Nachrichten vor dieser Bestätigung sind nicht garantiert.

Diese bestätigten Werte sind PoC-Ziele und keine Verfügbarkeits- oder Leistungszusage für eine Produktionsumgebung.

**Nachweis:** Performance-Test mit mindestens 50 WebSocket-Clients, mindestens 20 Nachrichten pro Sekunde, Messung der p95-Live-Latenz sowie Neustart- und Wiederanlauftest.

### NFA-08 Wartbarkeit und Reproduzierbarkeit

Die Komponenten müssen modular getrennt, über dokumentierte Schnittstellen verbunden und reproduzierbar containerisiert sein. Umgebungsabhängige Konfiguration darf nicht fest im Quellcode eingebettet werden. Datenbankschema und Schnittstellenänderungen müssen versioniert und nachvollziehbar sein.

**Nachweis:** Compose-Start in einer sauberen Umgebung, statische Konfigurationsprüfung, Migrationstest und unabhängiger Neustart einzelner Worker.

### NFA-09 Datenminimierung und Zugriffstrennung

Das System muss Identitätsdaten, fachliche Anwendungsdaten und Laufzeitdaten logisch trennen. Passwörter müssen ausschließlich durch Supabase Auth im verwalteten `auth`-Schema verarbeitet werden; private E2EE-Schlüssel dürfen nicht serverseitig gespeichert werden. Fachliche Profile liegen in einem getrennten Anwendungsschema und referenzieren ausschließlich die stabile Supabase-User-ID. Services dürfen nur die Datenbank- und Netzwerkzugriffe erhalten, die sie für ihre Aufgabe benötigen. Ein Supabase-Secret- oder `service_role`-Schlüssel darf niemals an den Browser ausgeliefert werden. Logs dürfen keine sensiblen Payloads enthalten.

Redis-Daten müssen grundsätzlich mit einer harten TTL von 30 Tagen versehen werden. Das gilt nicht für kürzere, sicherheits- oder laufzeitbedingte TTLs: WebSocket-Tickets laufen nach 30 Sekunden ab, Presence-Daten nach ihrer festgelegten operativen TTL. Die Daten- und Zugriffstrennung muss auch für die at-rest-geschützten Speicher gelten.

**Nachweis:** Prüfung von Datenbankfeldern, Rollen und Credentials, Container-Netzwerken sowie Serverlogs [R6, R15].

### NFA-10 Testbarkeit und Qualitätsziel

Die geschäftskritischen Funktionen für Identität, Verschlüsselung, Signaturprüfung, Berechtigungen, Routing, Persistenz und Fehlerbehandlung müssen durch Unit-, Integrations- und End-to-End-Tests abgedeckt werden. Das Testkonzept definiert dafür als Projektqualitätsziel mindestens 80 Prozent Statement- und Branch-Coverage, gemessen mit einer einheitlichen Coverage-Metrik.

**Nachweis:** CI-Lauf mit Coverage-Bericht, Integrationstests mit RabbitMQ, Redis, Supabase PostgreSQL und Supabase Auth sowie E2E-Szenarien mit mindestens zwei Clients.

## 4. Sicherheits- und Datenschutzanforderungen

Die folgenden Regeln konkretisieren die Sicherheitsgrenze der Baseline:

1. Private E2EE-Schlüssel dürfen das Endgerät nicht verlassen.
2. Klartextnachrichten dürfen nicht an Traefik, Gateway, Broker, Worker oder Datenbank gesendet werden.
3. Passwörter dürfen nicht im Anwendungsschema gespeichert oder durch einen selbst entwickelten Service geprüft werden; die Identitätsverwaltung liegt bei Supabase Auth.
4. Eine Nachricht darf nur nach erfolgreicher Token-, Mitgliedschafts- und Signaturprüfung veröffentlicht werden.
5. Signaturen müssen mindestens `messageId`, `senderId`, `targetId`, `timestamp`, den verschlüsselten AES-Schlüssel, den IV und den Ciphertext binden.
6. TLS muss für externe HTTP- und WebSocket-Kommunikation verwendet werden.
7. Fehlgeschlagene Autorisierung darf keine Information über geschützte Nachrichteninhalte preisgeben.
8. Logs dürfen keine Passwörter, privaten Schlüssel, Klartexte oder vollständigen Zugriffstokens enthalten.
9. Verschlüsselte Daten, Schlüsselmetadaten und Zugriffsberechtigungen müssen logisch getrennt verwaltet werden.
10. Für den PoC gelten Web Crypto API, ECDH auf `secp256r1`, ECDSA auf `secp256r1`, AES-GCM mit 256 Bit und das Single-Device-Modell. KDF, Key-Wrapping, Schlüsselpaare und kanonische Signaturkodierung müssen vor der Implementierung im Protokollvertrag dokumentiert werden.

TLS schützt den Transportkanal, ersetzt aber keine Ende-zu-Ende-Verschlüsselung. E2EE schützt den Nachrichteninhalt auch vor vermittelnden Servern; sie schützt nicht automatisch alle Metadaten [R6, R14].

## 5. Daten- und Schnittstellenbaseline

### 5.1 Logische Datenobjekte

Die nachfolgenden logischen Objekte bilden die gemeinsame Grundlage für [Datenhaltung](Datenhaltung), Services und Diagramme:

| Objekt | Mindestinhalt | Autoritative Ablage |
| --- | --- | --- |
| Benutzerkonto | stabile `auth.users.id`, Identitäten, Auth-Metadaten und Sitzungsbezug | verwaltetes Supabase-`auth`-Schema |
| Benutzerprofil | `user_id` als Referenz auf `auth.users.id`, Benutzername, Anzeigename, Zeitstempel | Supabase-PostgreSQL-Anwendungsschema |
| Öffentlicher Schlüssel | `key_id`, Benutzerbezug, Algorithmus beziehungsweise Protokollversion, Schlüsselmaterial, Fingerprint, Status, Gültigkeitsdaten | Supabase-PostgreSQL-Anwendungsschema |
| Raum | `room_id`, Raumtyp, Name, Ersteller, Zeitstempel | Supabase-PostgreSQL-Anwendungsschema |
| Mitgliedschaft | Raum, Benutzer, Mitgliedschaftsstatus, Beitritts- und Austrittszeit | Supabase-PostgreSQL-Anwendungsschema |
| Nachrichten-Schlüsselumschlag | `messageId`, Empfänger beziehungsweise Ziel, verschlüsselter AES-Schlüssel, Verfahren und Zeitstempel | Supabase-PostgreSQL-Anwendungsschema |
| Nachricht | `messageId`, `senderId`, `targetId`, `timestamp` als Unix-Millisekundenwert, verschlüsselter AES-Schlüssel, IV, Ciphertext und Signatur | Supabase-PostgreSQL-Anwendungsschema |
| Systembestätigung | Nachricht, Bestätigungstyp (`server_ack` oder `delivery_ack`), Empfängerbezug, Zeitstempel | optional Supabase PostgreSQL beziehungsweise Event-Vertrag; kein `read_ack` |
| Presence | Benutzer, Status und Ablaufzeit | Redis mit TTL |
| WebSocket-Ticket | zufälliges Einmal-Ticket, Benutzerreferenz und Ablaufzeit | Redis mit TTL |

Die Datenhaltung speichert keine Passwörter, privaten Schlüssel, Klartexte oder unverschlüsselten AES-Schlüssel. Persistierte verschlüsselte Payloads und dafür vorgesehene Redis-Daten müssen at rest geschützt werden. Für Redis-Daten gilt grundsätzlich eine harte Aufbewahrungs-TTL von 30 Tagen; kurzlebige Sicherheits- und Laufzeitdaten wie WebSocket-Tickets mit 30 Sekunden TTL und Presence-Daten mit ihrer operativen TTL behalten ihre jeweils kürzere TTL. Das Datenformat muss den verschlüsselten AES-Schlüssel zusammen mit IV und Ciphertext enthalten. `stored_seq` kann als Cursor für die Historienabfrage verwendet werden; es bezeichnet die Reihenfolge erfolgreicher Speicherung und ist keine Garantie für eine globale fachliche Nachrichtenreihenfolge.

### 5.2 Nachrichten- und Queue-Vertrag

Der verbindliche PoC-Vertrag verwendet den Topic-Exchange `chat_events` und folgende Routing-Schlüssel:

- `msg.private.<empfängerId>` für private Nachrichten;
- `msg.group.<gruppeId>` für Gruppennachrichten;
- `storage.queue` als permanente Queue mit Binding auf `msg.#`;
- `delivery.queue` als permanente Queue für den Delivery Service;
- Redis-Zuordnung `userId -> gatewayId` sowie interne Pub/Sub-Kanäle für die Zustellung an den richtigen Gateway-Knoten;
- `chat_dlq_storage` als Dead-Letter-Queue nach drei fehlgeschlagenen Persistenzversuchen.

Der Nachrichtenkörper verwendet mindestens folgende JSON-Struktur:

```json
{
  "messageId": "uuid-v4",
  "senderId": "user-123",
  "targetId": "user-456-or-group-789",
  "timestamp": 1782129600000,
  "payload": {
    "encryptedKey": "base64...",
    "iv": "base64...",
    "ciphertext": "base64...",
    "signature": "base64..."
  }
}
```

`targetId` bezeichnet bei privaten Nachrichten den Empfänger und bei Gruppennachrichten die Gruppe. `timestamp` wird als unveränderter Unix-Timestamp in Millisekunden vom Absender-Client erzeugt. Der Vertrag darf keinen Klartext und keine privaten Schlüssel enthalten. Die Signatur muss die für die Integritätsprüfung relevanten Felder in einer dokumentierten kanonischen Darstellung binden. Systembestätigungen dürfen nur `server_ack` und `delivery_ack` enthalten; `read_ack` ist ausgeschlossen.

## 6. Literaturgestützte Begründung und Traceability

| Begründung | Zugeordnete Anforderungen | Quelle |
| --- | --- | --- |
| Anforderungen müssen eindeutig, prüfbar und nachvollziehbar sein. | alle FA und NFA | [R1] |
| WebSockets ermöglichen bidirektionale Echtzeitkommunikation. | FA-01, NFA-07 | [R2] |
| Reverse Proxy und Router entkoppeln öffentliche Zugriffe von Gateway-Instanzen. | FA-02, FA-12, FA-13 | [R3] |
| Supabase Auth verwaltet Benutzerkonten, Sitzungen und JWT-Ausgabe über einen dedizierten Auth-API-Server und ein geschütztes `auth`-Schema. | FA-03, FA-13, NFA-09 | [R4] |
| Supabase-JWTs können serverseitig über die projektbezogene JWKS-Schnittstelle verifiziert werden. | FA-03, NFA-03 | [R5] |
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
| Web Crypto API und aktuelle Kryptografie-Leitlinien unterstützen AES-GCM, ECDH und ECDSA; die projektspezifische Auswahl wird durch das Team festgelegt. | FA-06, FA-07 | [R16, R17, R18, R19] |
| RabbitMQ bewahrt Reihenfolge nur unter bestimmten Queue-, Producer- und Consumer-Bedingungen; die fachliche Raumreihenfolge wird deshalb im Frontend über Client-Timestamps hergestellt. | FA-08, FA-10 | [R20, R21] |
| RPO und RTO sind organisations- und geschäftsabhängige Wiederherstellungsziele; für den PoC wurden konkrete Testgrenzen bestätigt. | NFA-04, NFA-05, NFA-07 | [R22] |
| Read Receipts besitzen neben ihrem Nutzwert auch Datenschutz- und Belastungsrisiken; sie werden im PoC ausgeschlossen. | FA-10, NFA-09 | [R23, R24] |

## 7. Akzeptanz- und Testszenarien

| ID | Szenario | Erwartetes Ergebnis | Bezug |
| --- | --- | --- | --- |
| AT-01 | Benutzer registriert sich beziehungsweise meldet sich über Supabase Auth an. | Der Client erhält eine gültige Supabase-Identität und ein signiertes Zugriffstoken; das Gateway akzeptiert das gültige Token. | FA-03, NFA-03 |
| AT-02 | Anfrage mit fehlendem, manipuliertem oder abgelaufenem Token. | Das Gateway verweigert den Zugriff; es werden keine geschützten Daten preisgegeben. | FA-03, NFA-03 |
| AT-03 | Zwei Benutzer bauen WebSocket-Verbindungen auf. | Beide Clients fordern zunächst ein mit einem gültigen Supabase-JWT autorisiertes Ticket an. Jedes Ticket kann genau einmal innerhalb von 30 Sekunden verwendet werden; beide Verbindungen sind bidirektional nutzbar. | FA-01, FA-03 |
| AT-04 | Benutzer A ruft den öffentlichen Schlüssel von Benutzer B ab und erstellt einen Raum. | Der Schlüssel ist eindeutig zugeordnet; die Mitgliedschaft wird gespeichert. Beim Senden einer Nachricht wird der neue AES-Schlüssel für das Ziel verschlüsselt. | FA-04, FA-05, FA-06 |
| AT-05 | Benutzer A sendet einen gültigen verschlüsselten und signierten Payload. | Mitgliedschaft und Signatur werden geprüft; RabbitMQ erhält die Nachricht. | FA-05, FA-07, FA-08 |
| AT-06 | Ein signiertes Nachrichtenfeld oder die Signatur wird manipuliert. | Die Nachricht wird abgewiesen, weder gespeichert noch zugestellt. | FA-07, NFA-02 |
| AT-07 | Storage Worker verarbeitet eine gültige Nachricht. | Supabase PostgreSQL enthält genau einen Datensatz; die RabbitMQ-Nachricht wird erst nach dem Commit bestätigt. | FA-09, NFA-04 |
| AT-08 | Eine Nachricht wird doppelt zugestellt. | Die Idempotenzprüfung verhindert einen doppelten fachlichen Datensatz. | FA-09 |
| AT-09 | Ein nicht behebbarer Speicherfehler tritt auf. | Es gibt keine falsche Persistenzbestätigung; nach drei fehlgeschlagenen Versuchen wird die Nachricht nachvollziehbar in `chat_dlq_storage` abgelegt. | FA-09, NFA-04 |
| AT-10 | Empfänger ist online und an einem anderen Gateway verbunden. | Der Delivery Service liest die Gateway-Zuordnung aus Redis und übergibt den verschlüsselten Payload per Redis Pub/Sub an das richtige Gateway; dieses stellt ihn über WebSocket zu. | FA-08, FA-10, FA-12 |
| AT-11 | Empfänger ist offline. | Die Nachricht bleibt in Supabase PostgreSQL verfügbar und wird nach der nächsten Anmeldung inkrementell nachgeladen. | FA-10, NFA-01 |
| AT-12 | Eine Gateway- oder Worker-Instanz fällt aus. | Andere Anwendungsknoten bleiben bei verfügbarer geteilter Infrastruktur funktionsfähig; der Client kann neu verbinden. | FA-12, NFA-05 |
| AT-13 | Ein Container wird neu gestartet. | Persistierte Raum- und Chatdaten bleiben erhalten. | FA-09, FA-13, NFA-04 |
| AT-14 | Zwei Clients führen einen vollständigen Chatdurchlauf aus. | Die Nachricht wird nur auf den Clients entschlüsselt; Server, Broker, Worker und Datenbank enthalten keinen Klartext. Der private Schlüssel bleibt als nicht exportierbarer Schlüssel im Browser-Speicher. | FA-06, NFA-01 |
| AT-15 | Ein Backup wird in einer leeren Umgebung wiederhergestellt. | Die fachlich erforderlichen Raum- und verschlüsselten Nachrichtendaten sind wieder verfügbar. | NFA-04 |
| AT-16 | Die CI-Pipeline führt die Tests aus. | Unit-, Integrations- und E2E-Tests laufen reproduzierbar; das definierte Coverage-Ziel wird berichtet. | NFA-10 |
| AT-17 | Der Browser-Speicher eines Benutzers wird gelöscht. | Der alte private Schlüssel ist nicht wiederherstellbar; der Benutzer muss ein neues Schlüsselpaar registrieren. | FA-06 |
| AT-18 | Nachrichten eines Raums treffen live und aus der Historie in unterschiedlicher Reihenfolge ein. | Das Frontend sortiert beide Datenmengen nach dem unveränderten Unix-Timestamp in Millisekunden; bei Gleichstand wird deterministisch nach `messageId` aufgelöst. | FA-10, NFA-07 |
| AT-19 | Eine Nachricht wird serverseitig persistiert und an einen online verbundenen Empfänger zugestellt. | Der Absender erhält einen `server_ack`, der Empfänger eine `delivery_ack`; es wird kein `read_ack` erzeugt oder gespeichert. | FA-09, FA-10, NFA-09 |

Eine strikte globale Nachrichtenreihenfolge wird durch diese Anforderungen nicht garantiert. Falls das Projekt eine Reihenfolge benötigt, muss sie als eigene fachliche Garantie mit einem Verfahren und einem Testkriterium ergänzt werden.

## 8. Quellenlage und Abgleich mit den übrigen Wiki-Seiten

Die Quellenlage muss zwischen einer abgeschlossenen Wiki-Seite und einer ausdrücklich bestätigten Teamentscheidung unterscheiden. In der vorherigen Revision wurden insbesondere Inhalte aus `Technologien-und-Programmiersprachen.md` und `Datenhaltung.md` wie eine fertige Baseline behandelt. Das war eine zu starke Aussage. Beide Seiten sind weiterhin Arbeitsstände und werden in dieser Revision nicht als abgeschlossene Quellen bewertet.

| Quelle | Bearbeitungsstatus | Was in dieser Anforderungsanalyse verwendet wird | Verbindlichkeit |
| --- | --- | --- | --- |
| `Systemarchitektur.md` | vollständig und maßgeblich | Systemziel, Komponentenbegriffe, E2EE-Grenze, RabbitMQ-basierte Entkopplung, Persistenz, Offline-Fähigkeit und horizontale Skalierung | einzige vollständig freigegebene Wiki-Quelle |
| Ausdrückliche Teamentscheidungen | bestätigt, aber keine Wiki-Seite | Supabase Auth statt Keycloak, Supabase PostgreSQL, Group & Room Service, Delivery Service mit `delivery.queue`, ECDH `secp256r1` mit ECDSA, Single-Device-E2EE, clientbasierte Raumreihenfolge über Unix-Millisekunden-Timestamps, WebSocket-Tickets, DLQ nach drei Versuchen, 30-Tage-TTL für Redis-Daten, genau zwei Rollen, Infrastruktur- und Identitätsverwaltung ohne Moderation sowie nur `server_ack` und `delivery_ack` | verbindlich, sofern im Team bestätigt; nicht mit dem Status anderer Wiki-Seiten verwechseln |
| `Technologien-und-Programmiersprachen.md` | unvollständiger Arbeitsstand | keine eigenständige fachliche Verbindlichkeit; Überschneidungen bleiben nur wegen der oben genannten Teamentscheidungen bestehen | nicht als abgeschlossen übernommen |
| `Datenhaltung.md` | unvollständiger Arbeitsstand | keine eigenständige fachliche Verbindlichkeit; Datenobjekte und optionale Zustell-/Lesestatus bleiben prüf- und synchronisationsbedürftig | nicht als abgeschlossen übernommen |
| `Dockerumgebung.md` | unvollständiger Arbeitsstand | keine verbindliche Infrastrukturquelle | später aus der Baseline ableiten |
| `Testkonzept.md` | unvollständiger Arbeitsstand | keine verbindliche Testquelle; die Akzeptanztests in Abschnitt 7 sind die vorläufige Anforderungsgrundlage | später aus FA/NFA/AT ableiten |
| `Use‐Case‐Diagramm.md` | unvollständiger Arbeitsstand | kein abgeschlossener Use-Case-Bestand; die zwei Rollen und die Use Cases werden aus diesem Dokument abgeleitet | aktueller Inhalt nicht maßgeblich |
| `Home.md`, `Stakeholder.md`, `UML‐-und-Anforderungsdiagramme.md`, `Probleme-bei-der-Umsetzung.md` | unvollständig beziehungsweise Platzhalter | keine abgeschlossene Anforderungsquelle | später ergänzen und synchronisieren |

### 8.1 Festgestellte Abweichung innerhalb der maßgeblichen Architekturquelle

`Systemarchitektur.md` ist die einzige als fertig gesetzte Wiki-Quelle. Die dort beschriebenen Komponenten Group & Room Service sowie Delivery Service mit `delivery.queue` und Redis-Gateway-Routing werden durch die aktuelle Teamentscheidung bestätigt. Abweichungen bestehen weiterhin beim Identitäts- und Datenhaltungsmodell sowie beim Kryptografieprofil: Supabase Auth ersetzt den selbst entwickelten Auth Service und Keycloak, Supabase PostgreSQL ersetzt die Datenbankalternative PostgreSQL/MongoDB, und pro Nachricht wird ein neuer AES-Schlüssel verwendet statt eines zentralen Raumschlüssels.

Diese Abweichung darf nicht stillschweigend als Übereinstimmung dargestellt werden. Für die Anforderungsanalyse werden die späteren Teamentscheidungen als explizite Entscheidungen dokumentiert; bevor andere Seiten als Implementierungs- oder Diagrammvorlagen erstellt werden, muss die fertige `Systemarchitektur.md` entweder auf diese Entscheidungen synchronisiert oder die Abweichung vom Team ausdrücklich zurückgenommen werden. Das ist eine Synchronisationsaufgabe, keine Begründung dafür, die unvollständigen anderen Seiten als fertig zu behandeln.

### 8.2 Ergebnis und Empfehlung

Die Anforderungsanalyse ist als fachliche Ableitungsbasis geschlossen. Sie nimmt keine der übrigen Wiki-Seiten als vollständig an. Die Festlegung auf genau zwei Rollen ist erledigt: `Nutzer` und `Administrator`; eine zusätzliche Moderator- oder Raumadministratorrolle wird nicht eingeführt.

Die Quellenlage sollte nicht unbesprochen bleiben, aber sie muss auch nicht in jeder Folgeseite erneut diskutiert werden. Ein einmaliger Hinweis wie dieser Abschnitt reicht aus. Danach sollen die anderen Seiten aus dieser Baseline und der synchronisierten `Systemarchitektur.md` abgeleitet werden.

Die empfohlene Reihenfolge für die weitere Dokumentation lautet:

1. `Systemarchitektur.md` redaktionell auf Supabase Auth, Supabase PostgreSQL sowie den bestätigten Delivery Service synchronisieren.
2. `Dockerumgebung.md`, `Testkonzept.md`, Use Cases sowie UML-Diagramme aus dieser finalisierten Baseline ableiten.
3. `Datenhaltung.md` und die Technologie-Seite auf dieselben Begriffe, Datenobjekte, Schnittstellen und Queue-Verträge synchronisieren.
4. Danach können Implementierung, Migrationen und konkrete Infrastrukturkonfiguration beginnen.

## 9. Festgelegte Entscheidungen und Implementierungsgrenzen

### 9.1 Durch das Team bestätigte PoC-Entscheidungen

Die folgenden Entscheidungen wurden für den PoC bestätigt und sind Bestandteil dieser Baseline:

| Thema | Bestätigte Entscheidung |
| --- | --- |
| Identität | Supabase Auth verwaltet Accounts, Passwörter, Sitzungen, Token-Refresh und JWT-Ausgabe; Keycloak entfällt. Ein eigener Dienst darf keine Passwörter direkt aus der Datenbank prüfen. |
| E2EE-Modell | Hybride Verschlüsselung im Client über die Web Crypto API; AES-GCM mit 256 Bit und neuer AES-Schlüssel pro Nachricht |
| Schlüsselverwaltung | Ein Gerät pro Benutzer; privater Schlüssel nicht exportierbar in IndexedDB; keine Wiederherstellung nach Browser- oder Geräteverlust |
| WebSocket-Authentifizierung | HTTP-POST auf `/api/ws-ticket`, Prüfung des Supabase-JWTs im Gateway, zufälliges Redis-Ticket mit 30 Sekunden TTL, sofortige Löschung nach einmaliger Verwendung |
| Messaging | Topic-Exchange `chat_events`; `msg.private.<empfängerId>` und `msg.group.<gruppeId>`; permanente `storage.queue` und `delivery.queue` |
| Persistenzfehler | Höchstens drei Verarbeitungsversuche; danach Weiterleitung an `chat_dlq_storage` |
| Delivery Service | Verbindlicher PoC-Bestandteil; konsumiert `delivery.queue`, ermittelt die Gateway-Zuordnung in Redis und löst die Zustellung über Redis Pub/Sub und das zuständige Gateway aus |
| Kryptografieprofil | ECDH auf `secp256r1` für die Schlüsselvereinbarung, ECDSA auf `secp256r1` für Signaturen und AES-GCM mit 256 Bit mit neuem AES-Schlüssel pro Nachricht. Die genaue KDF-/Key-Wrapping-Kodierung bleibt technische Ausarbeitung. |
| Nachrichtenreihenfolge | Eventual Consistency pro Raum im Frontend; der Client erzeugt einen Unix-Timestamp in Millisekunden, der unverändert gespeichert wird. Das Frontend sortiert Live- und Historiennachrichten nach diesem Wert; Vector Clocks sind nicht vorgesehen. |
| Aufbewahrung und at-rest-Schutz | Verschlüsselte Payloads und dafür vorgesehene Redis-Daten werden at rest geschützt. Redis-Daten erhalten grundsätzlich eine harte TTL von 30 Tagen; WebSocket-Tickets und Presence behalten ihre kürzeren operativen TTLs. |
| Rollenmodell | Genau zwei Rollen: `Nutzer` und `Administrator`. Der Administrator ist für Infrastruktur- und Identitätsmanagement zuständig, aber nicht für Moderation und darf weder private Schlüssel noch Nachrichtenklartexte einsehen. |
| Bestätigungen | Nur `server_ack` und `delivery_ack`; es gibt keine Lesebestätigung (`read_ack`). |
| PoC-Leistungsziele | 50 gleichzeitig verbundene Clients, 20 akzeptierte Nachrichten pro Sekunde, höchstens 1 Sekunde p95-Live-Latenz, höchstens 5 Minuten Wiederanlaufzeit und RPO 0 nach `server_ack`. |

### 9.2 Finalisierte Aufbewahrungs- und Betriebsentscheidungen

Die folgenden Entscheidungen schließen die zuvor offenen Punkte O-04 und O-05 für den PoC:

| Thema | Finalisierte PoC-Entscheidung |
| --- | --- |
| Nachrichten und Systembestätigungen | Verschlüsselte Nachrichten sowie `server_ack` und `delivery_ack` werden 30 Tage in Supabase PostgreSQL aufbewahrt und anschließend automatisiert gelöscht. |
| Benutzer-, Raum- und Mitgliedschaftsdaten | Diese Daten bleiben bis zur Konten- beziehungsweise Raumlöschung erhalten. Public-Key-Versionen werden nicht vor den von ihnen referenzierten Nachrichten gelöscht. |
| Redis | Redis-Daten erhalten grundsätzlich eine maximale TTL von 30 Tagen. WebSocket-Tickets laufen nach 30 Sekunden ab; Presence-Daten behalten ihre kürzere operative TTL. |
| DLQ | Nicht erfolgreich persistierbare Nachrichten bleiben höchstens 7 Tage in `chat_dlq_storage` und werden danach gelöscht oder für die Fehleranalyse exportiert. |
| Backups und Wiederherstellung | Supabase-Backups unterliegen dem Backup-Fenster des verwendeten Managed-Tarifs. Die fachliche Löschung aus der aktiven Datenbank garantiert keine sofortige Entfernung aus bereits erstellten Backups. |
| Betriebsmodell | Der PoC verwendet ein verwaltetes Supabase-Projekt. Das lokale Supabase-CLI-Profil dient reproduzierbaren Entwicklungs- und Integrationstests; vollständiges Self-Hosting ist nicht Bestandteil dieses PoC. |

### 9.3 Recherchierte Entscheidungsgrundlagen und technische Ausarbeitungen

Die Recherche begründet die getroffenen Entscheidungen. Die verbleibenden Punkte sind technische Ausarbeitungen und keine offenen fachlichen Entscheidungen.

#### Kryptografieprofil: O-01 erledigt

Die Web Crypto API stellt die benötigten Primitive bereit, versteht sich aber ausdrücklich als technische Schnittstelle und nicht als Auswahlberatung für Anwendungen [R16]. Die W3C-Leitlinien empfehlen authentifizierte Verschlüsselung wie AES-GCM und nennen ECDSA als geeignetes Signaturverfahren [R17]. NIST standardisiert AES-GCM sowie Verfahren für elliptische Diffie-Hellman-Schlüsselvereinbarung [R18, R19].

Das Team hat ECDH auf `secp256r1` für die Schlüsselvereinbarung und ECDSA auf `secp256r1` für Signaturen ausgewählt. Die Auswahl der Algorithmen ist damit geschlossen. ECDH ist selbst kein Nachrichtenverschlüsselungsformat; für die Implementierung müssen noch die technische KDF-/Key-Wrapping-Variante, die Schlüsselpaare und die kanonische Signaturkodierung im Protokollvertrag beschrieben werden. Als technische Ausarbeitung bietet sich eine getrennte ECDH-/ECDSA-Schlüsselverwendung mit HKDF-SHA-256 für die Ableitung eines Schlüsselumschlags an. Das ist eine implementierungsnahe Empfehlung, keine neue Produktentscheidung.

#### Nachrichtenreihenfolge: O-02 erledigt

RabbitMQ kann die FIFO-Reihenfolge innerhalb einer einzelnen Queue und eines einzelnen Publishing-Kontexts bewahren; mehrere Producer, Consumer und Redeliveries verändern jedoch nicht automatisch die fachliche Reihenfolge [R20]. Lamport zeigt, dass verteilte Systeme zunächst nur eine partielle Ereignisordnung besitzen [R21].

Für den MVP ist deshalb die vom Team festgelegte Frontend-Reihenfolge maßgeblich: Der Client erzeugt beim Senden einen Unix-Timestamp in Millisekunden, der unverändert gespeichert wird. Das Frontend sortiert Live- und Historiennachrichten innerhalb eines Raums nach diesem Wert. Diese Regel ist eventual consistent und keine kausale oder serverseitige Totalordnung. Client-Uhren können abweichen; bei identischen Werten sollte `messageId` nur als deterministischer Tie-Breaker dienen.

#### Leistungsziele: O-03 erledigt

RTO bezeichnet die maximal akzeptierte Zeit bis zur Wiederherstellung eines Dienstes; RPO bezeichnet den maximal akzeptierten Zeitraum an Daten, dessen Verlust akzeptiert wird [R22]. Die Werte ergeben sich nicht aus der Chat-Technologie, sondern aus dem erwarteten Projektumfang, der Betriebsumgebung und der akzeptierten Ausfallfolge.

Für die lokale Docker-Compose-Umgebung gelten als bestätigte PoC-Ziele: 50 gleichzeitig verbundene Clients, 20 akzeptierte Nachrichten pro Sekunde, höchstens 1 Sekunde p95-Live-Latenz und höchstens 5 Minuten Wiederanlaufzeit nach einem Anwendungskomponenten-Neustart. Für eine durch `server_ack` bestätigte Persistenz gilt RPO 0. Diese Werte sind keine Produktions-SLA.

#### Aufbewahrung und Löschung: Entscheidung umgesetzt

Die DSGVO verlangt unter anderem Zweckbindung, Datenminimierung und Speicherbegrenzung sowie angemessene Maßnahmen für Vertraulichkeit, Integrität, Verfügbarkeit und Wiederherstellung [R15]. Daraus folgt jedoch keine einheitliche Aufbewahrungsdauer für euer Projekt.

Als PoC werden ausschließlich synthetische Testdaten verwendet. Verschlüsselte Nachrichten und Systembestätigungen werden 30 Tage in Supabase PostgreSQL aufbewahrt. Benutzer-, Raum- und Mitgliedschaftsdaten bleiben bis zur fachlichen Löschung bestehen. Supabase-Backups folgen dem Retentionsfenster des verwalteten Tarifs; die Anforderungsanalyse verspricht keine sofortige Entfernung bereits erstellter Sicherungskopien. Die technische Umsetzung der Verschlüsselung at rest und des täglichen Löschjobs wird in Datenhaltung und Betriebsdokumentation beschrieben.

#### Supabase-Betriebsmodell: Entscheidung umgesetzt

Supabase wird im PoC als verwaltete Plattform verwendet. Das lokale Supabase-CLI-Profil dient ausschließlich Entwicklung, Migrationen und Integrationstests. Vollständiges Self-Hosting würde zusätzliche Verantwortlichkeit für Updates, Härtung, Backups, Hochverfügbarkeit und Monitoring erzeugen [R25]; deshalb ist es nicht Teil des PoC. Die lokale Entwicklungsumgebung ist ebenfalls nicht mit einem produktiven Self-Hosting gleichzusetzen [R26].

#### Bestätigte Abgrenzungen: Administration und Bestätigungen

Der PoC kennt genau `Nutzer` und `Administrator`. Der Administrator ist für striktes Infrastruktur- und Identitätsmanagement vorgesehen; eine Moderationsrolle und serverseitige Inhaltsmoderation gibt es nicht. Der Administrator darf keinen Nachrichtenklartext und keine privaten Schlüssel einsehen.

Das System erzeugt nur `server_ack` und `delivery_ack`. Lesebestätigungen (`read_ack`) sind ausdrücklich ausgeschlossen. Untersuchungen zu Read Receipts stützen die datenschutzbewusste Abgrenzung [R23, R24]; die konkrete Entscheidung stammt jedoch aus dem Teammeeting.

## 10. Informationen, die aus dem Repository ableitbar sind

Ohne weitere fachliche Rückfrage können folgende Punkte als Dokumentations- und Konsistenzarbeit umgesetzt werden:

- die Komponentenrollen und Datenflüsse gemäß der Baseline in Architektur- und Docker-Dokumentation übertragen;
- die alte Keycloak- beziehungsweise selbst entwickelte Passwort-Authentifizierung in Systemarchitektur, Dockerumgebung und Testkonzept durch Supabase Auth ersetzen;
- RabbitMQ als verbindlichen Broker und Supabase PostgreSQL als Anwendungsdatenbank in `Home.md` und den Folgekapiteln vereinheitlichen;
- den bestätigten `chat_events`-Vertrag, `storage.queue`, `delivery.queue`, Redis-Gateway-Routing und `chat_dlq_storage` in Architektur, Datenhaltung und Tests übertragen;
- die bestätigte WebSocket-Ticket-Logik und das Single-Device-Modell in den Sicherheits- und Clientabschnitten dokumentieren;
- Use Cases, UML-Diagramme, Schnittstellentabellen und Testfälle aus den IDs FA/NFA/AT ableiten;
- Datenmodell, Queue-Vertrag und Akzeptanztests auf identische Begriffe und Feldnamen prüfen;
- Markdown-Struktur, interne Links, Tabellen, Quellenangaben und Zeichencodierung prüfen;
- konkrete Vorschläge für Routing-Key-Namen, Testdaten und Dokumentationsvorlagen vorbereiten, solange sie als Vorschlag und nicht als Teamentscheidung gekennzeichnet bleiben.

Diese Arbeiten ersetzen keine Entscheidung über zusätzliche Sicherheitsgarantien, eine Erweiterung des Produktumfangs oder rechtliche Aufbewahrungspflichten außerhalb der synthetischen PoC-Testdaten.

## 11. Literaturverzeichnis

- **[R1]** ISO/IEC/IEEE (2018): *ISO/IEC/IEEE 29148:2018 Systems and software engineering – Life cycle processes – Requirements engineering*. [ISO](https://www.iso.org/standard/72089.html).
- **[R2]** Fette, I. & Melnikov, A. (2011): *The WebSocket Protocol*. RFC 6455. [RFC Editor](https://www.rfc-editor.org/rfc/rfc6455).
- **[R3]** Traefik (o. J.): *HTTP Routers*. [Traefik Documentation](https://doc.traefik.io/traefik/routing/routers/).
- **[R4]** Supabase (o. J.): *Auth Architecture*. [Supabase Documentation](https://supabase.com/docs/guides/auth/architecture).
- **[R5]** Supabase (o. J.): *JSON Web Tokens*. [Supabase Documentation](https://supabase.com/docs/guides/auth/jwts).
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
- **[R25]** Supabase (o. J.): *Self-Hosting*. [Supabase Documentation](https://supabase.com/docs/guides/self-hosting).
- **[R26]** Supabase (o. J.): *Local Development & CLI*. [Supabase Documentation](https://supabase.com/docs/guides/local-development).
