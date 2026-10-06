# API und Kommunikation

[Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home) · [Systemarchitektur](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Systemarchitektur) · [Datenhaltung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Datenhaltung)

Die Browseranwendung verwendet HTTP für Anmeldung, Benutzerverzeichnis, öffentliche Schlüssel und Verlauf sowie WebSocket für laufende Chat-Kommunikation und Heartbeats. Das Gateway stellt den gemeinsamen Zugang bereit. Die Benutzer- und Authentifizierungsrouten leitet es mit YARP an den UserService weiter; Chat-Annahme und History werden im Gateway selbst bearbeitet. Zwischen Gateway, Storage und Delivery erfolgt die Übergabe über RabbitMQ. Der letzte Live-Schritt von Delivery zum Gateway verwendet Redis Pub/Sub.

Die folgende Referenz beschreibt den am **5. Oktober 2026** geprüften Vertrag. Beispiele verwenden frei gewählte IDs und Platzhalter. Die Platzhalter für Schlüssel und verschlüsselte Daten sind keine gültigen kryptografischen Testvektoren.

## Authentifizierung und HTTP-Routen

Geschützte HTTP-Anfragen senden `Authorization: Bearer <accessToken>`. Gateway und UserService validieren Signatur, Aussteller, Audience und Lebensdauer des Supabase-JWT. Der erwartete Aussteller lautet `<Supabase-URL>/auth/v1`, die Audience `authenticated`. Öffentliche Signaturschlüssel werden über die konfigurierte Authority bezogen. Autorisierung beruht auf der geprüften Benutzeridentität, nicht auf einer vom Client frei angegebenen Absender-ID.

| Methode und Pfad | Zugriff | Anfrage | Erfolgreiche Antwort |
|---|---|---|---|
| `POST /api/auth/register` | Ohne Access-Token | `email`, `password` | `200`: `message`, `requiresEmailConfirmation` |
| `POST /api/auth/login` | Ohne Access-Token | `email`, `password` | `200`: `accessToken`, `refreshToken`, `expiresAt`, `user` |
| `POST /api/auth/refresh` | Refresh-Token im Body | `refreshToken` | `200`: neue Sitzungsantwort |
| `POST /api/auth/logout` | Bearer-JWT | Kein fachlicher Body | `204` |
| `GET /api/users` | Bearer-JWT | Kein Body | `200`: Array aus `userId`, `displayName`, `isOnline` |
| `PUT /api/users/me/public-key` | Bearer-JWT | `publicKey` | `200`: `userId`, `keyId`, `publicKey`, `updatedAt` |
| `GET /api/users/{userId}/public-key` | Bearer-JWT | Benutzer-UUID im Pfad | `200`: veröffentlichter Schlüssel |
| `POST /api/chat` | Bearer-JWT | `targetId`, `text`, optional `requestId` | `200`: Publish-Bestätigung |
| `GET /api/chat/history/{otherUserId}` | Bearer-JWT | Optional `limit`, `before` | `200`: `messages`, `nextCursor` |
| `GET /ws` mit WebSocket-Upgrade | JWT beim Verbindungsaufbau | Optional Token im Queryparameter `access_token` | WebSocket-Verbindung |
| `GET /health` | Öffentlich | Kein Body | `200`: statische Gateway-Lebensmeldung |
| `GET /api/chat/test-auth` | Bearer-JWT | Kein Body | `200`: erkannte Supabase-Benutzer-ID |

`/health` prüft nicht die vollständige Betriebsbereitschaft von RabbitMQ, Redis oder Supabase. Die Diagnose-Route `test-auth` ist kein zusätzlicher fachlicher Chat-Anwendungsfall. Eine vorhandene Proxyroute zu einem Ticket-Service gehört nicht zum hier belegten Chat-Funktionsumfang.

