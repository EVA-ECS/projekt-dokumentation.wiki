# Systemarchitektur

[Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home) · [API und Kommunikation](https://github.com/EVA-ECS/projekt-dokumentation/wiki/API-und-Kommunikation) · [Datenhaltung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Datenhaltung)

EVA-ECS ist eine verteilte Chat-Anwendung für private Gespräche zwischen zwei angemeldeten Personen. Die Verarbeitung ist auf ein API-Gateway, einen UserService, einen Storage-Service und einen Delivery-Service aufgeteilt. RabbitMQ entkoppelt die Annahme einer Nachricht von ihrer Speicherung und Weiterleitung. Redis vermittelt die Live-Zustellung zum Gateway und hält kurzlebige Anwesenheitsinformationen. Supabase übernimmt die Authentifizierung und die dauerhafte Datenhaltung.

Seit der Überarbeitung vom **6. Oktober 2026** unterstützt die Anwendung mehrere Gateway-, UserService-, Storage- und Delivery-Container in einem Compose-Projekt. Traefik verteilt HTTP-Anfragen und neue WebSocket-Verbindungen auf die Gateway-Instanzen. Die Live-Zustellung verwendet Redis-Broadcast und die lokale Verbindungsliste jedes Gateways. Der Startaufruf und ein reproduzierbarer Nachweis über zwei unterschiedliche Gateways stehen unter [Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb#6-mehrere-gateways-und-worker-starten).

Diese Skalierung ist im Quellcode und in der Compose-Konfiguration umgesetzt. Ein erfolgreicher Mehrknotenlauf, gemessener Durchsatz und störungsfreier Weiterbetrieb bei Ausfällen benötigen gesonderte Laufzeitnachweise.

## Komponenten und Verantwortlichkeiten

```mermaid
flowchart TB
    A[Browser A] -->|HTTP und WebSocket| T[Traefik]
    B[Browser B] -->|HTTP und WebSocket| T
    T --> G1[Gateway 1]
    T --> G2[Gateway 2]
    G1 -->|Benutzerfunktionen über YARP| U[UserService-Instanzen]
    G2 -->|Benutzerfunktionen über YARP| U
    G1 -->|Nachricht veröffentlichen| SQ[RabbitMQ: storage_queue]
    G2 -->|Nachricht veröffentlichen| SQ
    SQ -->|Konkurrierende Consumer| S[Storage-Instanzen]
    S -->|Speichern| DB[Supabase]
    S -->|Nach Speicherung weiterleiten| DQ[RabbitMQ: delivery_queue]
    DQ -->|Konkurrierende Consumer| D[Delivery-Instanzen]
    D -->|Veröffentlichen| R[Redis: gateway:delivery]
    R -->|Pub/Sub| G1
    R -->|Pub/Sub| G2
    G1 -->|Zustellung bei lokaler Verbindung| A
    G2 -->|Zustellung bei lokaler Verbindung| B
```

Das Diagramm zeigt beispielhaft zwei bereits auf unterschiedliche Gateways verteilte Browser. Zwei geöffnete Browserfenster allein beweisen diese Verteilung noch nicht. UserService wird vom Gateway über den internen Dienstnamen angesprochen; die Compose-Konfiguration richtet dafür keinen eigenen Traefik-Router ein.

| Komponente | Aufgabe | Eigener Zustand und Abhängigkeiten |
|---|---|---|
| Browser-Frontend | Anmeldung, Auswahl eines Gesprächspartners, Ver- und Entschlüsselung, Darstellung und Nachladen des Verlaufs | Lokaler Sitzungs- und Schlüsselzustand; HTTP und WebSocket zum Gateway |
| API-Gateway | JWT-Prüfung, Weiterleitung der Benutzer-API, WebSocket-Verbindungen, Prüfung des Nachrichten-Envelopes, Publish und History-Abfrage | Prozesslokale Verbindungsliste; RabbitMQ, Redis und Supabase |
| UserService | Registrierung, Login, Refresh, Logout, Benutzerverzeichnis und öffentliche Schlüssel | Supabase Auth; Redis für Anwesenheitsinformationen |
| Storage-Service | Raum bestimmen, verschlüsselte Nachricht speichern, anschließend an Delivery weiterleiten | RabbitMQ und Supabase/PostgREST |
| Delivery-Service | Gespeicherte Nachricht entgegennehmen und einen Live-Zustellversuch zum Gateway auslösen | RabbitMQ, Redis und begrenzter Worker-Pool |
| RabbitMQ | Asynchrone Übergabe zwischen den Verarbeitungsschritten | Exchanges, Queues und ausstehende Nachrichten |
| Redis | Kurzlebige Presence sowie Pub/Sub zwischen Delivery und Gateway | TTL-Schlüssel und flüchtige Veröffentlichungen |
| Supabase | Identitäten, öffentliche Schlüsselmetadaten und PostgreSQL-Daten | Auth-Benutzer sowie Profile, Räume, Mitgliedschaften und Nachrichten |

Die Backend-Projekte zielen auf .NET 8. Gateway und UserService verwenden ASP.NET Core, Storage und Delivery den Worker SDK. Das Gateway integriert YARP als Reverse Proxy. Die Brokerintegration verwendet MassTransit 8.3.6. Die Zerlegung ist damit serviceorientiert und ereignisgestützt. Gemeinsame Verträge und das gemeinsam verwendete Supabase-Datenmodell bleiben Kopplungspunkte: Storage schreibt das Nachrichtenmodell, das Gateway liest es direkt.

Quellgrundlage: [Gateway/Program.cs](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Program.cs), [UserService/Program.cs](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Program.cs), [Storage-Service/Program.cs](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Program.cs) und [Delivery-Service/Program.cs](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Program.cs).

## Ablauf einer privaten Nachricht

Der Browser verschlüsselt den Nachrichteninhalt und übergibt das serialisierte Envelope an das Gateway. Das Gateway entnimmt die Absenderidentität dem geprüften JWT, kontrolliert Empfänger und Envelope-Struktur und erzeugt eine neue Nachrichten-ID sowie einen UTC-Zeitstempel. Anschließend veröffentlicht es ein `ChatMessageEvent` über RabbitMQ. Nach erfolgreichem Abschluss dieses Publish-Aufrufs erhält der Sender die Antwort `published`.

Der Storage-Consumer liest das Event aus `storage_queue`. Er ruft zuerst die Datenbankfunktion zur Ermittlung beziehungsweise Anlage des privaten Raums auf und schreibt danach die Nachricht. Erst wenn die Speicherung erfolgreich abgeschlossen ist, sendet er dasselbe Event direkt an `delivery_queue`. Delivery konsumiert diese Queue und versucht die Weitergabe über Redis. Das Gateway empfängt das Event auf seinem Redis-Kanal und überträgt es an die lokal registrierte WebSocket-Verbindung des Empfängers.

```mermaid
sequenceDiagram
    participant A as Browser A
    participant G as Gateway
    participant Q as RabbitMQ
    participant S as Storage
    participant DB as Supabase
    A->>G: Envelope mit Ziel-ID
    G->>G: Identität und Struktur prüfen<br/>ID und Zeit setzen
    G->>Q: ChatMessageEvent
    Q-->>G: Publish abgeschlossen
    G-->>A: published<br/>requestId, messageId, timestamp
    Q->>S: storage_queue
    S->>DB: Privaten Raum ermitteln<br/>oder anlegen
    DB-->>S: room_id
    S->>DB: Nachricht speichern
    DB-->>S: Schreibaufruf erfolgreich
    S->>Q: Send an delivery_queue
```

Der zweite Abschnitt beginnt mit dem gespeicherten Ereignis in der Delivery-Queue:

```mermaid
sequenceDiagram
    participant Q as RabbitMQ
    participant D as Delivery
    participant R as Redis
    participant G1 as Gateway 1
    participant G2 as Gateway 2
    participant B as Browser B
    Q->>D: delivery_queue
    D->>R: Mapping und Presence lesen
    Note over D,R: Kein Mapping: Broadcast auch ohne Presence
    D->>R: Publish auf gateway:delivery
    R-->>D: Subscriberanzahl
    R-->>G1: ChatMessageEvent
    R-->>G2: ChatMessageEvent
    G1->>G1: Kein lokaler Ziel-Socket: keine Zustellung
    G2-->>B: WebSocket-Ereignis bei lokaler Verbindung
    B->>B: Prüfen und entschlüsseln<br/>Nachricht anzeigen
```

Ist keine Live-Zustellung möglich, bleibt die bereits gespeicherte Nachricht über die History abrufbar. Die Schritte nach dem Publish laufen asynchron. Die Reihenfolge der Antworten in den Diagrammen verdeutlicht die Zuständigkeiten; sie ist keine globale Zeitordnung zwischen der Antwort an den Sender und bereits laufenden Broker-Consumern. Eine sehr schnelle Speicherung kann beispielsweise vor dem Eintreffen der Publish-Antwort im Browser abgeschlossen sein.

Quellgrundlage: [Gateway/Services/ChatManagerService.cs](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/ChatManagerService.cs), [Storage-Service/QueueReceiver.cs](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/QueueReceiver.cs) und [Gateway/Services/RedisDeliverySubscriber.cs](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/RedisDeliverySubscriber.cs).

## Bedeutung von Bestätigungen

Eine Nachricht durchläuft mehrere voneinander getrennte Zustände. Nur die Veröffentlichung wird dem Sender durch den aktuellen Anwendungsvertrag ausdrücklich bestätigt.

| Beobachtung | Belastbare Bedeutung | Daraus nicht ableitbar |
|---|---|---|
| Antwort `published` | Der Publish-Aufruf des Gateways wurde erfolgreich abgeschlossen. | Speicherung, Live-Empfang oder Anzeige |
| Erfolgreiches Nachrichteninsert | Supabase hat den Schreibaufruf erfolgreich beantwortet; eine bereits vorhandene ID kann ignoriert worden sein. | Nachfolgender Delivery-Send oder Empfängerempfang |
| Redis-Publish mit Subscriber-Anzahl größer null | Auf dem ausgewählten Kanal gab es Subscriber. | Vorhandensein des Ziel-Sockets oder Anzeige im Browser |
| Erfolgreiches lokales WebSocket-Senden | Der serverseitige Sendeaufruf wurde abgeschlossen. | Erfolgreiche Entschlüsselung oder Lesen durch den Nutzer |
| Nachricht in History | Der Datensatz ist für diese autorisierte Verlaufabfrage abrufbar. | Vorangegangene Live-Zustellung oder Lesestatus |

Es gibt keinen dauerhaften Zustell- oder Lesestatus und keine Ende-zu-Ende-Quittung des Empfängers. Die interne Delivery-Bezeichnung `Delivered` bezieht sich auf den Redis-Publish mit mindestens einem Subscriber. Sie ist nicht gleichbedeutend mit einer fachlichen Empfangsbestätigung.

## Entkopplung, Wiederholung und Konsistenz

RabbitMQ bildet die zeitliche Grenze zwischen dem anfragenden Client und den Backend-Consumern. Ein kurzfristig beschäftigter Consumer muss den Browser nicht bis zum Ende seiner Verarbeitung warten lassen. Gleichzeitig benötigt die erfolgreiche Veröffentlichung eine erreichbare Brokerverbindung. Der Gateway-Publish ist auf zehn Sekunden begrenzt.

Storage und Delivery konfigurieren jeweils drei Wiederholungen im Abstand von fünf Sekunden. Das ergibt einen Erstversuch und bis zu drei zusätzliche Versuche. MassTransit verwaltet die Transportbestätigung; der Anwendungscode implementiert keine eigenen manuellen ACK- oder NACK-Aufrufe. Storage wartet im Consumer auf Speicherung **und** anschließenden Send. Delivery wartet auf das Ende des ausgeliehenen Workers. Dauerhaft fehlerhafte Consumer-Verarbeitungen werden bei der unveränderten MassTransit-Standardbehandlung in eine Queue mit Suffix `_error` verschoben. Nachrichten ohne passenden Consumer können in `_skipped` landen. Das ist die Framework-Semantik, kein in dieser Dokumentationsprüfung beobachteter Fehlerlauf. [MassTransit: Exceptions](https://masstransit.massient.com/concepts/exceptions).

Die Speicherung verhindert über `on_conflict=id` und `resolution=ignore-duplicates` einen erneuten Insert derselben Nachrichten-ID, sofern das erwartete eindeutige Datenbankschema vorliegt. Diese Idempotenz betrifft den Datensatz. Raumermittlung und Delivery-Send werden bei einem erneuten Consumer-Lauf trotzdem ausgeführt. Zwischen Datenbankinsert und Send gibt es weder eine gemeinsame Transaktion noch eine konfigurierte transaktionale Outbox.

| Fehlerstelle | Mögliche Folge im aktuellen Ablauf |
|---|---|
| Speicherung scheitert | Kein anschließender Delivery-Send in diesem Versuch; der Consumer schlägt fehl und wird gemäß Konfiguration wiederholt. |
| Speicherung gelingt, Delivery-Send scheitert | Der Datensatz bleibt bestehen. Ein weiterer Versuch kann das Event erneut weiterleiten. |
| Weiterleitung gelingt, Transportbestätigung geht verloren | Erneute Verarbeitung und mehrfache Live-Ereignisse sind möglich. |
| Redis wirft beim Routing oder Publish eine Exception | Delivery schlägt fehl; die konfigurierte Wiederholung greift. |
| Presence fehlt | Ohne Gateway-Mapping veröffentlicht Delivery trotzdem auf dem gemeinsamen Kanal; es entsteht nur eine Warnmeldung. |
| Kein Redis-Subscriber oder kein Ziel-Socket | Delivery bzw. Gateway beendet den Live-Versuch regulär. Es entsteht keine zusätzliche Offline-Warteschlange. |
| Gateway hat keinen passenden Socket oder WebSocket-Senden scheitert | Der Subscriber protokolliert den Fall. Eine Rückmeldung an den ursprünglichen Delivery-Consumer fehlt. |

Die Anwendung erreicht somit keine durchgängige Exactly-once-Zustellung. Wiederholbare Brokerverarbeitung und ein gegen doppelte IDs geschützter Insert werden mit einem flüchtigen Live-Pfad kombiniert. Redis Pub/Sub speichert verpasste Veröffentlichungen nicht zum späteren Abruf. Der dauerhaft gespeicherte Verlauf ist der vorhandene Wiederabrufweg. [Redis: Delivery semantics](https://redis.io/docs/latest/develop/pubsub/#delivery-semantics).

Quellgrundlage: [Storage-Service/SupabaseChatMessageStore.cs](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/SupabaseChatMessageStore.cs), [Delivery-Service/Processing/DeliveryMessageProcessor.cs](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Processing/DeliveryMessageProcessor.cs) und [Delivery-Service/Routing/RedisDeliveryRouter.cs](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Routing/RedisDeliveryRouter.cs).

## Nebenläufigkeit und Reihenfolge

Storage begrenzt die parallele Verarbeitung über MassTransit-Prefetch und ein Consumer-Limit. Beide orientieren sich an `Storage:WorkerCount`, standardmäßig drei. Die vorhandenen Klassen `Worker` und `WorkerPool` werden im aktiven Storage-Startprogramm nicht registriert und vom aktiven Consumer nicht verwendet.

Delivery verwendet dagegen einen tatsächlich registrierten `DeliveryWorkerPool`. Er hält standardmäßig drei wiederverwendbare Worker in einer `ConcurrentBag`. Ein Worker bleibt bis zum Ende der asynchronen Verarbeitung ausgeliehen und wird im `finally` zurückgegeben. Prefetch und Consumer-Limit sind auf dieselbe Workeranzahl eingestellt. Dadurch bleibt die gleichzeitige Verarbeitung begrenzt; der Pool ist keine Garantie für unbegrenzten Durchsatz.

Diese Parallelität sichert weder eine globale noch eine gesprächsbezogene Zustellreihenfolge. Unterschiedliche Bearbeitungszeiten und Wiederholungen können die Live-Reihenfolge verändern. Die History ordnet nach Gateway-Zeitstempel und Nachrichten-ID als zweitem Sortierkriterium. Das ist eine stabile Sortierung, aber keine kausale Sequenznummer.

Die WebSocket-Registry verwendet einen `SemaphoreSlim` pro lokaler Verbindung, damit nicht mehrere asynchrone Send-Aufrufe gleichzeitig auf denselben Socket schreiben. Dieser Schutz ist auf den Prozess und den Socket begrenzt; er koordiniert weder Broker-Worker noch verschiedene Gateway-Instanzen. Quellgrundlage: [DeliveryWorkerPool.cs](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Processing/DeliveryWorkerPool.cs) und [WebSocketConnectionRegistry.cs](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/WebSocketConnectionRegistry.cs).

## Verbindungen, Presence und mehrere Gateway-Knoten

Jede Gateway-Instanz verwaltet ihre WebSocket-Verbindungen lokal. Alle Instanzen abonnieren den gemeinsamen Redis-Kanal `gateway:delivery`. Liegt keine besondere Benutzer-Gateway-Zuordnung vor, veröffentlicht Delivery das Ereignis auf diesem gemeinsamen Kanal. Alle Gateways empfangen es, aber nur eine Instanz mit einer passenden lokalen Verbindung kann die Nachricht an diesen Empfänger weiterreichen. Eine zentrale Zuordnung von Benutzern zu Gateway-Instanzen ist für diesen Broadcast-Pfad nicht erforderlich.

Presence ist in diesem Pfad kein Ausschlusskriterium mehr: Auch bei fehlendem Presence-Eintrag veröffentlicht Delivery die Nachricht. Der fehlende Eintrag erzeugt lediglich eine Warnmeldung. Eine bestehende WebSocket-Verbindung bleibt auf der Gateway-Instanz, die sie angenommen hat; nach einer erneuten Verbindung kann ein anderes Gateway zuständig sein. Eine zusätzliche Sticky-Session-Konfiguration ist im Compose-Aufbau nicht enthalten.

Eine neue Verbindung ersetzt die vorherige Verbindung desselben Benutzers auf derselben Instanz; die alte Verbindung wird mit dem Anwendungscode `4001` geschlossen. Beim Aufbau und bei einem `presence.heartbeat` setzt das Gateway einen Redis-Schlüssel mit Ablaufzeit. Standardmäßig lautet der Schlüssel `eva-chat:online:<userId>` und ist 60 Sekunden gültig.

Beim Verbindungsende entfernt das Gateway den Socket aus seiner Registry, löscht aber den Presence-Schlüssel nicht unmittelbar. Der Online-Status kann deshalb bis zum Ablauf der TTL hinter dem tatsächlichen Verbindungszustand zurückliegen. Presence dient der Anzeige; im Broadcast-Pfad verhindert ein fehlender Eintrag die Live-Weiterleitung nicht.

Die zusätzlich vorhandene Delivery-Abzweigung für `gateway_for_user:<userId>` und `gateway:delivery:<gatewayId>` wird im aktuellen Aufbau nicht benötigt: Das Gateway schreibt keine solchen Zuordnungen und abonniert nur den gemeinsamen Kanal. Ein extern oder aus einem früheren Aufbau vorhandener Mapping-Eintrag würde den Broadcast umgehen und kann die Live-Zustellung verhindern, solange kein Subscriber den instanzbezogenen Kanal bedient. Der gemeinsame Broadcast-Kanal muss auf allen Gateways und Delivery-Instanzen übereinstimmen.

Die Sitzungsersetzung gilt weiterhin nur innerhalb einer Instanz. Derselbe Benutzer kann auf verschiedenen Gateways gleichzeitig einen Socket besitzen; dann können mehrere Instanzen das Broadcast-Ereignis an seine jeweiligen Verbindungen senden. Ein Gateway-Ausfall beendet dessen Sockets. Wiederverbindung und History-Nachladen bilden den Wiederanlaufpfad; eine laufende Verbindung wird nicht auf eine andere Instanz übertragen.

Mehrere Storage- bzw. Delivery-Instanzen konsumieren gemeinsam ihre jeweilige RabbitMQ-Queue. Sie teilen die Arbeit als konkurrierende Consumer, während Redis das Live-Ereignis an alle Gateway-Subscriber verteilt. Der Broadcast verursacht pro Nachricht Aufwand auf jeder Gateway-Instanz; eine lineare Durchsatzsteigerung ist daraus nicht ableitbar. Redis, RabbitMQ, Traefik und der gemeinsame Docker-Host bleiben einzelne Ausfallpunkte.

Quellbelege der Überarbeitung: [Docker-Compose und skalierbare Dienste](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/docker-compose.yaml), [Gateway-Registry und Instanzprotokollierung](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/WebSocketConnectionRegistry.cs) sowie [Delivery-Broadcast ohne Presence-Abbruch](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Routing/RedisDeliveryRouter.cs).

Quellgrundlage: [RedisUserPresenceStore.cs](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/RedisUserPresenceStore.cs), [RedisRoutingOptions.cs](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Configuration/RedisRoutingOptions.cs) und [RedisDeliveryRouter.cs](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Routing/RedisDeliveryRouter.cs).

## Architekturentscheidungen und ihre Grenzen

| Entscheidung | Nutzen für das Projekt | Konsequenz |
|---|---|---|
| Gateway als gemeinsamer Zugang | Einheitliche HTTP-/WebSocket-Schnittstelle und zentrale Annahme von Chat-Nachrichten | Der Verbindungszustand liegt auf dem Gateway; dessen Ausfall beendet seine Sockets. |
| Speicherung vor Live-Weiterleitung | Der normale Delivery-Pfad setzt einen erfolgreichen Schreibaufruf voraus. | Live-Zustellung wartet auf Supabase; Datenbank und Send bleiben getrennte Operationen. |
| Verschlüsseltes Envelope als opaker String | Backend-Services benötigen den Nachrichtenklartext nicht. | Metadaten bleiben sichtbar; die Serverprüfung ersetzt keine kryptografische Prüfung im Browser. |
| Redis Pub/Sub für die Live-Weitergabe | Einfache Vermittlung zwischen Delivery und Gateway | Keine dauerhafte Wiederholung verpasster Live-Events |
| History direkt im Gateway | Kurzer Lesepfad mit dem Token des Nutzers | Kopplung des Gateways an das gemeinsame Datenbankschema |
| Gemeinsame Contracts | Einheitliche fachliche Struktur zwischen Services | Änderungen am Vertrag müssen mit allen Produzenten und Consumern abgestimmt werden. |

Die technischen Vertragsdetails stehen in [API und Kommunikation](https://github.com/EVA-ECS/projekt-dokumentation/wiki/API-und-Kommunikation). [Datenhaltung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Datenhaltung) beschreibt die Speicherung, den Raum-Lock und die Grenzen der nachgewiesenen Datenbankautorisierung.
