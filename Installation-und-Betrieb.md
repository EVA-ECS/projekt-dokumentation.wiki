# Installation und Betrieb

Der lokale Aufbau umfasst Frontend, mehrere Gateway- und Worker-Instanzen, UserService, RabbitMQ, Redis und Traefik. Supabase wird als externer Authentifizierungs- und Datenbankdienst vorausgesetzt. Die Compose-Datei vom 6. Oktober 2026 unterstützt die Skalierung von Gateway, UserService, Storage und Delivery und setzt die Broker-/Redis-Verbindungswerte für den Containerverbund. Für Storage wird weiterhin ein privates Contracts-Paket benötigt; das vollständige Supabase-Basisschema einschließlich Berechtigungen ist nicht versioniert.

Die Schritte berücksichtigen die Überarbeitung von Docker, Gateway und Delivery vom **6. Oktober 2026**. Die optionale Compose-Ergänzung ist eine aus dem Quellcode abgeleitete **lokale Vorlage**. Die aktuelle Compose-Datei wurde auf Konfigurationsgültigkeit geprüft; ein vollständiger Containerstart und ein Mehrgateway-/Supabase-Gesamttest wurden bei dieser Wiki-Aktualisierung nicht ausgeführt. Die getrennten Prüfstände stehen unter [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung).

## Voraussetzungen

| Voraussetzung | Zweck |
|---|---|
| Git und Zugriff auf die EVA-ECS-Repositories | Gemeinsamer Quellstand |
| Docker mit Compose und Linux-Containern | Container-Build und lokaler Betrieb |
| Freie Ports `80`, `8080`, `8081`, `15672` | Gemeinsamer Gateway-Zugang über Traefik, Administrationsoberflächen und Frontend |
| Supabase-Testprojekt mit bestehendem Chat-Schema | Anmeldung, Profile, Räume, Nachrichten und Rechteprüfung |
| Supabase-Projekt-URL, Publishable Key und Backend Secret Key | Backend-Konfiguration |
| Leseberechtigung auf `EVA_ECS.Chat.Contracts` Version `1.0.1` | NuGet-Restore von Storage |
| Optional .NET-8-SDK und Node.js | Lokale .NET-Entwicklung und Unit-Tests außerhalb der Container |
| Node.js ab `22.13` für Frontendtests | Installation und Prüfung des Expo-Frontends |

Die Dockerfiles verwenden .NET 8 für die Backend-Dienste sowie Node 24 und Nginx für den Frontend-Build. Ein lokal installiertes .NET-SDK ist für diese Docker-Builds nicht erforderlich. [Gateway-Dockerfile](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Dockerfile), [Frontend-Dockerfile](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/Dockerfile).

## 1. Repositories nebeneinander bereitstellen

Die relativen Build- und Projektreferenzen setzen diese Struktur voraus:

```text
EVA-ECS/
├── Contracts/
├── Delivery-Service/
├── Docker/
│   └── docker-compose.yaml
├── Frontend/
│   └── chat-app/
├── Gateway/
├── Storage-Service/
└── UserService/
```

Für eine neue Arbeitskopie können die dokumentierten Revisionen direkt ausgecheckt werden. Beispiel in PowerShell, innerhalb eines neuen Elternverzeichnisses `EVA-ECS`:

```powershell
$revisions = [ordered]@{
    'Contracts'       = '73b95e3b9ae4843b12c1712708baaa3b954e3e6b'
    'Delivery-Service' = '5960dca083c9e13b9c7c7611fb291bb26e2501e0'
    'Docker'          = 'dd6b37501d575c05d28460ce0bb6f084e88df6f9'
    'Frontend'        = '997473027ca2ff89c09d1af6e23185716e34ae60'
    'Gateway'         = '31b3996fd328e4b64d0f27cbb4a39a00242e07ce'
    'Storage-Service' = '0f07b58591af94ddf49db39aa6b65c843871e30b'
    'UserService'     = 'cbb8937834f0666d4088ba8ee7d5aee583ccdc2f'
}
foreach ($repo in $revisions.Keys) {
    git clone "https://github.com/EVA-ECS/$repo.git" $repo
    if ($LASTEXITCODE -ne 0) { throw "Klonen von $repo fehlgeschlagen." }
    git -C $repo checkout --detach $revisions[$repo]
    if ($LASTEXITCODE -ne 0) { throw "Revision von $repo fehlt." }
}
```

Gateway und Delivery bauen mit dem Elternverzeichnis als Docker-Kontext, damit das Contracts-Projekt verfügbar ist. Storage verwendet seinen eigenen Repositoryordner als Kontext und lädt Contracts über NuGet. [Compose-Buildkontexte](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/docker-compose.yaml), [Delivery-Projektreferenz](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Delivery-Service.csproj), [Storage-Paketreferenz](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Storage-Service.csproj).

