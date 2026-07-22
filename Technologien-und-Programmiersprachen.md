# Technologien und Programmiersprachen

## Ziel der Technologieanalyse

Für die Umsetzung des verteilten Chat-Systems werden die eingesetzten Technologien und Programmiersprachen nicht nur nach persönlicher Präferenz ausgewählt. Entscheidend sind die Anforderungen der geplanten Systemarchitektur:

- bidirektionale Echtzeitkommunikation über WebSockets,
- horizontale Skalierung mehrerer Gateway- und Worker-Instanzen,
- asynchrone und zuverlässige Nachrichtenverarbeitung,
- persistente Speicherung von Benutzern, Räumen und Nachrichten,
- zentrale und sichere Authentifizierung,
- Ende-zu-Ende-Verschlüsselung auf dem Client,
- möglichst geringer Entwicklungs- und Wartungsaufwand.

Die Architektur sieht vor, dass private Schlüssel und Klartextnachrichten das Endgerät nicht verlassen. Das Frontend übernimmt daher die Verschlüsselung und Signierung. Gateway, Message Broker, Worker und Datenbank verarbeiten ausschließlich verschlüsselte Nachrichten.

Die Authentifizierung wird nicht vollständig selbst entwickelt. Stattdessen wird Keycloak als zentraler Identity Provider eingesetzt. Keycloak übernimmt unter anderem Anmeldung, Benutzerverwaltung, Passwortspeicherung, Sitzungsverwaltung, Rollen und Single Sign-on. Das Chat-System bindet Keycloak über OpenID Connect an.

---

## Verwendete Technologien

| Technologie | Zweck | Begründung |
|---|---|---|
| **Node.js** | Laufzeitumgebung für Gateway und selbst entwickelte Backend-Services | Node.js eignet sich für netzwerk- und I/O-orientierte Anwendungen. Die Services warten überwiegend auf WebSocket-Nachrichten, HTTP-Anfragen, RabbitMQ, Redis oder PostgreSQL. Für die benötigten Systeme stehen etablierte Bibliotheken und Clients zur Verfügung. |
| **Express** | HTTP-API des Chat-Gateways und weiterer eigener Services | Express ist ein schlankes Node.js-Webframework für HTTP-Routing und Middleware. Es lässt sich einfach mit einem HTTP-Server, einer WebSocket-Implementierung und einer OpenID-Connect- beziehungsweise Token-Prüfung kombinieren. |
| **WebSocket** | Permanente Echtzeitverbindung zwischen Client und Gateway | WebSockets ermöglichen eine bidirektionale Kommunikationsverbindung, über die Client und Server jederzeit Daten senden können. Dadurch müssen Chatnachrichten nicht durch wiederholte HTTP-Anfragen abgefragt werden. |
| **Traefik** | Reverse Proxy, Routing und Load Balancing | Traefik bildet den gemeinsamen Einstiegspunkt des Systems. Es leitet HTTP- und WebSocket-Verbindungen an verfügbare Gateway-Instanzen weiter und kann Docker-Container über Labels dynamisch erkennen. Keycloak kann ebenfalls hinter Traefik erreichbar gemacht werden. |
| **Keycloak** | Identity Provider für Authentifizierung, Benutzerverwaltung und Single Sign-on | Keycloak stellt Login, Logout, Benutzerkonten, Rollen, Sitzungen, Passwortregeln und Single Sign-on bereits bereit. Dadurch muss keine eigene sicherheitskritische Authentifizierungslogik entwickelt werden. Die Anbindung erfolgt über OpenID Connect. |
| **OpenID Connect** | Standardisierte Anmeldung und Übertragung der Benutzeridentität | OpenID Connect baut auf OAuth 2.0 auf und ermöglicht es Anwendungen, Benutzer über einen Identity Provider zu authentifizieren. Keycloak stellt dafür standardisierte Endpunkte und zeitlich begrenzte Tokens bereit. |
| **RabbitMQ** | Asynchrone Nachrichtenverarbeitung zwischen Services | RabbitMQ entkoppelt den Empfang einer Nachricht von ihrer Speicherung und Zustellung. Nachrichten können in getrennte Queues für Storage- und Delivery-Worker geleitet werden. Acknowledgements und Dead-Letter-Exchanges verbessern die Zuverlässigkeit bei Verarbeitungsfehlern. |
| **Redis** | Presence-Daten, Gateway-Zuordnung, kurzlebige Zustände und Pub/Sub | Redis ermöglicht schnelle Zugriffe auf kurzlebige Laufzeitinformationen. Dazu gehören Online-Status und die Zuordnung eines Benutzers zu einer Gateway-Instanz. Redis Pub/Sub kann Zustellbefehle an das zuständige Gateway verteilen. Die Authentifizierungssitzungen werden von Keycloak und nicht von Redis verwaltet. |
| **PostgreSQL** | Dauerhafte Speicherung relationaler Anwendungsdaten | PostgreSQL speichert Chat-Profile, Räume, Mitgliedschaften, verschlüsselte Raumschlüssel und Chatnachrichten. Transaktionen und Write-Ahead Logging unterstützen Datenintegrität und zuverlässige Persistenz. Keycloak benötigt zusätzlich eine eigene persistente Datenbank beziehungsweise ein getrenntes Schema. |
| **Web Crypto API** | Kryptographische Operationen im Webclient | Die Web Crypto API ermöglicht Schlüsselgenerierung, Verschlüsselung, Entschlüsselung, Hashing sowie digitale Signaturen direkt im Browser. Dadurch können private Schlüssel und Klartextnachrichten auf dem Endgerät verbleiben. |
| **Argon2** | Passwort-Hashing innerhalb von Keycloak | Die Speicherung und Prüfung von Passwörtern wird von Keycloak übernommen. Aktuelle Keycloak-Versionen verwenden außerhalb von FIPS-Umgebungen standardmäßig Argon2 als Passwort-Hashing-Verfahren. Das Projekt implementiert keine eigene Passwortspeicherung. |
| **Docker** | Isolierte Ausführung der einzelnen Komponenten | Jeder Service wird mit seinen Abhängigkeiten in einem eigenen Container ausgeführt. Dadurch entstehen reproduzierbare und voneinander getrennte Laufzeitumgebungen. |
| **Docker Compose** | Gemeinsame Konfiguration und lokaler Start des Gesamtsystems | Docker Compose beschreibt Services, Netzwerke, Umgebungsvariablen und Volumes zentral in einer YAML-Datei. Das vollständige System kann dadurch mit wenigen Befehlen gestartet und beendet werden. |

