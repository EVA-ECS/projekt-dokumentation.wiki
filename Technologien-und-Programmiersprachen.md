# Technologien und Programmiersprachen

Ziel der Technologieanalyse

Für die Umsetzung des verteilten Chat-Systems werden die eingesetzten Technologien und Programmiersprachen nicht nur nach persönlicher Präferenz ausgewählt. Entscheidend sind die Anforderungen der geplanten Systemarchitektur:

bidirektionale Echtzeitkommunikation über WebSockets,
horizontale Skalierung mehrerer Gateway- und Worker-Instanzen,
asynchrone und zuverlässige Nachrichtenverarbeitung,
persistente Speicherung von Benutzern, Räumen und Nachrichten,
zustandsbehaftetes Session-Management,
Ende-zu-Ende-Verschlüsselung auf dem Client,
möglichst geringer Entwicklungs- und Wartungsaufwand.

Die Architektur sieht vor, dass private Schlüssel und Klartextnachrichten das Endgerät nicht verlassen. Das Frontend übernimmt daher die Verschlüsselung und Signierung, während Gateway, Message Broker, Worker und Datenbank ausschließlich verschlüsselte Nachrichten verarbeiten.

## Verwendete Technologien

| Technologie | Zweck | Begründung |
|--------------|-------|------------|
|Node.js| Laufzeitumgebung für Gateway und Backend-Services| Node.js eignet sich für netzwerk- und I/O-orientierte Anwendungen. Die Services warten überwiegend auf WebSocket-Nachrichten, HTTP-Anfragen, RabbitMQ, Redis oder PostgreSQL. Außerdem stehen passende Bibliotheken für alle benötigten Komponenten zur Verfügung| |
| Express| HTTP-API des Chat-Gateways und weiterer Services| Express ist ein schlankes Node.js-Webframework für HTTP-Routing und Middleware. Es lässt sich einfach mit einem HTTP-Server und einer WebSocket-Implementierung kombinieren.|
| | | |
| | | | 
| | | | 
| | | |




## Programmiersprachen

| Sprache | Einsatzgebiet | Begründung |
|----------|---------------|------------|
| | | |
| | | |

## Fazit
Kurze Zusammenfassung, warum diese Technologien gewählt wurden.