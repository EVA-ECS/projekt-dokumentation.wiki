# Anforderungsanalyse

## Funktionale Anforderungen
* **Anforderung 1 (Echtzeit-Kommunikation):** Das System muss eine persistente, bidirektionale Echtzeit-Kommunikation zwischen Clients und Servern via WebSockets aufbauen und aufrechterhalten.
* **Anforderung 2 (Verteilte Zustandssynchronisation):** Das System muss Nachrichten über einen zentralen Message Broker (z.B. Redis, RabbitMQ) nach dem Publish-Subscribe-Muster an alle horizontal skalierten Server-Knoten verteilen.
* **Anforderung 3 (Infrastruktur & Bereitstellung):** Die gesamte Architektur (Chat-Server, Message Broker, Client) muss vollständig containerisiert und über eine zentrale `docker-compose.yml` ausführbar sein.
* **Anforderung 4 (Dynamisches Routing - optional):** Ein vorgeschalteter Load Balancer (z.B. Traefik) muss eingehende Client-Anfragen automatisch und gleichmäßig auf die aktiven Chat-Knoten verteilen.
* **Anforderung 5 (Persistenz - optional):** Der Chat-Verlauf muss in einer Datenbank gespeichert werden, sodass Nachrichten bei einem Neuladen der Anwendung erhalten bleiben.

## Nicht-funktionale Anforderungen
* **Performance:** Die Latenz bei der Nachrichtenübertragung muss durch den Verzicht auf klassischen HTTP-Overhead minimiert werden, um ein verzögerungsfreies Chat-Erlebnis (Echtzeit) zu gewährleisten.
* **Sicherheit:** Die Architektur verringert durch die strenge Isolation der Dienste in einzelnen Docker-Containern netzwerkinterne Angriffsvektoren.
* **Wartbarkeit:** Durch die konsequente Entkopplung der Systemkomponenten (Microservice-Ansatz) können einzelne Knoten geupdatet oder ausgetauscht werden, ohne das Gesamtsystem offline zu nehmen.
* **Skalierbarkeit:** Das System ist zwingend horizontal skalierbar konzipiert. Bei steigender Nutzerlast können dynamisch weitere Chat-Server-Instanzen hinzugefügt werden.
* **Benutzerfreundlichkeit (Ausfallsicherheit):** Das System muss im Sinne der *Graceful Degradation* fehlertolerant sein. Fällt ein Server-Knoten aus, verbindet sich der Client unbemerkt neu, ohne dass der Chat-Dienst als Ganzes ausfällt.

## Warum genau diese Anforderungen?
*Begründung anhand der Literaturrecherche und der Projektziele.*

Um die SMART-Ziele des Projekts zu erreichen, wurde das System gezielt als verteilte Architektur entworfen. Die funktionalen und nicht-funktionalen Anforderungen stützen sich auf etablierte Muster des Software-Engineerings für skalierbare Systeme:

**Vermeidung des Single Point of Failure (SPOF) & Horizontale Skalierbarkeit**
Klassische Client-Server-Modelle limitieren die Skalierbarkeit an die Hardware-Ressourcen eines einzelnen Servers. Wie Tanenbaum und Van Steen (2017) in *Distributed Systems: Principles and Paradigms* definieren, sollten Fehler in verteilten Systemen partiell und nicht global auftreten. Dies rechtfertigt unsere Anforderung an die Ausfallsicherheit: Durch den Aufbau mehrerer unabhängiger Chat-Knoten (horizontal skalierbar) eliminieren wir den Single Point of Failure (SPOF). Coulouris et al. (2011) untermauern in *Distributed Systems: Concepts and Design* zudem, dass vorgeschaltete Load Balancer essenziell sind, um Client-Verbindungen dynamisch zu verteilen, anstatt teuer vertikal skalieren zu müssen.

**Echtzeit-Kommunikation via WebSockets**
Der offizielle IETF-Standard *RFC 6455* (Fette & Melnikov, 2011) beschreibt die technischen Limitierungen des zustandslosen HTTP-Protokolls für bidirektionale Kommunikation und spezifiziert WebSockets als Lösung. Dies belegt unsere Performance-Anforderung: WebSockets ermöglichen eine persistente TCP-Verbindung, wodurch der massive Overhead durch ständige HTTP-Header-Übertragungen (Long-Polling) entfällt. Grigorik (2013, *High Performance Browser Networking*) zeigt auf, dass für latenzkritische Anwendungen die Reduzierung von Round-Trip-Times essenziell ist, was die Wahl dieser Technologie rechtfertigt.

**Zustandslose Server & Publish-Subscribe-Muster**
Da WebSockets zustandsbehaftet sind, entsteht das Problem, dass Server A nicht weiß, welche Clients mit Server B verbunden sind. Hohpe und Woolf (2003, *Enterprise Integration Patterns*) definieren den Message Broker als zentrales Architekturmuster für asynchrones Messaging. Dies rechtfertigt unsere funktionale Anforderung 2: Die Chat-Server bleiben zustandslos und entkoppelt, da der Broker (z.B. Redis) die Inter-Service-Kommunikation übernimmt. Das hochzitierte Paper *The many faces of publish/subscribe* (Eugster et al., 2003) liefert die akademische Begründung für diese lose Kopplung, da die Server lediglich als Publisher und Subscriber agieren, was die Systemkomplexität drastisch reduziert und konsistente Chat-Verläufe garantiert (vgl. Kleppmann, 2017).