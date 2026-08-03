# Use-Case-Diagramm

> **Status:** Fachliche Use Cases aus der finalisierten [Anforderungsanalyse](Anforderungsanalyse) abgeleitet.

## 1. Zweck und Systemgrenze

Diese Seite beschreibt die fachlichen Ziele, die ein Akteur mit dem verteilten Chat-System erreichen kann. Sie legt fest, **was** das System leisten muss; die technische Umsetzung über Chat-Gateway, RabbitMQ, Redis, Storage Worker, Delivery Service und Supabase PostgreSQL wird in der [Systemarchitektur](Systemarchitektur) und in den nachfolgenden technischen Wiki-Seiten beschrieben.

Das System umfasst die verschlüsselte Echtzeitkommunikation, die Raum- und Mitgliedschaftsverwaltung, die Offline-Synchronisation sowie das Identitäts- und Infrastrukturmanagement. Der Nachrichteninhalt wird ausschließlich auf den Clients ver- und entschlüsselt.

## 2. Akteure

| Akteur | Typ | Verantwortung beziehungsweise Ziel |
|---|---|---|
| **Nutzer** | Menschliche Rolle | Sich anmelden, Räume verwenden, verschlüsselte Nachrichten senden und empfangen sowie die eigene Schlüsselidentität verwalten. |
| **Administrator** | Menschliche Rolle | Infrastruktur- und Identitätsmanagement durchführen. Der Administrator moderiert keine Inhalte und erhält keinen Zugriff auf Nachrichtenklartexte oder private Schlüssel. |
| **Supabase Auth** | Externes System | Benutzerkonten, Anmeldung, Sessions, Token-Refresh und signierte JWTs bereitstellen. Supabase Auth ist kein zusätzliches fachliches Rollenmodell. |

RabbitMQ, Redis, Traefik, Chat-Gateway, User & Directory Service, Group & Room Service, Storage Worker und Delivery Service sind interne Systemkomponenten. Sie werden deshalb nicht als eigenständige menschliche Akteure modelliert.

## 3. Use-Case-Übersicht

```mermaid
flowchart LR
    user["Nutzer"]
    admin["Administrator"]
    auth["Supabase Auth\n(externes System)"]

    subgraph system["Verteiltes Chat-System"]
        UC01(["UC-01\nKonto registrieren / anmelden"])
        UC02(["UC-02\nSchlüsselidentität verwalten"])
        UC03(["UC-03\nRaum erstellen und verwalten"])
        UC04(["UC-04\nRaum betreten und Schlüssel beziehen"])
        UC05(["UC-05\nEchtzeitverbindung aufbauen"])
        UC06(["UC-06\nVerschlüsselte Nachricht senden"])
        UC07(["UC-07\nNachricht empfangen"])
        UC08(["UC-08\nHistorie und Offline-Nachrichten synchronisieren"])
        UC09(["UC-09\nOnline- und Offline-Status verwenden"])
        UC10(["UC-10\nIdentitäts- und Infrastrukturmanagement"])
    end

    user --- UC01
    user --- UC02
    user --- UC03
    user --- UC04
    user --- UC05
    user --- UC06
    user --- UC07
    user --- UC08
    user --- UC09
    admin --- UC10
    auth --- UC01
    auth --- UC05

    UC06 -. "<<include>>" .-> UC05
    UC07 -. "<<include>>" .-> UC05
    UC08 -. "bei Offline-Zustand" .-> UC01
```

Die Verbindung zu Supabase Auth bezeichnet eine technische Systemgrenze: Die Authentifizierung wird von einem externen Dienst ausgeführt. Sie führt keine dritte Benutzerrolle ein.

## 4. Fachliche Use Cases

### UC-01: Konto registrieren und anmelden

| Element | Beschreibung |
|---|---|
| Primärer Akteur | Nutzer |
| Unterstützendes System | Supabase Auth |
| Ziel | Eine gültige Identität und ein gültiges Zugriffstoken für die Chat-Anwendung erhalten. |
| Vorbedingung | Der Nutzer besitzt noch kein Konto oder verfügt bereits über gültige Zugangsdaten. |
| Ablauf | Der Nutzer registriert sich beziehungsweise meldet sich an. Supabase Auth verwaltet Passwort, Session und Token. Das Frontend erhält ein signiertes JWT und verwendet die darin enthaltene stabile Benutzer-ID. |
| Ergebnis | Der Nutzer ist authentifiziert; das Gateway kann das JWT serverseitig prüfen. |
| Anforderungen | FA-03, NFA-03 |

