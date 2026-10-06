# Projektverlauf und Zielerreichung

[Zur Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home)

## Nachvollziehbarer Entwicklungsverlauf

Die folgende Übersicht rekonstruiert wesentliche Schritte aus der Projektskizze und der sichtbaren Versionshistorie. Sie ist kein nachträglich erfundenes Sprint- oder Sitzungsprotokoll. Arbeitsstunden, individuelle Anteile, Meetingtermine und eine vollständige Aufgabenverteilung lassen sich daraus nicht zuverlässig bestimmen.

| Phase | Belegbarer Schwerpunkt | Ergebnis |
| --- | --- | --- |
| Projektskizze | Mehrere Chat-Knoten, Broker, WebSockets und Docker; Wiki als Dokumentationsform | Ursprüngliche Muss-/Kann-Ziele und typische Anwendung festgehalten. |
| August 2026 | Dienstgrundlagen, gemeinsame Nachrichtenverträge, Authentifizierung und Benutzerverzeichnis | Eigenständige Repositories für fachliche Dienste und Oberfläche; Anbindung an Supabase. |
| September 2026 | E2EE, privater Nachrichtenfluss, Speicherung, Delivery, Historie und Frontend-Integration | Konkreter Browserpfad für private, verschlüsselte Gespräche. |
| Ende September 2026 | Fehlerbehandlung, Konfiguration und Bedienungsdetails | Überarbeitung von Gateway-/Compose-Konfiguration und Chatoberfläche. |
| 4.–5. Oktober 2026 | Zentralisierte Unit-Tests und Coverage-Grenzen | Einheitliche Testeinstiege für die fünf Anwendungsrepositories; dokumentierte Berichte und Mindestwerte. |
| 6. Oktober 2026 | Mehrgateway-Betrieb und skalierbare Anwendungscontainer | Docker-Branch `Gateway` in `dev` übernommen; Traefik-Zugang, entfernte feste Containernamen/Hostport und Delivery-Broadcast auch ohne Presence. Gateway protokolliert Benutzerverbindungen mit Instanzkennung. |

