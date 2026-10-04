# Offene Punkte und Empfehlungen

Diese Liste beschreibt nächste Arbeiten, keine bereits ausgeführten Codekorrekturen. Sie aktualisiert den Kollegenentwurf vom 03.10.2026: UserService-Tests, Storage-Consumer-Tests, Jest und Coverage sind inzwischen vorhanden. Diese Punkte werden deshalb nicht erneut als fehlende Implementierung geführt.

## Vor dem nächsten belastbaren Gesamtnachweis

| Priorität | Arbeit | Abschlusskriterium |
|---|---|---|
| 1 | Ursprüngliche Muss-Ziele M1/M2 klären | Zwei eindeutig unterschiedliche Chatknoten mit je einem Client und Kommunikation in beide Richtungen belegt, oder ausdrücklich dokumentierte Umfangsänderung |
| 1 | Delivery-Konfiguration abgleichen | Richtige Containerhosts, Credentials, Presence-Präfix und Kanal; realer Live-Pfad funktioniert |
| 1 | Storage-Paketbezug reproduzierbar machen | `npm test` startet auf einem frischen, berechtigten Checkout und erzeugt neue Test-/Coverage-Berichte |
| 1 | Datenbankvoraussetzungen sichern | Basisschema, Profilanlage, Migrationen und RLS nachvollziehbar; Raum-RPC vor Storage-Start vorhanden |
| 1 | Integration und Browser-E2E tatsächlich ausführen | Versand, Speicherung, Anzeige, Reload und Zugriffsschutz mit echten Testdiensten protokolliert |
| 2 | Gemeinsamen Abgabestand festhalten | Repo-Commits/Tags, Compose, Wiki und Testberichte beziehen sich auf denselben Stand |
| 2 | Alte Queues und Konfigurationsreste prüfen | Punkt-/Unterstrich-Queues und ungenutzte Ticketroute sind erklärt oder kontrolliert bereinigt; keine unbesehenen Datenlöschungen |
| 2 | Unit-Tests in CI einbinden | Sechs Testbefehle mit reproduzierbarem Restore und abrufbaren Reports |

### Warum der Mehrknotenfall gesondert ist

Zwei Browser am selben Gateway erfüllen das ursprüngliche Zwei-Knoten-Ziel nicht. Ein eigener Aufbau muss die Instanzzuordnung belegen. Der gemeinsame Redis-Kanal könnte als Ansatz für einen begrenzten Mehrinstanzversuch untersucht werden; daraus wird vorab keine funktionierende Lösung abgeleitet. Die gezielte `gateway_for_user`-Routingvariante ist im Gateway nicht vollständig umgesetzt.

### Warum vorhandene E2E-Dateien noch Arbeit bedeuten

Der Playwright-Test erwartet eine eigene Umgebung mit passenden Ports und Containern. Er kann Testkonten und Daten verändern und Testcontainer pausieren. Er darf nur gegen die dafür vorgesehene Testumgebung laufen. Der ältere .NET-Anwendungstest enthält Erwartungen an frühere Formate. Erst Anpassung, Ausführung und Protokoll machen daraus einen aktuellen Nachweis; ein Skip zählt nicht als Erfolg.

## Sinnvolle spätere Erweiterungen

- Last-/Ausfalltests und ein präziseres Monitoring.
- Eine transaktionale Outbox und gegebenenfalls ein durchgängiges Bestätigungsprotokoll.
- Schlüsselwiederherstellung und Multi-Device, danach gegebenenfalls Gruppenfunktionen.

Diese Erweiterungen sind von den offenen ursprünglichen Muss-Zielen zu trennen. Eine produktive Hochverfügbarkeitsplattform, neue Kryptografieprotokolle oder zusätzliche Orchestrierungswerkzeuge werden nicht allein für eine vollständigere Dokumentation benötigt.

## Kurzer Prüfplan für einen künftigen Systemlauf

1. Versionsstand und Testumgebung ohne Geheimwerte festhalten.
2. Dienste mit abgestimmter Konfiguration starten und tatsächliche Consumer prüfen.
3. A und B in getrennten persistenten Browserprofilen anmelden, in beide Richtungen senden und History nach Reload prüfen.
4. Mit Konto C den Zugriff auf A/B über Gateway und direkte Datenbank-API prüfen.
5. Einen definierten Ausfall und Wiederanlauf beobachten; `published` nicht mit Empfang verwechseln.
6. M1/M2 mit nachweislich verschiedenen Chatknoten separat prüfen.

Ergebnis pro Fall als bestanden, fehlgeschlagen, übersprungen oder nicht ausgeführt festhalten. Bisher wurden diese Systemläufe im Rahmen des dokumentierten Testkonzepts nicht durchgeführt. Die offene Abnahmematrix steht auf [Testkonzept](Testkonzept).

---

[← Fazit und Ausblick](Fazit-und-Ausblick) · [Übersicht](Home) · [Architekturentscheidungen →](Architekturentscheidungen-und-Vorlesungsbezug)