---

## Begründung der einzelnen Technologien

### Node.js

Die selbst entwickelten Backend-Services des Chat-Systems sind überwiegend I/O-orientiert. Sie führen beispielsweise folgende Operationen aus:

- HTTP-Anfragen entgegennehmen,
- WebSocket-Verbindungen offen halten,
- Access Tokens von Keycloak validieren,
- Nachrichten an RabbitMQ senden,
- Nachrichten aus Queues konsumieren,
- Presence- und Gateway-Zuordnungen in Redis verwalten,
- Daten in PostgreSQL speichern.

Die Services führen dagegen nur wenige lang laufende, CPU-intensive Berechnungen direkt in der Anwendung aus. Kryptographische Operationen werden größtenteils auf dem Client oder über native Kryptographie-Implementierungen ausgeführt.

Node.js stellt außerdem die Web Crypto API und das Modul `node:crypto` bereit. `node:crypto` enthält unter anderem Funktionen für Hashing, HMAC, Verschlüsselung, Entschlüsselung, Signierung und Signaturprüfung.

### Express

Das Chat-Gateway benötigt eine HTTP-API, beispielsweise für:

- den Health-Check,
- geschützte API-Endpunkte,
- Benutzersuche,
- Sitzungs- beziehungsweise Tokenprüfung,
- spätere Verwaltungsendpunkte.

Express ist ein minimales und flexibles Node.js-Webframework, das HTTP-Routing und Middleware zur Verfügung stellt. Es bildet nur eine dünne Schicht über den Funktionen von Node.js und kann daher gut mit dem bestehenden HTTP- und WebSocket-Server verbunden werden.

Die eigentliche Anmeldung findet nicht im Express-Gateway statt. Der Benutzer wird über Keycloak authentifiziert. Das Gateway prüft anschließend das von Keycloak ausgestellte Access Token.

### WebSocket

Ein klassischer HTTP-Aufruf besteht normalerweise aus einer Anfrage und einer Antwort. Für ein Chat-System müsste der Client neue Nachrichten daher regelmäßig abfragen.

WebSockets stellen dagegen eine dauerhafte bidirektionale Kommunikationssitzung zwischen Browser und Server bereit. Nach dem Verbindungsaufbau können beide Seiten selbstständig Daten senden. Das eignet sich besonders für Chats, Benachrichtigungen und Statusänderungen.

```text
Client A ───── WebSocket ───── Gateway 1
Client B ───── WebSocket ───── Gateway 2
```

Beim Aufbau der WebSocket-Verbindung muss der Client seine Identität gegenüber dem Gateway nachweisen. Dafür wird ein gültiges, von Keycloak ausgestelltes Token geprüft. Das genaue Übertragungsverfahren muss so gewählt werden, dass das Token nicht unnötig in Logs oder dauerhaft sichtbaren URLs landet.

### Traefik

Traefik wird als zentraler Einstiegspunkt vor den öffentlich erreichbaren Komponenten eingesetzt:

```text
                         ┌── Chat-Gateway 1
Client ── Traefik ──────┼── Chat-Gateway 2
                         ├── Chat-Gateway 3
                         └── Keycloak
```

Der Client muss dadurch nicht wissen, wie viele Gateway-Instanzen existieren oder unter welchen internen Adressen diese erreichbar sind. Er verwendet eine gemeinsame öffentliche Adresse beziehungsweise klar definierte Routen.

Traefik kann:

- HTTP- und HTTPS-Anfragen routen,
- Verbindungen auf mehrere Instanzen verteilen,
- Docker-Container über Labels erkennen,
- WebSocket-Verbindungen weiterleiten,
- TLS-Zertifikate verwalten,
- Keycloak hinter einem Reverse Proxy bereitstellen.

