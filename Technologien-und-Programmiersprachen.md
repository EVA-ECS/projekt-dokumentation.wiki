# Technologien und Programmiersprachen

Ziel der Technologieanalyse

Für die Umsetzung des verteilten Chat-Systems werden die eingesetzten Technologien und Programmiersprachen nicht nur nach persönlicher Präferenz ausgewählt. Entscheidend sind die Anforderungen der geplanten Systemarchitektur:

bidirektionale Echtzeitkommunikation über WebSockets,
horizontale Skalierung mehrerer Gateway- und Worker-Instanzen,
asynchrone und zuverlässige Nachrichtenverarbeitung,
persistente Speicherung von Benutzern, Räumen und Nachrichten,
zustandsbehaftetes Session-Management,
Ende-zu-Ende-Verschlüsselung auf dem Client,
möglichst geringer Entwicklungs- und Wartungsaufwand.

Die Architektur sieht vor, dass private Schlüssel und Klartextnachrichten das Endgerät nicht verlassen. Das Frontend übernimmt daher die Verschlüsselung und Signierung, während Gateway, Message Broker, Worker und Datenbank ausschließlich verschlüsselte Nachrichten verarbeiten.

## Verwendete Technologien

| Technologie | Zweck | Begründung |
|--------------|-------|------------|
|Node.js| Laufzeitumgebung für Gateway und Backend-Services| Node.js eignet sich für netzwerk- und I/O-orientierte Anwendungen. Die Services warten überwiegend auf WebSocket-Nachrichten, HTTP-Anfragen, RabbitMQ, Redis oder PostgreSQL. Außerdem stehen passende Bibliotheken für alle benötigten Komponenten zur Verfügung| |
| Express| HTTP-API des Chat-Gateways und weiterer Services| Express ist ein schlankes Node.js-Webframework für HTTP-Routing und Middleware. Es lässt sich einfach mit einem HTTP-Server und einer WebSocket-Implementierung kombinieren.|
| WebSocket| Permanente Echtzeitverbindung zwischen Client und Gateway| WebSockets ermöglichen eine bidirektionale Kommunikationsverbindung, über die Client und Server jederzeit Daten senden können. Dadurch müssen Chatnachrichten nicht durch wiederholte HTTP-Anfragen abgefragt werden.|
| Traefik | Reverse Proxy, Routing und Load Balancing| Traefik bildet den gemeinsamen Einstiegspunkt des Systems. Es leitet HTTP- und WebSocket-Verbindungen an verfügbare Gateway-Instanzen weiter und kann Docker-Container über Labels dynamisch erkennen.| 
| RabbitMQ | Asynchrone Nachrichtenverarbeitung zwischen Services | RabbitMQ entkoppelt den Empfang einer Nachricht von ihrer Speicherung und Zustellung. Nachrichten können in getrennte Queues für Storage- und Delivery-Worker geleitet werden. Acknowledgements und Dead-Letter-Exchanges verbessern die Zuverlässigkeit bei Verarbeitungsfehlern.| 
| Redis |Session Store, Presence-Daten, Gateway-Zuordnung und Pub/Sub | Redis ermöglicht schnelle Zugriffe auf kurzlebige Zustände. Dazu gehören Sessions, Online-Status und die Zuordnung eines Benutzers zu einer Gateway-Instanz. Redis Pub/Sub kann Zustellbefehle an das zuständige Gateway verteilen.|
| PostgreSQL  | Dauerhafte Speicherung relationaler Daten | PostgreSQL speichert Benutzer, Räume, Mitgliedschaften, verschlüsselte Raumschlüssel und Chatnachrichten. Transaktionen und Write-Ahead Logging unterstützen Datenintegrität und zuverlässige Persistenz.| 
| Web Crypto API | Kryptographische Operationen im Webclient | Die Web Crypto API ermöglicht Schlüsselgenerierung, Verschlüsselung, Entschlüsselung, Hashing sowie digitale Signaturen direkt im Browser. Dadurch können private Schlüssel und Klartextnachrichten auf dem Endgerät verbleiben. |
| Argon2id | Sicheres Hashing von Benutzerpasswörtern | Passwörter werden nicht verschlüsselt oder im Klartext gespeichert, sondern mit einem absichtlich rechenintensiven Passwort-Hashing-Verfahren verarbeitet. OWASP empfiehlt Argon2id als bevorzugtes Verfahren.| 
| Docker  | Isolierte Ausführung der einzelnen Komponenten| Jeder Service wird mit seinen Abhängigkeiten in einem eigenen Container ausgeführt. Dadurch entstehen reproduzierbare und voneinander getrennte Laufzeitumgebungen.|
|Docker Compose | Gemeinsame Konfiguration und lokaler Start des Gesamtsystems| Docker Compose beschreibt Services, Netzwerke, Umgebungsvariablen und Volumes zentral in einer YAML-Datei. Das vollständige System kann dadurch mit wenigen Befehlen gestartet und beendet werden.|

