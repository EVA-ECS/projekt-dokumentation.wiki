# Dockerumgebung und Betrieb

## Verzeichnisstruktur und Voraussetzungen

Die Repositories müssen für die vorhandenen Build-Kontexte nebeneinanderliegen:

```text
EVA-ECS/
  Contracts/
  Delivery-Service/
  Docker/docker-compose.yaml
  Frontend/chat-app/
  Gateway/
  Storage-Service/
  UserService/
```

Vorausgesetzt werden eine laufende Docker-Engine mit Compose, passende Supabase-Test-/Demokonfiguration, das vorbereitete Datenbankschema und gegebenenfalls Zugang zu GitHub Packages für das Storage-Contracts-Paket. Lokale .NET-Tests benötigen zusätzlich ein .NET-8-SDK; Frontendtests eine passende Node-/npm-Umgebung mit den deklarierten Entwicklungsabhängigkeiten.

## Dienste und Ports

| Hostadresse | Zweck |
|---|---|
| `http://localhost:8081` | Frontend-Webexport über nginx |
| `http://localhost:8082` | direkter Gateway-Einstieg, Standardziel des gebauten Frontends |
| `http://localhost` | Gateway-Einstieg über Traefik |
| `http://localhost:8080` | Traefik-Dashboard |
| `http://localhost:15672` | RabbitMQ-Verwaltung |
| `http://localhost:8082/swagger` | Gateway-Swagger bei Development-Umgebung |

UserService, Storage, Delivery, Redis und RabbitMQ-AMQP werden innerhalb der Compose-Netze angesprochen. Supabase läuft extern. `data-net` ist intern; Dienste mit benötigtem Außenkontakt sind zusätzlich an `public-net` angeschlossen. `rabbitmq-management-net` ist separat. Das ebenfalls definierte `internal-net` ist keinem Dienst zugeordnet und bietet daher im aktuellen Aufbau keine zusätzliche Isolation.

## Bekannte Konfigurationsabweichung vor einem Start

Der unveränderte Delivery-Service liest aus `appsettings.json` RabbitMQ unter `localhost`, Redis unter `localhost:6379` und Presence unter `presence:`. Compose setzt dort lediglich `RABBITMQ_HOST`, das der Options-Binder nicht als `RabbitMQ:Host` übernimmt. Die Development-Datei überschreibt nur Logging. Damit ist ein funktionierender Live-Pfad aus der eingecheckten Konfiguration nicht ableitbar.

Eine minimale **noch anzuwendende und zu prüfende** Compose-Override-Datei könnte diese Werte setzen. Dies ist kein Bericht über eine bereits vorgenommene Änderung:

```yaml
services:
  chat-gateway:
    environment:
      RabbitMQ__Username: ${RMQ_USER:?RMQ_USER setzen}
      RabbitMQ__Password: ${RMQ_PASS:?RMQ_PASS setzen}
  storage-worker:
    environment:
      RabbitMQ__Host: rabbitmq
      RabbitMQ__Username: ${RMQ_USER:?RMQ_USER setzen}
      RabbitMQ__Password: ${RMQ_PASS:?RMQ_PASS setzen}
  delivery-worker:
    environment:
      RabbitMQ__Host: rabbitmq
      RabbitMQ__Username: ${RMQ_USER:?RMQ_USER setzen}
      RabbitMQ__Password: ${RMQ_PASS:?RMQ_PASS setzen}
      Redis__ConnectionString: redis:6379
      Redis__PresenceKeyPrefix: "eva-chat:online:"
      Redis__SingleGatewayDeliveryChannel: "gateway:delivery"
```

Die Brokerbenutzer müssen zum **tatsächlich vorhandenen Brokerbestand** passen. Ein bestehendes Volume und der importierte Benutzer aus `Gateway/definitions.json` werden nicht durch eine geänderte `.env` verlässlich ersetzt. Zugangskonfiguration und Definitionen sind gemeinsam abzugleichen; echte Werte werden nicht im Wiki veröffentlicht.

## Reproduzierbarer Startablauf