Bei Keycloak müssen dabei insbesondere Hostname-, Proxy-Header- und TLS-Einstellungen korrekt konfiguriert werden.

### Keycloak

Keycloak ersetzt den zuvor geplanten selbst entwickelten Auth Service.

Keycloak übernimmt:

- Registrierung und Verwaltung von Benutzerkonten,
- Authentifizierung mit Benutzername und Passwort,
- Login und Logout,
- Verwaltung von Benutzersitzungen,
- Ausstellung zeitlich begrenzter Access Tokens,
- Rollen- und Rechteverwaltung,
- Single Sign-on,
- Passwortregeln,
- optional Mehrfaktor-Authentifizierung,
- optional Anbindung externer Identity Provider.

Die Anbindung erfolgt über OpenID Connect. Das Webfrontend kann dafür beispielsweise `keycloak-js` verwenden. Nach erfolgreicher Anmeldung erhält der Client ein Access Token. Dieses wird bei geschützten HTTP-Anfragen und beim Aufbau autorisierter Echtzeitverbindungen vom Gateway geprüft.

```text
1. Der Benutzer öffnet das Frontend.
2. Das Frontend leitet zur Anmeldung an Keycloak weiter.
3. Keycloak authentifiziert den Benutzer.
4. Das Frontend erhält über den OpenID-Connect-Flow ein Access Token.
5. Das Frontend sendet das Token bei geschützten Anfragen an das Gateway.
6. Das Gateway validiert Signatur, Ablaufzeit, Aussteller und Zielgruppe.
7. Erst danach wird der Zugriff erlaubt.
```

Keycloak wird als eigenständige Infrastrukturkomponente betrieben und nicht in TypeScript programmiert. Das Team konfiguriert Realms, Clients, Rollen, Redirect-URIs und Sicherheitsrichtlinien.

### Abgrenzung zwischen Keycloak und User Directory Service

Keycloak und der User Directory Service besitzen unterschiedliche Aufgaben.

**Keycloak verwaltet Identitäts- und Anmeldedaten:**

- interne Benutzer-ID,
- Benutzername,
- E-Mail-Adresse,
- Passwort-Hash,
- Rollen,
- Authentifizierungsfaktoren,
- Benutzersitzungen.

**Der User Directory Service verwaltet chat-spezifische Profildaten:**

- Referenz auf die Keycloak-Benutzer-ID,
- Anzeigename,
- Avatar,
- öffentlicher E2EE-Schlüssel,
- Kontakte,
- Blockierungen,
- Online-Status,
- Chat-Einstellungen.

```text
Keycloak
├── Benutzer-ID
├── Loginname
├── Passwort
├── Rollen
└── Authentifizierung

User Directory Service
├── keycloakUserId
├── Public Key
├── Anzeigename
├── Avatar
├── Kontakte
└── Online-Status
```

Passwörter und Login-Sitzungen werden nicht zusätzlich in der Anwendungsdatenbank gespeichert.

### RabbitMQ

RabbitMQ übernimmt die zuverlässige und asynchrone Verteilung der verschlüsselten Chatnachrichten.

```text
Chat-Gateway
      │
      ▼
RabbitMQ Exchange
      │
      ├── storage.queue  ── Storage Worker
      │
      └── delivery.queue ── Delivery Worker
```

Das Gateway muss nicht warten, bis die Datenbank die Nachricht gespeichert und der Empfänger sie erhalten hat. Es veröffentlicht die Nachricht zunächst beim Broker. Die zuständigen Worker verarbeiten sie anschließend unabhängig voneinander.

Vorteile:

- Entkopplung der Services,
- Pufferung bei Lastspitzen,
- parallele Verarbeitung durch mehrere Worker,
- getrennte Speicherung und Zustellung,
- Acknowledgements nach erfolgreicher Verarbeitung,
- Dead-Letter-Queue bei wiederholten Fehlern.

Im AMQP-Modell werden Nachrichten an Exchanges veröffentlicht. Die Exchanges verteilen sie anhand von Bindings an Queues, aus denen die Consumer sie verarbeiten.

### Redis

Redis erfüllt in der Architektur folgende Aufgaben:

1. Speicherung des Online-Status,
2. Zuordnung eines Nutzers zur zuständigen Gateway-Instanz,
3. Verwaltung weiterer kurzlebiger Anwendungszustände,
4. interne Kommunikation über Pub/Sub.

Beispiel für die Gateway-Zuordnung:

```text
user:4711 → gateway-2
```

Ein Delivery Worker kann damit prüfen, über welches Gateway ein Empfänger aktuell erreichbar ist. Anschließend sendet er über einen Redis-Pub/Sub-Kanal einen Zustellauftrag an diese Gateway-Instanz.

```text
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
```

Redis Pub/Sub besitzt eine At-most-once-Semantik. Ist ein Subscriber beim Senden nicht erreichbar, wird die Nachricht nicht später erneut zugestellt. Deshalb wird Redis Pub/Sub nur für kurzfristige interne Zustellbefehle verwendet. Die dauerhafte Chatnachricht wird unabhängig davon über RabbitMQ und PostgreSQL verarbeitet.

