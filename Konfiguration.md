# Konfiguration

Die Dienste beziehen ihre Einstellungen aus `appsettings.json` und aus Umgebungsvariablen. Für verschachtelte .NET-Einstellungen wird ein doppelter Unterstrich verwendet: `RabbitMQ__Host` entspricht `RabbitMQ:Host`. Die Compose-Datei liest außerdem Variablen aus einer lokalen `.env` im Verzeichnis `Docker`. Diese Datei konfiguriert zunächst die Ersetzung in Compose; nur explizit an einen Container weitergereichte Werte erreichen den jeweiligen Dienst.

Die Übersicht berücksichtigt die Überarbeitung von Docker, Gateway und Delivery vom **6. Oktober 2026**. Start und Skalierung stehen unter [Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb).

## Lokale `.env`

Im Docker-Repository liegt keine versionierte `.env.example`. Für eine neue lokale Umgebung kann folgende Datei `Docker/.env` als Ausgangspunkt dienen. Alle Platzhalter müssen vor dem Start ersetzt werden.

```dotenv
SUPABASE_URL=https://<projekt>.supabase.co
SUPABASE_PUBLISHABLE_KEY=<publishable-key-des-testprojekts>
SUPABASE_SECRET_KEY=<backend-secret-des-testprojekts>

GITHUB_USER=<github-benutzer-mit-paketzugriff>
GITHUB_TOKEN=<token-mit-lesezugriff-auf-das-contracts-paket>

RMQ_USER=<broker-benutzer>
RMQ_PASS=<broker-passwort>

```

