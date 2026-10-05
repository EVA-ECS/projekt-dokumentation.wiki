# Konfiguration

Die Dienste beziehen ihre Einstellungen aus `appsettings.json` und aus Umgebungsvariablen. Für verschachtelte .NET-Einstellungen wird ein doppelter Unterstrich verwendet: `RabbitMQ__Host` entspricht `RabbitMQ:Host`. Die Compose-Datei liest außerdem Variablen aus einer lokalen `.env` im Verzeichnis `Docker`. Diese Datei konfiguriert zunächst die Ersetzung in Compose; nur explizit an einen Container weitergereichte Werte erreichen den jeweiligen Dienst.

Die Übersicht beschreibt den geprüften Quellcode vom **5. Oktober 2026**. Eine Vorlage für den gemeinsamen Start steht unter [Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb).

## Lokale `.env`

Im Docker-Repository liegt keine versionierte `.env.example`. Für eine neue lokale Umgebung kann folgende Datei `Docker/.env` als Ausgangspunkt dienen. Alle Platzhalter müssen vor dem Start ersetzt werden.

```dotenv
SUPABASE_URL=https://<projekt>.supabase.co
SUPABASE_PUBLISHABLE_KEY=<publishable-key-des-testprojekts>
SUPABASE_SECRET_KEY=<backend-secret-des-testprojekts>

GITHUB_USER=<github-benutzer-mit-paketzugriff>
GITHUB_TOKEN=<token-mit-lesezugriff-auf-das-contracts-paket>

RMQ_USER=<lokaler-broker-benutzer>
RMQ_PASS=<lokales-broker-passwort>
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

Das Gateway verwendet für die History den angemeldeten Benutzer und dessen Token. Ein Backend-Schlüssel ersetzt dort nicht die Datenbankberechtigungen dieses Benutzers. Die bereitgestellte Compose-Datei reicht Supabase-Werte zusätzlich an Delivery und den Secret Key an Gateway weiter; daraus folgt kein zusätzlicher funktionaler Bedarf. Delivery liest in seinem aktuellen Startcode keine Supabase-Konfiguration. [Gateway-Start](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/Program.cs), [UserService-Start](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Program.cs), [Storage-Start](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Program.cs), [Delivery-Start](https://github.com/EVA-ECS/Delivery-Service/blob/bf6b071e5e5341b51af41427c4296708cb7bc535/Program.cs).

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

Gateway und Storage verwenden im Startcode den virtuellen Host `/`. Storage konsumiert fest `storage_queue`; Delivery konsumiert standardmäßig `delivery_queue`. Beide Consumer konfigurieren drei Wiederholungsversuche im Abstand von fünf Sekunden. Workerzahl und Prefetch begrenzen die parallele Verarbeitung. [Storage-Start](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Program.cs), [Delivery-Start](https://github.com/EVA-ECS/Delivery-Service/blob/bf6b071e5e5341b51af41427c4296708cb7bc535/Program.cs).

Die Schreibweise `RABBITMQ_HOST` in der vorhandenen Compose-Datei bindet nicht an `RabbitMQ:Host`. Beim Storage fällt dies wegen des passenden Standardwerts `rabbitmq` nicht sofort auf. Delivery hat in `appsettings.json` dagegen `localhost` und lokale Standardzugangsdaten. Im Container verweist `localhost` auf den Delivery-Container selbst. Für einen gemeinsamen Start müssen deshalb die tatsächlichen .NET-Variablen gesetzt werden. [Compose](https://github.com/EVA-ECS/Docker/blob/a210ac0b4225aec54d7e307665341dced7844324/docker-compose.yaml), [Delivery-Einstellungen](https://github.com/EVA-ECS/Delivery-Service/blob/bf6b071e5e5341b51af41427c4296708cb7bc535/appsettings.json).

`RMQ_USER` und `RMQ_PASS` konfigurieren im unveränderten Compose nur die Initialisierung des Brokers. Gleichzeitig lädt dieser `Gateway/definitions.json`, das ein festes Demo-Konto und die zusätzlichen Queues `storage.queue` und `delivery.queue` enthält. Diese Namen mit Punkt unterscheiden sich von den tatsächlich verwendeten Namen mit Unterstrich. Die Variablen allein synchronisieren weder diese Importdatei noch die Client-Zugangsdaten. Für eine neue lokale Umgebung beschreibt die Betriebsanleitung einen gesonderten Override ohne diesen Import. Bei einem vorhandenen RabbitMQ-Datenvolume müssen dessen bestehende Benutzer und Berechtigungen berücksichtigt werden. [Importkonfiguration](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/rabbitmq.conf), [Definitionen](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/definitions.json).

### Redis und Online-Status

| Variable | Dienste | Abgestimmter Wert |
|---|---|---|
| `Redis__ConnectionString` | Gateway, UserService, Delivery | `redis:6379` |
| `Redis__PresenceKeyPrefix` | Gateway, Delivery | `eva-chat:online:` |
| `Redis__PresenceTtlSeconds` | Gateway | Standard `60`; zulässiger Bereich `1` bis `3600` |
| `Redis__SingleGatewayDeliveryChannel` | Gateway, Delivery | `gateway:delivery` |
| `Redis__GatewayMappingKeyPrefix` | Delivery | Standard `gateway_for_user:` |
| `Redis__DeliveryChannelPrefix` | Delivery | Standard `gateway:delivery:` |

Gateway erneuert die Präsenz mit begrenzter Lebensdauer. UserService prüft den Schlüssel `eva-chat:online:<userId>` mit einem fest im Code hinterlegten Präfix. Dieses Präfix sollte deshalb auch in Gateway und Delivery verwendet werden. Obwohl die Delivery-Optionsklasse bereits `eva-chat:online:` als Standard besitzt, überschreibt die mitgelieferte `appsettings.json` den Wert mit `presence:`. Der gemeinsame Betrieb benötigt eine explizite Angleichung. [Gateway-Optionen](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/Configuration/RedisRoutingOptions.cs), [Delivery-Optionen](https://github.com/EVA-ECS/Delivery-Service/blob/bf6b071e5e5341b51af41427c4296708cb7bc535/Configuration/RedisOptions.cs), [UserService-Präsenzabfrage](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Services/UserDirectoryService.cs).

Delivery besitzt zusätzlich Routing über benutzerspezifische Gateway-Zuordnungen. Der integrierte aktuelle Aufbau arbeitet mit einem Gateway und dem gemeinsamen Kanal. Die vorhandenen Konfigurationsfelder sind deshalb kein Nachweis eines bereits vollständig betriebenen Mehr-Gateway-Systems.

### Frontend und HTTP

`EXPO_PUBLIC_GATEWAY_URL` bestimmt die vom Browser erreichbare Gateway-Basisadresse. Das Frontend leitet daraus auch die WebSocket-Adresse ab: Aus `http://` wird `ws://`, aus `https://` wird `wss://`. Die Compose-Datei baut das Frontend mit `http://localhost:8082`. Der Browser sendet seine Anfragen dadurch direkt an den veröffentlichten Gateway-Port. Traefik ist separat auf Port `80` erreichbar, liegt aber bei dieser Frontend-Einstellung nicht im Anfrageweg. [API-Client](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/utils/api-client.ts), [Compose](https://github.com/EVA-ECS/Docker/blob/a210ac0b4225aec54d7e307665341dced7844324/docker-compose.yaml).

