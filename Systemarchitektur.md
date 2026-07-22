# Systemarchitektur: Verteiltes, persistentes und sicheres E2EE-Chat-System

Im Gegensatz zu klassischen, ephemeren (flüchtigen) Chat-Systemen, bei denen die Lebensdauer eines Kommunikationsraums strikt an die aktive Client-Verbindung gekoppelt ist (vgl. Melo et al. 2021), fokussiert sich die hier vorgestellte Architektur auf permanente Datenpersistenz, asynchrone Nachrichtenverarbeitung via RabbitMQ und eine kryptographische Zugangskontrolle. Auf den Einsatz zustandsloser JSON Web Tokens (JWT) wird dabei zugunsten eines stateful Session-Managements explizit verzichtet.

## System-Komponenten
Das System basiert auf einer modular aufgebauten Microservices-Architektur, um horizontale Skalierbarkeit und Ausfallsicherheit zu gewährleisten:

1. **Frontend (Web/Mobile App)**: Stellt die Benutzeroberfläche (UI) bereit, verwaltet lokal das asymmetrische Schlüsselpaar (Public/Private Key) des Nutzers im sicheren Speicher des Endgeräts und initiiert eine persistente WebSocket-Verbindung für den bidirektionalen Echtzeit-Datenaustausch.
2. **Chat-Gateway (API & WebSocket Gateway)**: Fungiert als zentraler Einstiegspunkt (Reverse Proxy). Es übernimmt das Routing von HTTP-Anfragen (wie Login-Prozesse oder Nutzersuchen) und hält die aktiven WebSocket-Verbindungen der Clients. Dieser wird mit Traefik umgesetzt.
3. **Auth Service**: Verantwortlich für die initiale Authentifizierung (Verifikation von Benutzernamen und Passwort) sowie das nachgelagerte Session-Management.
4. **Session Store (Redis)**: Ein In-Memory-Datenspeicher, der für ein hochperformantes, zustandsbehaftetes Session-Management eingesetzt wird.
5. **User & Directory Service**: Verwaltet die Benutzer-Metadaten, ermöglicht die globale Suche nach registrierten Benutzernamen und dient als Verzeichnis für die Verteilung der öffentlichen Schlüssel (Public Keys).
6. **Group & Room Service**: Verwaltet die logischen Strukturen, Berechtigungen und Metadaten von Einzel- sowie Gruppenchats.
7. **Message Broker (RabbitMQ)**: Entkoppelt den physischen Nachrichtenempfang von der persistenten Speicherung und der finalen Auslieferung, um Datenverluste bei Lastspitzen zu verhindern.
8. **Storage Service (Persistence)**: Ein eigenständiger Worker-Service, welcher Nachrichten aus der dedizierten RabbitMQ-Warteschlange konsumiert und diese dauerhaft in das Datenbanksystem überführt.
9. **Datenbank (PostgreSQL / MongoDB)**: Gewährleistet die relationale oder dokumentenbasierte Speicherung von Nutzerstammdaten, Chatraum-Konfigurationen und der historischen Chat-Historie.

## Authentifizierung & Session Management
Da aus Sicherheits- und Widerrufsgründen (Revocation) auf zustandslose JWT-Strukturen verzichtet wird, implementiert das System eine klassische, zustandsbehaftete Session-Architektur, welche den Sicherheitsrichtlinien des *Open Web Application Security Project* (OWASP o. J.) entspricht:

1. **Login-Prozess**: Das Frontend übermittelt die Credentials (`username` und `password`) über eine TLS-verschlüsselte Verbindung an das Chat-Gateway, welches die Anfrage an den *Auth Service* delegiert.
2. **Validierung**: Der *Auth Service* verifiziert das Passwort, welches serverseitig mittels starker, adaptiver Hashing-Verfahren (z. B. Argon2id oder bcrypt) abgeglichen wird, gegen die primäre Datenbank.
3. **Session-Generierung**: Nach erfolgreicher Verifikation generiert der Dienst eine kryptographisch sichere, nicht vorhersagbare Sitzungs-ID auf Basis des UUIDv4-Standards.
4. **Speicherung**: Diese Sitzungs-ID wird im *Redis Store* als Schlüssel hinterlegt und transient mit der internen User-ID des Nutzers verknüpft, wobei eine feste vordefinierte Lebensdauer (Time-to-Live, TTL) zugewiesen wird.
5. **Rückgabe**: Die Sitzungs-ID wird im HTTP-Response-Header als Cookie mit den Attributen `HttpOnly`, `Secure` und `SameSite=Strict` an den Client zurückgegeben, um Cross-Site-Scripting- (XSS) und Cross-Site-Request-Forgery-Angriffe (CSRF) effektiv zu unterbinden (vgl. OWASP o. J.).
6. **Zukünftige Requests**: Bei jeder nachfolgenden HTTP-Anfrage oder dem Aufbau einer WebSocket-Verbindung extrahiert das Gateway das Cookie, validiert die Sitzung direkt per In-Memory-Abfrage gegen den Redis-Cluster und leitet autorisierte Anfragen an die internen Microservices weiter.