## Begründung der einzelnen Technologien

### Node.js
Die Backend-Services des Chat-Systems sind überwiegend I/O-orientiert. Sie führen beispielsweise folgende Operationen aus:
* HTTP-Anfragen entgegennehmen,
* WebSocket-Verbindungen offen halten,
* Nachrichten an RabbitMQ senden,
* Nachrichten aus Queues konsumieren,
* Sessions in Redis prüfen,
* Daten in PostgreSQL speichern.

Die Services führen dagegen nur wenige lang laufende, CPU-intensive Berechnungen direkt in der Anwendung aus. Kryptographische Operationen werden größtenteils auf dem Client oder über native Kryptographie-Implementierungen ausgeführt.

Node.js stellt außerdem die Web Crypto API und das Modul node:crypto bereit. node:crypto enthält unter anderem Funktionen für Hashing, HMAC, Verschlüsselung, Entschlüsselung, Signierung und Signaturprüfung und verwendet dafür native OpenSSL-Funktionen.


### Express

Das Chat-Gateway benötigt eine HTTP-API, beispielsweise für:
* den Health-Check,
* Login-Anfragen,
* Session-Prüfungen,
* Benutzersuche,
* spätere Verwaltungsendpunkte.

Express ist ein minimales und flexibles Node.js-Webframework, das HTTP-Routing und Middleware zur Verfügung stellt. Es bildet nur eine dünne Schicht über den Funktionen von Node.js und kann daher gut mit dem bestehenden HTTP- und WebSocket-Server verbunden werden.

***

### WebSocket

Ein klassischer HTTP-Aufruf besteht normalerweise aus einer Anfrage und einer Antwort. Für ein Chat-System müsste der Client neue Nachrichten daher regelmäßig abfragen.

WebSockets stellen dagegen eine dauerhafte bidirektionale Kommunikationssitzung zwischen Browser und Server bereit. Nach dem Verbindungsaufbau können beide Seiten selbstständig Daten senden. Das eignet sich besonders für Chats, Benachrichtigungen und Statusänderungen.

Beispiel:
`Client A ───── WebSocket ───── Gateway 1
Client B ───── WebSocket ───── Gateway 2`



### Traefik
Traefik wird als zentraler Einstiegspunkt vor den Chat-Gateways eingesetzt:


`
                         ┌── Chat-Gateway 1
Client ── Traefik ──────┼── Chat-Gateway 2
                         └── Chat-Gateway 3
`

Der Client muss dadurch nicht wissen, wie viele Gateway-Instanzen existieren oder unter welchen internen Adressen diese erreichbar sind. Er verwendet immer dieselbe öffentliche Adresse.

Traefik kann:

* HTTP- und HTTPS-Anfragen routen,
* Verbindungen auf mehrere Instanzen verteilen,
* Docker-Container über Labels erkennen,
* WebSocket-Verbindungen weiterleiten,
* später TLS-Zertifikate verwalten.


Die offizielle Traefik-Dokumentation beschreibt Traefik als Reverse Proxy und Load Balancer für Microservices. Über den Docker-Provider können Routing und Load Balancing direkt anhand von Container-Labels konfiguriert werden.