Ein eigener Dienst prüft keine Passwörter und liest keine Passwort-Hashes aus `auth.users`.

### UC-02: Schlüsselidentität verwalten

| Element | Beschreibung |
|---|---|
| Primärer Akteur | Nutzer |
| Ziel | Ein E2EE-Schlüsselpaar erzeugen und den öffentlichen Teil für andere berechtigte Nutzer verfügbar machen. |
| Vorbedingung | Der Nutzer ist angemeldet. |
| Ablauf | Der Client erzeugt die ECDH- und ECDSA-Schlüsselpaare über die Web Crypto API. Der private Schlüssel bleibt nicht exportierbar im Browser-Speicher. Nur öffentliche Schlüssel, Fingerprints und Versionen werden an das System übertragen. |
| Ergebnis | Andere Nutzer können den öffentlichen Schlüssel abrufen; der private Schlüssel verlässt das Gerät nicht. |
| Sonderfall | Nach Verlust oder Löschung des Browser-Speichers ist keine Wiederherstellung des alten privaten Schlüssels möglich. Der Nutzer registriert ein neues Schlüsselpaar. |
| Anforderungen | FA-04, FA-06, FA-07, NFA-01 |

### UC-03: Raum erstellen und verwalten

| Element | Beschreibung |
|---|---|
| Primärer Akteur | Nutzer |
| Ziel | Einen privaten oder Gruppenraum erstellen und dessen Mitgliedschaften verwalten. |
| Vorbedingung | Der Nutzer ist angemeldet. Für Änderungen an einem bestehenden Raum besitzt er die dafür erforderliche Berechtigung. |
| Ablauf | Der Nutzer legt einen Raum an, wählt den Raumtyp und fügt berechtigte Nutzer hinzu beziehungsweise entfernt sie gemäß dem Rollen- und Mitgliedschaftsmodell. Der Group & Room Service prüft die Berechtigungen und speichert Raum und Mitgliedschaften. |
| Ergebnis | Der Raum und seine gültigen Mitgliedschaften sind dauerhaft gespeichert. |
| Anforderungen | FA-05, NFA-09 |

### UC-04: Raum betreten und Schlüssel beziehen

| Element | Beschreibung |
|---|---|
| Primärer Akteur | Nutzer |
| Ziel | Als berechtigtes Mitglied die für den Raum benötigten öffentlichen Informationen und Schlüsselumschläge erhalten. |
| Vorbedingung | Der Nutzer ist authentifiziert und Mitglied des Raums. |
| Ablauf | Der Client fragt die Raumdaten, Mitgliedschaften und öffentlichen Schlüssel der berechtigten Teilnehmer ab. Für eine Nachricht erzeugt der Absender einen neuen AES-GCM-Schlüssel und verschlüsselt beziehungsweise verpackt ihn für die vorgesehenen Empfänger. |
| Ergebnis | Der Client besitzt die für die E2EE-Kommunikation erforderlichen öffentlichen Informationen; geheime Schlüssel bleiben lokal. |
| Anforderungen | FA-04, FA-05, FA-06, NFA-01 |

### UC-05: Echtzeitverbindung aufbauen

| Element | Beschreibung |
|---|---|
| Primärer Akteur | Nutzer |
| Unterstützende Komponenten | Traefik, Chat-Gateway, Redis |
| Ziel | Eine authentifizierte WebSocket-Verbindung für Echtzeitkommunikation aufbauen. |
| Vorbedingung | Der Nutzer besitzt ein gültiges Supabase-JWT. |
| Ablauf | Das Frontend sendet das JWT per HTTPS an `/api/ws-ticket`. Das Gateway validiert das Token, erzeugt ein zufälliges Einweg-Ticket mit 30 Sekunden TTL und speichert die Zuordnung in Redis. Das Frontend verwendet das Ticket genau einmal beim WebSocket-Handshake. |
| Ergebnis | Das Gateway ordnet die aktive Verbindung dem Nutzer zu; die Verbindung kann Nachrichten empfangen und senden. |
| Sonderfall | Ein fehlendes, manipuliertes, abgelaufenes oder bereits verwendetes Ticket führt zur Ablehnung. |
| Anforderungen | FA-01, FA-03, FA-11, NFA-02, NFA-03 |

