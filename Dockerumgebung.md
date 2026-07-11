# Dokumentation der Container-Infrastruktur


Diese Dokumentation beschreibt die virtualisierte Laufzeitumgebung des E2EE-Chat-Systems. Die Architektur ist sprachenagnostisch entworfen und nutzt Docker Compose für die lokale Entwicklung sowie als Basis für spätere Orchestrierungs-Plattformen (z. B. Kubernetes oder Docker Swarm).

## Grundprinzipien der Umgebung
Jeder eigene Entwickelte Service wir in einem seperatem Container gekapselt. Welches Basis-Image später in den jeweiligen `Dockerfiles` verwendet wird, ist für die Gesamtsarchitektur irrelevant.
Alle selbst geschriebenen Container sind zustandslos. Die können jederzeit zerstört und neu gestartet werden. Persistenz wird ausschließlich in den davor vorgesehnen Infrastruktur-Containern verwaltet.
Sämtliche Konfigurationen werden über Umgebungsvariablen in den Container injeziert.

## Netzwerktopologie
Um die Angriffsfläche zu minimieren, wird das System in isolierte virtuelle Netzwerke unterteilt.
Nicht jeder Container darf mit dem anderen Kommunizieren.

| Netzwerkname 	| Type 	| Beschreibung 	|
|--------------	|------	|--------------	|
| `public-net`  | Bridge     	| Nur Gateway und optional das Frontend.|
| `internal-net` | Bridge     	| Kommunikation zwischen Gateway und Services.|
| `data-net` | Bridge     	| Streng isoliert. Nur RabbitMQ, Redis, Datenbank. Nur Services mit r/w haben zugriff.|

## Infrastruktur-Services

Diese Container basieren auf offiziellen, fertigen Images, da sie unabhängig von späteren Programmiersprachen-Wahl existieren.

- RabbitMQ als `Message Broker`
  - Image: `rabbitmq:management-alpine`
  - Volumes: Bind-Mount für persistente Queues (`rabbitmq_data`).
  - Ports: Intern `5672` (AMQP), intern `15672` (Management UI - optional lokal nach außen gemappt).

- Redis als `Session Store`
  - Image: `redis:trixie`
  - Argumente: Start mit --appendonly yes für rudimentäre Persistenz bei Neustarts.
  - Volumes: `redis_data`.

- Datenbank als persistenter Speicher
  - Image: `postgres:18.4`
  - Volumes: `db_data`.


## Applikations-Service
Für diese Services müssen später in den jeweiligen Ordnern in dem Repository eigene Dockerfile-Dateien geschrieben werden. In der `docker-compose.yml` werden sie abstrakt über Build-Kontexte eingebunden.

- `chat-gateway`: Der einzige Service, der Ports nach außen öffnet (z. B. `8080`). Agiert im `public-net` und `internal-net`.
- auth-service: Benötigt Zugriff auf das `internal-net` (für Anfragen vom Gateway) und das `data-net` (um Sessions in Redis und User in der DB zu prüfen).
- `user-service` & `room-service`: Benötigen `internal-net` und `data-net` (nur DB).
- `storage-service` & `delivery-service`: Dies sind asynchrone Worker. Sie benötigen keine offenen Ports, da sie keine HTTP-Requests entgegennehmen. Sie sind nur mit dem `data-net` verbunden, um auf RabbitMQ und die Datenbank/Gateway-Routen zuzugreifen.


```docker-compose.yml
version: '3.8'

services:
  database:
    image: postgres:18.4
    restart: always
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASS}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - data-net

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    restart: always
    volumes:
      - redis_data:/data
    networks:
      - data-net

  rabbitmq:
    image: rabbitmq:management-alpine
    restart: always
    environment:
      RABBITMQ_DEFAULT_USER: ${RMQ_USER}
      RABBITMQ_DEFAULT_PASS: ${RMQ_PASS}
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    networks:
      - data-net
    ports:
      - "15672:15672"

  chat-gateway:
    build:
      context: ./services/gateway # Je nach dir Struktur
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      - AUTH_SERVICE_URL=http://auth-service:3000
      - RABBITMQ_URL=amqp://${RMQ_USER}:${RMQ_PASS}@rabbitmq:5672
    networks:
      - public-net
      - internal-net
    depends_on:
      - auth-service
      - rabbitmq

  auth-service:
    build:
      context: ./services/auth # Je nach dir Struktur
    restart: unless-stopped
    environment:
      - DB_HOST=database
      - REDIS_HOST=redis
    networks:
      - internal-net
      - data-net
    depends_on:
      - database
      - redis

  user-directory:
    build:
      context: ./services/user # Je nach dir Struktur
    restart: unless-stopped
    networks:
      - internal-net
      - data-net

  storage-worker:
    build:
      context: ./services/storage # Je nach dir Struktur
    restart: unless-stopped
    environment:
      - DB_HOST=database
      - RABBITMQ_URL=amqp://${RMQ_USER}:${RMQ_PASS}@rabbitmq:5672
    networks:
      - data-net
    depends_on:
      - rabbitmq
      - database

  delivery-worker:
    build:
      context: ./services/delivery # Je nach dir Struktur
    restart: unless-stopped
    environment:
      - RABBITMQ_URL=amqp://${RMQ_USER}:${RMQ_PASS}@rabbitmq:5672
      - GATEWAY_INTERNAL_URL=http://chat-gateway:8080
    networks:
      - internal-net
      - data-net
    depends_on:
      - rabbitmq

networks:
  public-net:
    driver: bridge
  internal-net:
    driver: bridge
    internal: true
  data-net:
    driver: bridge
    internal: true

volumes:
  db_data:
  redis_data:
  rabbitmq_data:
```

Um Images klein zu halten, wird in der Dockerfile ein Multistage build (`build` und `prod`) genutzt.

## Dockerfile Template

```dockerfile
# STAGE 1
# Verwendung eines vollwertigen Images mit allen nötigen Compilern/Tools
FROM <LANGUAGE_SDK_IMAGE>:<VERSION> AS builder

# Arbeitsverzeichnis im Container festlegen
WORKDIR /app

# Schritt 1: Nur Konfigurationsdateien für Abhängigkeiten kopieren 
COPY <DEPENDENCY_CONFIG_FILE> ./ 
RUN <INSTALL_DEPENDENCIES_COMMAND>

# Schritt 2: Den restlichen Quellcode kopieren
COPY . .

# Schritt 3: Quellcode kompilieren oder transpilieren
RUN <BUILD_COMMAND>

# Stage 2
# Verwendung eines extrem schlanken Images
FROM <MINIMAL_RUNTIME_IMAGE>:<VERSION>

WORKDIR /app

# Nur die fertigen Artefakte aus der 'builder'-Stage kopieren
# Compiler und Quellcode bleiben in der Build-Stage zurück
COPY --from=builder /app/<BUILD_ARTIFACT> ./

# (Optional) Port-Deklaration zur Dokumentation (z. B. für das Gateway)
# EXPOSE <PORT>

# Definieren des Startbefehls für den Microservice
CMD ["<RUN_ARTIFACT_COMMAND>"]
```