Redis ist in dieser Architektur nicht für die primäre Verwaltung der Login-Sitzungen zuständig. Keycloak verwaltet seine eigenen Benutzersitzungen und verwendet für verteilte Cache- und Cluster-Funktionen seine eigene Cache-Infrastruktur.

### PostgreSQL

PostgreSQL wird für dauerhaft zu speichernde Anwendungsdaten verwendet:

- Chat-Profile,
- öffentliche Schlüssel,
- Chat-Räume,
- Gruppenmitgliedschaften,
- Berechtigungen,
- verschlüsselte Chat-Schlüssel,
- verschlüsselte Nachrichten,
- Zeitstempel und Zustellinformationen.

Diese Daten besitzen klare Beziehungen. Beispielsweise gehört eine Nachricht zu einem Raum und einem Absender, während ein Benutzer Mitglied in mehreren Räumen sein kann. Ein relationales Datenbanksystem ist für solche Strukturen geeignet.

PostgreSQL verwendet Write-Ahead Logging. Änderungen werden zunächst in das Transaktionsprotokoll geschrieben, bevor die eigentlichen Datendateien verändert werden. Dadurch werden Datenintegrität und Wiederherstellbarkeit unterstützt.

Keycloak benötigt ebenfalls eine persistente relationale Datenbank. Für eine saubere Trennung sollte Keycloak eine eigene Datenbank oder mindestens ein getrenntes Schema und einen eigenen Datenbankbenutzer erhalten.

### Web Crypto API

Die Ende-zu-Ende-Verschlüsselung findet im Webclient statt.

Die Web Crypto API kann unter anderem verwendet werden für:

- sichere Zufallswerte,
- Schlüsselgenerierung,
- symmetrische Verschlüsselung,
- asymmetrische Kryptographie,
- Hashing,
- digitale Signaturen,
- Signaturprüfung.

Der Private Key verbleibt auf dem Endgerät. Das Gateway, RabbitMQ, die Worker und PostgreSQL verarbeiten nur verschlüsselte Daten.

### Argon2 in Keycloak

Das Projekt implementiert keine eigene Passwort-Hashing-Logik. Keycloak übernimmt die Speicherung und Prüfung der Passwörter.

Aktuelle Keycloak-Versionen verwenden in Nicht-FIPS-Umgebungen standardmäßig Argon2. Die konkrete Konfiguration sollte in der Projektumgebung dokumentiert und nicht nur vorausgesetzt werden.

Die Verwendung von Keycloak reduziert das Risiko, dass selbst geschriebene Login- oder Passwortlogik Sicherheitsfehler enthält.

### Docker und Docker Compose

Alle Komponenten werden getrennt in Containern ausgeführt:

```text
traefik
keycloak
chat-gateway
user-directory-service
room-service
storage-worker
delivery-worker
rabbitmq
redis
postgresql
```

Docker Compose ermöglicht es, diese Multi-Container-Anwendung in einer gemeinsamen YAML-Datei zu beschreiben. Dort werden unter anderem festgelegt:

- Images und Dockerfiles,
- Ports,
- Netzwerke,
- Volumes,
- Umgebungsvariablen,
- Abhängigkeiten,
- Health Checks,
- Anzahl der Instanzen.

Keycloak wird ebenfalls als Container betrieben und benötigt eine persistente Datenbankkonfiguration.

---

## Programmiersprachen

| Sprache | Einsatzgebiet | Begründung |
|---|---|---|
| **TypeScript** | Webfrontend, Chat-Gateway, User Directory Service, Group & Room Service, Storage Worker und Delivery Worker | TypeScript ermöglicht Client- und Serverentwicklung in einer gemeinsamen Sprache. Die statische Typprüfung erkennt viele fehlerhafte Datenstrukturen bereits vor der Ausführung. Für WebSockets, RabbitMQ, Redis, PostgreSQL, Web Crypto und die Integration mit OpenID Connect stehen geeignete APIs und Bibliotheken zur Verfügung. |
| **SQL** | Datenbankschema, Abfragen, Migrationen und Transaktionen in PostgreSQL | Die persistenten Daten besitzen relationale Beziehungen. SQL ermöglicht strukturierte Abfragen, Constraints, Transaktionen und die Definition konsistenter Datenmodelle. |
| **YAML** | Docker-Compose- und Infrastrukturkonfiguration | Docker Compose und weitere Infrastrukturwerkzeuge verwenden YAML zur deklarativen Beschreibung von Services, Netzwerken, Volumes und Konfigurationen. |
| **Python – untersuchte Alternative** | Mögliche serverseitige Kryptographie oder einzelne Microservices | Python besitzt sehr gute Bibliotheken wie `cryptography` und PyNaCl. Für die vorliegende Architektur entsteht daraus jedoch kein entscheidender Vorteil, weil die Ende-zu-Ende-Verschlüsselung im Browser und nicht in einem serverseitigen Python-Dienst stattfinden soll. |
| **Java – indirekt durch Keycloak** | Interne Implementierung von Keycloak | Keycloak selbst ist eine fertige externe Identity-and-Access-Management-Lösung. Das Projektteam entwickelt Keycloak nicht in Java, sondern konfiguriert und betreibt es als eigenständige Komponente. |

---

