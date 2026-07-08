# Echtzeit-Chat-System

Willkommen im Projekt-Wiki!

Dieses Wiki dokumentiert die Planung, Konzeption, Entwicklung und Umsetzung unseres Projekts zur Entwicklung eines **ausfallsicheren und skalierbaren Echtzeit-Chat-Systems**. Es dient als zentrale Dokumentation für die verwendeten Technologien, Architekturentscheidungen, Anforderungen sowie den Entwicklungs- und Testprozess.

## Projektziel

Ziel dieses Projekts ist die Entwicklung eines ausfallsicheren und skalierbaren Echtzeit-Chat-Systems. Herkömmliche Client-Server-Architekturen besitzen häufig einen zentralen Server, der sowohl einen Engpass als auch einen **Single Point of Failure** darstellt. Fällt dieser Server aus, ist das gesamte System nicht mehr verfügbar.

Um dieses Problem zu lösen, wird das Chat-System als **verteiltes Netzwerk mehrerer identischer Serverinstanzen (Knoten)** realisiert. Die Synchronisation des Systemzustands und der Chat-Nachrichten zwischen den einzelnen Instanzen erfolgt mithilfe des **Publish-Subscribe-Musters** über einen zentralen Message Broker (z. B. Redis, RabbitMQ oder Kafka).

Die Clients verbinden sich über **WebSockets** mit einer beliebigen Serverinstanz und können unabhängig davon in Echtzeit mit allen anderen verbundenen Clients kommunizieren. Dadurch wird eine hohe Verfügbarkeit, bessere Lastverteilung und eine einfache horizontale Skalierbarkeit des Systems erreicht.


## Inhaltsverzeichnis
- [Literaturrecherche](Literaturrecherche)
- [Technologien und Programmiersprachen](Technologien-und-programmiersprachen)
- [Anforderungsanalyse](Anforderungsanalyse)
- [UML- und Anforderungsdiagramme](UML‐-und-Anforderungsdiagramme)
- [Systemarchitektur](Systemarchitektur)
- [Datenhaltung](Datenhaltung)
- [Use-Case-Diagramm](Use‐Case‐Diagramm)
- [Testkonzept](Testkonzept)
- [Dockerumgebung](Dockerumgebung)
- [Quellen](Quellen)

# Aufgabenverteilung

| Thema | Bearbeiter |
|--------|------------|
| Literaturrecherche | Linda |
| Technologien und Programmiersprachen | Linda |
| Anforderungsanalyse | Siar |
| UML- und Anforderungsdiagramme | Siar |
| Systemarchitektur & Datenflüsse | Robin |
| Datenhaltung | Zein |
| Use-Case-Diagramm | Niklas |
| Testkonzept (≥80 % Coverage, TDD) | Robin |
| Dockerumgebung | Robin |