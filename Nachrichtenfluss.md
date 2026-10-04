# Nachrichtenfluss und Kommunikation zwischen den Services

Diese Seite folgt einer privaten Nachricht von Alice zu Bob. Sie beschreibt den implementierten Ablauf unter funktionierender Konfiguration; ein vollständiger Integrations- oder End-to-End-Lauf wurde nicht durchgeführt.

## Schritt für Schritt

1. **Frontend:** Alice wählt Bob aus. Der Browser verschlüsselt den Text mit der vorhandenen E2EE-Identität.
2. **Gateway:** Es übernimmt Alice aus der authentifizierten Identität, prüft den Payload und erzeugt Nachrichten-ID und UTC-Zeitstempel.
3. **RabbitMQ:** Das Gateway veröffentlicht das `ChatMessageEvent`. Nach erfolgreichem Publish antwortet es mit `published`.
4. **Storage:** Der Consumer von `storage_queue` ermittelt den privaten Raum und speichert das verschlüsselte Event in Supabase/PostgreSQL.
5. **Weitergabe:** Erst nach erfolgreicher Speicherung sendet Storage an `delivery_queue`.
6. **Delivery und Redis:** Delivery prüft die Erreichbarkeit und veröffentlicht auf dem im MVP gemeinsamen Kanal `gateway:delivery`.
7. **Gateway und Empfänger:** Das Gateway sendet an Bobs lokale WebSocket-Verbindung. Bobs Browser prüft die Teilnehmer und entschlüsselt den Inhalt.

## Ablaufdiagramm

```mermaid
sequenceDiagram
  participant A as Browser A
  participant G as Gateway
  participant Q as RabbitMQ
  participant S as Storage
  participant DB as Supabase / PostgreSQL
  participant D as Delivery
  participant R as Redis
  participant B as Browser B
  A->>A: E2EE-Envelope erzeugen
  A->>G: WebSocket-Sendewunsch
  G->>G: Identität / Struktur prüfen, ID + UTC-Zeit erzeugen
  G->>Q: Publish ChatMessageEvent
  G-->>A: published nach erfolgreichem Publish
  Q->>S: storage_queue
  S->>DB: privaten Raum per RPC ermitteln
  DB-->>S: room_id
  S->>DB: Nachricht nach ID speichern
  alt Speicherung erfolgreich
    DB-->>S: Erfolg
    S->>Q: Send an delivery_queue
    Q->>D: Event konsumieren
    D->>R: Presence prüfen
    alt Empfänger online erkannt
      D->>R: Publish gateway:delivery
      R->>G: Zustellevent
      G->>B: an lokale Zielverbindung senden
      B->>B: Teilnehmer prüfen und entschlüsseln
    else Empfänger offline / kein Subscriber
      Note over D,B: Kein Live-Nachlieferpuffer; History bleibt Nachladeweg
    end
  else Speicherung fehlgeschlagen
    DB-->>S: Fehler
    Note over S,Q: begrenzte Consumer-Wiederholung, danach Fehlerbehandlung
  end
```

Das Diagramm verwendet ein Gateway, passend zum Standard-Compose. Aus der graphischen Reihenfolge der Publish-Antwort folgt keine Garantie, dass andere Prozesse währenddessen noch nicht weiterarbeiten; garantiert ist nur, dass diese Antwort selbst keinen Storage-Abschluss abwartet.

## Was die Statuswerte bedeuten

| Status im Frontend | Aussage |
|---|---|
| `sending` | Sendeversuch läuft |
| `published` | Gateway-Publish war erfolgreich; keine Aussage über Speicherung oder Lesen |
| `stored` | Eigene Nachricht in der History wiedergefunden oder eingehendes Event aus dem regulären Storage-vor-Delivery-Pfad |
| `unconfirmed` | Wegen Fehler, Timeout oder Abbruch ist der Versand nicht bestätigt; das ist kein sicherer Beweis, dass nichts verarbeitet wurde |

Ein Offline-Empfänger erhält aus Redis Pub/Sub keine dauerhafte Nachliefergarantie. Gespeicherte Nachrichten können später über die History geladen werden. Ein eigenes durchgängiges `delivered`- oder `read`-Quittungsprotokoll ist nicht implementiert.

Die Nachrichtenfelder stehen auf [API und Kommunikation](API-und-Kommunikation), die Transaktionsgrenzen auf [Datenhaltung](Datenhaltung), die zugehörigen Tests auf [Testkonzept](Testkonzept). Belege: [G2](Quellen#g2), [G3](Quellen#g3), [S1](Quellen#s1), [S2](Quellen#s2), [D2](Quellen#d2), [F2](Quellen#f2).

---

[← Technologien](Technologien-und-Programmiersprachen) · [Übersicht](Home) · [API und Kommunikation →](API-und-Kommunikation)