## Warum TypeScript statt Python?

### Python besitzt gute Kryptographie-Bibliotheken

Python wurde als mögliche Sprache ausdrücklich betrachtet. Die Bibliothek `cryptography` bietet unter anderem:

- symmetrische Verschlüsselung,
- authentifizierte Verschlüsselung,
- RSA,
- elliptische Kurven,
- digitale Signaturen,
- Hashverfahren,
- Schlüsselableitungsfunktionen.

Python ist daher grundsätzlich für kryptographische Anwendungen geeignet. Die Entscheidung für TypeScript bedeutet nicht, dass Python unsicher oder ungeeignet wäre.

### Entscheidender Punkt: Die Verschlüsselung findet im Client statt

Die geplante Architektur setzt auf Ende-zu-Ende-Verschlüsselung. Der private Schlüssel eines Benutzers verbleibt auf dessen Endgerät. Auch die Klartextnachricht soll das Endgerät nicht verlassen.

```text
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
```

Ein serverseitiger Python-Kryptographie-Service würde dagegen beispielsweise so aussehen:

```text
Browser
   │
   │ Klartext oder Schlüsselmaterial
   ▼
Python-Kryptographie-Service
   │
   ▼
verschlüsselter Payload
```

In diesem Fall könnte der Server vor der Verschlüsselung auf den Klartext zugreifen. Das würde dem Ziel widersprechen, dass nur die Kommunikationspartner die Nachrichten entschlüsseln können.

Python läuft außerdem nicht regulär als native Anwendungssprache im Browser. TypeScript wird dagegen zu JavaScript übersetzt und kann dort direkt die standardisierte Web Crypto API verwenden.

### TypeScript kann sichere Kryptographie verwenden

TypeScript implementiert kryptographische Algorithmen nicht selbst. Stattdessen werden etablierte APIs und Bibliotheken verwendet.

**Im Browser:**

- Web Crypto API,
- gegebenenfalls ein geprüftes libsodium-Binding.

**In Node.js:**

- Web Crypto API,
- `node:crypto`,
- gegebenenfalls libsodium.

Die eigentlichen kryptographischen Operationen werden somit nicht als selbst entwickelte TypeScript-Algorithmen umgesetzt.

### Gemeinsame Datenmodelle

TypeScript ermöglicht die Wiederverwendung gemeinsamer Datenmodelle zwischen Frontend und Backend:

```ts
export interface EncryptedMessage {
  messageId: string;
  roomId: string;
  senderId: string;
  ciphertext: string;
  nonce: string;
  signature: string;
  createdAt: string;
}
```

Dieser Typ kann von mehreren Komponenten verwendet werden:

```text
Frontend
Gateway
Storage Worker
Delivery Worker
```

Bei einer Mischung aus TypeScript und Python müssten entsprechende Modelle zusätzlich in Python definiert und dauerhaft synchron gehalten werden.

### Zusätzlicher Aufwand eines gemischten Stacks

| Einheitlicher TypeScript-Stack | Gemischter TypeScript-/Python-Stack |
|---|---|
| ein primärer Paketmanager | npm und pip |
| zentrale Typdefinitionen | getrennte TypeScript- und Python-Modelle |
| ähnliche Dockerfiles | unterschiedliche Basisimages und Buildprozesse |
| gemeinsame Testwerkzeuge | mehrere Testframeworks |
| eine primäre Laufzeitumgebung | Node.js und Python |
| einfachere CI/CD-Pipeline | zusätzliche Build- und Prüfschritte |

Microservices erlauben grundsätzlich unterschiedliche Programmiersprachen. Eine zusätzliche Sprache sollte jedoch einen messbaren oder funktionalen Vorteil bieten. Für die bisher definierten Services wurde kein solcher Vorteil für Python festgestellt.

Keycloak stellt dabei keinen selbst entwickelten zusätzlichen Sprach-Stack dar. Es wird als fertiges Produkt betrieben und über standardisierte Protokolle angebunden.

---

## Sprach- und Technologieauswahl pro Komponente

### Frontend und Client-Kryptographie

**Auswahl:** TypeScript mit Web Crypto API und OpenID-Connect-Anbindung an Keycloak

**Aufgaben:**

- Benutzeroberfläche,
- Anmeldung über Keycloak,
- Verwaltung des öffentlichen und privaten E2EE-Schlüssels,
- Generierung symmetrischer Chat-Schlüssel,
- Verschlüsselung und Entschlüsselung von Nachrichten,
- digitale Signierung,
- Signaturprüfung,
- Aufbau der WebSocket-Verbindung.

**Begründung:**

Die Kryptographie muss für das geplante E2EE-Modell auf dem Endgerät ausgeführt werden. Da das Frontend als Webanwendung vorgesehen ist, kann TypeScript direkt auf die Web Crypto API des Browsers zugreifen.

Für die Authentifizierung kann das Frontend `keycloak-js` oder eine standardkonforme OpenID-Connect-Bibliothek einsetzen. Bei browserbasierten öffentlichen Clients dürfen keine dauerhaft geheimen Client-Secrets im Frontend gespeichert werden. Der Authorization Code Flow mit PKCE ist hierfür vorgesehen.

