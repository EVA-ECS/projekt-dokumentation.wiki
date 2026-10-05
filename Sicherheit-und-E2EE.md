# Sicherheit und Ende-zu-Ende-Verschlüsselung

EVA-ECS verschlüsselt den Text privater Nachrichten im Browser vor dem Versand und entschlüsselt ihn dort nach Empfang oder Abruf des Verlaufs. Die Backenddienste verarbeiten den verschlüsselten Nachrichtencontainer und seine Metadaten. Diese Aussage beschreibt den implementierten Datenpfad unter der Voraussetzung unveränderter Clients und vertrauenswürdiger Schlüsselzuordnung; sie ist kein Nachweis eines unabhängig geprüften Sicherheitsprotokolls.

## Schutzbereiche und Vertrauensannahmen

| Schutzbereich | Aktuelle Umsetzung | Grenze |
|---|---|---|
| Zugang zum Konto | Supabase Auth; JWT-Prüfung in Gateway und UserService | Kontoschutz ersetzt keine Prüfung der kryptografischen Identität des Gegenübers. |
| Vertraulichkeit des Nachrichtentextes | ECDH P-256 und AES-GCM-256 im Browser | Das Schlüsselverzeichnis und der ausgelieferte Clientcode bleiben Vertrauensgrundlagen. |
| Integrität des Inhalts | AES-GCM mit zusätzlicher Bindung der Teilnehmer- und Schlüssel-IDs | Keine separate digitale Signatur und kein Nichtabstreitbarkeitsnachweis. |
| Zugriff auf gespeicherte Gespräche | Authentifizierter History-Endpunkt, Teilnehmerfilter, Abruf mit dem Nutzertoken | Die konfigurierte Datenbankautorisierung muss zusätzlich korrekt sein. |
| Schutz privater Schlüssel | Nicht exportierbarer `CryptoKey` in IndexedDB | Kein Schutz gegen beliebige Operationen durch kompromittierten Code mit Zugriff auf denselben Browserkontext. |
| Schutz des Transportwegs | HTTP-/WebSocket-Endpunkte sind konfigurierbar | Die lokale HTTP-/WS-Konfiguration stellt selbst keine Transportverschlüsselung bereit. |

Als zu schützende Werte sind neben Nachrichtentexten auch Passwörter, Access- und Refresh-Tokens, private Schlüssel sowie die administrativen Zugangsdaten der Backenddienste zu berücksichtigen. Öffentliche Schlüssel sind kein Geheimnis; ihre zuverlässige Zuordnung zu einem Konto ist jedoch sicherheitsrelevant.

## Authentifizierung und Sitzungen

Registrierung, Anmeldung, Token-Erneuerung und Abmeldung werden vom Frontend über das Gateway an den UserService gesendet. Der UserService bindet die Supabase-Auth-API ein. Gateway und UserService konfigurieren die Prüfung von Signatur, Aussteller, Audience `authenticated` und Tokenlebensdauer. Die öffentlichen Prüfschlüssel werden über die konfigurierte Authentifizierungsinstanz bezogen.

Der Sender einer Nachricht wird im Gateway aus dem authentifizierten Benutzer abgeleitet. Ein vom Aufrufer mitgeschicktes `SenderId`-Feld des HTTP-Modells bestimmt somit nicht die tatsächliche Absenderidentität. Zusätzlich prüft das Gateway, dass Sender und Empfänger im E2EE-Container zu den äußeren Routingdaten passen. Diese Prüfungen sind Autorisierung und Strukturvalidierung; sie prüfen nicht die kryptografische Gültigkeit des Ciphertexts.

Das Frontend speichert Access-Token, Refresh-Token, Ablaufzeit und Kontoinformationen gemeinsam. Auf Webplattformen verwendet es AsyncStorage. Für native Plattformen ist Expo SecureStore vorgesehen; daraus folgt keine native Unterstützung des browserabhängigen Verschlüsselungscodes. Die Tokens werden im Web nicht in einem für JavaScript unzugänglichen HttpOnly-Cookie abgelegt.

Vor geschützten Aufrufen wird bei einer Restlaufzeit von höchstens 60 Sekunden eine Erneuerung versucht. Zusätzlich existieren eine Prüfung alle 30 Sekunden und eine Prüfung beim Aktivieren der App. Gleichzeitig angeforderte Erneuerungen teilen sich denselben laufenden Aufruf. Bei einer abgewiesenen Erneuerung mit HTTP 401 wird die Sitzung gelöscht. Die lokale Abmeldung wird auch bei einem Fehler des serverseitigen Logout-Aufrufs durchgeführt.