Quellgrundlage: [Gateway/Program.cs](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Program.cs), [Gateway/appsettings.json](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/appsettings.json), [UserService/Controllers/AuthController.cs](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Controllers/AuthController.cs) und [UserService/Controllers/UsersController.cs](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Controllers/UsersController.cs).

### Sitzungs- und Benutzervertrag

Die Registrierung verlangt eine gültige E-Mail-Adresse und ein Passwort mit mindestens sechs Zeichen. Der UserService normalisiert die E-Mail-Adresse vor Registrierung und Login durch Entfernen äußerer Leerzeichen und Umwandlung in Kleinbuchstaben. Zusätzliche Regeln der Supabase-Konfiguration bleiben möglich. Die Registrierungsantwort enthält keine Sitzung; sie informiert darüber, ob eine E-Mail-Bestätigung erforderlich ist. Falls Supabase bei Registrierung unmittelbar eine Sitzung zurückgibt, versucht der UserService, diese zu beenden, damit die Anmeldung anschließend über den Login erfolgt.

Eine Sitzungsantwort hat folgende Form; `expiresAt` ist eine Unix-Zeit in Sekunden:

```json
{
  "accessToken": "<access-token>",
  "refreshToken": "<refresh-token>",
  "expiresAt": 1791190800,
  "user": {
    "userId": "11111111-1111-4111-8111-111111111111",
    "email": "alice@example.invalid"
  }
}
```

Logout ruft Supabase mit `scope=local` auf. Daraus folgt keine im Gateway implementierte sofortige Trennung aller bereits offenen WebSocket-Verbindungen. Der WebSocket-Handshake prüft das JWT; innerhalb der laufenden Empfangsschleife findet keine erneute Prüfung von Ablauf oder Widerruf statt. Das konkrete Sitzungsverhalten ist deshalb auch im [Sicherheitskapitel](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Sicherheit-und-E2EE) relevant.

`GET /api/users` liefert alle anderen bestätigten Auth-Benutzer, alphabetisch nach dem als Anzeigenamen verwendeten E-Mail-Wert sortiert. Die API ist kein Kontakt- oder Freundschaftsverzeichnis. Ihr Ergebnis enthält den Presence-Status aus Redis, dessen Aktualität von Heartbeat und TTL abhängt. Der aktuelle Benutzer wird entfernt; eine zusätzliche clientseitig steuerbare Such- oder Seitenabfrage besitzt diese Route nicht.

Für öffentliche Schlüssel akzeptiert der UserService Base64url-kodierte SPKI-Daten der Kurve P-256. Der Fingerprint `keyId` wird als `sha256:` mit anschließendem Base64url-SHA-256-Wert der SPKI-Bytes berechnet. Beim Upload ergibt sich der Schlüsselinhaber ausschließlich aus dem JWT. Beim Abruf wird ein nicht vorhandener veröffentlichter Schlüssel mit `404` und `public_key_not_found` beantwortet.

Quellgrundlage: [UserService/Models/ApiContracts.cs](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Models/ApiContracts.cs), [SupabaseAuthClient.cs](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Services/SupabaseAuthClient.cs) und [UserDirectoryService.cs](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Services/UserDirectoryService.cs).

## Nachrichtenformat am Gateway

Das Feld `text` enthält trotz seines Namens **keinen Klartext**, sondern einen JSON-String mit dem verschlüsselten Browser-Envelope. Das innere Objekt enthält diese Felder:

| Feld | Bedeutung |
|---|---|
| `version` | Envelope-Version, aktuell `1` |
| `senderId` | UUID des authentifizierten Absenders |
| `recipientId` | UUID des Empfängers; muss zum äußeren `targetId` passen |
| `senderKeyId` | Kennung des verwendeten Absenderschlüssels |
| `recipientKeyId` | Kennung des verwendeten Empfängerschlüssels |
| `iv` | Initialisierungsvektor des verschlüsselten Inhalts |
| `ciphertext` | Verschlüsselter Nachrichteninhalt |