### Chat-Gateway

**Auswahl:** TypeScript mit Node.js, Express und `ws`

**Aufgaben:**

- HTTP-Anfragen entgegennehmen,
- WebSocket-Verbindungen verwalten,
- Access Tokens von Keycloak validieren,
- Benutzeridentität und Rollen aus validierten Token-Informationen übernehmen,
- verschlüsselte Nachrichten entgegennehmen,
- digitale Signaturen verifizieren,
- Nachrichten an RabbitMQ veröffentlichen,
- Nachrichten an verbundene Clients weiterleiten.

**Begründung:**

Das Gateway ist überwiegend I/O-orientiert. Node.js eignet sich für viele parallele Netzwerkverbindungen. Express stellt das HTTP-Routing bereit, während WebSockets für die dauerhafte Clientkommunikation verwendet werden.

Die Authentifizierung wird nicht selbst implementiert. Das Gateway prüft die von Keycloak ausgestellten Tokens anhand der OpenID-Connect- beziehungsweise OAuth-2.0-Mechanismen.

Für neue Implementierungen sollte die Token-Prüfung vorzugsweise mit einer gepflegten standardkonformen OpenID-Connect- oder JWT-Bibliothek erfolgen. Die langfristige Nutzung eines spezifischen Keycloak-Node-Adapters sollte vor der Implementierung anhand der aktuellen Keycloak-Dokumentation geprüft werden, da mehrere ältere sprachspezifische Adapter als veraltet angekündigt wurden.

### Identity Provider

**Auswahl:** Keycloak mit OpenID Connect

**Aufgaben:**

- Benutzerkonten verwalten,
- Benutzer authentifizieren,
- Passwörter sicher speichern,
- Login und Logout bereitstellen,
- Benutzersitzungen verwalten,
- Access Tokens ausstellen,
- Rollen und Berechtigungen verwalten,
- Single Sign-on ermöglichen,
- optional Mehrfaktor-Authentifizierung bereitstellen.

**Begründung:**

Authentifizierung und Passwortspeicherung sind sicherheitskritische Funktionen. Durch Keycloak muss das Projekt keine eigene Login-, Passwort-Reset-, Sitzungs- oder SSO-Implementierung entwickeln.

Keycloak stellt standardisierte OpenID-Connect-Endpunkte bereit und kann dadurch unabhängig von der Programmiersprache der eigenen Services angebunden werden.

### User Directory Service

**Auswahl:** TypeScript mit Node.js

**Aufgaben:**

- Chat-Profile verwalten,
- Benutzersuche bereitstellen,
- öffentliche E2EE-Schlüssel speichern und ausliefern,
- Kontakte und Blockierungen verwalten,
- Online-Status verwalten,
- Presence-Events verarbeiten,
- Chat-Profil über die Keycloak-Benutzer-ID zuordnen.

**Begründung:**

Der Service besteht hauptsächlich aus HTTP-, Redis- und PostgreSQL-Operationen. Eine zusätzliche Python-Laufzeit bietet hierfür keinen erkennbaren Vorteil.

Authentifizierungsdaten wie Passwörter werden nicht im User Directory Service gespeichert.

### Group & Room Service

**Auswahl:** TypeScript mit Node.js

**Aufgaben:**

- Einzel- und Gruppenräume verwalten,
- Mitgliedschaften und Berechtigungen prüfen,
- verschlüsselte Chat-Schlüssel speichern,
- Benutzer zu Gruppen hinzufügen oder entfernen.

**Begründung:**

Die Daten besitzen relationale Strukturen und werden in PostgreSQL gespeichert. TypeScript ermöglicht gemeinsame Definitionen für Räume, Teilnehmer, Rollen und verschlüsselte Schlüssel.

### Storage Worker

**Auswahl:** TypeScript mit Node.js

**Aufgaben:**

- Nachrichten aus `storage.queue` konsumieren,
- Nachrichtenstruktur validieren,
- verschlüsselte Daten in PostgreSQL speichern,
- Nachricht nach erfolgreicher Speicherung bestätigen,
- bei Fehlern ein NACK auslösen,
- fehlgeschlagene Nachrichten in eine Dead-Letter-Queue weiterleiten.

**Begründung:**

Der Storage Worker führt hauptsächlich RabbitMQ- und Datenbank-I/O aus. Python wäre ebenfalls technisch möglich, liefert für diese Aufgabe aber keinen ausreichenden Zusatznutzen. Eine einheitliche Sprache ermöglicht die Verwendung desselben Nachrichtenmodells wie im Gateway.

### Delivery Worker

**Auswahl:** TypeScript mit Node.js

**Aufgaben:**

- Nachrichten aus `delivery.queue` konsumieren,
- Empfänger und Gateway-Zuordnung in Redis suchen,
- Zustellauftrag über Redis Pub/Sub senden,
- erfolgreiche Verarbeitung bestätigen.

**Begründung:**

Der Delivery Worker interagiert vorwiegend mit RabbitMQ und Redis. Beide Systeme besitzen unterstützte Node.js-Clients. Die Ereignis- und Nachrichtenmodelle können mit Gateway und Storage Worker gemeinsam verwendet werden.

---

## Betrachtete Alternativen