### RabbitMQ
RabbitMQ übernimmt die zuverlässige und asynchrone Verteilung der verschlüsselten Chatnachrichten.

`
Chat-Gateway
      │
      ▼
RabbitMQ Exchange
      │
      ├── storage.queue  ── Storage Worker
      │
      └── delivery.queue ── Delivery Worker

`
Das Gateway muss nicht warten, bis die Datenbank die Nachricht gespeichert und der Empfänger sie erhalten hat. Es veröffentlicht die Nachricht zunächst beim Broker. Die zuständigen Worker verarbeiten sie anschließend unabhängig voneinander.

Vorteile:
* Entkopplung der Services,
* Pufferung bei Lastspitzen,
* parallele Verarbeitung durch mehrere Worker,
* getrennte Speicherung und Zustellung,
* Acknowledgements nach erfolgreicher Verarbeitung,
* Dead-Letter-Queue bei wiederholten Fehlern.

Im AMQP-Modell werden Nachrichten an Exchanges veröffentlicht. Die Exchanges verteilen sie anhand von Bindings an Queues, aus denen die Consumer sie verarbeiten.

RabbitMQ weist darauf hin, dass Acknowledgements für die Datensicherheit wichtig sind. Wird eine Nachricht nicht erfolgreich verarbeitet, kann sie erneut zugestellt oder über eine Dead-Letter-Konfiguration weitergeleitet werden


### Redis

Redis erfüllt in der Architektur mehrere Aufgaben:

1. Speicherung aktiver Sessions,
2. Speicherung des Online-Status,
3. Zuordnung eines Nutzers zur zuständigen Gateway-Instanz,
4. interne Kommunikation über Pub/Sub.

Beispiel für die Gateway-Zuordnung:


`
user:4711 → gateway-2

`
Ein Delivery Worker kann damit prüfen, über welches Gateway ein Empfänger aktuell erreichbar ist. Anschließend sendet er über einen Redis-Pub/Sub-Kanal einen Zustellauftrag an diese Gateway-Instanz

`
Delivery Worker
      │
      ▼
Redis: gateway-2-channel
      │
      ▼
Chat-Gateway 2
      │
      ▼
WebSocket des Empfängers

`

Redis dokumentiert node-redis als empfohlenen JavaScript-Client. Außerdem ermöglicht Redis Pub/Sub die Verteilung einer veröffentlichten Nachricht an alle aktuell abonnierten Teilnehmer eines Kanals.

Redis Pub/Sub besitzt allerdings eine At-most-once-Semantik. Ist ein Subscriber beim Senden nicht erreichbar, wird die Nachricht nicht später erneut zugestellt. Deshalb wird Redis Pub/Sub nur für kurzfristige interne Zustellbefehle verwendet. Die dauerhafte Chatnachricht wird unabhängig davon über RabbitMQ und PostgreSQL verarbeitet.

### PostgreSQL

PostgreSQL wird für dauerhaft zu speichernde Daten verwendet:

* Benutzerkonten,
* öffentliche Schlüssel,
* Chat-Räume,
* Gruppenmitgliedschaften,
* Berechtigungen,
* verschlüsselte Chat-Schlüssel,
* verschlüsselte Nachrichten,
* Zeitstempel und Zustellinformationen.

Diese Daten besitzen klare Beziehungen. Beispielsweise gehört eine Nachricht zu einem Raum und einem Absender, während ein Benutzer Mitglied in mehreren Räumen sein kann. Ein relationales Datenbanksystem ist für solche Strukturen geeignet.

PostgreSQL verwendet Write-Ahead Logging. Änderungen werden zunächst in das Transaktionsprotokoll geschrieben, bevor die eigentlichen Datendateien verändert werden. Dadurch werden Datenintegrität und Wiederherstellbarkeit unterstützt.

### Docker und Docker Compose

Alle Komponenten werden getrennt in Containern ausgeführt:

`
traefik
chat-gateway
auth-service
user-directory-service
room-service
storage-worker
delivery-worker
rabbitmq
redis
postgresql
`

