# Probleme bei der Umsetzung

## 1. Gemeinsame Contracts und NuGet

Mehrere Services verwenden gemeinsame Chat-Contracts. Dabei traten Build- und Authentifizierungsprobleme mit GitHub Packages bzw. NuGet auf.

Wichtig ist eine konsistente Strategie:

- entweder gemeinsames Projekt per `ProjectReference`
- oder versioniertes internes NuGet-Paket

Der aktuelle Stand ist noch nicht vollständig einheitlich: Gateway und Delivery referenzieren ein gemeinsames Projekt, während Storage `EVA_ECS.Chat.Contracts` als Paket verwendet.

## 2. Docker-Build-Kontexte

Services mit ProjectReferences benötigen einen Build-Kontext, der auch das Contracts-Verzeichnis enthält. Falsche Build-Kontexte führen zu Restore- oder Publish-Fehlern.

## 3. Supabase-Konfiguration

Mehrere Services benötigen unterschiedliche Supabase-Werte:

- URL
- Publishable Key
- serverseitiger Secret-/Service-Key

Fehlende oder falsch benannte Umgebungsvariablen führen bereits beim Start zu Fehlern.

## 4. JWT-Validierung

Die JWT-Prüfung wurde so aufgebaut, dass der Gateway die Supabase Authority und JWKS verwendet. Hardcodierte JWT-Secrets sind dadurch für die normale Tokenprüfung nicht erforderlich.

## 5. Swagger

Swagger steht nur im Development-Modus zur Verfügung. Bei falschem Port oder falschem `ASPNETCORE_ENVIRONMENT` erscheint `/swagger` deshalb nicht.

## 6. WebSocket und Session

Der aktuelle Connection Registry-Ansatz verwaltet pro Benutzer eine aktive Verbindung. Eine neue Verbindung kann eine vorherige Verbindung desselben Benutzers ersetzen. Das Frontend behandelt den speziellen Close-Code `4001` entsprechend.

## 7. E2EE und mehrere Geräte

Da der private Schlüssel lokal gespeichert wird, kann ein neuer Browser nicht automatisch auf alte verschlüsselte Nachrichten zugreifen. Das ist sicherheitstechnisch beabsichtigt, erfordert aber für Multi-Device-Nutzung ein späteres Key-Recovery-/Device-Management-Konzept.

## 8. Nachrichtenstatus

`published` bedeutet lediglich, dass das Gateway an RabbitMQ publiziert hat. Ein echtes Ende-zu-Ende-Zustellmodell mit Zuständen wie `stored`, `delivered` und `read` ist davon zu unterscheiden.

## 9. Datenbankmigrationen

Die Migrationen werden bewusst nicht automatisch ausgeführt. Das verhindert überraschende produktive Schemaänderungen, erfordert aber eine dokumentierte Deployment-Reihenfolge.