### Python

**Vorteile:**

- etablierte Kryptographie-Bibliotheken,
- gute Lesbarkeit,
- großes Ökosystem,
- gute Unterstützung für Datenanalyse und Machine Learning,
- RabbitMQ- und Redis-Clients vorhanden.

**Nachteile für diese Architektur:**

- läuft nicht regulär direkt im Browser,
- kein Vorteil für die clientseitige E2EE,
- zusätzliche Laufzeitumgebung,
- zusätzliche Docker- und CI/CD-Konfiguration,
- getrennte Datenmodelle zwischen Frontend und Backend,
- kein erkennbarer Mehrwert für die hauptsächlich I/O-orientierten Worker.

**Entscheidung:**

Python wird derzeit nicht eingesetzt, da keine Komponente identifiziert wurde, bei der die Vorteile den zusätzlichen Betriebs- und Wartungsaufwand überwiegen.

Python kann später sinnvoll werden, falls ein Service hinzukommt, der beispielsweise Machine Learning, umfangreiche Datenanalyse oder eine ausschließlich in Python verfügbare Bibliothek benötigt.

### Go

**Vorteile:**

- statisch typisiert,
- kompakte Binärdateien,
- gute Parallelitätsmechanismen,
- geringer Laufzeit-Overhead,
- geeignet für Netzwerkdienste.

**Nachteile für dieses Projekt:**

- zusätzliche Sprache und Toolchain,
- Frontend kann nicht in derselben Sprache umgesetzt werden,
- gemeinsame TypeScript-Modelle wären nicht direkt nutzbar,
- zusätzlicher Einarbeitungsaufwand für das Team.

**Entscheidung:**

Go wäre besonders für sehr stark belastete Infrastruktur- oder Netzwerkdienste interessant. Für den aktuellen Projektumfang überwiegt jedoch der Vorteil eines einheitlichen TypeScript-Stacks.

### Java

**Vorteile:**

- statische Typisierung,
- ausgereiftes Backend-Ökosystem,
- gute Unterstützung für Microservices und Messaging,
- umfangreiche Unternehmensbibliotheken.

**Nachteile für selbst entwickelte Projektservices:**

- zusätzliche Sprache und Toolchain,
- getrennte Frontend- und Backend-Sprachen,
- zusätzlicher Build- und Konfigurationsaufwand,
- kein notwendiger Vorteil für den aktuellen Funktionsumfang.

**Entscheidung:**

Die eigenen Projektservices werden nicht in Java entwickelt. Keycloak ist zwar intern eine Java-basierte Anwendung, wird jedoch als fertiges Identity-and-Access-Management-System eingesetzt. Das Team muss deshalb keinen eigenen Java-Service entwickeln oder warten.

---

## Ergebnis der Sprachauswahl

| Komponente | Gewählte Sprache beziehungsweise Technik |
|---|---|
| Webfrontend | TypeScript |
| Clientseitige E2EE | TypeScript mit Web Crypto API |
| Anmeldung im Frontend | OpenID Connect mit Keycloak |
| Chat-Gateway | TypeScript mit Node.js |
| Identity Provider | Keycloak |
| User Directory Service | TypeScript mit Node.js |
| Group & Room Service | TypeScript mit Node.js |
| Storage Worker | TypeScript mit Node.js |
| Delivery Worker | TypeScript mit Node.js |
| Datenbankschema und Abfragen | SQL |
| Container- und Infrastrukturdefinition | YAML |

---

## Fazit

Für das geplante Chat-System wird TypeScript als primäre Programmiersprache für das Frontend und die selbst entwickelten Backend-Services gewählt. Die Entscheidung basiert nicht auf der pauschalen Annahme, TypeScript sei schneller oder besitze bessere Kryptographie-Bibliotheken als Python.

Python verfügt mit `cryptography` über eine umfangreiche und etablierte Kryptographie-Bibliothek. Der entscheidende Architekturpunkt ist jedoch, dass die Ende-zu-Ende-Verschlüsselung direkt im Webclient ausgeführt werden muss. Nur dadurch bleiben private Schlüssel und Klartextnachrichten auf dem Endgerät. TypeScript kann hierfür unmittelbar die standardisierte Web Crypto API des Browsers verwenden.

Die Authentifizierung wird mit Keycloak umgesetzt. Dadurch entfallen ein selbst entwickelter Auth Service, eine eigene Passwortspeicherung und eine selbst entwickelte Login-Sitzungsverwaltung. Keycloak verwaltet Benutzeridentitäten, Passwörter, Sitzungen, Rollen und Single Sign-on und stellt diese Funktionen über OpenID Connect bereit.

Redis bleibt weiterhin Bestandteil der Architektur, wird aber nicht als primärer Auth-Session-Store eingesetzt. Es verwaltet Chat-spezifische Laufzeitdaten wie Presence, Online-Status, Gateway-Zuordnungen und interne Zustellwege.

Auch die übrigen serverseitigen Komponenten profitieren von TypeScript. Gateway, Directory Service, Room Service sowie Storage- und Delivery-Worker führen überwiegend I/O-orientierte Aufgaben aus. Für Node.js stehen passende Bibliotheken und Clients für WebSockets, RabbitMQ, Redis, PostgreSQL und OpenID Connect zur Verfügung.

