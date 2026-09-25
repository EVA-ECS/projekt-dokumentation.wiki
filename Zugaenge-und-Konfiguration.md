# Zugänge und Konfiguration

## Supabase

Projekt-Dashboard:

`https://supabase.com/dashboard/project/svjwdxhozkulzgxxyzce`

Projekt-URL:

`https://svjwdxhozkulzgxxyzce.supabase.co`

## Sicherheitsregel

**Passwörter, Secret Keys und Tokens werden nicht im GitHub-Wiki gespeichert.**

Das gilt insbesondere für:

- Supabase-Login-Passwort
- `SUPABASE_SECRET_KEY`
- GitHub Personal Access Token
- RabbitMQ-Passwörter außerhalb lokaler Entwicklungsdefaults

Solche Werte gehören in einen Passwortmanager, lokale `.env`-Dateien oder Secret Stores.

## Beispiel `.env`

```env
SUPABASE_URL=https://svjwdxhozkulzgxxyzce.supabase.co
SUPABASE_PUBLISHABLE_KEY=<publishable-key>
SUPABASE_SECRET_KEY=<server-secret>
GITHUB_USER=<username>
GITHUB_TOKEN=<personal-access-token>
RMQ_USER=admin
RMQ_PASS=<password>
```

## Frontend

Das Frontend nutzt beim Docker-Build beispielsweise:

```env
EXPO_PUBLIC_GATEWAY_URL=http://localhost:8082
```

Außerhalb von Docker kann die URL entsprechend angepasst werden.

## Geheimnisse in Git vermeiden

Empfohlene Dateien:

```text
.env
.env.local
```

Diese müssen über `.gitignore` ausgeschlossen sein. Stattdessen kann eine `.env.example` ohne reale Secrets committed werden.
