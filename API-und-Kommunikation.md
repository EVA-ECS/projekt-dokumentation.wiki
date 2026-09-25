# API und Kommunikation

## 1. Basis-URLs in der lokalen Docker-Umgebung

| Dienst | URL |
|---|---|
| Traefik / Gateway über Port 80 | `http://localhost` |
| Gateway direkt | `http://localhost:8082` |
| Frontend | `http://localhost:8081` |
| Traefik Dashboard | `http://localhost:8080` |
| RabbitMQ Management | `http://localhost:15672` |
| Swagger des Gateways | `http://localhost:8082/swagger` |

## 2. Auth-Endpunkte

Diese Endpunkte werden im UserService implementiert und über YARP im Gateway bereitgestellt.

| Methode | Endpunkt | Auth | Zweck |
|---|---|---|---|
| POST | `/api/auth/register` | nein | Konto registrieren |
| POST | `/api/auth/login` | nein | anmelden und Session erhalten |
| POST | `/api/auth/refresh` | nein | Access Token erneuern |
| POST | `/api/auth/logout` | Bearer JWT | Session abmelden |

## 3. Nutzer-Endpunkte

| Methode | Endpunkt | Auth | Zweck |
|---|---|---|---|
| GET | `/api/users` | Bearer JWT | andere Nutzer laden |
| PUT | `/api/users/me/public-key` | Bearer JWT | eigenen E2EE-Public-Key veröffentlichen |
| GET | `/api/users/{userId}/public-key` | Bearer JWT | Public Key eines anderen Nutzers laden |

## 4. Chat-Endpunkte

### Nachricht per HTTP

`POST /api/chat`

Der Endpunkt erwartet eine bereits verschlüsselte Nachricht. Der Sender wird nicht aus einem frei übergebenen Feld vertraut, sondern aus dem verifizierten JWT ermittelt.

### Verlauf

`GET /api/chat/history/{otherUserId}?limit=50&before=...`

Der Endpunkt liest private Nachrichten zwischen dem aktuell authentifizierten Benutzer und `otherUserId`. Der Access Token wird an die Supabase Data API weitergegeben, sodass RLS weiterhin greift.

## 5. WebSocket

Verbindung:

```text
ws://<gateway>/ws?access_token=<JWT>
```

Der Query-Token wird nur für den `/ws`-Endpunkt als Bearer Token akzeptiert.

### Heartbeat

```json
{
  "type": "presence.heartbeat"
}
```

Das Frontend sendet den Heartbeat ungefähr alle 30 Sekunden, damit der Presence-Eintrag aktualisiert wird.

### Nachricht senden

```json
{
  "type": "chat.message.send",
  "requestId": "<uuid>",
  "targetId": "<user-uuid>",
  "text": "<verschluesseltes-json-als-string>"
}
```

### Publish-Bestätigung

```json
{
  "status": "published",
  "requestId": "<uuid>",
  "messageId": "<uuid>",
  "timestamp": "<utc-timestamp>"
}
```

Diese Bestätigung bedeutet: **RabbitMQ-Publish erfolgreich**. Sie ist keine Speicher- oder Lesebestätigung.

## 6. WebSocket-Grenzen

Das Gateway akzeptiert nur Textnachrichten bis maximal **64 KiB**. Außerdem wird verhindert, dass ein Nutzer Nachrichten an sich selbst sendet.

## 7. Fehlerbehandlung

Beispiele für Fehlercodes:

- `invalid_message`
- `publish_failed`
- `invalid_history_request`
- `history_unavailable`
- `history_timeout`
- `invalid_credentials`
- `invalid_refresh_token`
- `authentication_service_unavailable`
- `public_key_not_found`