## Kryptographie: Chat-Erstellung & Rechteprüfung
Das kryptographische Protokoll sichert die Vertraulichkeit durch eine Ende-zu-Ende-Verschlüsselung (E2EE) und garantiert die Authentizität sowie Integrität von Nachrichten durch digitale Signaturen.

### Einen neuen Chat starten
1. Nutzer A initiiert eine Suchanfrage über den *User Directory Service* und ruft den verifizierten öffentlichen Schlüssel (Public Key) von Nutzer B ab.
2. Das Frontend von Nutzer A generiert lokal einen kryptographisch starken, symmetrischen Daten-Schlüssel (kryptographischer Sitzungsschlüssel, z. B. AES-256 im GCM-Modus).
3. Dieser symmetrische Chat-Schlüssel wird anschließend mittels eines asymmetrischen Verfahrens (wie RSA-OAEP oder ECC/ECDH) zweifach verschlüsselt:
   - Einmal mit dem Public Key von Nutzer A (für die eigene Dekodierungsfähigkeit der Historie).
   - Einmal mit dem Public Key von Nutzer B (für den Empfänger).
4. Beide asymmetrisch verschlüsselten Chiffretexte des Chat-Schlüssels werden an den *Group & Room Service* übertragen und dort persistent in den Raum-Metadaten hinterlegt.
5. *Gruppenchats*: Bei der Skalierung auf Gruppenchats wird das Prinzip des Schlüsselverteilungsraums adaptiert. Der zentrale Chat-Schlüssel wird für jeden autorisierten Teilnehmer individuell mit dessen jeweiligem Public Key verschlüsselt und serverseitig gespeichert (vgl. Signal Messenger 2024).

### Rechteprüfung (Digitale Signatur vs. Private-Key-Exposition)
Um die Autorisierung eines Senders serverseitig zu überprüfen, ohne den geheimen privaten Schlüssel (Private Key) des Nutzers zu gefährden, wird ein mathematisches Signaturverfahren eingesetzt:

1. Nutzer A formuliert die Nachricht, verschlüsselt diese lokal mit dem symmetrischen Chat-Schlüssel und berechnet einen kryptographischen Hashwert (z. B. SHA-256) über den resultierenden Chiffretext sowie die Raum-ID.
2. Das Frontend von Nutzer A signiert diesen mathematischen Hashwert lokal auf dem Endgerät mit seinem *Private Key*. Der Private Key verlässt somit zu keinem Zeitpunkt die Sicherheitsdomäne des Clients.
3. Der verschlüsselte Payload, der berechnete Zeitstempel und die digitale Signatur werden an das Chat-Gateway übermittelt.
4. Der Server (Gateway/Room Service) lädt den authentifizierten *Public Key* von Nutzer A aus dem Verzeichnis und verifiziert die mathematische Validität der Signatur.
5. *Ergebnis*: Verläuft die mathematische Verifikation der Signatur erfolgreich, ist der kryptographische Beweis erbracht, dass der Absender im Besitz des korrespondierenden Private Keys ist und die Nachricht auf dem Transportweg nicht manipuliert wurde. Der Server autorisiert den Schreibvorgang, ohne jemals Einblick in den privaten Schlüssel oder den Klartext der Nachricht gehabt zu haben.

## Nachrichten-Routing via Message Broker (RabbitMQ)
Zur Gewährleistung einer hohen horizontalen Skalierbarkeit sowie zur Absorption von Lastspitzen (Spike-Shedding) wird die Nachrichtenverarbeitung durch den Einsatz von RabbitMQ nach dem Publish-Subscribe-Entwurfsmuster asynchron entkoppelt (vgl. RabbitMQ 2024):