Eine HTTP-Anfrage an `POST /api/chat` sieht schematisch so aus:

```json
{
  "targetId": "22222222-2222-4222-8222-222222222222",
  "requestId": "client-request-001",
  "text": "{\"version\":1,\"senderId\":\"11111111-1111-4111-8111-111111111111\",\"recipientId\":\"22222222-2222-4222-8222-222222222222\",\"senderKeyId\":\"sha256:<sender-fingerprint>\",\"recipientKeyId\":\"sha256:<recipient-fingerprint>\",\"iv\":\"<base64url-iv>\",\"ciphertext\":\"<base64url-ciphertext>\"}"
}
```

Der HTTP-Datentyp erlaubt zusätzlich `senderId`, aber das Gateway verwendet diesen Wert nicht als Absenderautorität. Maßgeblich bleibt die Identität aus dem JWT. `targetId` muss eine nichtleere, vom Absender verschiedene UUID sein. Das Gateway kontrolliert die Envelope-Version, übereinstimmende Teilnehmer-IDs und nichtleere Werte für Schlüsselkennungen, IV und Ciphertext. Die UTF-8-Länge des Envelopes darf 64 KiB nicht überschreiten.

Diese Prüfung bestätigt die Form und Zuordnung, nicht die kryptografische Gültigkeit der enthaltenen Daten. Das Gateway entschlüsselt nicht und prüft hier weder die Existenz des Zielprofils noch, ob der Empfänger den Inhalt tatsächlich entschlüsseln kann. Die Profildaten werden später bei der Raumermittlung im Storage-Pfad relevant.

Nach erfolgreichem Publish antwortet das Gateway:

```json
{
  "status": "published",
  "requestId": "client-request-001",
  "messageId": "33333333-3333-4333-8333-333333333333",
  "timestamp": "2026-10-05T10:00:00Z"
}
```

`requestId` ordnet die Antwort der lokalen Anfrage zu. Sie ist **kein Idempotenzschlüssel**: Das Gateway erzeugt bei jedem angenommenen Sendewunsch eine neue `messageId`. Ein erneuter Clientversuch nach unklarer Antwort kann daher eine zusätzliche fachliche Nachricht erzeugen. `published` bestätigt den abgeschlossenen Publish-Aufruf, nicht Speicherung oder Empfang. Die Details dieser Grenzen stehen in [Systemarchitektur](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Systemarchitektur).

Quellgrundlage: [Gateway/Controllers/ChatController.cs](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Controllers/ChatController.cs) und [ChatManagerService.cs](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/ChatManagerService.cs).

## WebSocket-Protokoll

Der Client öffnet `/ws` mit einem WebSocket-Upgrade. Für diesen Pfad akzeptiert das Gateway das Access-Token auch als `access_token` im Querystring. Bei fehlendem Upgrade antwortet der Controller mit `400`; geschützte Verbindungen benötigen eine gültige Authentifizierung.

Für einen Sendewunsch verwendet der Browser dieselben Nachrichtenfelder wie im HTTP-Vertrag und ergänzt `type: "chat.message.send"`. Der Wert von `text` bleibt der oben gezeigte serialisierte Envelope-String. Die Antwort hat dieselbe `published`-Struktur. Zum Erneuern der Anwesenheitsinformation sendet der Client:

```json
{
  "type": "presence.heartbeat"
}
```

Der Heartbeat aktualisiert ausschließlich die Presence-TTL und erhält keine eigene fachliche Bestätigung. Der Server erkennt diesen Typ gesondert. Andere Typwerte werden im aktuellen Controller nicht streng auf `chat.message.send` begrenzt: Wenn die übrigen Nachrichtenfelder gültig sind, kann auch ein anderer beziehungsweise fehlender Typ den Sendepfad erreichen. Clients sollen trotzdem den vorgesehenen Typ verwenden.