Docker Compose ermöglicht es, diese Multi-Container-Anwendung in einer gemeinsamen YAML-Datei zu beschreiben. Dort werden unter anderem festgelegt:

* Images und Dockerfiles,
* Ports,
* Netzwerke,
* Volumes,
* Umgebungsvariablen,
* Abhängigkeiten,
* Anzahl der Instanzen.

Die Docker-Dokumentation beschreibt Compose als Werkzeug zum Definieren und Ausführen von Multi-Container-Anwendungen. Services, Netzwerke und Volumes werden in einer zentralen Konfiguration verwaltet.



## Programmiersprachen

| Sprache | Einsatzgebiet | Begründung |
|----------|---------------|------------|
| TypeScript | Webfrontend, Chat-Gateway, Auth Service, User Directory Service, Group & Room Service, Storage Worker und Delivery Worker| TypeScript ermöglicht Client- und Serverentwicklung in einer gemeinsamen Sprache. Die statische Typprüfung erkennt viele fehlerhafte Datenstrukturen bereits vor der Ausführung. Für WebSockets, RabbitMQ, Redis, PostgreSQL und Kryptographie stehen geeignete APIs und Bibliotheken zur Verfügung.|
|SQL |Datenbankschema, Abfragen, Migrationen und Transaktionen in PostgreSQL | Die persistenten Daten besitzen relationale Beziehungen. SQL ermöglicht strukturierte Abfragen, Constraints, Transaktionen und die Definition konsistenter Datenmodelle.|
|YAML| Docker-Compose- und Infrastrukturkonfiguration | Docker Compose und weitere Infrastrukturwerkzeuge verwenden YAML zur deklarativen Beschreibung von Services, Netzwerken, Volumes und Konfigurationen.|
| Python – untersuchte Alternative| Mögliche serverseitige Kryptographie oder einzelne Microservices| Python besitzt sehr gute Bibliotheken wie cryptography und PyNaCl. Für die vorliegende Architektur entsteht daraus jedoch kein entscheidender Vorteil, weil die Ende-zu-Ende-Verschlüsselung im Browser und nicht in einem serverseitigen Python-Dienst stattfinden soll.|


## Warum TypeScript statt Python?

### Python besitzt gute Kryptographie-Bibliotheken

Python wurde als mögliche Sprache ausdrücklich betrachtet. Die Bibliothek cryptography bietet unter anderem:

* symmetrische Verschlüsselung,
* authentifizierte Verschlüsselung,
* RSA,
* elliptische Kurven,
* digitale Signaturen,
* Hashverfahren,
* Schlüsselableitungsfunktionen.

Python ist daher grundsätzlich für kryptographische Anwendungen geeignet.

Die Entscheidung für TypeScript bedeutet somit nicht, dass Python unsicher oder ungeeignet wäre.

**Entscheidender Punkt: Die Verschlüsselung findet im Client statt**

Die geplante Architektur setzt auf Ende-zu-Ende-Verschlüsselung. Der private Schlüssel eines Benutzers verbleibt auf dessen Endgerät. Auch die Klartextnachricht soll das Endgerät nicht verlassen.

Der gewünschte Ablauf ist:

`
Klartextnachricht
      │
      ▼
Verschlüsselung im Browser
      │
      ▼
verschlüsselter Payload
      │
      ▼
Gateway → RabbitMQ → Worker → PostgreSQL
`

Ein serverseitiger Python-Kryptographie-Service würde dagegen beispielsweise so aussehen:

`
Browser
   │
   │ Klartext oder Schlüsselmaterial
   ▼
Python-Kryptographie-Service
   │
   ▼
verschlüsselter Payload
`
In diesem Fall könnte der Server vor der Verschlüsselung auf den Klartext zugreifen. Das würde dem Ziel widersprechen, dass nur die Kommunikationspartner die Nachrichten entschlüsseln können.

Python läuft außerdem nicht regulär als native Anwendungssprache im Browser. TypeScript wird dagegen zu JavaScript übersetzt und kann dort direkt die standardisierte Web Crypto API verwenden.

