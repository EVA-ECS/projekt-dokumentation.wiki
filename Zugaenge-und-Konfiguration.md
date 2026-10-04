# Zugänge und Konfiguration

| Variable / Einstellung | Verwendung | Veröffentlichbarer Inhalt |
|---|---|---|
| `SUPABASE_URL` | Basisadresse von Auth und REST | Platzhalter `https://<projekt-id>.supabase.co` |
| `SUPABASE_PUBLISHABLE_KEY` | vorgesehenes API-Projektkennzeichen bei Benutzerzugriff | Im Beispiel Platzhalter; keine Verwechslung mit Secret Key |
| `SUPABASE_SECRET_KEY` | privilegierte Backendzugriffe | ausschließlich Platzhalter |
| `GITHUB_USER`, `GITHUB_TOKEN` | Paket-Restore, soweit vom Build benötigt | Benutzer-/Tokenplatzhalter; Token nicht veröffentlichen |
| `RMQ_USER`, `RMQ_PASS` | Brokerbenutzer und konsistente Backend-Konfiguration | Platzhalter statt tatsächlicher Zugangsdaten |
| `RabbitMQ__Host` | .NET-Konfigurationsschlüssel für Brokerhost | im Compose-Netz `rabbitmq` |
| `Redis__ConnectionString` | Redis-Verbindung der .NET-Dienste | im Compose-Netz `redis:6379` |
| `Redis__PresenceKeyPrefix` | übereinstimmender Presence-Namensraum | `eva-chat:online:` |
| `EXPO_PUBLIC_GATEWAY_URL` | öffentliche Frontend-Buildadresse | lokaler Demo-Einstieg; niemals Backend-Secret |

Beispielstruktur einer lokal gehaltenen `.env`:

```dotenv
SUPABASE_URL=https://<projekt-id>.supabase.co
SUPABASE_PUBLISHABLE_KEY=<publishable-key>
SUPABASE_SECRET_KEY=<backend-secret>
GITHUB_USER=<paket-benutzer>
GITHUB_TOKEN=<paket-token>
RMQ_USER=<broker-benutzer>
RMQ_PASS=<broker-passwort>
```

Eine `.env.example` darf diese Variablen mit Platzhaltern erläutern. Tatsächliche Tokens, Passwörter und private Schlüssel gehören in lokale beziehungsweise verwaltete Secret-Ablagen. Ein `.gitignore` verhindert nur zukünftiges versehentliches Hinzufügen; es entfernt keine bereits veröffentlichten Werte aus der Historie. Bei belegter früherer Veröffentlichung müssen betroffene Zugangsdaten erneuert werden.

Die Beispielwerte sind keine fertig nutzbare Konfiguration. Zuständigkeit, Bezugsweg und Rechteumfang der Zugänge gehören in die interne Teamübergabe; Anmeldedaten und personenbezogene Prüfungskennungen gehören nicht in das öffentliche Wiki.

Belege: [C](Quellen#c), Backend-Konfiguration in [G](Quellen#g), [U](Quellen#u), [S](Quellen#s), [D](Quellen#d), Frontend-Build [F3](Quellen#f3).

---

[← Docker und Betriebsgrenzen](Dockerumgebung) · [Übersicht](Home) · [Testkonzept und Nachweisstand →](Testkonzept)