Eingehende Chat-Nachrichten vom Server sind direkt als `ChatMessageEvent` serialisiert. Es gibt darum keine zusätzliche äußere `type`-Eigenschaft und keinen separaten Klartext:

```json
{
  "messageId": "33333333-3333-4333-8333-333333333333",
  "senderId": "11111111-1111-4111-8111-111111111111",
  "targetId": "22222222-2222-4222-8222-222222222222",
  "ciphertext": "<serialisiertes-verschluesseltes-envelope>",
  "timestamp": "2026-10-05T10:00:00Z"
}
```

Der Empfänger muss `ciphertext` als Envelope verarbeiten. Antworten an den Sender (`status`) und eingehende Nachrichten (`messageId`, `senderId`, `targetId`, `ciphertext`) sind unterschiedliche Formen desselben WebSocket-Kanals.

Das Gateway sammelt fragmentierte WebSocket-Nachrichten bis zum Ende der Nachricht. Es akzeptiert Textnachrichten bis zu insgesamt 64 KiB; der äußere JSON-Body zählt dabei mit. Nichttext-Nachrichten oder Überschreitungen schließen die Verbindung mit dem im Code verwendeten Status `MessageTooBig` (`1009`). Fehlerhaftes JSON führt dagegen zu einer Fehlerantwort, ohne den Empfangsloop sofort zu beenden.

| Fall nach dem Upgrade | Verhalten |
|---|---|
| Ungültiges JSON | `status: "error"`, `code: "invalid_json"` |
| Ungültige Teilnehmer oder Envelope-Felder | `status: "error"`, `code: "invalid_message"`; nach Möglichkeit mit `requestId` |
| Publish nicht bestätigt | `status: "error"`, `code: "publish_failed"`; mit `requestId` |
| Zweite Verbindung desselben Nutzers auf derselben Instanz | Vorheriger Socket wird mit Code `4001` geschlossen. |
| Verbindungen desselben Nutzers auf unterschiedlichen Instanzen | Keine instanzübergreifende Ersetzung; jede Instanz verwaltet ihren lokalen Socket. |
| Kein lokaler Socket für eingehende Redis-Nachricht | Gateway protokolliert den Fall; kein neuer Socket wird erzeugt. |

Anwendungsfehler nach dem Upgrade sind WebSocket-Nachrichten, keine nachträglichen HTTP-Fehlercodes. Die Publish-Fehlerantwort erlaubt außerdem keine sichere Aussage, ob bei einem Verbindungsabbruch bereits eine Veröffentlichung stattgefunden hat.

## History und Cursor

`GET /api/chat/history/{otherUserId}?limit=50` lädt eine Seite des privaten Gesprächs mit genau diesem anderen Nutzer. `otherUserId` muss eine nichtleere fremde UUID sein. `limit` liegt zwischen 1 und 100; der Standard ist 50. Der optionale Parameter `before` übernimmt unverändert den `nextCursor` der vorherigen Antwort.

```json
{
  "messages": [],
  "nextCursor": null
}
```

Eine gefüllte `messages`-Liste enthält dieselben fünf Felder wie eine Live-Nachricht. Die erste Abfrage liefert die neueste Seite, innerhalb der Antwort chronologisch von alt nach neu geordnet. Ein nichtleerer `nextCursor` zeigt an, dass ältere Nachrichten vorhanden sind. Er ist ein opaker Base64url-kodierter Wert aus Zeitstempel und Nachrichten-ID. Clients müssen ihn nicht selbst konstruieren.

Intern lädt das Gateway `limit + 1` Zeilen, absteigend nach `created_at` und `id`. So erkennt es, ob eine weitere Seite nötig ist. Der Cursor begrenzt die nächste Abfrage auf ältere Zeitstempel beziehungsweise bei gleichem Zeitstempel auf kleinere IDs. Mehr als 512 Zeichen, ungültiges Cursor-JSON sowie leere ID oder Zeit werden abgewiesen. Die Autorisierung der History und der genaue Teilnehmerfilter sind in [Datenhaltung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Datenhaltung) beschrieben.