1. **Publishing**: Das Chat-Gateway nimmt die mittels Signatur validierte, verschlüsselte Nachricht entgegen und publiziert diese unverzüglich an einen zentralen Exchange (z. B. `chat.messages.exchange`).
2. **Routing / Queues**: Der Exchange operiert als Nachrichtenverteiler (Fanout- oder Topic-Routing) und dupliziert die Nachricht deterministisch in zwei strukturell getrennte Warteschlangen (Queues):
   - `storage.queue`
   - `delivery.queue`
3. **Persistenz (Storage)**: Der *Storage Service* agiert als autonomer Consumer der `storage.queue`. Er entnimmt die verschlüsselten Datenpakete sequentiell und führt die persistente Speicherung in der Datenbank (PostgreSQL/MongoDB) durch, wodurch die persistente Chat-Historie unabhängig von der aktuellen Systemlast garantiert wird.
4. **Echtzeit-Zustellung (Delivery)**: Parallel dazu verarbeitet der *Delivery Service* die Daten aus der `delivery.queue`. Der Dienst gleicht die Ziel-User-IDs mit der Routing-Tabelle des Gateways ab. Liegt eine aktive WebSocket-Verbindung vor, wird das verschlüsselte Paket direkt im Push-Verfahren an den Client übermittelt. Befindet sich der Empfänger im Offline-Status, wird das Paket innerhalb der Delivery-Queue verworfen oder quersigniert; der Client synchronisiert die verpassten Datenbestände bei der nächsten Session-Initialisierung inkrementell aus der persistenten Datenbankhistorie.


# Queue deklaration
Die delivery_queue (wird vom` delivery-worker` ausgelesen).
Die storage_queue (wird vom `storage-worker` ausgelesen).

Oder

1-1 Topic Exchange:
`chat.private.<Empfänger-ID>` `delivery-worker` weiß mit welchem Server und hört auf Key.

Gruppenchats:
Eine Nachricht geht an den Routing Key `chat.group.<Gruppen-ID>`.

DLQ bei db health down
DLQ: `storage_failed_queue`.

Der `storage-worker` versucht, die Nachricht zu speichern. Klappt das nicht, lehnt er die Nachricht mit einem **NACK** (Negative Acknowledge) ohne Requeue ab. RabbitMQ schiebt sie daraufhin automatisch in die DLQ.

# Online / Offline

Wenn sich jemand am `auth-service` anmeldet oder die WebSocket-Verbindung am chat-gateway schließt, wird ein Event (wie `user.status.online` oder `user.status.offline`) an einen Exchange gesendet.
Der `user-directory-Service` lauscht auf diese Events und aktualisiert den Status im Cache oder in der Datenbank, damit andere Nutzer sofort sehen, dass der Kontakt online gekommen ist.

# Aufgaben des Group & Room Service

- Raum-Metadaten: Erstellt neue Chats (1-zu-1 oder Gruppen) und speichert wer Mitglied in welchem Chat ist.

- Schlüssel-Verteilung (Key Management): Wenn Nutzer A eine Gruppe mit Nutzer B und C erstellt, generiert Nutzer A einen AES-Schlüssel, verschlüsselt diesen mit den Public Keys von A, B und C und sendet das Paket an den Server. Der Group & Room Service speichert diese verschlüsselten Schlüssel ab.

- Zugriffskontrolle: Bevor Nutzer B den AES-Schlüssel für einen Raum herunterladen darf, prüft der Group & Room Service, ob Nutzer B wirklich Mitglied in diesem Raum ist.



