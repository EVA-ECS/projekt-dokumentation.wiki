# Systemarchitektur: Verteiltes, persistentes und sicheres E2EE-Chat-System

Im Gegensatz zu klassischen, ephemeren (flüchtigen) Chat-Systemen, bei denen die Lebensdauer eines Kommunikationsraums strikt an die aktive Client-Verbindung gekoppelt ist (vgl. Melo et al. 2021), fokussiert sich die hier vorgestellte Architektur auf permanente Datenpersistenz, asynchrone Nachrichtenverarbeitung via RabbitMQ und eine kryptographische Zugangskontrolle. Auf den Einsatz zustandsloser JSON Web Tokens (JWT) wird dabei zugunsten eines stateful Session-Managements explizit verzichtet.

## 1. System-Komponenten
Das System basiert auf einer modular aufgebauten Microservices-Architektur, um horizontale Skalierbarkeit und Ausfallsicherheit zu gewährleisten:

1. **Frontend (Web/Mobile App)**: Stellt die Benutzeroberfläche (UI) bereit, verwaltet lokal das asymmetrische Schlüsselpaar (Public/Private Key) des Nutzers im sicheren Speicher des Endgeräts und initiiert eine persistente WebSocket-Verbindung für den bidirektionalen Echtzeit-Datenaustausch.
2. **Chat-Gateway (API & WebSocket Gateway)**: Fungiert als zentraler Einstiegspunkt (Reverse Proxy, implementiert mit Traefik). Es übernimmt das Routing von HTTP-Anfragen (wie Login-Prozesse oder Nutzersuchen) und hält die aktiven WebSocket-Verbindungen der Clients.
3. **Auth Service**: Verantwortlich für die initiale Authentifizierung (Verifikation von Benutzernamen und Passwort) sowie das nachgelagerte Session-Management.
4. **Session Store (Redis)**: Ein In-Memory-Datenspeicher, der für ein hochperformantes, zustandsbehaftetes Session-Management eingesetzt wird.
5. **User & Directory Service**: Verwaltet die Benutzer-Metadaten, ermöglicht die globale Suche nach registrierten Benutzernamen und dient als Verzeichnis für die Verteilung der öffentlichen Schlüssel (Public Keys).
6. **Group & Room Service**: Verwaltet die logischen Strukturen, Berechtigungen und Metadaten von Einzel- sowie Gruppenchats (inklusive Raum-Metadaten und Schlüsselverteilung).
7. **Message Broker (RabbitMQ)**: Entkoppelt den physischen Nachrichtenempfang von der persistenten Speicherung und der finalen Auslieferung, um Datenverluste bei Lastspitzen zu verhindern.
8. **Storage Service (Persistence)**: Ein eigenständiger Worker-Service, welcher Nachrichten aus der dedizierten RabbitMQ-Warteschlange konsumiert und diese dauerhaft in das Datenbanksystem überführt.
9. **Datenbank (PostgreSQL / MongoDB)**: Gewährleistet die relationale oder dokumentenbasierte Speicherung von Nutzerstammdaten, Chatraum-Konfigurationen und der historischen Chat-Historie.

## 2. Authentifizierung, Session- & Präsenzmanagement

### Session Management
Da aus Sicherheits- und Widerrufsgründen (Revocation) auf zustandslose JWT-Strukturen verzichtet wird, implementiert das System eine klassische, zustandsbehaftete Session-Architektur, welche den Sicherheitsrichtlinien des *Open Web Application Security Project* (OWASP o. J.) entspricht:

1. **Login-Prozess**: Das Frontend übermittelt die Credentials (`username` und `password`) über supabase.
2. **Validierung**: Subapase verifiziert das Passwort.
3. **Session-Generierung**: Nach erfolgreicher Verifikation generiert der Dienst eine kryptographisch sichere, nicht vorhersagbare Sitzungs-ID auf Basis des UUIDv4-Standards.
4. **Speicherung**: Diese Sitzungs-ID wird im *Redis Store* als Schlüssel hinterlegt und transient mit der internen User-ID des Nutzers verknüpft, wobei eine feste vordefinierte Lebensdauer (Time-to-Live, TTL) zugewiesen wird.
5. **Rückgabe**: Die Sitzungs-ID wird im HTTP-Response-Header als Cookie mit den Attributen `HttpOnly`, `Secure` und `SameSite=Strict` an den Client zurückgegeben, um Cross-Site-Scripting- (XSS) und Cross-Site-Request-Forgery-Angriffe (CSRF) effektiv zu unterbinden (vgl. OWASP o. J.).
6. **Zukünftige Requests**: Bei jeder nachfolgenden HTTP-Anfrage oder dem Aufbau einer WebSocket-Verbindung extrahiert das Gateway das Cookie, validiert die Sitzung direkt per In-Memory-Abfrage gegen den Redis-Cluster und leitet autorisierte Anfragen an die internen Microservices weiter.

