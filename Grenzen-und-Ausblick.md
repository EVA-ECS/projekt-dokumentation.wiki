# Grenzen und Ausblick

[Zur Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home)

Die folgenden Punkte beschreiben überprüfbare Einschränkungen und sinnvolle nächste Nachweise. Sie sind keine Behauptung, dass alle denkbaren Erweiterungen für das Modul umgesetzt werden müssen. Der Kick-off fordert ausdrücklich eine erkennbare Dokumentation unfertiger oder eingeschränkter Teile (S. 14).

## Aktuelle Grenzen

| Bereich | Grenze | Praktische Folge |
| --- | --- | --- |
| Chat-Knoten | Nur ein Gateway im Standardaufbau; Verbindungsliste lokal | Das zentrale Muss-Ziel zweier unabhängig erreichbarer Chat-Knoten ist offen. |
| Routing | Delivery unterstützt Zuordnungen zu einzelnen Gateways; der Gateway-Lebenszyklus erzeugt und pflegt sie nicht vollständig | Vorbereitete Routinglogik ist keine durchgehend implementierte Mehrgateway-Lösung. |
| Startkonfiguration | Delivery benötigt abweichend von der vorhandenen Compose-Übergabe die tatsächlich gelesenen RabbitMQ-/Redis-Schlüssel | Ohne passende Konfiguration kann der Dienst Broker und Redis im Containerverbund nicht korrekt nutzen. |
| Datenbankaufbau | Migrationen sind vorhanden, vollständige Ausgangs-DDL und produktive Zugriffsregeln fehlen im Repository | Ein neues Supabase-Projekt lässt sich aus dem Quellcode allein nicht vollständig und nachweisbar gleichwertig herstellen. |
| Versionierung | Nicht alle Dienste beziehen Contracts auf dieselbe Art | Ein vollständiger Build setzt passende Projekt-/Paketversionen und gegebenenfalls Paketquellenzugriff voraus. |
| Zuverlässigkeit | Datenbank-Schreiben und Delivery-Send sind nicht atomar gekoppelt | Wiederholungen und ein Abstand zwischen gespeicherter Nachricht und Live-Signal müssen berücksichtigt werden. |
| Live-Zustellung | Redis Pub/Sub und WebSocket haben im aktuellen Protokoll keine Ende-zu-Ende-Empfangsquittung | Erfolgreiche interne Weiterleitung beweist weder Browserempfang noch Lesen. |
| Reihenfolge | Sortierung nach Zeitstempel und ID, parallele Verarbeitung möglich | Keine globale kausale Reihenfolge oder garantierte Zustellreihenfolge über alle Verarbeitungsschritte. |
| E2EE-Identität | Schlüssel liegt in einem Browserprofil; keine Wiederherstellung und kein Multi-Device-Verfahren | Browserdatenverlust oder ein Wechsel des Profils kann den Zugriff auf verschlüsselte Kommunikation verhindern. |
| Schlüsselvertrauen | Gegenstellen-Schlüssel stammen aus einem zentralen Verzeichnis | Keine unabhängige Identitätsprüfung oder Key-Transparency-Absicherung implementiert. |
| Transport und Betrieb | Lokaler HTTP/WS-Aufbau; Managementzugänge und Dienstzugänge erfordern bewusste Konfiguration | Keine dokumentierte Freigabe als gehärtete Internetbereitstellung. |
| Funktionsumfang | Private Einzelgespräche | Keine Gruppenräume, Dateianhänge, dauerhaften Lesequittungen oder eigene Wiederherstellungsoberflächen. |
| Nachweise | Frontend-Prüfungen ausgeführt; .NET-/Gesamtsystem- und Mehrknotenprüfungen hier nicht ausgeführt | Keine pauschale Aussage, alle Dienste oder alle ursprünglichen Ziele seien erfolgreich abgenommen. |
| Storage-Anwendungstest | Log-Assertions erwarten den früheren Worker-Pfad; der aktive Consumer erzeugt andere Meldungen | Vor einer aussagekräftigen Ausführung sind neben der Testumgebung auch die Assertions anzupassen. |

Details und Belege: [Systemarchitektur](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Systemarchitektur), [Konfiguration](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Konfiguration), [Datenhaltung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Datenhaltung), [Sicherheit und E2EE](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Sicherheit-und-E2EE), [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung).

## Priorität 1: Reproduzierbaren Gesamtstand herstellen und prüfen