Die Route setzt `Cache-Control: no-store`. Ungültige Parameter ergeben `400` mit `invalid_history_request`, ein fehlgeschlagener Supabase-HTTP-Zugriff `502` mit `history_unavailable` und ein serverseitiger Zeitablauf `504` mit `history_timeout`. Der konfigurierte History-HTTP-Client hat ein Zeitlimit von 15 Sekunden. Quellgrundlage: [ChatHistoryController.cs](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Controllers/ChatHistoryController.cs) und [SupabaseChatHistoryStore.cs](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/SupabaseChatHistoryStore.cs).

## Interner Ereignisvertrag und Broker-Topologie

Der aktive .NET-Vertrag ist `Chat.Contracts.Events.ChatMessageEvent`:

```csharp
public record ChatMessageEvent(
    string MessageId,
    string SenderId,
    string TargetId,
    string Ciphertext,
    DateTime Timestamp
);
```

`MessageId`, `SenderId` und `TargetId` enthalten UUIDs. `TargetId` bezeichnet den Empfänger, keinen Raum. `Ciphertext` transportiert das unveränderte Envelope als String. `MessageId` und `Timestamp` werden vom Gateway gesetzt. MassTransit ergänzt seine Transport-Metadaten; die hier gezeigten fünf Felder sind der fachliche Payload, keine vollständige RabbitMQ-Rohnachricht.

| Übergabe | Technischer Mechanismus | Bedeutung |
|---|---|---|
| Gateway → Storage | MassTransit `Publish<ChatMessageEvent>`; Routing-Key `chat.message.published`; Consume-Topologie für `storage_queue` | Veröffentlichung einer angenommenen Nachricht |
| Storage → Delivery | Direkter MassTransit-Send an `queue:delivery_queue` nach erfolgreicher Speicherung | Gespeicherte Nachricht zur Live-Verarbeitung |
| Delivery → Gateway | Redis-Publish des JSON-Events | Flüchtiger Live-Zustellversuch |
| Gateway → Browser | WebSocket-Textnachricht mit dem Event | Übergabe an die lokale Empfängerverbindung |

Delivery deaktiviert `ConfigureConsumeTopology`. Es soll seine Nachrichten vom direkten Storage-Send erhalten und bindet sich nicht automatisch an die ursprüngliche Gateway-Veröffentlichung. Der Queue-Name ist bei Delivery konfigurierbar und muss zum vom Storage verwendeten Ziel `delivery_queue` passen.

Im Mehrgateway-Aufbau vom 6. Oktober 2026 veröffentlicht Delivery ohne Benutzer-Gateway-Mapping auf `gateway:delivery`, auch wenn der Presence-Eintrag fehlt. Alle Gateway-Instanzen abonnieren diesen Kanal und reichen das Event nur an einen passenden lokalen Socket weiter. HTTP und `/ws` erreichen die Gateways über Traefik auf `http://localhost`; der Clientvertrag bleibt gleich. Ein vorhandener Mapping-Eintrag lenkt den Publish weiterhin auf `gateway:delivery:<gatewayId>`, obwohl die aktuellen Gateways diesen Kanal nicht abonnieren. Quellbelege: [Delivery-Router](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Routing/RedisDeliveryRouter.cs), [Gateway-Subscriber](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/RedisDeliverySubscriber.cs), [Compose](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/docker-compose.yaml).

