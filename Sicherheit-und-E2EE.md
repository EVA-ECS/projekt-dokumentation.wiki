# Sicherheit und Ende-zu-Ende-Verschlüsselung

## 1. Sicherheitsmodell

Private Chatnachrichten werden bereits im Frontend verschlüsselt. Backend-Komponenten transportieren und speichern lediglich den verschlüsselten Payload.

Damit ist die eigentliche Nachricht nicht im Klartext für Gateway, RabbitMQ, Storage-Service, Delivery-Service oder Datenbank vorgesehen.

## 2. Authentifizierung

Supabase stellt Access- und Refresh-Tokens bereit. Das Gateway validiert Access-Tokens über die Supabase Authority:

```text
<SUPABASE_URL>/auth/v1
```

Geprüft werden insbesondere:

- Signatur
- Issuer
- Audience `authenticated`
- Token-Laufzeit

Die Benutzer-ID wird aus `sub` beziehungsweise `NameIdentifier` entnommen.

## 3. Schlüsselverwaltung

Das Frontend verwaltet pro Benutzer eine lokale E2EE-Identität.

Der private Schlüssel wird lokal über IndexedDB gespeichert und verlässt den Browser nicht. Der öffentliche Schlüssel wird über den UserService veröffentlicht.

Ein Key Identifier wird als SHA-256-Fingerabdruck des Public Keys erzeugt.

## 4. Verschlüsselter Payload

Der aktuelle Payload besitzt die Version `1` und enthält mindestens:

```json
{
  "version": 1,
  "senderId": "...",
  "recipientId": "...",
  "senderKeyId": "...",
  "recipientKeyId": "...",
  "iv": "...",
  "ciphertext": "..."
}
```

Das Gateway prüft die Struktur und stellt sicher, dass `senderId` zum authentifizierten Benutzer und `recipientId` zum Ziel des Requests passt.

## 5. Manipulationsschutz

Das Frontend entschlüsselt den Ciphertext ausschließlich mit der erwarteten lokalen Identität und den zugehörigen Public-Key-Informationen. Kann eine Nachricht nicht sicher entschlüsselt oder einem Benutzer zugeordnet werden, wird sie nicht als Klartext angezeigt.

## 6. Browserbindung

Die aktuelle Implementierung schützt vor unbemerktem Ersetzen der lokalen Schlüsselidentität. Wenn das Konto bereits einen Public Key besitzt, der nicht zum lokalen privaten Schlüssel passt, wird der Schlüssel nicht automatisch überschrieben.

Folge: Ein Benutzer kann eine bestehende E2EE-Identität nicht ohne Weiteres auf einem neuen Browser fortführen. Ein sauberer Multi-Device-/Key-Recovery-Prozess ist ein zukünftiges Thema.

## 7. Backend-Secrets

Backend-Secret-Keys dürfen nur serverseitig verwendet werden. Für History-Abfragen verwendet das Gateway ausdrücklich keinen Service-Role-Key als Ersatz für Benutzerrechte, sondern den Benutzer-Access-Token plus Supabase RLS.

## 8. Sicherheitsregeln für das Repository

Nicht committen:

- Supabase Secret Key
- Supabase Login-Passwörter
- GitHub Personal Access Tokens
- produktive RabbitMQ-Passwörter
- private Schlüssel
- `.env` mit echten Secrets

Stattdessen `.env.example`, lokale Secrets, CI-Secrets oder Secret Stores verwenden.
