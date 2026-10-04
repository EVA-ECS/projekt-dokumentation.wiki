# Sicherheit und Ende-zu-Ende-Verschlüsselung

## Getrennte Schutzaufgaben

Authentifizierung beantwortet, welches Konto einen Aufruf ausführt. Autorisierung beschränkt dessen Zugriff. E2EE schützt Nachrichteninhalte zwischen den Browsern. HTTPS/WSS schützt zusätzlich den Transport einschließlich Tokens. Keine dieser Maßnahmen ersetzt die anderen.

## Tatsächlicher Kryptografieablauf

1. Der Browser erzeugt ein langfristiges ECDH-Schlüsselpaar auf P-256. Der private `CryptoKey` ist nicht exportierbar und wird in IndexedDB gespeichert.
2. Der öffentliche Schlüssel wird als SPKI/Base64url veröffentlicht. Die Schlüssel-ID ist ein SHA-256-Fingerabdruck mit Präfix `sha256:`.
3. Aus lokalem privaten und fremdem öffentlichen Schlüssel wird ein paarweiser AES-GCM-Schlüssel mit 256 Bit abgeleitet.
4. Pro Nachricht erzeugt der Browser einen zufälligen 12-Byte-IV. AES-GCM verwendet einen 128-Bit-Authentifizierungstag.
5. Version, Sender, Empfänger und beide Schlüssel-IDs gehen als Additional Authenticated Data in die Prüfung ein.
6. Das Envelope wird über das Backend transportiert und gespeichert; Klartext entsteht regulär erst wieder bei lokaler Entschlüsselung.

```json
{
  "version": 1,
  "senderId": "<Sender-UUID>",
  "recipientId": "<Empfaenger-UUID>",
  "senderKeyId": "sha256:<Fingerprint>",
  "recipientKeyId": "sha256:<Fingerprint>",
  "iv": "<Base64url>",
  "ciphertext": "<Base64url>"
}
```

Es wird **kein neuer AES-Schlüssel je Nachricht** erzeugt: Bei gleichbleibenden langfristigen ECDH-Schlüsseln ergibt sich derselbe paarweise Schlüssel. Neu ist der IV. AES-GCM-Authentifizierung ist keine separate digitale ECDSA-Signatur und liefert keinen Nichtabstreitbarkeitsnachweis.

## Schlüsselidentität und Vertrauen

Die normale Frontendlogik verhindert, dass ein neuer Browser ohne passenden lokalen privaten Schlüssel den bereits veröffentlichten Schlüssel still ersetzt. Das Konto kann dann nicht ohne Weiteres für neue Chats fortgeführt werden; es geht nicht nur um die Lesbarkeit alter Nachrichten. Ein Recovery- oder Multi-Device-Verfahren ist nicht vorhanden.

Diese Frontendsperre ist nicht gleichbedeutend mit einer serverseitigen Unveränderlichkeit des Public Keys: Der authentifizierte `PUT`-Endpunkt veröffentlicht einen gültigen eigenen Schlüssel. Die Dokumentation darf die UX-Sicherung nicht als umfassendes Schlüsselrotationsprotokoll darstellen.

Das System vertraut dem Public-Key-Verzeichnis. Ein Fingerabdruck bestätigt die Konsistenz eines gelieferten Schlüssels, nicht unabhängig die menschliche Identität seines Besitzers. Manuelle Fingerabdruckverifikation, Key Transparency, Ratchet, Forward Secrecy und Post-Compromise Security sind nicht implementiert.

## Verbleibende Angriffs- und Datenoberflächen

| Bereich | Tatsächliche Grenze |
|---|---|
| Metadaten | Sender, Empfänger, Raum, Zeit und Schlüssel-IDs bleiben für Infrastruktur beziehungsweise Datenhaltung sichtbar |
| Browser | Nicht exportierbarer Schlüssel schützt nicht vor allen Operationen durch bösartigen Code derselben Origin; Web-Sessiondaten sind im Browser zugänglich |
| Transport | Standard-Compose nutzt HTTP/WS; für extern erreichbaren Betrieb sind HTTPS/WSS und passend konfigurierte URLs erforderlich |
| Query-Token | WebSocket-URL enthält `access_token`; URLs mit Tokens dürfen nicht in veröffentlichte Logs/Screenshots gelangen |
| Sessionablauf | JWT-Prüfung erfolgt beim Handshake; eine laufende Receive-Schleife prüft Tokenablauf oder Widerruf nicht erneut |
| Datenbank | History nutzt Benutzerrechte; konkrete RLS-Wirkung ist noch durch die tatsächlichen Policies und Tests zu belegen |
| Verwaltung | Storage/UserService besitzen privilegierte Supabase-Zugänge; diese bleiben serverseitig und gehören nicht in öffentliche Konfigurationen |

Das Gateway prüft Envelope-Struktur und Teilnehmerbindung, kann aber als nicht entschlüsselnder Vermittler keine erfolgreiche AES-GCM-Prüfung garantieren. Eine passende Struktur ist kein Beleg, dass nur sinnvolle verschlüsselte Nachrichten veröffentlicht werden.

RLS-Policies müssen am tatsächlichen Tabellenbestand eingerichtet und geprüft werden; ein privilegierter Zugriffspfad ist nicht mit Benutzerrechten gleichzusetzen. Die Trennung zwischen Service-Zugriff und nutzergebundenem History-Zugriff folgt dem vorgesehenen Supabase-Modell. [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security)

Belege: [F1](Quellen#f1), [F2](Quellen#f2), [G1](Quellen#g1), [G2](Quellen#g2), [G4](Quellen#g4), [U2](Quellen#u2).

---

[← Datenhaltung und Chatverlauf](Datenhaltung) · [Übersicht](Home) · [Docker und Betriebsgrenzen →](Dockerumgebung)