Beim WebSocket-Aufbau transportiert der Browser das Access-Token im Queryparameter `access_token`. Das Gateway berücksichtigt diesen Parameter für `/ws`. Die JWT-Prüfung erfolgt beim Verbindungsaufbau; der laufende Empfangspfad enthält keine erneute Prüfung des Tokenablaufs pro Nachricht und keine automatische Beendigung der Verbindung bei Ablauf. Eine sofortige Sperrung aller bestehenden Verbindungen ist damit nicht implementiert. URL-Protokollierung muss das Token berücksichtigen; vor einer externen Bereitstellung sind HTTPS/WSS und eine passende Protokollierung ohne Zugangstokens erforderlich.

Quellbelege: [JWT-Konfiguration des Gateways](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/Program.cs), [Chat-Autorisierung](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/Controllers/ChatController.cs), [UserService-Authentifizierung](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Program.cs), [Sitzungsspeicher](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/auth/session-storage.ts) und [Erneuerungslogik](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/auth/auth-context.tsx).

## Lebenszyklus der E2EE-Identität

### Erzeugung und Aufbewahrung

Beim Öffnen des Chats sucht der Client in der IndexedDB-Datenbank `eva-e2ee`, Object Store `identities`, nach einer Identität für die angemeldete `userId`. Er fragt außerdem den derzeit veröffentlichten öffentlichen Schlüssel dieses Kontos ab.

Existiert noch kein Schlüssel, erzeugt Web Crypto ein ECDH-Schlüsselpaar auf der Kurve P-256. Der private Schlüssel wird als nicht exportierbarer `CryptoKey` mit Berechtigung zur Schlüsselableitung erzeugt und zusammen mit dem öffentlichen Schlüssel und dessen ID in IndexedDB gespeichert. Der öffentliche Schlüssel wird als SPKI exportiert und Base64url-kodiert. Seine Kennung lautet `sha256:` gefolgt vom Base64url-kodierten SHA-256-Hash der SPKI-Bytes.

Der private Schlüssel wird im implementierten Pfad nicht an das Backend übermittelt. Auch beim Abmelden wird er nicht gelöscht. Das Konto kann im gleichen erhaltenen Browserprofil weiterverwendet werden.

### Veröffentlichung und Prüfung

Die Veröffentlichung erfolgt authentifiziert über `PUT /api/users/me/public-key`. Der UserService verwendet die Identität aus dem Token, validiert Base64url, vollständiges SPKI-Format und die P-256-Kurve und berechnet die Schlüssel-ID selbst. Gespeichert wird der öffentliche Schlüssel in den Supabase-Nutzermetadaten unter `e2ee_public_key`, zusammen mit ID und Aktualisierungszeitpunkt.

Der Client prüft bei einer Verzeichnisantwort, ob `userId` und der aus dem öffentlichen Schlüssel berechnete Hash passen. Das erkennt inkonsistente Antworten. Es beweist jedoch nicht unabhängig, dass dieser Schlüssel tatsächlich der erwarteten Person gehört: Ein passend ersetzter öffentlicher Schlüssel besitzt ebenfalls einen gültigen Hash.

### Zweiter Browser und Schlüsselverlust

Ist bereits ein öffentlicher Kontoschlüssel vorhanden, aber im aktuellen Browser fehlt die passende lokale Identität, bricht der Client ab. Er überschreibt den veröffentlichten Schlüssel nicht automatisch. Damit vermeidet der normale Benutzerpfad einen stillen Schlüsseltausch beim Wechsel des Browserprofils.

Diese Kontrolle ist eine Clientregel. Der veröffentlichende Serverendpunkt überschreibt den gespeicherten öffentlichen Schlüssel bei einem gültigen authentifizierten Aufruf; er erzwingt weder den Besitz des alten privaten Schlüssels noch eine unveränderliche erste Registrierung. Es gibt auch keinen serverseitigen Schlüsselverlauf. Der aktuelle Ansatz ist deshalb keine durchgängige Sperre gegen Schlüsselwechsel durch andere Clients oder einen übernommenen Account.

Bei gelöschter IndexedDB, Wechsel des Geräts oder Verlust des Browserprofils gibt es keinen Export-, Wiederherstellungs- oder Migrationsablauf. Ein erneutes Login oder neues Passwort ersetzt den verlorenen privaten Schlüssel nicht. Mehrgerätebetrieb und kontrollierte Rotation sind nicht umgesetzt. Wird ein öffentlicher Schlüssel außerhalb des normalen Frontendpfads ersetzt, kann das Entschlüsseln älterer Nachrichten zusätzlich am fehlenden früheren Gegenstellenschlüssel scheitern.