Die Web Crypto API stellt kryptographische Primitive für Browseranwendungen bereit. Dazu gehören sichere Zufallswerte, Schlüsselgenerierung, Verschlüsselung, Entschlüsselung, Hashing, Signierung und Verifikation.

**TypeScript kann ebenfalls sichere Kryptographie verwenden**

TypeScript implementiert kryptographische Algorithmen nicht selbst. Stattdessen werden etablierte APIs und Bibliotheken verwendet:

**Im Browser**
* Web Crypto API
* gegebenenfalls ein geprüftes libsodium-Binding

**In Node.js**
* Web Crypto API
* node:crypto
* gegebenenfalls libsodium

Node.js bietet eine Implementierung des Web-Crypto-Standards. Zusätzlich stellt node:crypto Wrapper für native OpenSSL-Funktionen zur Verfügung. Die eigentlichen kryptographischen Operationen werden somit nicht als selbst geschriebener TypeScript-Code ausgeführt.



## Zusätzlicher Aufwand eines gemischten Stacks

Würde ein Teil des Systems in Python und ein anderer Teil in TypeScript umgesetzt, müssten zwei Ökosysteme gepflegt werden:



| Einheitlicher TypeScript-Stack | Gemischter TypeScript-/Python-Stack |
|----------|---------------|
| ein primärer Paketmanager| npm und pip|
| eine zentrale Typdefinition| getrennte TypeScript- und Python-Modelle |
| ähnliche Dockerfiles | unterschiedliche Basisimages und Buildprozesse | 
| gemeinsame Testwerkzeuge| mehrere Testframeworks | 
| eine Laufzeitumgebung | Node.js und Python | 
| einfachere CI/CD-Pipeline| zusätzliche Build- und Prüfschritte |


Microservices erlauben grundsätzlich unterschiedliche Programmiersprachen. Eine zusätzliche Sprache sollte jedoch einen messbaren oder funktionalen Vorteil bieten. Für die bisher definierten Services wurde kein solcher Vorteil für Python festgestellt.


***

## Sprachwahl pro Komponente

### Frontend und Client-Kryptographie

**Auswahl:** TypeScript mit Web Crypto API

Aufgaben:

* Benutzeroberfläche,
* Verwaltung des öffentlichen und privaten Schlüssels,
* Generierung symmetrischer Chat-Schlüssel,
* Verschlüsselung und Entschlüsselung von Nachrichten,
* digitale Signierung,
* Signaturprüfung,
* Aufbau der WebSocket-Verbindung.

**Begründung:**

Die Kryptographie muss für das geplante **E2EE-Modell** auf dem Endgerät ausgeführt werden. Da das Frontend als Webanwendung vorgesehen ist, kann TypeScript direkt auf die Web Crypto API des Browsers zugreifen. Python würde hierfür eine zusätzliche Browser-Laufzeit oder eine WebAssembly-Lösung benötigen.


### Chat-Gateway
**Auswahl:** TypeScript mit Node.js, Express und ws

Aufgaben:

* HTTP-Anfragen entgegennehmen,
* WebSocket-Verbindungen verwalten,
* Sessions über Redis prüfen,
* verschlüsselte Nachrichten entgegennehmen,
* digitale Signaturen verifizieren,
* Nachrichten an RabbitMQ veröffentlichen,
* Nachrichten an verbundene Clients weiterleiten.

**Begründung:**

Das Gateway ist überwiegend I/O-orientiert. Node.js eignet sich für viele parallele Netzwerkverbindungen. Express stellt das HTTP-Routing bereit, während WebSockets für die dauerhafte Clientkommunikation verwendet werden.

Für JavaScript beziehungsweise Node.js existieren dokumentierte Clients für RabbitMQ und Redis. RabbitMQ stellt beispielsweise offizielle JavaScript-Tutorials mit dem amqp.node-Client bereit. Redis empfiehlt node-redis als JavaScript-Client.


### Auth Service
**Auswahl:**
**Aufgaben:*

**Begründung**

### User Directory Service

Auswahl: TypeScript mit Node.js

**Aufgaben:**

