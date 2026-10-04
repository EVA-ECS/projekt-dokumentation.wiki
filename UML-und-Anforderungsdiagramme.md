# UML- und Anforderungsdiagramme

Die Komponentenübersicht steht in [Systemarchitektur](Systemarchitektur); die fachliche Use-Case-Übersicht in [Use Case Diagramm](Use-Case-Diagramm). Die folgenden Diagramme ergänzen Dynamik, Zustand und den aktiven Datenvertrag. Sie beschreiben den Codepfad unter funktionierender Konfiguration, keinen bereits nachgewiesenen Gesamtlauf.

## Anmeldung

```mermaid
sequenceDiagram
  actor B as Benutzer
  participant F as Frontend
  participant G as Gateway / YARP
  participant U as UserService
  participant A as Supabase Auth
  B->>F: Zugangsdaten eingeben
  F->>G: POST /api/auth/login
  G->>U: Request weiterleiten
  U->>A: Auth-Anfrage
  alt Anmeldung gültig
    A-->>U: Access- und Refresh-Token
    U-->>G: Session
    G-->>F: Session
    F->>F: Lokal verwalten, E2EE-Identität laden
  else Anmeldung abgelehnt
    A-->>U: Fehler
    U-->>G: API-Fehler
    G-->>F: Fehler
    F-->>B: Verständliche Rückmeldung
  end
```

## Speicherung vor Live-Zustellung

Das zentrale Sequenzdiagramm steht auf [Nachrichtenfluss](Nachrichtenfluss#ablaufdiagramm). Es wird dort gepflegt, damit verschiedene Diagrammseiten nicht voneinander abweichen.

## Zustände im Frontend

```mermaid
stateDiagram-v2
  [*] --> sending: lokaler Sendewunsch
  sending --> published: Gateway antwortet published
  sending --> unconfirmed: Fehler, Timeout oder Verbindungsabbruch
  published --> stored: in History wiedergefunden
  unconfirmed --> stored: später in History wiedergefunden
  unconfirmed --> published: verspätete korrelierte Publish-Antwort
```

Das Modell zeigt eigene gesendete Nachrichten. Eingehende Chat-Events werden im regulären Storage-vor-Delivery-Pfad direkt als `stored` eingeordnet. `stored` bedeutet nicht gelesen; es gibt keinen Übergang zu einem implementierten `read`- oder `delivered`-Status. Duplikate sollen einen bereits höheren Status nicht zurücksetzen.

## Aktiver Vertrag und Persistenzabbildung

```mermaid
classDiagram
  class ChatMessageEvent {
    string MessageId
    string SenderId
    string TargetId
    string Ciphertext
    DateTime Timestamp
  }
  class StoredMessage {
    Guid id
    Guid room_id
    Guid sender_id
    Guid receiver_id
    string content
    DateTimeOffset created_at
  }
  class PrivateRoom {
    Guid id
    bool is_group
  }
  class RoomMember {
    Guid room_id
    Guid user_id
  }
  ChatMessageEvent ..> StoredMessage : Storage bildet ab
  PrivateRoom "1" --> "0..*" StoredMessage : enthält
  PrivateRoom "1" --> "2" RoomMember : aktiver privater Chat
```

`PrivateRoom` und `RoomMember` sind hier konzeptionelle Datenobjekte, keine behaupteten gleichnamigen C#-Klassen. Die Darstellung ist auf den privaten Chat beschränkt und kein vollständiges Datenbankschema. Der alternative Contract `ChatMessagePublishedEvent` wird nicht als aktiver Nachrichtenvertrag eingezeichnet.

## Rückverfolgbarkeit

| Modell | Anforderungen | Abnahme |
|---|---|---|
| Anmeldung | FR-01 bis FR-04, NFR-01 | AT-01, AT-02 |
| Nachrichtenfolge | FR-08 bis FR-10 | AT-05, AT-06, AT-09, AT-10 |
| Frontendzustände | FR-08, FR-11, NFR-04 | AT-06, AT-07, AT-10 |
| Vertrag / Datenhaltung | FR-09, FR-11, NFR-02, NFR-09 | AT-07 bis AT-09 |
| Zwei-Knoten-Ziel aus der Skizze | M1, M2 | AT-12; nicht durch das Ein-Gateway-Diagramm nachgewiesen |

Belege: [G](Quellen#g), [S](Quellen#s), [D](Quellen#d), [F](Quellen#f), [K](Quellen#k).

---

[← Architekturentscheidungen](Architekturentscheidungen-und-Vorlesungsbezug) · [Übersicht](Home) · [Quellen und Versionsstand →](Quellen)