Quellbelege: [lokaler Schlüssellebenszyklus](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/e2ee/e2ee.ts), [öffentliche Schlüsselendpunkte](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Controllers/UsersController.cs), [Schlüsselvalidierung](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Services/UserDirectoryService.cs) und [Speicherung der Schlüsselmetadaten](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Services/SupabaseAuthClient.cs).

## Verschlüsselung einer Nachricht

1. Der Sender lädt den öffentlichen Schlüssel des Empfängerkontos aus dem authentifizierten Verzeichnis und prüft Konto-ID und Schlüssel-ID.
2. Aus dem eigenen privaten ECDH-Schlüssel und diesem öffentlichen Schlüssel leitet Web Crypto direkt einen AES-GCM-Schlüssel mit 256 Bit ab.
3. Der Browser erzeugt einen zufälligen IV mit 12 Byte für diese Nachricht.
4. Der Text wird UTF-8-kodiert und mit AES-GCM verschlüsselt. Die Taglänge beträgt 128 Bit.
5. Als zusätzlich authentifizierte Daten, kurz AAD, wird ein JSON-Array aus Version, Sender-ID, Empfänger-ID und den beiden Schlüssel-IDs verwendet.
6. Der resultierende JSON-Container wird über das Gateway verschickt. Im WebSocket-Vertrag heißt das Feld hierfür `text`, obwohl es bereits den verschlüsselten Container enthält.

```mermaid
sequenceDiagram
    participant A as Browser A
    participant V as Schlüsselverzeichnis
    participant B as Backendpfad
    participant C as Browser B
    A->>V: Öffentlichen Schlüssel von B laden
    V-->>A: Konto-ID, Public Key, Key-ID
    A->>A: ECDH ableiten<br/>IV erzeugen<br/>AES-GCM verschlüsseln
    A->>B: Envelope und Routingdaten
    B-->>C: Gespeicherte Nachricht<br/>live oder per History
    C->>V: Öffentlichen Schlüssel von A laden
    V-->>C: Konto-ID, Public Key, Key-ID
    C->>C: Teilnehmer prüfen<br/>ECDH ableiten<br/>AES-GCM entschlüsseln
```

Der Container besitzt die Felder `version`, `senderId`, `recipientId`, `senderKeyId`, `recipientKeyId`, `iv` und `ciphertext`. IV und Ciphertext sind Base64url-kodiert. Diese Kodierung dient dem Transport und ist selbst keine zusätzliche Verschlüsselung.

Beim Entschlüsseln werden Containerformat, eigene Beteiligung und lokale Schlüssel-ID geprüft. Anschließend lädt der Client den öffentlichen Schlüssel der Gegenstelle, prüft dessen ID und leitet denselben AES-Schlüssel ab. Zusätzlich müssen die äußeren Teilnehmerangaben der Nachricht mit denen im Container übereinstimmen. AES-GCM lehnt einen nicht passenden Integritätstag ab. Die Oberfläche ersetzt einen nicht entschlüsselbaren Inhalt durch einen Fehlerhinweis.

Auch der Sender kann seinen gespeicherten Text entschlüsseln: Er verwendet seinen eigenen privaten Schlüssel und den öffentlichen Empfängerschlüssel. Für die Entschlüsselung wiederholter Nachrichten hält das Frontend einen begrenzten Cache validierter öffentlicher Gegenstellenschlüssel im Arbeitsspeicher.

Quellbelege: [E2EE-Implementierung](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/e2ee/e2ee.ts), [Prüfung der Teilnehmer](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/chat/messages.ts) und [Versand/Anzeige](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/chat/use-private-chat.ts).

## Kryptografische Grenzen

**Langfristiger gemeinsamer Schlüssel:** Für unveränderte ECDH-Schlüssel eines Kontopaars entsteht wieder derselbe AES-Schlüssel. Pro Nachricht wird der IV neu erzeugt, nicht das ECDH-Schlüsselpaar. Ein Ratchet, ephemere Sitzungsschlüssel und Forward Secrecy sind nicht implementiert. Ein später kompromittierter privater Schlüssel kann deshalb auch die Vertraulichkeit aufgezeichneter früherer Nachrichten dieses Kontos beeinträchtigen.