Die GitHub-Werte benötigt der aktuelle Storage-Build zum Wiederherstellen des privaten Pakets `EVA_ECS.Chat.Contracts` in Version `1.0.1`. Gateway und Delivery referenzieren dagegen das benachbarte Contracts-Projekt direkt und benötigen dafür keinen privaten NuGet-Feed. Der aktuelle Contracts-Quellstand trägt die Paketversion `2.0.0`; diese ersetzt den von Storage angeforderten Paketstand nicht automatisch. [Storage-Projekt](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Storage-Service.csproj), [Storage-NuGet-Konfiguration](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/nuget.config), [Contracts-Projekt](https://github.com/EVA-ECS/Contracts/blob/73b95e3b9ae4843b12c1712708baaa3b954e3e6b/EVA-ECS.Chat.Contracts/EVA-ECS.Chat.Contracts.csproj).

`SUPABASE_SECRET_KEY` gehört ausschließlich in Backend-Umgebungen. Das Frontend erhält weder diesen Schlüssel noch einen GitHub-Token. Die `.env` wird im Docker-Repository ignoriert. Zugangsdaten dürfen nicht in Wiki-Beispiele, Screenshots oder veröffentlichte Konfigurationsausgaben kopiert werden. Der Storage-Dockerfile verwendet für den Paketrestore derzeit Build-Argumente und Umgebungsvariablen; ein gesonderter Build-Secret-Mechanismus ist dort nicht umgesetzt. [Dockerfile](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Dockerfile).

## Einstellungen der Dienste

### Supabase

| .NET-Variable | Verwendet von | Bedeutung |
|---|---|---|
| `Supabase__Url` | Gateway, UserService, Storage | Projekt-URL ohne `/rest/v1` oder `/auth/v1`; die Dienste ergänzen den jeweiligen Pfad |
| `Supabase__PublishableKey` | Gateway, UserService | Gateway liest History mit Publishable Key und Benutzer-Access-Token; UserService nutzt den Schlüssel für Auth-Aufrufe |
| `Supabase__SecretKey` | UserService, Storage | Privilegierte Backend-Aufrufe, unter anderem Benutzerverwaltung bzw. Speicherung und Raum-RPC |

Das Gateway verwendet für die History den angemeldeten Benutzer und dessen Token. Ein Backend-Schlüssel ersetzt dort nicht die Datenbankberechtigungen dieses Benutzers. Die bereitgestellte Compose-Datei reicht Supabase-Werte zusätzlich an Delivery und den Secret Key an Gateway weiter; daraus folgt kein zusätzlicher funktionaler Bedarf. Delivery liest in seinem aktuellen Startcode keine Supabase-Konfiguration. [Gateway-Start](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Program.cs), [UserService-Start](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Program.cs), [Storage-Start](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Program.cs), [Delivery-Start](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Program.cs).

### RabbitMQ

| Variable | Dienste | Wert für den gemeinsamen lokalen Stack |
|---|---|---|
| `RabbitMQ__Host` | Gateway, Storage, Delivery | `rabbitmq` |
| `RabbitMQ__Username` | Gateway, Storage, Delivery | Dasselbe lokale Konto wie im Broker |
| `RabbitMQ__Password` | Gateway, Storage, Delivery | Passwort dieses Kontos |
| `RabbitMQ__Port` | Delivery | `5672` |
| `RabbitMQ__VirtualHost` | Delivery | `/` |
| `RabbitMQ__QueueName` | Delivery | `delivery_queue` |
| `Storage__WorkerCount` | Storage | Standard `3`; mindestens `1` |
| `Delivery__WorkerCount` | Delivery | Standard `3`; zulässiger Bereich `1` bis `256` |

Gateway und Storage verwenden im Startcode den virtuellen Host `/`. Storage konsumiert fest `storage_queue`; Delivery konsumiert standardmäßig `delivery_queue`. Beide Consumer konfigurieren drei Wiederholungsversuche im Abstand von fünf Sekunden. Workerzahl und Prefetch begrenzen die parallele Verarbeitung. [Storage-Start](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Program.cs), [Delivery-Start](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Program.cs).

Die aktuelle Compose-Datei verwendet `RabbitMq__Host`, `RabbitMq__Username` und `RabbitMq__Password` für Gateway, Storage und Delivery. Die .NET-Konfiguration liest Schlüssel ohne Unterscheidung der Groß-/Kleinschreibung; `RabbitMq__Host` bindet daher an `RabbitMQ:Host`. Die frühere Schreibweise `RABBITMQ_HOST` wurde entfernt. Delivery erhält außerdem `Redis__ConnectionString=redis:6379`; seine lokalen `localhost`-Standardwerte werden im Compose-Betrieb überschrieben. [Compose](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/docker-compose.yaml), [Delivery-Einstellungen](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/appsettings.json), [.NET-Konfigurationsschlüssel](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-8.0#configuration-keys-and-values).

`RMQ_USER` und `RMQ_PASS` konfigurieren jetzt sowohl die Brokerinitialisierung als auch die drei Messaging-Clients. Ohne eigene Werte setzt Compose `admin` und `secret`. Gleichzeitig lädt der Broker weiterhin `Gateway/definitions.json`, das ein festes Demo-Konto und die zusätzlichen Queues `storage.queue` und `delivery.queue` enthält. Diese Namen mit Punkt unterscheiden sich von den aktiven Namen mit Unterstrich. Die Variablen ändern die Importdatei nicht. Für eine neue lokale Umgebung beschreibt die Betriebsanleitung einen optionalen Override ohne diesen Import. Bei einem vorhandenen RabbitMQ-Datenvolume müssen dessen bestehende Benutzer und Berechtigungen berücksichtigt werden. [Importkonfiguration](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/rabbitmq.conf), [Definitionen](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/definitions.json).

### Redis und Online-Status

| Variable | Dienste | Abgestimmter Wert |
|---|---|---|
| `Redis__ConnectionString` | Gateway, UserService, Delivery | `redis:6379` |
| `Redis__PresenceKeyPrefix` | Gateway, Delivery | `eva-chat:online:` |
| `Redis__PresenceTtlSeconds` | Gateway | Standard `60`; zulässiger Bereich `1` bis `3600` |
| `Redis__SingleGatewayDeliveryChannel` | Alle Gateways und Delivery-Instanzen | Gemeinsamer Broadcast-Kanal `gateway:delivery`; der Optionsname bleibt trotz Mehrgateway-Betrieb unverändert |
| `Redis__GatewayMappingKeyPrefix` | Delivery | `gateway_for_user:`; im aktuellen Broadcast-Aufbau werden keine Zuordnungen angelegt |
| `Redis__DeliveryChannelPrefix` | Delivery | `gateway:delivery:`; nur bei vorhandenem Mapping verwendet, von den aktuellen Gateways nicht abonniert |

Gateway erneuert die Präsenz mit begrenzter Lebensdauer. UserService prüft den Schlüssel `eva-chat:online:<userId>` mit einem fest im Code hinterlegten Präfix. Dieses Präfix sollte deshalb auch in Delivery verwendet werden. Dort überschreibt `appsettings.json` den Optionsstandard weiterhin mit `presence:`. Im neuen Broadcast-Pfad verursacht fehlende Presence nur eine Warnung; sie verhindert das Publish nicht mehr. Eine explizite Angleichung vermeidet irreführende Warnmeldungen. [Gateway-Optionen](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Configuration/RedisRoutingOptions.cs), [Delivery-Router](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Routing/RedisDeliveryRouter.cs), [UserService-Präsenzabfrage](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Services/UserDirectoryService.cs).

Der Mehrgateway-Aufbau verwendet den gemeinsamen Kanal ohne zentrale Benutzer-Gateway-Zuordnung. Ein vorhandener `gateway_for_user:<userId>`-Eintrag hat im Delivery-Router Vorrang und lenkt das Ereignis auf einen instanzbezogenen Kanal. Solche Einträge passen nicht zum aktuellen Gateway-Subscriber und müssen bei der Diagnose berücksichtigt werden. [Gateway-Subscriber](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/RedisDeliverySubscriber.cs).

### Frontend und HTTP

`EXPO_PUBLIC_GATEWAY_URL` bestimmt die vom Browser erreichbare Gateway-Basisadresse. Das Frontend leitet daraus auch die WebSocket-Adresse ab: Aus `http://` wird `ws://`, aus `https://` wird `wss://`. Compose baut das Frontend jetzt mit `http://localhost`; API und `/ws` laufen über Traefik auf Port `80`. Das Frontend selbst bleibt unter `http://localhost:8081` erreichbar. Die direkte Gateway-Freigabe auf `8082` wurde entfernt, damit mehrere Gateways denselben externen Zugang nutzen können. Nach einem Wechsel vom alten Stand muss das Frontend neu gebaut werden. [API-Client](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/utils/api-client.ts), [Compose](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/docker-compose.yaml).

Die Adresse wird beim Export in das Web-Bundle eingebaut. Eine Änderung erfordert einen erneuten Frontend-Build. Für einen Zugriff von einem anderen Rechner ist `localhost` ungeeignet, weil es dann diesen anderen Rechner bezeichnet. Zusätzlich müssen Browser-Ursprung, Gateway-CORS und HTTPS zusammenpassen. Gateway erlaubt derzeit ausdrücklich `localhost` und `127.0.0.1` auf Port `8081` sowie `18081`; die Liste ist im Code festgelegt. Der lokale HTTP-Aufbau ist daher keine fertig konfigurierte externe Bereitstellung. [Frontend-Dockerfile](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/Dockerfile), [Gateway-CORS](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Program.cs).

## Mehrere Instanzen mit Docker Compose konfigurieren

### Zweck und Voraussetzungen

Horizontale Skalierung bedeutet im Projekt, dass **mehrere Container derselben Anwendungskomponente gleichzeitig** arbeiten. Dadurch können beispielsweise zwei Gateways unterschiedliche WebSocket-Verbindungen halten, während mehrere Storage- und Delivery-Instanzen die anstehenden Nachrichten gemeinsam verarbeiten. Die Dienste verwenden dieselben RabbitMQ-Queues, denselben Redis-Dienst und dasselbe Supabase-Projekt. Ihre Schnittstellen und Nachrichtenverträge bleiben gleich.

Der folgende Befehl stammt aus der [Docker-README](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/README.md). Er wird im Verzeichnis **`Docker`**, neben `docker-compose.yaml` und der lokalen `.env`, ausgeführt. Vorausgesetzt werden die zusammenpassenden Repositorystände aus [Quellen](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Quellen#referenzierte-quellcodestände), die benachbarten Quellcodeverzeichnisse und die vorbereitete Laufzeitkonfiguration. Die vollständigen Voraussetzungen stehen unter [Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb).

```powershell
docker compose up --scale chat-gateway=2 --scale storage-worker=2 --scale delivery-worker=2 --scale user-service=2 -d
```

### Bedeutung der einzelnen Bestandteile

| Bestandteil | Bedeutung im Projekt |
|---|---|
| `docker compose` | Liest die gemeinsame Compose-Konfiguration und verwaltet den darin beschriebenen Dienstverbund. |
| `up` | Erstellt und startet die erforderlichen Container bzw. gleicht einen bestehenden Aufbau mit der gewünschten Konfiguration ab. Die übrigen Dienste der Compose-Datei werden ebenfalls berücksichtigt. |
| `--scale chat-gateway=2` | Setzt die gewünschte **Gesamtzahl** der Gateway-Container auf zwei. Jede Instanz validiert Anfragen, hält ihre eigenen WebSockets und kann Nachrichten an RabbitMQ veröffentlichen. |
| `--scale storage-worker=2` | Startet insgesamt zwei Storage-Container. Beide konsumieren `storage_queue`, speichern Nachrichten und leiten erfolgreich gespeicherte Ereignisse an `delivery_queue` weiter. |
| `--scale delivery-worker=2` | Startet insgesamt zwei Delivery-Container. Beide konsumieren `delivery_queue` und lösen die Live-Weiterleitung über Redis aus. |
| `--scale user-service=2` | Startet insgesamt zwei UserService-Container für Authentifizierung, Nutzerverzeichnis und öffentliche Schlüssel. YARP verwendet weiterhin den internen Dienstnamen `user-service`; ein eigener Traefik-Router für diesen Dienst ist nicht eingerichtet. |
| `-d` | Bedeutet „detached“: Die Container laufen im Hintergrund, und die Konsole wird nach dem Start wieder freigegeben. Zum Anzeigen der Protokolle wird anschließend `docker compose logs` verwendet. |

`=2` bedeutet **zwei Instanzen insgesamt**, nicht zwei zusätzliche Container pro Aufruf. Die Angaben beziehen sich auf die **Dienstnamen** links in der Compose-Datei, nicht auf einzelne generierte Containernamen. Nach erfolgreichem Start sind acht Anwendungscontainer vorgesehen: je zwei Gateways, Storage-, Delivery- und UserService-Instanzen. Frontend, Traefik, Redis und RabbitMQ bleiben im beschriebenen Aufbau jeweils einmal vorhanden; insgesamt sind damit zwölf Container vorgesehen. Dies beschreibt die gewünschte Konfiguration, keinen hier beobachteten Startlauf. [Compose: up und --scale](https://docs.docker.com/reference/cli/docker/compose/up/), [Projektkonfiguration](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/docker-compose.yaml).

### Wie mehrere Gateways zusammenarbeiten

Der Browser behält einen einzigen Backendzugang: `http://localhost` für API-Anfragen und `ws://localhost/ws` für WebSockets. Traefik nimmt diese Verbindungen auf Port `80` entgegen und verteilt neue Anfragen bzw. Verbindungen auf die Gateway-Container. Die Gateways benötigen deshalb keine unterschiedlichen öffentlichen Ports. Eine bereits aufgebaute WebSocket-Verbindung bleibt bis zu ihrem Ende mit derselben Instanz verbunden; die Nachrichten innerhalb dieser Verbindung werden nicht für jeden Sendewunsch erneut auf Gateways verteilt.

Ein Beispiel mit zwei unterschiedlich verbundenen Benutzern verdeutlicht den Zustellweg:

1. Benutzer A ist über einen WebSocket mit Gateway 1 verbunden, Benutzer B mit Gateway 2.
2. Gateway 1 nimmt As verschlüsselte Nachricht an und veröffentlicht sie über RabbitMQ. Eine der Storage-Instanzen verarbeitet das Ereignis aus `storage_queue`.
3. Nach erfolgreicher Speicherung sendet Storage das Ereignis an `delivery_queue`. Eine der Delivery-Instanzen verarbeitet es und veröffentlicht ohne Gateway-Mapping auf `gateway:delivery`.
4. **Beide Gateways** empfangen den Redis-Broadcast. Gateway 1 hat keinen lokalen Socket für B und beendet seinen Zustellversuch. Gateway 2 findet Bs Verbindung und sendet die Nachricht über diesen Socket an B.

RabbitMQ-Consumer **teilen die Arbeit** einer Queue. Redis-Pub/Sub **verteilt das Live-Ereignis an alle abonnierten Gateways**. Dieser Unterschied ermöglicht die Weiterleitung zwischen verschiedenen Gateway-Instanzen, ohne im aktuellen Aufbau eine zentrale Benutzer-Gateway-Zuordnung zu pflegen. Ein fehlender Presence-Eintrag führt im Broadcast-Pfad nur zu einer Warnmeldung. Die zusätzliche Mapping-Abzweigung und ihre Grenzen sind im Abschnitt [Redis und Online-Status](#redis-und-online-status) beschrieben. Ablaufdiagramme und Quellbelege stehen unter [Systemarchitektur](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Systemarchitektur#verbindungen-presence-und-mehrere-gateway-knoten).

In der Compose-Datei wurden feste `container_name`-Werte für die vier skalierbaren Dienste und die direkte Gateway-Portfreigabe `8082:8080` entfernt. Compose kann dadurch mehrere Container desselben Dienstes erzeugen, und Traefik erreicht jedes Gateway auf dessen internem Port `8080`. Die Instanzen laufen innerhalb **eines Compose-Projekts auf demselben Docker-Host**; der Befehl startet keine voneinander unabhängigen vollständigen Stacks und verteilt die Container nicht automatisch auf mehrere Rechner. [Compose-Konfiguration](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/docker-compose.yaml), [Compose: container_name](https://docs.docker.com/reference/compose-file/services/#container_name).

### Instanzzahl, Workerzahl und Build unterscheiden

`--scale delivery-worker=2` bestimmt die Anzahl der **Container**. `Delivery__WorkerCount` bestimmt dagegen die Anzahl der wiederverwendbaren **Worker innerhalb jedes Containers** und begrenzt zusammen mit Prefetch die parallele Consumer-Verarbeitung. Bei zwei Delivery-Containern mit jeweils drei Workern sind bis zu sechs Consumer-Verarbeitungen gleichzeitig möglich, sofern genügend Nachrichten anstehen. `Storage__WorkerCount` begrenzt entsprechend die Consumerparallelität pro Storage-Instanz. Diese Werte beschreiben Parallelität; sie garantieren weder eine feste Nachrichtenrate noch eine bestimmte Zustellreihenfolge. [Delivery-Start](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Program.cs), [Storage-Start](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Program.cs).

Beim ersten Aufbau oder nach Änderungen an Anwendungscode bzw. Frontend-Buildadresse sollten die Images ausdrücklich neu gebaut werden. Dafür wird derselbe Startaufruf um `--build` ergänzt:

```powershell
docker compose config --quiet
docker compose up --build --scale chat-gateway=2 --scale storage-worker=2 --scale delivery-worker=2 --scale user-service=2 -d
```

`config --quiet` prüft zunächst die Compose-Konfiguration, ohne deren Zugangsdaten auszugeben. `--build` baut die Images vor dem Start; `--scale` legt unabhängig davon die Instanzzahlen fest. Wer die optionale Datei `compose.local.yaml` aus der Betriebsanleitung verwendet, muss sie bei allen Befehlen ausdrücklich einbeziehen, beispielsweise:

```powershell
docker compose -f docker-compose.yaml -f compose.local.yaml up --build --scale chat-gateway=2 --scale storage-worker=2 --scale delivery-worker=2 --scale user-service=2 -d
```

### Nachweis für die Demonstration

```powershell
docker compose ps chat-gateway storage-worker delivery-worker user-service
docker compose logs --tail 100 chat-gateway delivery-worker
docker compose exec redis redis-cli PUBSUB NUMSUB gateway:delivery
```

`ps` zeigt den tatsächlichen Containerzustand. Für die hier gewählte Konfiguration sollen je zwei laufende Container der vier Dienste sichtbar sein. Nach abgeschlossener Redis-Subscription sollen zwei Gateway-Subscriber für `gateway:delivery` gemeldet werden. Das beweist die Subscription, aber noch keinen Empfang durch einen Benutzer.

Für einen aussagekräftigen Mehrgateway-Nachweis werden zwei bestehende Testkonten in getrennten Browsersitzungen verwendet. Die Gateway-Protokolle nennen bei der WebSocket-Registrierung Benutzer-ID und Instanzkennung. Erst wenn die beiden Benutzer nachweisbar auf **unterschiedlichen** Gateways verbunden sind, werden Nachrichten in beide Richtungen gesendet und Speicherung, lokale WebSocket-Zustellung und Verlauf nach Neuladen geprüft. Zwei geöffnete Fenster oder zwölf gestartete Container allein belegen diesen Nachrichtenweg nicht. Die genaue Prüffolge steht unter [Mehrgateway-Betrieb nachvollziehbar prüfen](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb#mehrgateway-betrieb-nachvollziehbar-prüfen).

### Instanzzahl ändern und Aussagegrenzen

Für drei Gateways wird beispielsweise `--scale chat-gateway=3` verwendet; die gewünschten Zahlen der anderen Dienste können im selben Aufruf festgelegt werden. Um ausdrücklich wieder je eine Instanz zu betreiben, lautet der Aufruf:

```powershell
docker compose up --scale chat-gateway=1 --scale storage-worker=1 --scale delivery-worker=1 --scale user-service=1 -d
```

Beim Reduzieren der Gatewayanzahl werden Verbindungen auf entfernten Instanzen unterbrochen; die betroffenen Clients müssen sich erneut verbinden. `docker compose stop` hält den gesamten Aufbau an und erhält die Containerdaten. Eine Skalierung ist manuell konfiguriert, kein automatisches Hoch- oder Herunterskalieren anhand der Last.

Der Aufbau zeigt horizontale Skalierung der Anwendungskomponenten. Redis, RabbitMQ, Traefik und der gemeinsame Host bleiben einzelne Ausfallpunkte. Mehr Gateways bedeuten zudem mehr Broadcast-Verarbeitung und nicht automatisch proportional höheren Durchsatz. Lastverteilung, Skalierbarkeit und störungsfreier Weiterbetrieb bei Ausfällen sind deshalb getrennt zu bewerten. Die hier beschriebenen Live-, Last- und Ausfallversuche wurden bei der Wiki-Aktualisierung nicht ausgeführt; dokumentierte Prüfstände stehen unter [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung).

## Konfiguration prüfen

- Gleiche Supabase-Projekt-URL in den beteiligten Diensten verwenden; JWT-Aussteller und Datenbank müssen zusammenpassen.
- Broker-Host und Zugangsdaten für alle drei Messaging-Dienste explizit abstimmen.
- Redis-Adresse, Präsenzpräfix und Delivery-Kanal gemeinsam prüfen.
- Supabase-Basisschema, Profile, Berechtigungen und Migrationen vor dem ersten Speicherversuch bereitstellen.
- Beim Frontend die tatsächlich eingebaute Adresse und den Browser-Ursprung prüfen.

[Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb) · [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung) · [Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home)
