# ECS – EVA Chat System

<img src="https://raw.githubusercontent.com/wiki/EVA-ECS/projekt-dokumentation/assets/ecs-logo.webp" alt="ECS – EVA Chat System" width="260">

**Projektdokumentation für das Mastermodul Entwicklung verteilter Anwendungen (WK2608)**  
**Stand: 5. Oktober 2026**

ECS ist ein webbasiertes Chat-System mit getrennten Diensten für den Zugang, die Benutzerverwaltung, die Speicherung und die Nachrichtenzustellung. Angemeldete Benutzer können private Gespräche führen und gespeicherte Nachrichten nachladen. Der Browser verschlüsselt den Nachrichteninhalt vor dem Versand; die Server verarbeiten den verschlüsselten Inhalt und die für die Weiterleitung benötigten Metadaten.

Das Projekt untersucht, wie sich Echtzeitkommunikation auf mehrere zusammenarbeitende Prozesse verteilen lässt. WebSockets verbinden die Browser mit dem Gateway. RabbitMQ entkoppelt die Verarbeitungsschritte, Redis unterstützt die Anwesenheitserkennung und die Live-Weiterleitung, Supabase übernimmt Authentifizierung und persistente Datenhaltung. Docker Compose beschreibt die lokale Infrastruktur.

## Ausgangspunkt und aktueller Umfang

Die ursprüngliche Idee war ein horizontal skalierbarer Chat mit mindestens zwei gleichartigen Chat-Knoten. Die aktuelle Umsetzung ergänzt diese Idee um private Gespräche, Benutzerkonten, verschlüsselte Nachrichten und einen persistenten Verlauf. Sie umfasst mehrere spezialisierte Dienste. Die mitgelieferte Startkonfiguration betreibt jedoch nur **eine Gateway-Instanz**. Mehrere Fachservices erfüllen für sich genommen noch nicht das ursprüngliche Ziel zweier unabhängig erreichbarer Chat-Knoten.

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

Das in der Projektskizze benannte Team besteht aus Robin Hahn (Projektleitung), Niklas-Laurent Gröschel, Siar Noorzai, Zein Salloumi und Fatlinda Islami. Das Modul wird in der bereitgestellten Kick-off-Unterlage von Prof. Dr. Thomas Farrenkopf vorgestellt.

Die Dokumentation folgt deren Schwerpunkten: Problemstellung, Vorgehen, Architektur, Tests, Ausführung, Zielerreichung und offene Punkte. Die Kick-off-Unterlage nennt außerdem einen Projektbericht im PDF-Format. Dieses Wiki bildet die Markdown-Grundlage; ein formaler PDF-Bericht und Präsentationsfolien sind eigene Abgabeartefakte.

**Grundlagen:** Projektskizze, S. 1–3; bereitgestellte Screenshots der Aufgabenstellung; Kick-off, S. 8–9, 14, 23 und 26. Alle Seitenangaben beziehen sich auf die PDF-Seiten ab 1; siehe [Quellen](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Quellen).