**Vertrauen in das Verzeichnis:** Es gibt keinen unabhängigen Fingerabdruckvergleich durch die Nutzer, keine signierten Schlüsselketten und kein Key-Transparency-Verfahren. Ein kompromittierter Verzeichnisdienst kann passende Ersatzschlüssel liefern. Der SHA-256-Fingerabdruck allein verhindert dies nicht. Ebenso muss der ausgelieferte Browsercode vertrauenswürdig sein, da er Klartexte vor und nach der Verschlüsselung verarbeitet.

**Keine digitale Nachrichtensignatur:** AES-GCM authentifiziert unter dem gemeinsamen symmetrischen Schlüssel. Das ist keine separate Signatur des Absenders. Beide Gesprächspartner verfügen über die zur Ableitung nötigen eigenen Schlüssel; aus einem Container folgt kein gegenüber Dritten überprüfbarer Urheberschaftsnachweis.

**Begrenzte Bindung der Metadaten:** AAD schützt die im Container verwendeten Teilnehmer- und Schlüsselkennungen. Die außerhalb des Containers vergebenen Nachrichten-IDs und Zeitstempel gehören nicht zu diesen AAD. Die Zusammenführung gleicher Nachrichten-IDs in der Oberfläche ist außerdem kein vollständiger kryptografischer Replay-Schutz.

**Lokaler Client als Vertrauensgrenze:** `extractable: false` verhindert einen regulären Export des privaten Schlüssels über Web Crypto. Code mit Zugriff auf denselben Browserkontext kann den Schlüssel weiterhin für erlaubte kryptografische Operationen verwenden und angezeigte Klartexte lesen. Nicht-Exportierbarkeit ist somit kein Nachweis für Hardwarebindung oder Schutz bei kompromittiertem Clientcode.

Diese Grenzen ergeben sich aus dem [implementierten Nachrichtenformat und der Schlüsselableitung](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/e2ee/e2ee.ts). Eine formale Sicherheitsanalyse oder externe Prüfung wird durch die Projektimplementierung nicht ersetzt.

## Sichtbare Daten und Zugriff auf den Verlauf

Die Server sehen Sender- und Empfänger-ID, Nachrichten-ID, Zeitstempel, Raumbeteiligung, Schlüssel-IDs, IV und Ciphertext einschließlich seiner Länge. Der UserService kennt außerdem Kontodaten und öffentliche Schlüssel; Redis hält Anwesenheitsinformationen und vermittelt Live-Ereignisse. Benutzer-zu-Gateway-Zuordnungen sind im Delivery-Router vorbereitet, werden vom aktuellen Gateway aber nicht gepflegt. Kommunikationsbeziehungen und ungefähre Aktivität werden durch die Inhaltsverschlüsselung nicht verborgen. Alle angemeldeten Konten können im vorhandenen Nutzerverzeichnis andere bestätigte Konten mit deren E-Mail-Adresse sehen.

Für den History-Abruf übermittelt das Gateway den Access-Token des anfragenden Nutzers an die Supabase-REST-API. Es verwendet hierfür den Publishable Key und einen expliziten Filter auf das angefragte Kontopaar und private Räume. Der administrative Backendschlüssel wird in diesem Pfad nicht benutzt. Der HTTP-Endpunkt setzt `Cache-Control: no-store`. RLS ist damit Teil des vorgesehenen Schutzes und muss in der Datenbank korrekt eingerichtet sein; das korrekte Projekt- und Schema-Setup gehört zu [Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb) sowie [Datenhaltung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Datenhaltung).

UserService und Storage-Service benötigen für administrative Operationen beziehungsweise persistierende Verarbeitung privilegierte Backendzugriffe. Diese Zugangsdaten gehören ausschließlich in die Serverkonfiguration. Ihre Verfügbarkeit ersetzt keine Teilnehmerprüfung am öffentlichen Gateway. E2EE ergänzt die Zugriffskontrolle, da autorisierte History-Antworten weiterhin nur verschlüsselte Inhalte enthalten.

Quellbelege: [History-Controller](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/Controllers/ChatHistoryController.cs), [History-Abfrage mit Nutzertoken](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/Services/SupabaseChatHistoryStore.cs), [persistiertes Nachrichtenmodell](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/SupabaseChatMessageStore.cs) und [Kontenverzeichnis](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Services/UserDirectoryService.cs).

Weiterführend: [Benutzerhandbuch](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Benutzerhandbuch), [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung), [Grenzen und Ausblick](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Grenzen-und-Ausblick).