### UC-06: Verschlüsselte Nachricht senden

| Element | Beschreibung |
|---|---|
| Primärer Akteur | Nutzer |
| Ziel | Eine verschlüsselte und signierte Nachricht an einen privaten oder Gruppenraum senden. |
| Vorbedingung | Der Nutzer ist authentifiziert, besitzt eine aktive Verbindung und ist Mitglied des Raums. |
| Ablauf | Der Client erzeugt den Client-Timestamp in Unix-Millisekunden, einen neuen AES-GCM-256-Schlüssel, IV und Ciphertext. Der AES-Schlüssel wird für die vorgesehenen Empfänger verschlüsselt beziehungsweise verpackt. Der Client signiert den definierten Nachrichteninhalt. Das Gateway prüft Identität, Mitgliedschaft, Format und Signatur und veröffentlicht die Nachricht am Topic-Exchange `chat_events`. |
| Ergebnis | Die Nachricht wird an `storage.queue` und `delivery.queue` verteilt. Nach erfolgreichem Datenbank-Commit erhält der Absender `server_ack`. |
| Fehlerfall | Nach höchstens drei erfolglosen Speicherverarbeitungen wird die Nachricht in `chat_dlq_storage` abgelegt. Eine falsche Persistenzbestätigung wird nicht erzeugt. |
| Anforderungen | FA-05, FA-06, FA-07, FA-08, FA-09, NFA-01, NFA-02 |

### UC-07: Nachricht empfangen

| Element | Beschreibung |
|---|---|
| Primärer Akteur | Nutzer |
| Unterstützende Komponenten | Delivery Service, Redis, Chat-Gateway |
| Ziel | Eine für den Nutzer bestimmte Nachricht live empfangen und lokal entschlüsseln. |
| Vorbedingung | Der Empfänger ist Mitglied des Zielraums und besitzt eine aktive WebSocket-Verbindung oder lädt die Nachricht später aus der Historie. |
| Ablauf | Der Delivery Service konsumiert `delivery.queue`, ermittelt die Gateway-Zuordnung des Empfängers in Redis und übergibt den verschlüsselten Payload über Redis Pub/Sub an das zuständige Gateway. Das Gateway sendet ihn über WebSocket. Der Client prüft die Signatur, entschlüsselt lokal und bestätigt die Zustellung mit `delivery_ack`. |
| Ergebnis | Der Empfänger sieht den Klartext ausschließlich auf seinem Client. Der Server verarbeitet und speichert nur verschlüsselte Daten. |
| Sonderfall | Es wird keine Lesebestätigung (`read_ack`) erzeugt oder gespeichert. |
| Anforderungen | FA-08, FA-10, FA-12, NFA-01, NFA-02 |

### UC-08: Historie und Offline-Nachrichten synchronisieren

| Element | Beschreibung |
|---|---|
| Primärer Akteur | Nutzer |
| Ziel | Verpasste oder ältere Nachrichten aus der dauerhaften Historie laden. |
| Vorbedingung | Der Nutzer ist authentifiziert und für den Raum berechtigt. |
| Ablauf | Nach einer Anmeldung oder bei einer Historienabfrage lädt der Client verschlüsselte Nachrichten inkrementell aus Supabase PostgreSQL. Die Nachrichten werden lokal geprüft, entschlüsselt und innerhalb des Raums nach dem unveränderten Client-Timestamp sortiert. Bei gleichen Zeitstempeln dient `messageId` als deterministischer Tie-Breaker. |
| Ergebnis | Der Nutzer erhält die verfügbare Historie, ohne dass Redis oder RabbitMQ die dauerhafte Quelle sein müssen. |
| Anforderungen | FA-09, FA-10, NFA-01, NFA-04, NFA-07 |

### UC-09: Online- und Offline-Status verwenden