Die importierbare Datei `Gateway/definitions.json` enthält zusätzlich die älteren Queues `storage.queue` und `delivery.queue` an einem Fanout-Exchange `Chat.Contracts.Events:ChatMessageEvent`. Diese Punktnamen sind andere Queues als die aktiven Namen mit Unterstrich. Sie werden von den hier beschriebenen Consumern nicht bedient. Beim Fanout-Exchange entscheidet der Routing-Key nicht über die Auswahl der Empfängerqueues. Die tatsächliche Broker-Topologie muss deshalb mit der aktiven Verarbeitungskette abgeglichen werden; das bloße Vorhandensein einer ähnlich benannten Queue genügt nicht. [RabbitMQ: Exchanges](https://www.rabbitmq.com/docs/exchanges).

Quellgrundlage: [Contracts/Events/ChatMessageEvent.cs](https://github.com/EVA-ECS/Contracts/blob/73b95e3b9ae4843b12c1712708baaa3b954e3e6b/EVA-ECS.Chat.Contracts/Events/ChatMessageEvent.cs), [Storage-Service/QueueReceiver.cs](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/QueueReceiver.cs), [Delivery-Service/Program.cs](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Program.cs) und [Gateway/definitions.json](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/definitions.json).

### Versions- und Kompatibilitätsgrenze

Gateway und Delivery referenzieren das benachbarte Contracts-Projekt direkt. Dessen Projektdatei trägt die Paketversion `2.0.0`. Storage referenziert weiterhin das NuGet-Paket `EVA_ECS.Chat.Contracts` in Version `1.0.1`. Der aktive Code aller drei Services verwendet den fünfteiligen `ChatMessageEvent`; aus den Referenzen allein folgt aber keine automatisch einheitliche Paketversion. Ein reproduzierbarer gemeinsamer Restore und Build gehört zur [Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung).

Die ebenfalls im Contracts-Repository vorhandenen Typen `ChatMessagePublishedEvent`, `EncryptedMessagePayload` und `UserStatusChangedEvent` sind kein Beleg für ihre aktive Verwendung. Insbesondere gehören separate Felder für einen verschlüsselten Sitzungsschlüssel oder eine Signatur nicht zum beschriebenen aktiven Envelope-Vertrag. Eine Umstellung wäre eine abgestimmte Protokolländerung. Quellgrundlage: [Contracts/README.md](https://github.com/EVA-ECS/Contracts/blob/73b95e3b9ae4843b12c1712708baaa3b954e3e6b/README.md), [Gateway.csproj](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Gateway.csproj), [Delivery-Service.csproj](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Delivery-Service.csproj) und [Storage-Service.csproj](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Storage-Service.csproj).

## Fehlerantworten und Diagnose

Der UserService verwendet für fachlich behandelte Fehler die Form `{ "code": "...", "message": "..." }`. Registrierung schlägt bei entsprechenden Supabase-Clientfehlern mit `400` und `registration_failed` fehl. Login und Refresh liefern bei ungültigen Zugangsdaten beziehungsweise Refresh-Tokens `401`. Nicht erreichbare oder fehlerhafte Auth-Abhängigkeiten werden im Controller gewöhnlich auf `503` mit `authentication_service_unavailable` abgebildet; die Behandlung abgebrochener Anfragen erfolgt gesondert.

Für Benutzerverzeichnis und Schlüsselzugriffe existieren eigene Fehlercodes wie `user_directory_unavailable`, `invalid_public_key` und `public_key_service_unavailable`. Automatische Modellvalidierung und Authentifizierungs-Middleware können Antworten in einer anderen Form erzeugen. Clients dürfen deshalb nicht voraussetzen, dass jede Fehlerantwort ausschließlich aus `code` und `message` besteht.

Beim HTTP-Sendepfad sind `400` für ein ungültiges Envelope und `401` für fehlende Identität explizit vorgesehen. Im Gegensatz zur WebSocket-Schleife besitzt die HTTP-Aktion keine eigene Abbildung von Publish-Exceptions auf `publish_failed`. Diagnose und Wiederholungslogik müssen diese Unterschiede berücksichtigen. Betriebliche Prüfschritte zu Queues, Presence und Redis-Subscriber stehen in [Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb).
