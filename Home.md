# ECS – EVA Chat System

<img src="https://raw.githubusercontent.com/wiki/EVA-ECS/projekt-dokumentation/assets/ecs-logo.webp" alt="ECS – EVA Chat System" width="260">

**Projektdokumentation für das Mastermodul Entwicklung verteilter Anwendungen (WK2608)**  

ECS ist ein webbasiertes Chat-System mit getrennten Diensten für den Zugang, die Benutzerverwaltung, die Speicherung und die Nachrichtenzustellung. Angemeldete Benutzer können private Gespräche führen und gespeicherte Nachrichten nachladen. Der Browser verschlüsselt den Nachrichteninhalt vor dem Versand, die Server verarbeiten den verschlüsselten Inhalt und die für die Weiterleitung benötigten Metadaten.

Das Projekt untersucht, wie sich Echtzeitkommunikation auf mehrere zusammenarbeitende Prozesse verteilen lässt. WebSockets verbinden die Browser mit dem Gateway. RabbitMQ entkoppelt die Verarbeitungsschritte, Redis unterstützt die Anwesenheitserkennung und die Live-Weiterleitung, Supabase übernimmt Authentifizierung und persistente Datenhaltung. Docker Compose beschreibt die lokale Infrastruktur.

## Ausgangspunkt und aktueller Umfang

Die ursprüngliche Idee war ein horizontal skalierbarer Chat mit mindestens zwei gleichartigen Chat-Knoten. Die aktuelle Umsetzung ergänzt diese Idee um private Gespräche, Benutzerkonten, verschlüsselte Nachrichten und einen persistenten Verlauf. Seit dem **6. Oktober 2026** unterstützt die Anwendung den parallelen Betrieb mehrerer Gateway-, UserService-, Storage- und Delivery-Instanzen. Der [Docker-Compose-Aufruf für mehrere Instanzen](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb#6-mehrere-gateways-und-worker-starten) startet jeweils zwei Container dieser Dienste. Traefik bildet den gemeinsamen Einstieg für API- und WebSocket-Verbindungen und verteilt neue Verbindungen auf die Gateways. Delivery verteilt gespeicherte Chatnachrichten über einen gemeinsamen Redis-Pub/Sub-Kanal; jedes Gateway stellt Nachrichten an seine lokal verbundenen Empfänger zu. Redis, RabbitMQ und Traefik werden weiterhin jeweils als einzelne Instanz betrieben. Mehrknoten-, Last- und Ausfalltests sind getrennt vom Implementierungsnachweis zu protokollieren.

Die Dokumentation beschreibt den geprüften Quellcode und seine Konfiguration. Ein implementierter Verarbeitungspfad, ein erfolgreicher Unit-Test und ein nachgewiesener Betrieb des Gesamtsystems werden getrennt bewertet. Die konkreten Prüfergebnisse stehen unter [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung); Einschränkungen sind unter [Grenzen und Ausblick](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Grenzen-und-Ausblick) zusammengefasst.

## Orientierung

| Interesse | Einstieg |
| --- | --- |
| Aufgabenstellung und ursprüngliche Zusagen | [Projektidee und Ziele](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Projektidee-und-Ziele) |
| Fachlicher Umfang und überprüfbare Anwendungsfälle | [Anforderungen und Anwendungsfälle](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Anforderungen-und-Anwendungsfaelle) |
| Bedienung der Anwendung | [Benutzerhandbuch](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Benutzerhandbuch) |
| Komponenten und Ablauf einer Nachricht | [Systemarchitektur](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Systemarchitektur) |
| HTTP, WebSocket, Broker und Ereignisformate | [API und Kommunikation](https://github.com/EVA-ECS/projekt-dokumentation/wiki/API-und-Kommunikation) |
| Datenmodell, Historie und Nebenläufigkeit | [Datenhaltung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Datenhaltung) |
| Schlüssel, Verschlüsselung und Vertrauensgrenzen | [Sicherheit und E2EE](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Sicherheit-und-E2EE) |
| Auswahl der eingesetzten Technik | [Technologien und Entscheidungen](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Technologien-und-Entscheidungen) |
| Start, Voraussetzungen und Fehlersuche | [Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb), [Konfiguration](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Konfiguration) |
| Testaufbau und belegte Ergebnisse | [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung) |
| Fachlicher Bezug zum Mastermodul | [Verteilte Systeme im Projekt](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Verteilte-Systeme-im-Projekt) |
| Entwicklung, Zielabgleich und nächste Schritte | [Projektverlauf und Zielerreichung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Projektverlauf-und-Zielerreichung), [Grenzen und Ausblick](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Grenzen-und-Ausblick) |
| Unterlagen und dokumentierter Codezustand | [Quellen](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Quellen) |

## Team und Betreuung

Das in der Projektskizze benannte Team besteht aus Robin Hahn (Projektleitung), Niklas-Laurent Gröschel, Siar Noorzai, Zein Salloumi und Fatlinda Islami.