Die gewählte Architektur setzt daher auf:

- TypeScript für Frontend und selbst entwickelte Backend-Services,
- Keycloak und OpenID Connect für Authentifizierung und Single Sign-on,
- Web Crypto API für clientseitige Kryptographie,
- WebSockets für Echtzeitkommunikation,
- Traefik für Routing und Load Balancing,
- RabbitMQ für zuverlässige asynchrone Verarbeitung,
- Redis für Presence und internes Routing,
- PostgreSQL für dauerhafte Daten,
- Docker Compose für die reproduzierbare Ausführung des Gesamtsystems.

---

## Quellen

### TypeScript und Node.js

1. TypeScript, *The TypeScript Handbook – The Basics*:  
   https://www.typescriptlang.org/docs/handbook/2/basic-types.html

2. TypeScript, *The TypeScript Handbook – Introduction*:  
   https://www.typescriptlang.org/docs/handbook/intro.html

3. Node.js, *Web Crypto API*:  
   https://nodejs.org/api/webcrypto.html

4. Node.js, *Crypto*:  
   https://nodejs.org/api/crypto.html

5. Express, *Node.js Web Application Framework*:  
   https://expressjs.com/

### Keycloak, OpenID Connect und Authentifizierung

6. Keycloak, *Guides*:  
   https://www.keycloak.org/guides

7. Keycloak, *Planning for securing applications and services*:  
   https://www.keycloak.org/securing-apps/overview

8. Keycloak, *Securing applications and services with OpenID Connect*:  
   https://www.keycloak.org/securing-apps/oidc-layers

9. Keycloak, *Keycloak JavaScript adapter*:  
   https://www.keycloak.org/securing-apps/javascript-adapter

10. Keycloak, *Configuring a reverse proxy*:  
    https://www.keycloak.org/server/reverseproxy

11. Keycloak, *Configuring the hostname*:  
    https://www.keycloak.org/server/hostname

12. Keycloak, *Configuring Keycloak for production*:  
    https://www.keycloak.org/server/configuration-production

13. Keycloak, *All configuration – cache settings*:  
    https://www.keycloak.org/server/all-config

14. Keycloak, *Keycloak 25.0.0 released – Argon2 password hashing*:  
    https://www.keycloak.org/2024/06/keycloak-2500-released

15. Keycloak, *FIPS 140-2 support*:  
    https://www.keycloak.org/server/fips

16. Keycloak, *Deprecation of Keycloak adapters*:  
    https://www.keycloak.org/2022/02/adapter-deprecation

17. OpenID Foundation, *OpenID Connect Core 1.0*:  
    https://openid.net/specs/openid-connect-core-1_0.html

18. OWASP, *Password Storage Cheat Sheet*:  
    https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

19. OWASP, *Session Management Cheat Sheet*:  
    https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

### Kryptographie

20. MDN Web Docs, *Web Crypto API*:  
    https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API

21. MDN Web Docs, *SubtleCrypto*:  
    https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto

22. Python Cryptographic Authority, *cryptography Documentation*:  
    https://cryptography.io/en/latest/

23. Python Cryptographic Authority, *Cryptographic Primitives*:  
    https://cryptography.io/en/latest/hazmat/primitives/

24. OWASP, *Cryptographic Storage Cheat Sheet*:  
    https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html

### Kommunikation und Infrastruktur

25. MDN Web Docs, *WebSocket API*:  
    https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API

26. Traefik, *Exposing Services with Traefik Proxy*:  
    https://doc.traefik.io/traefik/expose/overview/

27. Traefik, *Docker Routing Configuration*:  
    https://doc.traefik.io/traefik/routing/providers/docker/

28. RabbitMQ, *AMQP 0-9-1 Model Explained*:  
    https://www.rabbitmq.com/tutorials/amqp-concepts

29. RabbitMQ, *Consumer Acknowledgements and Publisher Confirms*:  
    https://www.rabbitmq.com/docs/confirms

30. RabbitMQ, *Dead Letter Exchanges*:  
    https://www.rabbitmq.com/docs/dlx

31. RabbitMQ, *JavaScript Tutorial*:  
    https://www.rabbitmq.com/tutorials/tutorial-one-javascript

32. Redis, *Node-Redis Guide*:  
    https://redis.io/docs/latest/develop/clients/nodejs/

33. Redis, *Redis Pub/Sub*:  
    https://redis.io/docs/latest/develop/pubsub/

34. Redis, *Pub/Sub with Node-Redis*:  
    https://redis.io/docs/latest/develop/use-cases/pub-sub/nodejs/

### Datenbank und Container

35. PostgreSQL, *Reliability and the Write-Ahead Log*:  
    https://www.postgresql.org/docs/current/wal-reliability.html

36. PostgreSQL, *Write-Ahead Logging*:  
    https://www.postgresql.org/docs/current/wal-intro.html

37. Docker, *Docker Compose*:  
    https://docs.docker.com/compose/

38. Docker, *Multi-container applications*:  
    https://docs.docker.com/get-started/docker-concepts/running-containers/multi-container-applications/
