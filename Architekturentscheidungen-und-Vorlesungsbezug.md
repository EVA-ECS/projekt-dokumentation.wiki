# Architekturentscheidungen und Theoriebezug

Die folgenden Erläuterungen ordnen den vorhandenen Entwurf fachlich ein. Sie sind keine erfundene Historie formaler Teamentscheidungen. Die Vorlesungs-PDFs aus dem Kollegenentwurf lagen bei dieser Wiki-Überarbeitung nicht zur erneuten Prüfung vor; deshalb werden dessen genaue Folienseiten nicht als selbst geprüfte Belege übernommen.

## Entscheidung, Nutzen und Grenze

| Entwurfsentscheidung | Nutzen im Projekt | Preis und Grenze |
|---|---|---|
| Getrennte API-Dienste und Worker | Aufgaben und Kommunikationsgrenzen sind sichtbar | Mehr Prozesse, Konfiguration und abgestimmte gemeinsame Verträge |
| HTTP für Auth, Verzeichnis und History | Passend für einzelne Anfragen mit Antwort | Abhängigkeit von erreichbaren Diensten; Fehler müssen weitergegeben werden |
| WebSocket für Live-Nachrichten | Gateway kann neue Nachrichten ohne wiederholte Abrufanfragen senden | Verbindungszustand liegt lokal in einer Gateway-Instanz |
| RabbitMQ zwischen Gateway, Storage und Delivery | Zeitliche Entkopplung der Verarbeitung | Broker-Abhängigkeit, Wiederholung und Fehlerfenster |
| Speicherung vor Zustellung | Regulärer Live-Pfad führt zuerst durch den Speicherpfad | Eine Datenbankstörung verzögert auch den Live-Pfad |
| Redis für Presence/Pub/Sub, PostgreSQL für History | Kurzlebige Erreichbarkeit und dauerhafte Daten sind getrennt | Presence ist verzögert; Pub/Sub besitzt keinen dauerhaften Nachlieferpuffer |
| E2EE im Browser | Backend verarbeitet regulär keinen Nachrichtenklartext | Browserbindung und Vertrauen in das Schlüsselverzeichnis |
| Docker Compose | Startkonfiguration und Netze sind versionierbar | Kein automatischer Nachweis für Mehrknotenbetrieb oder Hochverfügbarkeit |

## Begriffe, die nicht gleichgesetzt werden dürfen

**Servicezerlegung und Replikation:** UserService, Storage und Delivery erfüllen unterschiedliche Aufgaben. Zwei Gateways wären dagegen zwei Instanzen desselben Dienstes. Nur Letzteres entspricht dem ursprünglichen Mehr-Chatknoten-Ziel.

**Client/Server-Rollen:** Gegenüber dem Browser ist das Gateway Server. Bei History-Anfragen ist es selbst Client der Supabase-API. Das Projekt ist kein Peer-to-Peer-Chat.

**HTTP und REST:** Die API besitzt ressourcenorientierte Teile wie Benutzer-Schlüssel und Verlauf. Auth-Aktionen sind aktionsorientiert; WebSocket-Ereignisse sind kein REST. Vollständige HATEOAS-Navigation wird nicht behauptet.

**Asynchronität und Zustellgarantie:** Ein erfolgreicher Publish-Aufruf ist kein abgeschlossener Gesamtprozess. Timeouts und Wiederholungen müssen fachlich eingeordnet werden. Die vorhandenen Statuswerte und Fehlerbehandlung machen diese Unsicherheit sichtbar.

**Lokale und verteilte Transaktion:** Der Raum-RPC koordiniert Änderungen innerhalb PostgreSQL. Er ist keine gemeinsame Transaktion mit RabbitMQ. Ein möglicher Outbox-Ausbau gehört in den [Ausblick](Fazit-und-Ausblick).

**Parallelität und Skalierung:** Mehr gleichzeitige Consumer/Worker sind nicht automatisch horizontale Gateway-Skalierung. Verfügbarkeit benötigt zudem einen definierten Messpunkt und tatsächliche Ausfallbeobachtungen.

## Bezug zum Modul

Das Projekt bietet konkrete Beispiele für Prozessgrenzen, Client/Server-Kommunikation, synchrone und asynchrone Schnittstellen, zustandsbehaftete Verbindungen, Konsistenz und Fehlerbehandlung. Die [Quellen](Quellen) benennen die im Kollegenentwurf aufgeführten Lehrunterlagen als weiterführende Grundlage. Die belegte Projektskizze verlangt einen praktischen Mehrknotennachweis; die theoretische Einordnung ersetzt ihn nicht.

Belege für die projektspezifischen Aussagen: [G](Quellen#g), [U](Quellen#u), [S](Quellen#s), [D](Quellen#d), [F](Quellen#f), [C](Quellen#c), [P](Quellen#p).

---

[← Offene Punkte](Offene-Punkte-und-Empfehlungen) · [Übersicht](Home) · [Diagramme →](UML-und-Anforderungsdiagramme)
