# Dockerumgebung

## 1. Ziel

Die Docker-Umgebung startet die zentralen Infrastruktur- und Anwendungsdienste gemeinsam.

Enthalten sind aktuell:

- Traefik
- Redis
- RabbitMQ
- Chat-Gateway
- UserService
- Frontend
- Storage-Service
- Delivery-Service

## 2. Ports

| Port Host | Dienst | Bedeutung |
|---|---|---|
| 80 | Traefik | externer API-Einstieg |
| 8080 | Traefik | Dashboard |
| 8081 | Frontend | Weboberfläche |
| 8082 | Gateway | direkter Entwicklungszugriff |
| 15672 | RabbitMQ | Management UI |

## 3. Netzwerke

### `public-net`

Verbindet Komponenten, die über Traefik oder untereinander auf Anwendungsebene kommunizieren müssen.

### `data-net`

Internes Netzwerk für Redis, RabbitMQ und Backend-Services. Es ist als `internal: true` definiert.

### `rabbitmq-management-net`

Separates Netzwerk für den RabbitMQ-Managementzugriff.

## 4. Volumes

- `redis_data`
- `rabbitmq_data`

Damit bleiben Laufzeitdaten der Infrastruktur auch nach Container-Neustarts erhalten.

## 5. Healthchecks

Healthchecks werden unter anderem für folgende Dienste verwendet:

- Traefik: Ping
- Redis: `redis-cli ping`
- RabbitMQ: `rabbitmq-diagnostics -q ping`
- Gateway: `GET /health`
- UserService: `GET /health`
- Frontend: HTTP-Abfrage auf `/`

Docker Compose verwendet diese Zustände auch für `depends_on`.

## 6. Start

Aus dem Docker-Repository:

```bash
docker compose up --build
```

Hintergrundmodus:

```bash
docker compose up -d --build
```

Status prüfen:

```bash
docker compose ps
```

Logs:

```bash
docker compose logs -f
```

Einzelnen Dienst neu bauen:

```bash
docker compose build chat-gateway
docker compose up -d chat-gateway
```

## 7. Erforderliche Umgebungsvariablen

Beispiel ohne echte Secrets:

```env
SUPABASE_URL=https://svjwdxhozkulzgxxyzce.supabase.co
SUPABASE_PUBLISHABLE_KEY=<publishable-key>
SUPABASE_SECRET_KEY=<server-side-secret>
GITHUB_USER=<github-user>
GITHUB_TOKEN=<github-token>
RMQ_USER=admin
RMQ_PASS=<local-password>
```

`SUPABASE_SECRET_KEY` und `GITHUB_TOKEN` dürfen nicht committed werden.

## 8. Build-Kontext

Einige Backendprojekte referenzieren das gemeinsame `Contracts`-Projekt. Deshalb ist bei Gateway bzw. Delivery der Build-Kontext größer als nur der einzelne Serviceordner.

Der Storage-Service verwendet derzeit das NuGet-Paket `EVA_ECS.Chat.Contracts` in Version `1.0.1`.

## 9. Typische Prüfungen

```bash
curl http://localhost:8082/health
curl http://localhost/health
```

Swagger im Development-Modus:

```text
http://localhost:8082/swagger
```