## 2. Supabase vorbereiten

Die Anwendung erwartet mindestens die Tabellen `profiles`, `rooms`, `room_members` und `messages` sowie Supabase Auth. Neue Auth-Konten müssen die für das Chat-Schema benötigten Profile erhalten. Das Gateway prüft JWTs über den Supabase-Aussteller und liest History über die Data API mit dem jeweiligen Benutzer-Token. Daher sind korrekt konfigurierte Zugriffsrechte und Row Level Security Teil der Betriebsgrundlage.

**Die drei mitgelieferten Migrationen ersetzen kein vollständiges Basisschema.** Sie setzen vorhandene Tabellen voraus. Das kleine Schema in `Database/Tests/receiver_id_migration_test.sql` dient ausschließlich einem isolierten Migrationstest und enthält weder eine komplette Auth-Anbindung noch die produktiven RLS-Regeln. Für ein neues, leeres Supabase-Projekt wird zusätzlich ein geprüfter Schema- und Berechtigungsstand des Teams benötigt. [Datenbankanleitung](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Database/README.md), [Testdatenbank](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Database/Tests/receiver_id_migration_test.sql).

Vor dem Start des aktuellen Speicherdienstes müssen folgende Erweiterungen verfügbar sein:

| Datei in `Storage-Service/Database/Migrations` | Wirkung |
|---|---|
| `20260905_add_receiver_id.sql` | Empfängerspalte, Fremdschlüssel und History-Indizes |
| `20260906_require_receiver_id_for_new_messages.sql` | Empfängerpflicht für neue und geänderte Nachrichten; Altbestände werden nicht automatisch ergänzt |
| `20260911_get_or_create_private_room.sql` | Transaktionale Funktion zur Suche bzw. Erstellung eines privaten Raums |

Bei einer bestehenden Installation gilt die im Repository beschriebene Einführungsfolge: Zuerst die Spalte ergänzen, den passenden Storage-Code bereitstellen und anschließend die Empfängerpflicht aktivieren. Die Raumfunktion muss verfügbar sein, bevor der aktuelle Code Nachrichten verarbeitet. Dienste und Tests führen diese Migrationen nicht automatisch aus. Der Backfill für Altbestände ist ein gesonderter, standardmäßig zurückgerollter Probelauf; er gehört nicht zum normalen Start. [Migrationsfolge und Altbestand](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Database/README.md).

## 3. Lokale Zugangsdaten eintragen

`Docker/.env` nach der Vorlage unter [Konfiguration](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Konfiguration) anlegen und alle Platzhalter ersetzen. Insbesondere muss das GitHub-Konto Zugriff auf das Storage-Contracts-Paket besitzen. Ein beliebiger GitHub-Token oder allein der vorhandene Contracts-Quellcode genügt dem aktuellen Storage-Restore nicht.

Die Konfiguration dieses Wikis enthält keine echten Projektzugangsdaten. Auch ein lokal erfolgreiches Paketrestore belegt noch nicht, dass Supabase-Schema und Laufzeitberechtigungen korrekt eingerichtet sind.

## 4. Optionale lokale Compose-Ergänzung

Die aktuelle Compose-Datei reicht RabbitMQ-Host und Zugangsdaten an Gateway, Storage und Delivery sowie `redis:6379` an Delivery weiter. Die früher fehlenden Verbindungswerte sind damit korrigiert. Delivery liest in seiner `appsettings.json` weiterhin das Präsenzpräfix `presence:`, während Gateway und UserService `eva-chat:online:` verwenden. Seit der Broadcast-Änderung verhindert diese Abweichung die Live-Zustellung nicht mehr, kann aber irreführende Offline-Warnungen erzeugen.

Die folgende **optionale zusätzliche Datei** `Docker/compose.local.yaml` vereinheitlicht Präfix und Kanal, setzt Workerzahlen ausdrücklich und vermeidet den alten Broker-Definitionsimport. Sie ist eine Dokumentationsvorlage und keine bereits im Docker-Repository enthaltene Änderung:

```yaml
services:
  rabbitmq:
    volumes:
      - ./rabbitmq.local.conf:/etc/rabbitmq/rabbitmq.conf:ro

  chat-gateway:
    environment:
      RabbitMQ__Host: rabbitmq
      RabbitMQ__Username: ${RMQ_USER:?RMQ_USER setzen}
      RabbitMQ__Password: ${RMQ_PASS:?RMQ_PASS setzen}
      Redis__ConnectionString: redis:6379
      Redis__PresenceKeyPrefix: "eva-chat:online:"
      Redis__SingleGatewayDeliveryChannel: "gateway:delivery"

  storage-worker:
    environment:
      RabbitMQ__Host: rabbitmq
      RabbitMQ__Username: ${RMQ_USER:?RMQ_USER setzen}
      RabbitMQ__Password: ${RMQ_PASS:?RMQ_PASS setzen}
      Storage__WorkerCount: "3"

  delivery-worker:
    environment:
      RabbitMQ__Host: rabbitmq
      RabbitMQ__Port: "5672"
      RabbitMQ__Username: ${RMQ_USER:?RMQ_USER setzen}
      RabbitMQ__Password: ${RMQ_PASS:?RMQ_PASS setzen}
      RabbitMQ__VirtualHost: "/"
      RabbitMQ__QueueName: delivery_queue
      Redis__ConnectionString: redis:6379
      Redis__PresenceKeyPrefix: "eva-chat:online:"
      Redis__SingleGatewayDeliveryChannel: "gateway:delivery"
      Delivery__WorkerCount: "3"
    depends_on:
      redis:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
```

Zusätzlich die Datei `Docker/rabbitmq.local.conf` mit folgendem Inhalt anlegen:

```ini
# Lokale Umgebung: kein Import der alten statischen definitions.json.
# Die Messaging-Topologie wird von MassTransit eingerichtet.
```

