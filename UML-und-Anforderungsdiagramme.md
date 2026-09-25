# UML- und Anforderungsdiagramme

## Komponentenübersicht

```mermaid
flowchart TB
    Client[Frontend Client]
    Gateway[Chat-Gateway]
    User[UserService]
    Rabbit[(RabbitMQ)]
    Storage[Storage-Service]
    Delivery[Delivery-Service]
    Redis[(Redis)]
    Supa[(Supabase)]

    Client --> Gateway
    Gateway --> User
    User --> Supa
    Gateway --> Rabbit
    Rabbit --> Storage
    Storage --> Supa
    Storage --> Rabbit
    Rabbit --> Delivery
    Delivery --> Redis
    Redis --> Gateway
    Gateway --> Client
```

## Sequenzdiagramm: Login

```mermaid
sequenceDiagram
    participant F as Frontend
    participant G as Gateway/YARP
    participant U as UserService
    participant S as Supabase Auth

    F->>G: POST /api/auth/login
    G->>U: Forward
    U->>S: Login
    S-->>U: Access + Refresh Token
    U-->>G: AuthSession
    G-->>F: AuthSession
```

## Sequenzdiagramm: Nachricht

```mermaid
sequenceDiagram
    participant A as Client A
    participant G as Gateway
    participant R as RabbitMQ
    participant S as Storage
    participant D as Delivery
    participant X as Redis
    participant B as Client B

    A->>A: Encrypt
    A->>G: WebSocket Nachricht
    G->>R: Publish ChatMessageEvent
    G-->>A: published
    R->>S: consume
    S->>S: persistieren
    S->>R: delivery event
    R->>D: consume
    D->>X: publish to gateway channel
    X->>G: delivery
    G->>B: WebSocket
    B->>B: decrypt
```

## Zustandsmodell einer gesendeten Frontend-Nachricht

```mermaid
stateDiagram-v2
    [*] --> sending
    sending --> published: Gateway bestätigt RabbitMQ Publish
    sending --> unconfirmed: Timeout / Verbindung verloren
    published --> stored: beim späteren Laden aus History
```