### Präsenzmanagement (Online / Offline-Status)
Das System nutzt eine eventgesteuerte Architektur zur Echtzeit-Aktualisierung des Nutzerstatus:
Meldet sich ein Nutzer am *Auth Service* an oder schließt er seine WebSocket-Verbindung am *Chat-Gateway*, wird unverzüglich ein entsprechendes Event (z. B. `user.status.online` oder `user.status.offline`) an einen dedizierten RabbitMQ-Exchange gesendet. Der *User & Directory Service* konsumiert diese Events und aktualisiert den Status in der Datenbank bzw. im In-Memory-Cache. Dadurch wird sichergestellt, dass andere Nutzer (Clients) Statusänderungen ihrer Kontakte verzögerungsfrei via Push-Benachrichtigung mitgeteilt bekommen.

## 3. Kryptographie und Raumverwaltung
Das kryptographische Protokoll sichert die Vertraulichkeit durch eine Ende-zu-Ende-Verschlüsselung (E2EE) und garantiert die Authentizität sowie Integrität von Nachrichten durch digitale Signaturen.

### Group & Room Service (Verwaltung und Zugriffskontrolle)
Der *Group & Room Service* orchestriert die logische Ebene der Chats:
* **Raum-Metadaten**: Erstellt und verwaltet neue Chats (1-zu-1 oder Gruppen) und führt Buch über die jeweiligen Mitgliedschaften.
* **Zugriffskontrolle**: Bevor ein Nutzer (z. B. Nutzer B) den verschlüsselten kryptographischen AES-Schlüssel für einen Raum abrufen darf, verifiziert der Service strikt, ob die anfragende User-ID tatsächlich als legitimes Mitglied in diesem Raum registriert ist.

### Einen neuen Chat starten (Schlüssel-Verteilung)
1. Nutzer A initiiert eine Suchanfrage über den *User & Directory Service* und ruft den verifizierten öffentlichen Schlüssel (Public Key) von Nutzer B ab.
2. Das Frontend von Nutzer A generiert lokal einen kryptographisch starken, symmetrischen Daten-Schlüssel (kryptographischer Sitzungsschlüssel, z. B. AES-256 im GCM-Modus).
3. Dieser symmetrische Chat-Schlüssel wird anschließend mittels eines asymmetrischen Verfahrens (wie RSA-OAEP oder ECC/ECDH) zweifach verschlüsselt:
   * Einmal mit dem Public Key von Nutzer A (für die eigene Dekodierungsfähigkeit der Historie).
   * Einmal mit dem Public Key von Nutzer B (für den Empfänger).
4. Beide asymmetrisch verschlüsselten Chiffretexte des Chat-Schlüssels werden an den *Group & Room Service* übertragen und dort persistent in den Raum-Metadaten hinterlegt.
5. **Gruppenchats**: Bei der Skalierung auf Gruppenchats wird das Prinzip des Schlüsselverteilungsraums adaptiert. Wenn Nutzer A eine Gruppe mit Nutzer B und C erstellt, generiert Nutzer A einen AES-Schlüssel, verschlüsselt diesen mit den Public Keys von A, B und C und sendet das Paket an den Server. Der *Group & Room Service* speichert diese für jeden autorisierten Teilnehmer individuell verschlüsselten Schlüssel serverseitig ab (vgl. Signal Messenger 2024).

### Rechteprüfung (Digitale Signatur vs. Private-Key-Exposition)
Um die Autorisierung eines Senders serverseitig zu überprüfen, ohne den geheimen privaten Schlüssel (Private Key) des Nutzers zu gefährden, wird ein mathematisches Signaturverfahren eingesetzt:

1. Nutzer A formuliert die Nachricht, verschlüsselt diese lokal mit dem symmetrischen Chat-Schlüssel und berechnet einen kryptographischen Hashwert (z. B. SHA-256) über den resultierenden Chiffretext sowie die Raum-ID.
2. Das Frontend von Nutzer A signiert diesen mathematischen Hashwert lokal auf dem Endgerät mit seinem *Private Key*. Der Private Key verlässt somit zu keinem Zeitpunkt die Sicherheitsdomäne des Clients.
3. Der verschlüsselte Payload, der berechnete Zeitstempel und die digitale Signatur werden an das *Chat-Gateway* übermittelt.
4. Der Server (Gateway/Room Service) lädt den authentifizierten *Public Key* von Nutzer A aus dem Verzeichnis und verifiziert die mathematische Validität der Signatur.
5. **Ergebnis**: Verläuft die mathematische Verifikation der Signatur erfolgreich, ist der kryptographische Beweis erbracht, dass der Absender im Besitz des korrespondierenden Private Keys ist und die Nachricht auf dem Transportweg nicht manipuliert wurde. Der Server autorisiert den Schreibvorgang, ohne jemals Einblick in den privaten Schlüssel oder den Klartext der Nachricht gehabt zu haben.

## 4. Nachrichten-Routing via Message Broker (RabbitMQ)
Zur Gewährleistung einer hohen horizontalen Skalierbarkeit sowie zur Absorption von Lastspitzen (Spike-Shedding) wird die Nachrichtenverarbeitung durch den Einsatz von RabbitMQ nach dem Publish-Subscribe-Entwurfsmuster asynchron entkoppelt (vgl. RabbitMQ 2024).

### Queue-Deklaration und Routing-Topologie
Das *Chat-Gateway* nimmt die mittels Signatur validierte, verschlüsselte Nachricht entgegen und publiziert diese unverzüglich an einen zentralen **Topic Exchange**. Das Routing erfolgt deterministisch basierend auf Routing-Keys:

* **1-zu-1 Chats**: Nachrichten werden an den Routing Key `chat.private.<Empfänger-ID>` gesendet.
* **Gruppenchats**: Nachrichten werden an den Routing Key `chat.group.<Gruppen-ID>` gesendet.

Der Exchange dupliziert die Nachricht in zwei strukturell getrennte Warteschlangen (Queues):
1. **`storage.queue`** (Konsumiert vom `storage-worker` zur asynchronen Datenbank-Sicherung).
2. **`delivery.queue`** (Konsumiert vom `delivery-worker` zur Live-Zustellung an den Client).

**Dead Letter Queue (DLQ):** 
Fällt das Datenbanksystem temporär aus (DB Health Down), versucht der `storage-worker` die Nachricht zu speichern. Schlägt dies fehl, lehnt der Worker die Nachricht mit einem **NACK** (Negative Acknowledge) ohne Requeue ab. RabbitMQ verschiebt diese Nachricht daraufhin automatisch in eine gesonderte `storage_failed_queue` (DLQ). Sobald die Datenbank wieder online ist, können die Nachrichten aus der DLQ verlustfrei nachverarbeitet werden.

### Verarbeitung der Queues
* **Persistenz (Storage)**: Der *Storage Service* entnimmt die verschlüsselten Datenpakete sequentiell und führt die Speicherung durch. Dadurch wird die persistente Chat-Historie unabhängig von der aktuellen Systemlast garantiert.
* **Echtzeit-Zustellung (Delivery)**: Der *Delivery Service* gleicht die Ziel-User-IDs mit der Routing-Tabelle ab. Liegt eine aktive WebSocket-Verbindung vor (der Worker weiß über den Routing-Key, welches Gateway zuständig ist), wird das Paket im Push-Verfahren übermittelt. Ist der Empfänger offline, wird das Paket in der Delivery-Queue verworfen; der Client synchronisiert die verpassten Datenbestände bei der nächsten Session-Initialisierung inkrementell aus der persistenten Datenbankhistorie.