| Element | Beschreibung |
|---|---|
| Primärer Akteur | Nutzer |
| Ziel | Die aktuelle Erreichbarkeit eines Nutzers für die Live-Zustellung berücksichtigen. |
| Vorbedingung | Der Nutzer besitzt eine aktive oder beendete WebSocket-Verbindung. |
| Ablauf | Das Gateway registriert beziehungsweise entfernt die Zuordnung `userId → gatewayId` in Redis. Der Delivery Service nutzt diese Information nur für die Live-Zustellung. Ist keine Zuordnung vorhanden, bleibt die Nachricht in PostgreSQL für die spätere Synchronisation erhalten. |
| Ergebnis | Online-Nutzer erhalten Nachrichten live; Offline-Nutzer können sie später aus der Historie laden. |
| Anforderungen | FA-10, FA-11, NFA-04 |

### UC-10: Identitäts- und Infrastrukturmanagement

| Element | Beschreibung |
|---|---|
| Primärer Akteur | Administrator |
| Ziel | Die für den PoC erforderliche Identitäts- und Infrastrukturkonfiguration verwalten. |
| Vorbedingung | Der Administrator ist über Supabase Auth authentifiziert und besitzt die Administratorberechtigung. |
| Umfang | Der Use Case umfasst ausschließlich administrative Aufgaben für Identitäten, Rollen, Zugänge und den Betrieb der vorgesehenen Infrastruktur. Die konkreten Bedienoberflächen und Einzelaktionen werden in der Betriebsdokumentation festgelegt. |
| Ausgeschlossen | Keine Inhaltsmoderation, kein Lesen von Nachrichtenklartexten, kein Zugriff auf private E2EE-Schlüssel und keine zusätzliche Moderatorrolle. |
| Anforderungen | FA-03, FA-12, FA-13, NFA-09 |

## 5. Beziehungen zwischen Use Cases

Die Beziehungen sind fachlich und nicht als direkte Aufrufkette zwischen den internen Microservices zu verstehen:

- **UC-01** stellt die Identität bereit, die für alle geschützten Nutzer-Use-Cases erforderlich ist.
- **UC-02** ist Voraussetzung für E2EE-Nachrichten in UC-06 und UC-07.
- **UC-03** und **UC-04** liefern die Mitgliedschafts- und Schlüsselgrundlage für UC-06.
- **UC-05** wird für die Live-Pfade von UC-06 und UC-07 verwendet.
- **UC-08** ist der dauerhafte Fallback für UC-07, wenn der Empfänger offline ist.
- **UC-09** optimiert die Live-Zustellung, ersetzt aber niemals die persistente Historie.

## 6. Ausdrückliche Abgrenzungen

Die folgenden Funktionen gehören nicht zum PoC und dürfen nicht aus den Use Cases abgeleitet werden:

- Moderation oder serverseitige Inhaltsprüfung;
- Einsicht des Administrators in Nachrichtenklartexte oder private Schlüssel;
- Lesebestätigungen (`read_ack`);
- Multi-Device-E2EE und Schlüsselwiederherstellung;
- Sprach- und Videoanrufe;
- Dateisynchronisation;
- vollständige Signal-Protokolleigenschaften wie Double Ratchet, Forward Secrecy und Post-Compromise Security;
- föderierte Server-zu-Server-Kommunikation.

## 7. Ableitung für weitere Diagramme

Die Use Cases bilden die fachliche Grundlage für die folgenden Diagramme:

| Diagramm | Aus dieser Seite abzuleiten |
|---|---|
| Klassendiagramm | `UserProfile`, `PublicKey`, `Room`, `Membership`, `Message`, `SystemAck` und deren Beziehungen |
| Sequenzdiagramm | Anmeldung und WebSocket-Ticket, Nachricht senden/speichern, Live-Zustellung und Offline-Synchronisation |
| Aktivitätsdiagramm | Validierung, Verschlüsselung, Routing, Persistenzbestätigung und Fehlerpfad |
| Anforderungsdiagramm | Zuordnung von UC-IDs zu `FA`, `NFA` und `AT` |

Die technischen Attribute des Klassendiagramms müssen mit der später synchronisierten [Datenhaltung](Datenhaltung) abgestimmt werden.