![Diagramm](https://github.com/user-attachments/assets/7f9f6091-2ba9-4834-9b15-8bd76993237e)


# Skalierungskonzept: Worker-Instanzen und Competing Consumers
Ein zentrales Designziel der Microservices-Architektur dieses Chat-Systems ist die horizontale Skalierbarkeit. Besonders die Verarbeitung von Nachrichten (Speicherung und Zustellung) stellt bei vielen parallelen Nutzern einen Flaschenhals dar.

Um diesen aufzulösen, werden der `Storage Service` und der `Delivery Service` nicht als einfache Single-Thread-Anwendungen, sondern als skalierbare Worker-Pools (1...n Instanzen) konzipiert, die über RabbitMQ orchestriert werden. Dies folgt dem bewährten Competing Consumers Pattern.

## Das Competing Consumers Pattern
Wenn das Chat-Gateway eine neue Nachricht empfängt, pusht es diese in den RabbitMQ-Exchange. Der Exchange leitet Kopien der Nachricht in die `storage.queue` und die `delivery.queue` weiter.

Anstatt nun jeweils nur einen Service zu haben, der diese Queues abarbeitet, können wir dynamisch $n$ Instanzen des `Storage Service` und $m$ Instanzen des `Delivery Service` starten (z. B. als mehrere Docker-Container).

Alle $n$ Storage-Worker lauschen auf dieselbe `storage.queue`. RabbitMQ kümmert sich automatisch um das Load Balancing: Es verteilt die eingehenden Nachrichten nach dem Round-Robin-Prinzip an freie Worker.

Vorteil: Wenn 10.000 Nachrichten pro Sekunde eintreffen, verarbeitet Worker 1 die erste Nachricht, Worker 2 die zweite, usw. Die Last wird perfekt parallelisiert.

## Skalierung des Storage Service (1...n)
Der Schreibzugriff auf eine relationale oder dokumentenbasierte Datenbank ist ein I/O-intensiver Vorgang.
Durch multiple Worker-Threads kann das System Datenbank-Verbindungspools (Connection Pooling) effizient nutzen.
Spitzenlasten (Spikes), z. B. am Silvesterabend, führen nicht zum Absturz des Systems. Die Nachrichten sammeln sich schlimmstenfalls kurzzeitig in der RabbitMQ an (Puffer-Wirkung) und werden von den 1...n Workern kontinuierlich in die Datenbank weggeschrieben, sobald sie Kapazitäten haben.

## Skalierung des Delivery Service (1...n)
Der Delivery Service hat die rechenintensive Aufgabe, zu prüfen, ob ein Empfänger gerade online ist, und ihm die Nachricht per WebSocket zuzustellen.
Die Herausforderung (WebSocket Routing):
Wenn der Chat-Gateway auch auf 1...n Instanzen skalieren wird (was bei vielen Nutzern nötig ist), ist Nutzer A vielleicht mit Gateway 1 verbunden und Nutzer B mit Gateway 2.

Die Lösung über Redis Pub/Sub. Wenn Nutzer B eine WebSocket-Verbindung aufbaut, speichert das Gateway dies im zentralen Redis-Store ab (Mapping: User_B -> Gateway_2). Ein beliebiger Delivery Worker greift sich die Nachricht für Nutzer B aus der RabbitMQ. Der Worker fragt bei Redis an: "Wo ist Nutzer B?". Redis antwortet: "Auf Gateway 2". Der Worker sendet den Zustellbefehl (z. B. über einen internen Redis Pub/Sub-Kanal) direkt an Gateway 2.
Gateway 2 pusht die Nachricht über den offenen WebSocket an Nutzer B.


![Diagramm](https://github.com/user-attachments/assets/2f0d306e-4afb-4a79-8234-147bcc959062)


Durch diese Architektur ist das System vollständig horizontal skalierbar. Fängt das System an, bei der Auslieferung zu verzögern, können DevOps-Ingenieure einfach weitere Container des Delivery-Workers starten, ohne das restliche System anrühren zu müssen.

---

## Literaturverzeichnis

T. Melo, A. Barros et. al. 2021, 'An end-to-end cryptography based real-time chat', *IEEE Xplore / International Conference on Communication Systems*, Dok.-Nr. 9476399.

OWASP (o. J.), *Session Management Cheat Sheet*, OWASP Cheat Sheet Series, <https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html> [Zugriffsdatum: 8. Juli 2026].

RabbitMQ 2024, *RabbitMQ Tutorials: Part 3 - Publish/Subscribe*, Broadcom Inc., <https://www.rabbitmq.com/tutorials/tutorial-three-python.html> [Zugriffsdatum: 8. Juli 2026].

Signal Messenger 2024, *The Signal Protocol: Technical Specifications and Cryptographic Architectures*, Signal Messenger LLC, <https://signal.org/docs/> [Zugriffsdatum: 8. Juli 2026].