Ausgangspunkt ist das Verzeichnis `EVA-ECS/Docker`. Vorher sind die Voraussetzungen aus [Datenhaltung](Datenhaltung) und [Konfiguration](Zugaenge-und-Konfiguration) sowie die Korrektur aus [Delivery-Konfiguration](Dockerumgebung#bekannte-konfigurationsabweichung-vor-einem-start) zu erledigen. Wenn der Vorschlag als `compose.override.yaml` gespeichert wird, ist er explizit einzubinden:

```powershell
docker compose -f docker-compose.yaml -f compose.override.yaml config --quiet
docker compose -f docker-compose.yaml -f compose.override.yaml up -d --build
docker compose -f docker-compose.yaml -f compose.override.yaml ps
docker compose -f docker-compose.yaml -f compose.override.yaml logs --tail 100 chat-gateway storage-worker delivery-worker
```

Ohne separate Override-Datei gelten die entsprechenden Befehle mit nur `-f docker-compose.yaml`, nachdem die Werte dort korrigiert wurden. `config --quiet` prüft die Auflösung, ohne die interpolierten Secret-Werte auszugeben. Die Startanleitung setzt einen korrigierten Stand voraus und ist in dieser Prüfung nicht als erfolgreich ausgeführt bestätigt.

Vor dem ersten Nachrichtenversand muss Storage gestartet sein und die aktive `storage_queue` mit Consumer existieren. Die importierten alten Punkt-Queues ersetzen diese Voraussetzung nicht. Danach:

```powershell
Invoke-RestMethod 'http://localhost:8082/health'
Invoke-RestMethod 'http://localhost/health'
docker compose -f docker-compose.yaml -f compose.override.yaml exec rabbitmq rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers
```

Der fachliche Rauchtest besteht aus zwei Browserprofilen mit zwei Konten, einer Nachricht in beide Richtungen, Reload und Wiederanzeige aus der History. Ein grüner `/health`-Aufruf allein reicht nicht.

## Volumes, Healthchecks und Alt-Topologie

Redis-AOF und die Volumes `redis_data`/`rabbitmq_data` können Daten über Containerneustarts erhalten. Sie sind weder Backup noch Schutz vor Verlust des Docker-Hosts. Für Storage und Delivery ist kein eigener Compose-Healthcheck definiert; die vorhandenen Prüfungen der anderen Dienste ersetzen keine Prüfung der gesamten Nachrichtenkette.

`Gateway/definitions.json` importiert zusätzlich `storage.queue` und `delivery.queue` mit Punkt. Die aktive Anwendung konsumiert `storage_queue` und `delivery_queue` mit Unterstrich. Diese Namen sind verschieden. Alte Queues können Nachrichtenkopien sammeln; Bestand und Inhalte müssen vor einer Bereinigung geprüft werden. Keine Queue und kein Volume wird allein zur „Reparatur“ ungeprüft geleert.

## Skalierungs- und Betriebsgrenze

Feste `container_name`-Werte und die feste Gateway-Hostportbindung verhindern einen unveränderten einfachen Scale-out dieses Dienstes. Compose dokumentiert die Einschränkung für `container_name` ausdrücklich. Ein zweiter Chatknoten benötigt eine passende separate Testkonfiguration und einen funktionalen Nachweis. [Docker-Compose-Referenz](https://docs.docker.com/reference/compose-file/services/)

Für die lokale Lehrdemo werden keine Produktionsverfügbarkeit oder sichere öffentliche Exposition behauptet. Die sichtbaren Managementports und `api.insecure=true` müssen bei externer Bereitstellung gesondert abgesichert werden. Der Buildwert `EXPO_PUBLIC_GATEWAY_URL` muss aus Sicht des Browsers erreichbar sein; eine spätere Container-Umgebungsvariable ändert den bereits exportierten Webcode nicht automatisch.

Belege: [C](Quellen#c), [D1](Quellen#d1), [D2](Quellen#d2), [G1](Quellen#g1), [G2](Quellen#g2), [F3](Quellen#f3), [S3](Quellen#s3).

---

[← Authentifizierung und E2EE](Sicherheit-und-E2EE) · [Übersicht](Home) · [Zugänge und Konfiguration →](Zugaenge-und-Konfiguration)
