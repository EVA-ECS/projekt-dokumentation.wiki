# API und Kommunikation

## Adressen und Identität

Im lokalen Standard-Compose läuft die Weboberfläche unter `http://localhost:8081`, das direkt adressierte Gateway unter `http://localhost:8082`. `http://localhost` ist der alternative Traefik-Eingang. Aus dem Browser eines anderen Rechners bezeichnet `localhost` diesen anderen Rechner; dafür muss die Frontend-Buildadresse angepasst werden.

Geschützte HTTP-Aufrufe verwenden `Authorization: Bearer <Access-Token>`. Gateway und UserService prüfen Signatur, Issuer, Audience `authenticated` und Laufzeit. Die Benutzer-ID stammt aus `sub` beziehungsweise `NameIdentifier`.

## HTTP-Schnittstellen

Die Felder sind die JSON-Namen der ASP.NET-Webserialisierung. Die Tabelle beschreibt die regulären Verträge; Fehlerantworten können je nach Validierungsschicht als API-Fehler oder ASP.NET-Validierungsproblem vorliegen.

| Methode und Pfad | Schutz | Request / Zweck | Reguläre Antwort |
|---|---|---|---|
| `POST /api/auth/register` | anonym | `{email, password}` | `{message, requiresEmailConfirmation}` |
| `POST /api/auth/login` | anonym | `{email, password}` | `{accessToken, refreshToken, expiresAt, user:{userId,email}}` |
| `POST /api/auth/refresh` | Refresh-Token im Body | `{refreshToken}` | erneuerte Session wie bei Login |
| `POST /api/auth/logout` | Bearer | Supabase-Logout | `204 No Content` |
| `GET /api/users` | Bearer | andere bestätigte Benutzer | Liste `{userId, displayName, isOnline}` |
| `PUT /api/users/me/public-key` | Bearer | `{publicKey}`; SPKI als Base64url | `{userId,keyId,publicKey,updatedAt}` |
| `GET /api/users/{userId}/public-key` | Bearer | veröffentlichten Schlüssel abrufen | Schlüsselantwort; `404` bei fehlendem Schlüssel |
| `POST /api/chat` | Bearer | `{targetId,text,requestId?}`; `text` enthält das serialisierte E2EE-JSON | `200`, `{status:"published",requestId,messageId,timestamp}` |
| `GET /api/chat/history/{otherUserId}?limit=50&before=...` | Bearer | private History, `otherUserId` als UUID | `200`, `{messages:[ChatMessageEvent],nextCursor}` |
| `GET /health` | anonym | Gateway-Lebensmeldung | `200`, statischer Status |
| `GET /api/chat/test-auth` | Bearer | Identitätsdiagnose | aktuelle Benutzer-ID |

Auth- und Nutzeraufrufe werden über YARP an den UserService geleitet. Chat und History implementiert das Gateway selbst. Ein optional übermitteltes `senderId` im HTTP-Chatrequest ist keine vertrauenswürdige Identitätsquelle und wird nicht zur Bestimmung des tatsächlichen Senders verwendet.

Für History gelten `limit=1…100`, standardmäßig 50, und ein opaker Cursor in `before`. Die Antwortseite ist chronologisch sortiert; `nextCursor=null` kennzeichnet das Ende. Der Client muss den Cursor unverändert zurückgeben. Ungültige Pagingparameter ergeben `400 invalid_history_request`, Datenbankfehler `502 history_unavailable`, intern erkannte Timeouts `504 history_timeout`. Fehlende/ungültige Authentifizierung führt bei geschützten HTTP-Routen zur Ablehnung. Ein ungültiger UUID-Pfad kann bereits am Routing scheitern.

Der HTTP-Chatcontroller fängt Publish-Fehler nicht wie die WebSocket-Schleife in ein eigenes `publish_failed`-Antwortobjekt um. Diese beiden Fehlerverträge dürfen nicht gleichgesetzt werden.

## WebSocket-Vertrag

Aufbau im lokalen Demo-System:

```text
ws://localhost:8082/ws?access_token=<Access-Token>
```

Der Query-Token wird für den WebSocket-Pfad übernommen. Ein implementierter `/api/ws-ticket`-Endpunkt ist nicht vorhanden. Die in YARP verbliebene Route `/api/ticket/{**catch-all}` zeigt auf einen nicht mitgelieferten `ticket-service` und ist kein funktionsfähiges Ticketverfahren.

Heartbeat des Frontends:

```json
{"type":"presence.heartbeat"}
```

Sendewunsch (schematisch; Platzhalter sind keine gültigen kryptografischen Testdaten):

```json
{
  "type": "chat.message.send",
  "requestId": "request-123",
  "targetId": "22222222-2222-4222-8222-222222222222",
  "text": "{\"version\":1,\"senderId\":\"11111111-1111-4111-8111-111111111111\",\"recipientId\":\"22222222-2222-4222-8222-222222222222\",\"senderKeyId\":\"sha256:...\",\"recipientKeyId\":\"sha256:...\",\"iv\":\"...\",\"ciphertext\":\"...\"}"
}
```

Antwort nach erfolgreichem Publish:

```json
{
  "status": "published",
  "requestId": "request-123",
  "messageId": "33333333-3333-4333-8333-333333333333",
  "timestamp": "2026-10-03T08:00:00Z"
}
```

Eine Live-Nachricht ist dagegen das serialisierte `ChatMessageEvent` mit `messageId`, `senderId`, `targetId`, `ciphertext` und `timestamp`. `ciphertext` enthält wiederum das gesamte serialisierte E2EE-Envelope. Es ist keine weitere `published`-Antwort.

Der Server behandelt `presence.heartbeat` besonders, erzwingt für übrige gültige Sendepayloads aber nicht strikt `type=chat.message.send`. Die Verwendung dieses Typs im Frontend darf nicht als vorhandene serverseitige Typ-Whitelist beschrieben werden.

## Validierung und Fehler

- Der Client begrenzt Klartext auf 4.000 Zeichen; der Gateway-WebSocket begrenzt die gesamte zusammengesetzte Textnachricht auf 64 KiB. Diese Grenzen beziehen sich auf verschiedene Darstellungen.
- Nichttextnachrichten und zu große WebSocket-Nachrichten führen zum Schließen. Fragmentierte Textnachrichten werden bis zum Ende gesammelt.
- Das Gateway prüft Version, Teilnehmer-IDs und nichtleere E2EE-Felder. Es prüft weder eine separate Signatur noch die tatsächliche Entschlüsselbarkeit.
- Nach dem Upgrade werden Anwendungsfehler als JSON mit `status:"error"` und beispielsweise `invalid_json`, `invalid_message` oder `publish_failed` zurückgegeben; es sind keine nachträglichen HTTP-Antwortcodes.
- `requestId` korreliert Request und Antwort. Es dedupliziert keinen erneuten Sendeversuch. Jeder akzeptierte neue Aufruf erhält eine neue serverseitige `messageId`.
- Das Frontend verbindet sich nach einem Abbruch erneut, sendet unbestätigte Nachrichten aber nicht automatisch nochmals. Ein Timeout lässt offen, ob die Verarbeitung bereits begonnen hat.

Belege: [G1](Quellen#g1)–[G4](Quellen#g4), [U1](Quellen#u1), [F2](Quellen#f2).

---

[← Nachrichtenfluss](Nachrichtenfluss) · [Übersicht](Home) · [Datenhaltung und Chatverlauf →](Datenhaltung)