Der zusätzliche Mount ersetzt beim Zusammenführen der Compose-Dateien den Mount auf denselben Containerpfad. Damit entfällt der bisher konfigurierte Definitionsimport mit festem Demo-Konto und zusätzlichen Queues mit Punkt im Namen. Die alte JSON-Datei wird zwar weiterhin eingebunden, aber von dieser Konfiguration nicht geladen. MassTransit richtet die von den Diensten verwendeten Queues und Bindings beim Start ein. [Compose-Regeln für Volumes](https://docs.docker.com/reference/compose-file/merge/#unique-resources), [ursprünglicher Import](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/rabbitmq.conf), [Storage-Endpoint](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Program.cs), [Delivery-Endpoint](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Program.cs).

Die Brokerinitialisierung über `.env` bezieht sich auf eine neue lokale RabbitMQ-Datenablage. Bei einem bereits vorhandenen Volume müssen die bestehenden Brokerzugänge passend bereitgestellt werden; das Ändern der `.env` ist keine Migration vorhandener Benutzer. Alte Queues werden durch die Ergänzung nicht entfernt. Den bestehenden Datenbestand nicht für einen Konfigurationswechsel löschen. [RabbitMQ-Initialisierung](https://www.rabbitmq.com/docs/access-control#default-user).

## 5. Bauen, starten und prüfen

Die Befehle werden im Verzeichnis `Docker` ausgeführt. Der aktuelle Repositorystand lässt sich mit der Basisdatei bauen und starten:

```powershell
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

Wer die optionale Ergänzung aus Abschnitt 4 angelegt hat, verwendet bei **allen** Compose-Befehlen zusätzlich `-f docker-compose.yaml -f compose.local.yaml`. `config --quiet` prüft die Konfiguration, ohne ihre Zugangsdaten auszugeben. Ohne `--scale` startet Compose standardmäßig eine Instanz je Dienst; Abschnitt 6 zeigt den Mehrinstanzbetrieb. Ein erfolgreicher Build ersetzt keine Prüfung der folgenden Laufzeitwege.

| Adresse | Zweck im bereitgestellten Compose-Aufbau |
|---|---|
| `http://localhost:8081` | Web-Frontend, ausgeliefert durch Nginx |
| `http://localhost/health` | Gateway-Health-Endpunkt über Traefik |
| `http://localhost/swagger` | Gateway-API-Beschreibung über Traefik bei der konfigurierten Entwicklungsumgebung |
| `http://localhost:8080/dashboard/` | Traefik-Dashboard |
| `http://localhost:15672` | RabbitMQ-Management |

Redis `6379` und RabbitMQ-AMQP `5672` sind nur innerhalb der Docker-Netze verfügbar. Gateways und UserService lauschen intern auf `8080`; Storage und Delivery bieten keinen öffentlichen HTTP-Endpunkt. Die Browseranfragen gehen an `http://localhost` und damit durch Traefik. Die frühere direkte Gateway-Freigabe auf Hostport `8082` entfällt. [Compose-Portzuordnung und Netze](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/docker-compose.yaml).

Nach dem Start sollten zwei bestätigte Testkonten im vorgesehenen Supabase-Testprojekt eine private Nachricht austauschen können. Dabei sind diese Zustände getrennt zu prüfen:

1. Anmeldung und Auflistung des anderen Kontos funktionieren.
2. Der Browser hat eine WebSocket-Verbindung und eigene lokale Schlüssel eingerichtet.
3. Der Sendeversuch erhält eine Bestätigung der Veröffentlichung an RabbitMQ.
4. Storage speichert die Nachricht mit Sender, Empfänger und privatem Raum.
5. Delivery reicht die gespeicherte Nachricht an den verbundenen Empfänger weiter.
6. Beide Beteiligten können den Verlauf nach einem Neuladen lesen; ein unbeteiligtes Konto kann ihn nicht lesen.

Die Veröffentlichung an RabbitMQ ist noch keine Speicher- oder Empfangsbestätigung. Diese Unterscheidung ist für eine aussagekräftige Demonstration des verteilten Ablaufs wesentlich.

## 6. Mehrere Gateways und Worker starten

Die [ausführliche Erklärung unter Konfiguration](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Konfiguration#mehrere-instanzen-mit-docker-compose-konfigurieren) erläutert jeden Befehlsbestandteil, die Anzahl der Container, den Nachrichtenweg über zwei Gateways sowie den Unterschied zwischen Container- und Workeranzahl.

Die Docker-README enthält folgenden Aufruf, der innerhalb **eines** Compose-Projekts jeweils zwei Instanzen der vier Anwendungskomponenten startet:

```powershell
docker compose up --scale chat-gateway=2 --scale storage-worker=2 --scale delivery-worker=2 --scale user-service=2 -d
```

Beim ersten Start oder nach Quellcodeänderungen zusätzlich `--build` verwenden. Für ausschließlich zusätzliche Gateways genügt `docker compose up -d --scale chat-gateway=2`. Die Zahl hinter `=` legt die gewünschte Instanzanzahl fest; es werden keine getrennten vollständigen Docker-Stacks gestartet. [Docker-README](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/README.md), [Compose: up und --scale](https://docs.docker.com/reference/cli/docker/compose/up/).

Die skalierbaren Dienste haben keine festen `container_name`-Werte; das Gateway belegt keinen eigenen Hostport. Traefik erkennt die Gateway-Container über Docker-Labels und verwendet ihren internen Port `8080` im Netz `docker_public-net`. Alle Clients behalten dieselbe Backendadresse. Traefik verteilt neue HTTP-/WebSocket-Verbindungen; eine bereits aufgebaute WebSocket-Verbindung bleibt bis zu ihrem Ende bei derselben Instanz. Für die Live-Zustellung hören alle Gateways auf `gateway:delivery`, und nur Gateways mit einem lokalen Ziel-Socket senden an den Empfänger. [Compose-Konfiguration](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/docker-compose.yaml), [Traefik: Docker-Provider](https://doc.traefik.io/traefik/reference/install-configuration/providers/docker/), [Routingablauf](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Systemarchitektur#verbindungen-presence-und-mehrere-gateway-knoten).

Storage- und Delivery-Instanzen teilen sich ihre jeweilige RabbitMQ-Queue als konkurrierende Consumer. Die Workerzahl innerhalb einer Instanz ist davon unabhängig: Zwei Delivery-Container mit jeweils drei Workern erlauben bis zu sechs gleichzeitige Consumer-Verarbeitungen bei passender Queueauslastung. Der UserService kann ebenfalls mehrfach gestartet werden; YARP adressiert weiterhin `http://user-service:8080`. Eine eigene Traefik-Lastverteilung für den UserService ist nicht konfiguriert.

### Mehrgateway-Betrieb nachvollziehbar prüfen

```powershell
docker compose ps chat-gateway storage-worker delivery-worker user-service
docker compose logs --tail 100 chat-gateway delivery-worker
docker compose exec redis redis-cli PUBSUB NUMSUB gateway:delivery
```

`ps` muss zwei laufende Gateway-Container zeigen. `PUBSUB NUMSUB` soll nach abgeschlossener Subscription zwei Subscriber für den gemeinsamen Kanal melden; dies belegt noch keinen Browserempfang. Anschließend mit **zwei bestehenden Testkonten in getrennten Browserprofilen oder Sitzungen** prüfen:

1. Frontend unter `http://localhost:8081` öffnen. Vorhandene lokale E2EE-Schlüssel und den bisherigen Browser-Ursprung beibehalten.
2. Die Gateway-Logs ordnen jede WebSocket-Registrierung über Benutzer-ID und `Environment.MachineName` einer Instanz zu. Für den Nachweis müssen die beiden Benutzer auf **unterschiedlichen** Gateways registriert sein. Zwei Browserfenster garantieren das nicht; falls nötig, eine Verbindung erneut aufbauen und die Zuordnung nochmals prüfen.
3. Nachrichten in beide Richtungen senden. Festhalten: Sender-/Empfängerinstanz, Nachrichten-ID, Speicherung, Redis-Empfang der Gateways und erfolgreicher WebSocket-Send auf der Empfängerinstanz. Ein Gateway ohne passenden lokalen Socket darf das Ereignis ohne Zustellung beenden.
4. Nach Neuladen prüfen, ob beide Benutzer den gespeicherten Verlauf mit ihren bestehenden Schlüsseln lesen können. Ein unbeteiligter Benutzer darf diesen Verlauf nicht abrufen können.
5. Für einen gesonderten Ausfallversuch in einer dafür vorgesehenen Testumgebung eine ausgewählte Gateway-Instanz anhalten. Verbindungsabbruch, Wiederverbindung zur verbleibenden Instanz und History-Nachladen protokollieren. Ein störungsfreier Übergang bestehender Sockets wird nicht zugesagt.

Das Testprotokoll nennt Datum, Revisionen, Containeranzahl, beteiligte Instanzen und beobachtete Ergebnisse. Diese Anleitung wurde bei der Wiki-Aktualisierung nicht als Live-Test ausgeführt.

## Betrieb, Diagnose und Beenden

Für die lokale Diagnose können die beteiligten Dienstprotokolle gemeinsam betrachtet werden:

```powershell
docker compose logs --tail 100 chat-gateway storage-worker delivery-worker
docker compose stop
```

`stop` hält Container an und erhält deren Daten. `docker compose ... down` entfernt den Compose-Aufbau; ohne `--volumes` bleiben die benannten Redis- und RabbitMQ-Volumes bestehen. Supabase liegt außerhalb dieses Stacks. Redis wird mit AOF und RabbitMQ mit einem eigenen Datenvolume betrieben. [Persistenzkonfiguration](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/docker-compose.yaml).

| Beobachtung | Zuerst prüfen |
|---|---|
| Storage-Build kann Contracts nicht laden | Paketversion `1.0.1`, GitHub-Paketzugriff und Build-Variablen |
| Delivery verbindet sich zu `localhost` | Aktuelle Docker-Revision und wirksame `RabbitMQ__Host`-/`Redis__ConnectionString`-Werte |
| Nachricht gespeichert, aber kein Live-Empfang | Delivery-Prozess, gemeinsamer Redis-Kanal, Subscriber, lokale Zielverbindung und unerwartete `gateway_for_user:`-Einträge |
| Offline-Warnung trotz offener Verbindung | Abweichendes Delivery-Präsenzpräfix `presence:`; im Broadcast-Pfad ist die Warnung kein Zustellabbruch |
| Fehler zu `receiver_id` oder Raum-RPC | Richtige Supabase-Instanz und angewendete Migrationen |
| Anmeldung funktioniert, History bleibt fehlerhaft | Benutzerrechte, RLS, History-Antwort und vorhandene Empfängerwerte |
| Frontend spricht falsche Adresse an | Beim Web-Export eingebaute Gateway-Adresse; neu bauen |
| Browser meldet fehlende lokale Schlüssel | Vorhandenen Browser-/IndexedDB-Speicher verwenden; der aktuelle Stand hat keine Schlüsselwiederherstellung |

Gateway und UserService antworten auf `/health` mit einem festen Statusobjekt. Ihre Health-Endpunkte führen keine vollständige Probe von Supabase, Messaging und Redis durch. Auch für Storage und Delivery ist kein eigener Compose-Healthcheck definiert. Ein grüner Containerstatus allein belegt deshalb keine erfolgreiche Nachrichtenzustellung. [Gateway-Health](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Controllers/ChatController.cs), [UserService-Health](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Controllers/HealthController.cs).

Der Compose-Aufbau dient dem lokalen Entwicklungs- und Demonstrationsbetrieb und unterstützt mehrere Anwendungsinstanzen auf demselben Host. Frontend, Traefik und Redis behalten feste Containernamen; gemeinsame Netznamen und feste Infrastrukturports sind für mehrere getrennte Stacks auf demselben Host zu berücksichtigen. Redis, RabbitMQ und Traefik sind nicht repliziert. Eine produktive Bereitstellung mit TLS, eingeschränkten Administrationszugängen, gesicherter Secret-Verteilung, Backup- und Wiederanlaufverfahren ist nicht durch die Compose-Datei nachgewiesen.

[Konfiguration](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Konfiguration) · [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung) · [Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home)
