# Anforderungsanalyse

## 1. Funktionale Anforderungen

### FR-01 Registrierung
Benutzer können sich mit E-Mail-Adresse und Passwort registrieren.

### FR-02 Anmeldung
Benutzer können sich anmelden und erhalten eine Auth-Session mit Access- und Refresh-Token.

### FR-03 Session-Erneuerung
Abgelaufene Access-Tokens können über den Refresh-Token erneuert werden.

### FR-04 Abmeldung
Authentifizierte Benutzer können ihre Session beenden.

### FR-05 Nutzerverzeichnis
Authentifizierte Benutzer können andere verfügbare Nutzer sehen.

### FR-06 E2EE-Schlüssel
Jeder Benutzer kann einen öffentlichen Schlüssel veröffentlichen und öffentliche Schlüssel anderer Benutzer abrufen.

### FR-07 Echtzeitverbindung
Ein authentifizierter Benutzer kann eine WebSocket-Verbindung zum Gateway aufbauen.

### FR-08 Private Nachricht
Ein Benutzer kann eine verschlüsselte private Nachricht an einen anderen Benutzer senden.

### FR-09 Nachrichtenpersistenz
Veröffentlichte Chat-Events werden durch den Storage-Service persistent gespeichert.

### FR-10 Live-Zustellung
Online-Empfänger erhalten Nachrichten über Redis/Gateway/WebSocket.

### FR-11 Chat-History
Ein Benutzer kann den Verlauf eines privaten Chats paginiert laden.

### FR-12 Presence
Aktive WebSocket-Verbindungen aktualisieren regelmäßig den Online-Status.

## 2. Nichtfunktionale Anforderungen

### NFR-01 Sicherheit
Authentifizierte Endpunkte müssen JWTs validieren. Private Chatnachrichten sollen ausschließlich auf den Endgeräten im Klartext vorliegen.

### NFR-02 Datenschutz
Datenbankzugriffe auf Benutzerinhalte müssen über RLS und Benutzerrechte abgesichert werden.

### NFR-03 Skalierbarkeit
Gateway-Instanzen sollen horizontal skalierbar sein. Redis dient zur gatewayübergreifenden Zustellung.

### NFR-04 Verfügbarkeit
Ausfälle einzelner Kommunikationspfade sollen nicht zwangsläufig das komplette System blockieren. Worker sind vom synchronen WebSocket-Request entkoppelt.

### NFR-05 Wartbarkeit
Die Services besitzen klar abgegrenzte Verantwortlichkeiten und eigene Tests.

### NFR-06 Testbarkeit
Kritische Komponenten müssen automatisiert auf Unit-, Integrations- oder E2E-Ebene geprüft werden können.

### NFR-07 Beobachtbarkeit
Services sollen Healthchecks und aussagekräftige Logs bereitstellen.

### NFR-08 Performance
Echtzeitnachrichten sollen ohne Polling über WebSocket zugestellt werden.

### NFR-09 Konsistenz privater Räume
Für ein Benutzerpaar darf nicht durch parallele erste Nachrichten mehrfach derselbe logische private Chatraum erzeugt werden.

## 3. Abgrenzung des aktuellen Stands

Der aktuelle Stand fokussiert private 1:1-Chats. Gruppenchat-Funktionalität ist nicht Teil des hier dokumentierten implementierten Kernflusses.

Ebenso ist die bestehende E2EE-Identität derzeit browsergebunden; vollständiges Multi-Device-Key-Management ist ein zukünftiger Erweiterungspunkt.