Der erste sinnvolle Schritt ist ein geschlossener Erststart auf einer definierten Testumgebung. Dazu gehören ein einheitlicher Versionssatz, vollständige Variablennamen, passende Brokerzugänge, verfügbare Contracts-Abhängigkeiten und ein dokumentiertes Datenbankschema einschließlich Rollen und Policies. Die in [Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb) genannten Ergänzungen machen die bekannten Anforderungen sichtbar; sie ersetzen keinen tatsächlich protokollierten Start.

**Abnahmekriterium:** Eine weitere Person kann ausschließlich mit Dokumentation, freigegebenen Testzugängen und festgelegten Quellcodeständen den Dienstverbund aufbauen und den privaten Nachrichtenfluss nachvollziehen. Ein Protokoll nennt Umgebung, Versionen, Befehle, Ergebnis und bekannte Einschränkungen. Die lokalen .NET-Tests sind ergänzend auf einer Maschine mit passendem SDK auszuführen.

## Priorität 2: Das ursprüngliche Mehrknotenziel nachweisen

Eine konsistente Mehrgateway-Strategie muss festlegen, welcher Knoten eine Verbindung besitzt, wie diese Zuordnung erneuert wird, wie Verbindungen ersetzt werden und wie veraltete Einträge nach einem Ausfall behandelt werden. Dazu gehören passende Redis-Kanäle beziehungsweise eine bewusst gewählte gemeinsame Verteilungsstrategie und eine Startkonfiguration ohne konkurrierende feste Hostports oder Containernamen.

**Abnahmekriterium:** Mindestens zwei Gateways laufen gleichzeitig. Zwei Clients sind nachweisbar mit unterschiedlichen Instanzen verbunden. Private Nachrichten werden in beide Richtungen gespeichert und zugestellt. Die Zuordnung und der Weg durch die beteiligten Dienste sind anhand von Protokollen nachvollziehbar. Erst dieser Versuch belegt M-01 und den instanzübergreifenden Teil von M-02.

## Priorität 3: Teilausfälle systematisch untersuchen

Nach einem erfolgreichen Grundlauf lassen sich Gateway, Storage, Broker und Redis einzeln unterbrechen. Für jeden Versuch sind Zeitpunkt, betroffene Operationen, sichtbarer Clientzustand, gespeicherte Nachrichten und Verhalten nach Wiederaufnahme festzuhalten. Besonders relevant sind der Ausfall zwischen Datenbankschreiben und Delivery-Send sowie eine nicht beim Client eingegangene Publish-Antwort.

**Abnahmekriterium:** Das Protokoll unterscheidet neue, angenommene, gespeicherte, live weitergeleitete und nachträglich geladene Nachrichten. Es nennt beobachtete Verluste oder Duplikate und die Wiederherstellungszeit. Ein Anspruch auf störungsfreien Weiterbetrieb darf nur so weit reichen, wie der Versuch ihn stützt.

## Priorität 4: Nachweise und Betriebsqualität vervollständigen

Automatische Testausführung für alle Anwendungsrepositories, archivierte Testberichte und ein konsistentes Release-Paket reduzieren die Gefahr auseinanderlaufender Komponenten. Ergänzend sind strukturierte Korrelationsdaten anhand der Nachrichten-ID, ein dokumentierter Umgang mit Fehlerqueues und ein geprüftes Backup-/Restore-Verfahren hilfreich. Lasttests sollten zuerst ein klares Szenario mit Verbindungszahl, Nachrichtenrate, Laufzeit und Messgrößen festlegen.

Die im Repository vorhandene Coverage-Schwelle kann hierfür als internes Qualitätsziel weiterverwendet werden. Sie ersetzt weder sinnvolle Assertions noch Integrations- oder Ausfalltests.

## Mögliche spätere Erweiterungen

Ein transaktionales Outbox-Verfahren könnte die Kopplung von Speicherung und Weiterleitung robuster gestalten. Empfangsquittungen und dauerhafte Lesestatus würden zusätzliche fachliche Bestätigungen einführen. Eine sichere Schlüsselwiederherstellung, nachvollziehbare Schlüsselwechsel oder mehrere Geräte pro Benutzer erfordern ein erweitertes Sicherheitsprotokoll; sie lassen sich nicht allein durch Synchronisieren von UI-Zuständen ergänzen.

Gruppenchat, Dateianhänge und weitere Komfortfunktionen vergrößern den Umfang. Für den aktuellen Projektabschluss haben reproduzierbare Ausführung und der Abgleich mit den ursprünglichen Muss-Zielen Vorrang.