![Diagramm Nachrichten-Routing](https://github.com/user-attachments/assets/7cf53adb-ceba-4d7a-ab26-2c907960cef0)

## 5. Skalierungskonzept: Worker-Instanzen und Competing Consumers
Ein zentrales Designziel der Microservices-Architektur dieses Chat-Systems ist die horizontale Skalierbarkeit. Besonders die Verarbeitung von Nachrichten (Speicherung und Zustellung) stellt bei vielen parallelen Nutzern einen potenziellen Flaschenhals dar. Um diesen aufzulösen, werden der `Storage Service` und der `Delivery Service` nicht als einfache Single-Thread-Anwendungen betrieben, sondern als skalierbare Worker-Pools (1...n Instanzen), die über RabbitMQ orchestriert werden.

### Das Competing Consumers Pattern
Wenn das *Chat-Gateway* eine neue Nachricht empfängt, pusht es diese in den RabbitMQ-Exchange, welcher Kopien in die `storage.queue` und die `delivery.queue` weiterleitet. Anstatt nur einen Service für die Abarbeitung bereitzustellen, können dynamisch $n$ Instanzen des `Storage Service` und $m$ Instanzen des `Delivery Service` (z. B. als mehrere Docker-Container) gestartet werden.

Alle Storage-Worker lauschen parallel auf dieselbe `storage.queue`. RabbitMQ übernimmt automatisch das Load Balancing und verteilt die eingehenden Nachrichten nach dem Round-Robin-Prinzip an freie Worker. Treffen beispielsweise 10.000 Nachrichten pro Sekunde ein, verarbeitet Worker 1 die erste Nachricht, Worker 2 die zweite usw. Die Last wird somit perfekt parallelisiert.

### Skalierung des Storage Service (1...n)
Der Schreibzugriff auf eine Datenbank ist ein I/O-intensiver Vorgang. Durch multiple Worker-Instanzen kann das System Datenbank-Verbindungspools (Connection Pooling) hocheffizient nutzen. Spitzenlasten (Spikes, z. B. am Silvesterabend) führen so nicht zum Absturz des Systems. Die Nachrichten sammeln sich schlimmstenfalls kurzzeitig als Puffer in RabbitMQ und werden von den Workern kontinuierlich in die Datenbank weggeschrieben, sobald Kapazitäten frei werden.

### Skalierung des Delivery Service (1...n) via Redis Pub/Sub
Der *Delivery Service* hat die rechenintensive Aufgabe, zu prüfen, ob ein Empfänger gerade online ist, und ihm die Nachricht per WebSocket zuzustellen.

**Die Herausforderung (WebSocket Routing):** 
Skaliert das *Chat-Gateway* ebenfalls auf mehrere Instanzen, ist Nutzer A unter Umständen mit Gateway 1 verbunden und Nutzer B mit Gateway 2. 

**Die Lösung (Redis Pub/Sub):**
Wenn Nutzer B eine WebSocket-Verbindung aufbaut, speichert das Gateway dieses Mapping (`User_B` -> `Gateway_2`) im zentralen Redis-Store ab. Ein beliebiger Delivery Worker greift sich die Nachricht für Nutzer B aus RabbitMQ und fragt bei Redis an: *"Wo ist Nutzer B?"*. Redis antwortet: *"Auf Gateway 2"*. Der Worker sendet den Zustellbefehl (z. B. über einen internen Redis Pub/Sub-Kanal) direkt an Gateway 2, welches die Nachricht über den offenen WebSocket an Nutzer B pusht.

![Diagramm Skalierungskonzept](https://github.com/user-attachments/assets/2f0d306e-4afb-4a79-8234-147bcc959062)

Durch diese Architektur ist das System vollständig horizontal skalierbar. Fängt das System an, bei der Auslieferung zu verzögern, können DevOps-Ingenieure einfach weitere Container des Delivery-Workers starten, ohne das restliche System anrühren zu müssen.

---

## Literaturverzeichnis

T. Melo, A. Barros et. al. 2021, 'An end-to-end cryptography based real-time chat', *IEEE Xplore / International Conference on Communication Systems*, Dok.-Nr. 9476399.

OWASP (o. J.), *Session Management Cheat Sheet*, OWASP Cheat Sheet Series, <https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html> [Zugriffsdatum: 8. Juli 2026].

RabbitMQ 2024, *RabbitMQ Tutorials: Part 3 - Publish/Subscribe*, Broadcom Inc., <https://www.rabbitmq.com/tutorials/tutorial-three-python.html> [Zugriffsdatum: 8. Juli 2026].

Signal Messenger 2024, *The Signal Protocol: Technical Specifications and Cryptographic Architectures*, Signal Messenger LLC, <https://signal.org/docs/> [Zugriffsdatum: 8. Juli 2026].