* Benutzerprofile verwalten,
* Benutzersuche bereitstellen,
* öffentliche Schlüssel speichern und ausliefern,
* Online-Status verwalten,
* Presence-Events verarbeiten.

**Begründung:**

Der Service besteht hauptsächlich aus HTTP-, Redis- und PostgreSQL-Operationen. Eine zusätzliche Python-Laufzeit bietet hierfür keinen erkennbaren Vorteil.


### Group & Room Service

**Auswahl:** TypeScript mit Node.js

**Aufgaben:**

* Einzel- und Gruppenräume verwalten,
* Mitgliedschaften und Berechtigungen prüfen,
* verschlüsselte Chat-Schlüssel speichern,
* Benutzer zu Gruppen hinzufügen oder entfernen.

**Begründung:**

Die Daten besitzen relationale Strukturen und werden in PostgreSQL gespeichert. TypeScript ermöglicht gemeinsame Definitionen für Räume, Teilnehmer, Rollen und verschlüsselte Schlüssel.


### Storage Worker

**Auswahl:** TypeScript mit Node.js

**Aufgaben:**

* Nachrichten aus storage.queue konsumieren,
* Nachrichtenstruktur validieren,
* verschlüsselte Daten in PostgreSQL speichern,
* Nachricht nach erfolgreicher Speicherung bestätigen,
* bei Fehlern ein NACK auslösen,
* fehlgeschlagene Nachrichten in eine Dead-Letter-Queue weiterleiten.

**Begründung:**

Der Storage Worker führt hauptsächlich RabbitMQ- und Datenbank-I/O aus. Python wäre ebenfalls technisch möglich, liefert für diese Aufgabe aber keinen ausreichenden Zusatznutzen. Eine einheitliche Sprache ermöglicht die Verwendung desselben Nachrichtenmodells wie im Gateway.


### Delivery Worker

**Auswahl:** TypeScript mit Node.js

**Aufgaben:**

* Nachrichten aus delivery.queue konsumieren,
* Empfänger und Gateway-Zuordnung in Redis suchen,
* Zustellauftrag über Redis Pub/Sub senden,
* erfolgreiche Verarbeitung bestätigen.

**Begründung:**

Der Delivery Worker interagiert vorwiegend mit RabbitMQ und Redis. Beide Systeme besitzen unterstützte Node.js-Clients. Die Ereignis- und Nachrichtenmodelle können mit Gateway und Storage Worker gemeinsam verwendet werden.


## Betrachtete Alternativen

### Python
**Vorteile**
* etablierte Kryptographie-Bibliotheken,
* gute Lesbarkeit,
* großes Ökosystem,
* gute Unterstützung für Datenanalyse und Machine Learning,
* RabbitMQ- und Redis-Clients vorhanden.
* Nachteile für diese Architektur
* läuft nicht regulär direkt im Browser,
* kein Vorteil für die clientseitige E2EE,
* zusätzliche Laufzeitumgebung,
* zusätzliche Docker- und CI/CD-Konfiguration,
* getrennte Datenmodelle zwischen Frontend und Backend,
* kein erkennbarer Mehrwert für die hauptsächlich I/O-orientierten Worker.

**Entscheidung**

Python wird nicht eingesetzt, da keine Komponente identifiziert wurde, bei der die Vorteile den zusätzlichen Betriebs- und Wartungsaufwand überwiegen.

Python kann später sinnvoll werden, falls ein Service hinzukommt, der beispielsweise Machine Learning, umfangreiche Datenanalyse oder eine ausschließlich in Python verfügbare Bibliothek benötigt.

### Go
**Vorteile**
* statisch typisiert,
* kompakte Binärdateien,
* gute Parallelitätsmechanismen,
* geringer Laufzeit-Overhead,
* geeignet für Netzwerkdienste.
* Nachteile für dieses Projekt
* zusätzliche Sprache und Toolchain,
* Frontend kann nicht in derselben Sprache umgesetzt werden,
* gemeinsame TypeScript-Modelle wären nicht direkt nutzbar,
* zusätzlicher Einarbeitungsaufwand für das Team.
**Entscheidung**

