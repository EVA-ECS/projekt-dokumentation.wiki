# Datenhaltung

## 1. Aufteilung

EVA unterscheidet zwischen dauerhaften und flüchtigen Daten.

| Typ | System | Beispiele |
|---|---|---|
| persistent | Supabase/PostgreSQL | Profile, Räume, Raum-Mitglieder, Nachrichten, Public Keys |
| flüchtig | Redis | Presence, Gateway-Zuordnung, Delivery-Pub/Sub |
| asynchron / transient | RabbitMQ | Chat- und Delivery-Events |
| lokal | IndexedDB | privater E2EE-Schlüssel |

## 2. Nachrichten

Private Nachrichten werden verschlüsselt gespeichert. Der Storage-Service bildet die Event-Felder wie folgt ab:

- `SenderId` → `sender_id`
- `TargetId` → `receiver_id`
- privater Chatraum → `room_id`
- verschlüsselter Inhalt → Nachrichteninhalt/Ciphertext

## 3. Receiver-ID-Migration

Für private Nachrichten wurde `messages.receiver_id` ergänzt. Die Einführung besteht aus mehreren Schritten:

1. `20260905_add_receiver_id.sql`
2. Storage-Code deployen
3. `20260906_require_receiver_id_for_new_messages.sql`
4. `20260911_get_or_create_private_room.sql`

Die Migrationen werden **nicht automatisch** beim Start des Storage-Service ausgeführt.

## 4. Private Räume

Die PostgreSQL-Funktion

```text
public.get_or_create_private_room(p_sender_id uuid, p_target_id uuid)
```

liefert für zwei Benutzer genau einen privaten Raum.

Sie verwendet einen transaktionalen Advisory Lock auf das sortierte Benutzerpaar. Dadurch führen gleichzeitig eintreffende erste Nachrichten von A → B und B → A nicht zu zwei unterschiedlichen Räumen.

Die Funktion ist `SECURITY DEFINER` und nur für `service_role` freigegeben.

## 5. Chat-History

Private History muss beide Kommunikationsrichtungen berücksichtigen:

```sql
WHERE room_id = @room_id
  AND ((sender_id = @current_user AND receiver_id = @other_user)
    OR (sender_id = @other_user AND receiver_id = @current_user))
ORDER BY created_at, id
```

Zusätzlich muss RLS sicherstellen, dass nur berechtigte Benutzer auf die Daten zugreifen können.

## 6. Altbestand

Alte Nachrichten werden nicht automatisch mit geratenen Empfänger-IDs versehen. Für mögliche Backfills existiert ein separater, bewusst manueller Prüfprozess.

Das ist wichtig, weil eine aktuelle Raum-Mitgliedschaft nicht zwingend beweist, wer zum ursprünglichen Nachrichtenzeitpunkt Empfänger war.

## 7. Redis-Daten

Redis enthält keine dauerhafte Chat-History. Presence- und Routing-Daten dürfen verloren gehen und werden durch neue Verbindungen bzw. Heartbeats wieder aufgebaut.