Die Adresse wird beim Export in das Web-Bundle eingebaut. Eine Änderung erfordert einen erneuten Frontend-Build. Für einen Zugriff von einem anderen Rechner ist `localhost` ungeeignet, weil es dann diesen anderen Rechner bezeichnet. Zusätzlich müssen Browser-Ursprung, Gateway-CORS und HTTPS zusammenpassen. Gateway erlaubt derzeit ausdrücklich `localhost` und `127.0.0.1` auf Port `8081` sowie `18081`; die Liste ist im Code festgelegt. Der lokale HTTP-Aufbau ist daher keine fertig konfigurierte externe Bereitstellung. [Frontend-Dockerfile](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/Dockerfile), [Gateway-CORS](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/Program.cs).

## Konfiguration prüfen

- Gleiche Supabase-Projekt-URL in den beteiligten Diensten verwenden; JWT-Aussteller und Datenbank müssen zusammenpassen.
- Broker-Host und Zugangsdaten für alle drei Messaging-Dienste explizit abstimmen.
- Redis-Adresse, Präsenzpräfix und Delivery-Kanal gemeinsam prüfen.
- Supabase-Basisschema, Profile, Berechtigungen und Migrationen vor dem ersten Speicherversuch bereitstellen.
- Beim Frontend die tatsächlich eingebaute Adresse und den Browser-Ursprung prüfen.

[Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb) · [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung) · [Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home)