Go wäre besonders für sehr stark belastete Infrastruktur- oder Netzwerkdienste interessant. Für den aktuellen Projektumfang überwiegt jedoch der Vorteil eines einheitlichen TypeScript-Stacks.


### Java
**Vorteile**
* statische Typisierung,
* ausgereiftes Backend-Ökosystem,
* gute Unterstützung für Microservices und Messaging,
* umfangreiche Unternehmensbibliotheken.
* Nachteile für dieses Projekt
* höhere Komplexität und zusätzlicher Ressourcenbedarf,
* getrennte Frontend- und Backend-Sprachen,
* zusätzlicher Build- und Konfigurationsaufwand,
* kein notwendiger Vorteil für den aktuellen Funktionsumfang.

**Entscheidung**

Java wäre für große Unternehmenssysteme eine geeignete Alternative. Für das Hochschulprojekt ist TypeScript aufgrund des kleineren Technologie-Stacks und der gemeinsamen Nutzung mit dem Frontend zweckmäßiger.

## Ergebnis der Sprachauswahl

| Komponente | Gewählte Sprache beziehungsweise Technik|
|----------|---------------|
| Webfrontend|TypeScript |
|Clientseitige E2EE | TypeScript mit Web Crypto API|
| Chat-Gateway|TypeScript mit Node.js |
|Auth Service| | 
| User Directory Service| TypeScript mit Node.js| 
| Group & Room Service|TypeScript mit Node.js | 
|Storage Worker |TypeScript mit Node.js | 
| Delivery Worker| TypeScript mit Node.js| 
| Datenbankschema und Abfragen|SQL | 
| Container- und Infrastrukturdefinition| YAML| 


## Fazit
Für das geplante Chat-System wird TypeScript als primäre Programmiersprache gewählt. Die Entscheidung basiert nicht auf der pauschalen Annahme, TypeScript sei schneller oder besitze bessere Kryptographie-Bibliotheken als Python.

Python verfügt mit cryptography über eine umfangreiche und etablierte Kryptographie-Bibliothek. Der entscheidende Architekturpunkt ist jedoch, dass die Ende-zu-Ende-Verschlüsselung direkt im Webclient ausgeführt werden muss. Nur dadurch bleiben private Schlüssel und Klartextnachrichten auf dem Endgerät. TypeScript kann hierfür unmittelbar die standardisierte Web Crypto API des Browsers verwenden.

Auch die serverseitigen Komponenten profitieren von TypeScript. Gateway, Auth Service, Directory Service, Room Service sowie Storage- und Delivery-Worker führen überwiegend I/O-orientierte Aufgaben aus. Für Node.js stehen passende Bibliotheken und Clients für WebSockets, RabbitMQ, Redis und PostgreSQL zur Verfügung.

Eine einheitliche Sprache ermöglicht darüber hinaus gemeinsame Datenmodelle für Benutzer, Sessions, verschlüsselte Nachrichten und Events. Der Einsatz eines zusätzlichen Python-Services würde mehrere Laufzeitumgebungen, Paketmanager, Buildprozesse und Datenmodelle erforderlich machen, ohne für die derzeit definierten Aufgaben einen ausreichenden funktionalen Vorteil zu bieten.

Die gewählte Architektur setzt daher auf:

* TypeScript für Frontend und Backend,
* Web Crypto API für clientseitige Kryptographie,
* WebSockets für Echtzeitkommunikation,
* Traefik für Routing und Load Balancing,
* RabbitMQ für zuverlässige asynchrone Verarbeitung,
* Redis für Sessions, Presence und internes Routing,
* PostgreSQL für dauerhafte Daten,
* Docker Compose für die reproduzierbare Ausführung des Gesamtsystems.


## Quellen