Beispielhafte Versionsbelege: [Frontend und privater Verlauf](https://github.com/EVA-ECS/Frontend/commit/182cb23), [Storage für private Nachrichten](https://github.com/EVA-ECS/Storage-Service/commit/3e8872a), [Docker-Integration](https://github.com/EVA-ECS/Docker/commit/efe1c67), [aktuelle Frontend-Tests](https://github.com/EVA-ECS/Frontend/commit/997473027ca2ff89c09d1af6e23185716e34ae60). Die vollständigen Referenzstände stehen unter [Quellen](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Quellen).

## Zusammenarbeit und Projektstruktur

Die Skizze sieht GitHub zur Versionskontrolle, Discord für Absprachen und ein GitHub-Kanban-Board zur Aufgabenverwaltung vor. Die vorhandenen Repositories und ihre Commit-/Merge-Historie belegen gemeinsame versionierte Entwicklung. Eine Prüfung des tatsächlichen Boardverlaufs oder von Discord-Protokollen ist nicht Bestandteil dieses Dokumentationsstands.

Die Implementierung liegt in sieben Repositories: Frontend, Gateway, UserService, Storage-Service, Delivery-Service, Contracts und Docker. Gegenüber der ursprünglich beschriebenen zentralen Ablage erfordert dies einen gemeinsam dokumentierten Versionssatz und eine definierte lokale Verzeichnisstruktur. Schnittstellenänderungen betreffen häufig mehrere Repositories gleichzeitig; insbesondere müssen alle am Nachrichtenpfad beteiligten Dienste denselben aktiven Vertrag verstehen.

## Abgleich der ursprünglichen Ziele

| Ziel | Bewertung des aktuellen Stands | Begründung und noch fehlender Nachweis |
| --- | --- | --- |
| **M-01: zwei unabhängige WebSocket-Chat-Knoten** | **Implementiert; Laufzeitnachweis offen** | `--scale chat-gateway=2` startet zwei Gateways hinter Traefik; Redis-Broadcast erreicht die lokalen Verbindungstabellen. Zwei Clients auf unterschiedlichen Instanzen sind im Abnahmeprotokoll nachzuweisen. |
| **M-02: Broker-Kommunikation zwischen Knoten** | **Implementiert; Mehrknotennachweis offen** | RabbitMQ verbindet Gateway, Storage und Delivery; der gemeinsame Redis-Kanal verteilt gespeicherte Ereignisse an alle Gateways. Der Test über zwei verschiedene Chat-Knoten ist beschrieben, hier aber nicht ausgeführt. |
| **M-03: containerisierter lokaler Aufbau** | **Umgesetzt; vollständiger Erststartnachweis offen** | Dockerfiles und skalierbare Compose-Konfiguration liegen vor; Broker-/Redis-Verbindungswerte sind korrigiert. Supabase-Basisschema, Berechtigungen und private Paketabhängigkeit bleiben Voraussetzungen. |
| **K-01: Lastverteilung** | **Gateway-Verteilung implementiert; Messung offen** | Das Frontend adressiert Traefik auf Port 80; dieser verteilt Anfragen und neue WebSocket-Verbindungen auf Gateway-Instanzen. Ein Lasttest mit gemessener Verteilung und Durchsatz steht aus. |
| **K-02: persistenter Verlauf in verteilter Datenbank** | **Persistenz im Code umgesetzt; Verteilungsnachweis offen** | Supabase-Speicherung, Cursor-Verlauf und lokale Entschlüsselung sind vorhanden. Eine konkrete replizierte Datenbanktopologie ist nicht Teil der Projektkonfiguration. |
| **K-03: störungsfreier Weiterbetrieb nach Knotenausfall** | **Teilweise Mechanismen vorhanden, Ziel offen** | Weitere Gateways können neue Verbindungen übernehmen; betroffene Sockets brechen ab. Wiederverbindung und Nachladen existieren, aber ein erfolgreicher kontrollierter Failover-Nachweis liegt nicht vor. Infrastruktur und Host bleiben einzelne Ausfallpunkte. |

Diese Bewertung beschreibt den zum Dokumentationsdatum belegbaren Stand. Ein offenes Ziel ist nicht automatisch ein fehlender Quellcodebaustein; teilweise fehlen Konfiguration, Integration oder eine aussagekräftige Ausführung. Umgekehrt ist ein vorhandener Baustein noch kein ausreichender Nachweis des Gesamtziels.

Belege der Überarbeitung vom 6. Oktober: [Docker `dd6b375`](https://github.com/EVA-ECS/Docker/commit/dd6b37501d575c05d28460ce0bb6f084e88df6f9), [Gateway `31b3996`](https://github.com/EVA-ECS/Gateway/commit/31b3996fd328e4b64d0f27cbb4a39a00242e07ce), [Delivery `5960dca`](https://github.com/EVA-ECS/Delivery-Service/commit/5960dca083c9e13b9c7c7611fb291bb26e2501e0). Die [Betriebsanleitung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb#6-mehrere-gateways-und-worker-starten) enthält den Startaufruf und die Abnahmeschritte.

## Erweiterungen gegenüber der Skizze

Benutzerkonten, private Gespräche, E2EE und die Aufteilung in Storage und Delivery konkretisieren die ursprüngliche Idee erheblich. Die Verarbeitung folgt inzwischen dem Prinzip, zunächst zu speichern und anschließend die Live-Zustellung zu versuchen. Der globale Chatraum aus dem Anwendungsszenario wurde in der aktuellen Oberfläche nicht umgesetzt.

Die dokumentierte Funktionserweiterung ist von einer formalen Änderung der vereinbarten Projektziele zu unterscheiden. Aus dem Code oder der Skizze lässt sich keine Zustimmung zu einer geänderten Muss-Priorisierung ableiten.

## Qualitätssicherung im aktuellen Stand

Bei der Dokumentationserstellung wurden die Frontend-Prüfungen ausgeführt: **101 Tests in 12 Testsammlungen bestanden**, ebenso Typprüfung und Lint-Prüfung. Die Coverage-Grenzen wurden erfüllt. Für die .NET-Dienste ist der Testaufbau vorhanden und beschrieben; ohne verfügbares SDK wurden ihre Tests in dieser Umgebung nicht ausgeführt. Ein Gesamtsystem-, Mehrknoten- oder Ausfalltest wurde hier nicht durchgeführt.

Die genaue Umgebung, Befehle, Messwerte und Aussagegrenzen stehen unter [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung). Eine Coverage-Schwelle von 80 Prozent ist im Projekt konfiguriert; sie wird nicht als Vorgabe aus dem Kick-off ausgegeben.

## Rückblick auf die technische Vorgehensweise

Aus der Umsetzung lassen sich drei fachliche Erkenntnisse ableiten. Erstens erleichtert ein gemeinsamer Nachrichtenvertrag die Zusammenarbeit zwischen Diensten, erfordert aber koordinierte Versionen. Zweitens schafft asynchrone Verarbeitung mehr Zwischenzustände: veröffentlicht, gespeichert und beim Benutzer angekommen sind verschiedene Ereignisse. Drittens hilft getrennte Zuständigkeit bei der Strukturierung, erhöht jedoch den Aufwand für Konfiguration, Fehlersuche und Integration.

Diese Punkte sind aus dem System abgeleitete Reflexionen. Individuelle Lernerfahrungen des Teams und konkrete organisatorische Schwierigkeiten sind ohne zusätzliche Aufzeichnungen nicht als historische Tatsachen dokumentiert.

## Vorbereitung der Demonstration

Eine kompakte Demonstration sollte zuerst den tatsächlich umgesetzten privaten Chat zeigen: zwei unterschiedliche Konten in getrennten Browserprofilen, Anmeldung, initialisierte Schlüssel, Nachrichtenaustausch und Nachladen nach einem Seitenreload. Die Browserprofile müssen für den jeweiligen Account erhalten bleiben, damit die lokalen Schlüssel verfügbar sind.

Danach lässt sich der Verarbeitungsfluss anhand von Architektur, Queue-Zustand und gespeichertem verschlüsseltem Inhalt erläutern. Ein nachgelagerter kontrollierter Unterbrechungsversuch gehört in eine geeignete Testumgebung und benötigt ein Protokoll. Eine solche Vorführung darf nicht als bereits erfolgreicher Mehrknoten-Failover angekündigt werden.

Die nächsten fachlichen und betrieblichen Arbeiten sind unter [Grenzen und Ausblick](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Grenzen-und-Ausblick) priorisiert. Die Struktur entspricht den Schwerpunkten des Kick-off für Überblick, Vorgehen, Ergebnisse und offene Punkte (S. 26 und 34–39).