**TypeScript und Node.js**
1. TypeScript, The TypeScript Handbook – The Basics:
[https://www.typescriptlang.org/docs/handbook/2/basic-types.html](https://www.typescriptlang.org/docs/handbook/2/basic-types.html?utm_source=chatgpt.com)
2. TypeScript, The TypeScript Handbook – Introduction:
[https://www.typescriptlang.org/docs/handbook/intro.html](https://www.typescriptlang.org/docs/handbook/intro.html?utm_source=chatgpt.com)
3. Node.js, Web Crypto API:
[https://nodejs.org/api/webcrypto.html](https://nodejs.org/api/webcrypto.html?utm_source=chatgpt.com)
4. Node.js, Crypto:
[https://nodejs.org/api/crypto.html](https://nodejs.org/api/crypto.html?utm_source=chatgpt.com)
5. Express, Node.js Web Application Framework:
https://expressjs.com/


**Kryptographie und Sicherheit**

6. MDN Web Docs, Web Crypto API:
[https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API?utm_source=chatgpt.com)
7. MDN Web Docs, SubtleCrypto:
[https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto?utm_source=chatgpt.com)
8. Python Cryptographic Authority, cryptography Documentation:
https://cryptography.io/en/latest/
9. Python Cryptographic Authority, Cryptographic Primitives:
[https://cryptography.io/en/latest/hazmat/primitives/](https://cryptography.io/en/latest/hazmat/primitives/?utm_source=chatgpt.com)
10. OWASP, Password Storage Cheat Sheet:
[https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html?utm_source=chatgpt.com)
11. OWASP, Session Management Cheat Sheet:
https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
12. OWASP, Cryptographic Storage Cheat Sheet:
[https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html?utm_source=chatgpt.com)


**Kommunikation und Infrastruktur**

13. MDN Web Docs, WebSocket API:
[https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API?utm_source=chatgpt.com)
14. Traefik, Exposing Services with Traefik Proxy:
[https://doc.traefik.io/traefik/expose/overview/](https://doc.traefik.io/traefik/expose/overview/?utm_source=chatgpt.com)
15. Traefik, Docker Routing Configuration:
[https://doc.traefik.io/traefik/routing/providers/docker/](https://doc.traefik.io/traefik/routing/providers/docker/?utm_source=chatgpt.com)
16. RabbitMQ, AMQP 0-9-1 Model Explained:
[https://www.rabbitmq.com/tutorials/amqp-concepts](https://www.rabbitmq.com/tutorials/amqp-concepts?utm_source=chatgpt.com)
17. RabbitMQ, Consumer Acknowledgements and Publisher Confirms:
https://www.rabbitmq.com/docs/confirms
18. RabbitMQ, Dead Letter Exchanges:
[https://www.rabbitmq.com/docs/dlx](https://www.rabbitmq.com/docs/dlx?utm_source=chatgpt.com)
19. RabbitMQ, JavaScript Tutorial:
[https://www.rabbitmq.com/tutorials/tutorial-one-javascript](https://www.rabbitmq.com/tutorials/tutorial-one-javascript?utm_source=chatgpt.com)
20. Redis, Node-Redis Guide:
[https://redis.io/docs/latest/develop/clients/nodejs/](https://redis.io/docs/latest/develop/clients/nodejs/?utm_source=chatgpt.com)
21. Redis, Redis Pub/Sub:
[https://redis.io/docs/latest/develop/pubsub/](https://redis.io/docs/latest/develop/pubsub/?utm_source=chatgpt.com)
22. Redis, Pub/Sub with Node-Redis:
[https://redis.io/docs/latest/develop/use-cases/pub-sub/nodejs/](https://redis.io/docs/latest/develop/use-cases/pub-sub/nodejs/?utm_source=chatgpt.com)

**Datenbank und Container**

23. PostgreSQL, Reliability and the Write-Ahead Log:
https://www.postgresql.org/docs/current/wal-reliability.html
24. PostgreSQL, Write-Ahead Logging:
[https://www.postgresql.org/docs/current/wal-intro.html](https://www.postgresql.org/docs/current/wal-intro.html?utm_source=chatgpt.com)
25. Docker, Docker Compose:
https://docs.docker.com/compose/
26. Docker, Multi-Container Applications:
[https://docs.docker.com/get-started/docker-concepts/running-containers/multi-container-applications/](https://docs.docker.com/get-started/docker-concepts/running-containers/multi-container-applications/?utm_source=chatgpt.com)