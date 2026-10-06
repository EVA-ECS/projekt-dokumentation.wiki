# Verteilte Systeme im Projekt

[Zur Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home)

Das Modul behandelt unter anderem Architekturmodelle, das Fehlen eines globalen Zustands, Synchronisation, Konsistenz und die Auswahl geeigneter Middleware. ECS macht diese Themen an einem konkreten Nachrichtenfluss sichtbar. Die folgenden Einordnungen beziehen sich auf den dokumentierten Codezustand; sie sind keine Behauptung über eine bereits gemessene Hochverfügbarkeit. Modulbezug: Kick-off, S. 4 und 8, siehe [Quellen](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Quellen).

## 1. Verteilung von Verantwortung und Zustand

Die Anwendung besteht aus getrennten Prozessen, die über HTTP, WebSocket, RabbitMQ und Redis kommunizieren. Jeder Prozess besitzt nur einen Ausschnitt des aktuellen Zustands. Das Gateway kennt seine lokalen WebSockets, Redis enthält zeitlich begrenzte Anwesenheitsinformationen, RabbitMQ verwaltet anstehende Verarbeitung und Supabase den gespeicherten Verlauf. Der Browser besitzt zusätzlich seine Sitzung, die lokalen Schlüssel und eine aktuelle Ansicht der Nachrichten.

Es gibt daher keinen einzelnen Zeitpunkt, zu dem alle Beteiligten automatisch denselben Zustand kennen. Eine Nachricht kann im Browser bereits sichtbar sein, im Broker warten und noch nicht in der Datenbank stehen. Ebenso kann ein Anwesenheitseintrag noch existieren, obwohl die zugehörige Verbindung gerade abgebrochen ist.

| Zustand | Verantwortlicher Ort | Bedeutung bei einem Ausfall |
| --- | --- | --- |
| WebSocket-Verbindung | Speicher der jeweiligen Gateway-Instanz | Nach Prozessverlust muss der Client eine neue Verbindung aufbauen. |
| Anwesenheit | Redis mit Ablaufzeit | Eintrag kann vorübergehend veraltet sein oder auslaufen. |
| Noch zu verarbeitende Nachricht | RabbitMQ | Wiederaufnahme hängt von Brokerzustand, Topologie und Consumer-Verhalten ab. |
| Gespeicherter Verlauf | Supabase/PostgreSQL | Grundlage für späteres Nachladen, sofern Plattform und Zugriffsregeln verfügbar sind. |
| Privater E2EE-Schlüssel | IndexedDB im Browserprofil | Serverseitig gespeicherte Daten allein stellen den Klartext nach Schlüsselverlust nicht wieder her. |

Mehrere Container auf einem Rechner bilden mehrere kommunizierende Prozesse, teilen sich jedoch den Ausfallbereich dieses Rechners. Das lokale Setup belegt keine Verteilung auf unabhängige physische Hosts.

## 2. Synchrone und asynchrone Kommunikation

Die Anwendung verwendet unterschiedliche Kommunikationsformen für unterschiedliche Aufgaben. HTTP-Aufrufe liefern beispielsweise ein Anmeldeergebnis, einen öffentlichen Schlüssel oder eine Seite des Verlaufs. Der Client wartet auf eine konkrete Antwort. Eine offene WebSocket-Verbindung ermöglicht bidirektionale Echtzeitkommunikation ohne einen neuen HTTP-Aufruf für jede Servernachricht.

RabbitMQ trennt die Annahme einer Nachricht von ihrer weiteren Verarbeitung. Das Gateway muss nicht warten, bis ein Empfänger die Nachricht liest. Storage und Delivery arbeiten als eigenständige Consumer. Diese Entkopplung begrenzt unmittelbare zeitliche Abhängigkeiten, führt aber zusätzliche Zwischenzustände und Fehlerfälle ein.

Redis Pub/Sub dient im aktuellen Pfad der Live-Weiterleitung von Delivery an das Gateway. Redis dokumentiert für Pub/Sub eine Zustellung ohne dauerhafte Wiederholung verpasster Ereignisse. Im Projekt gleicht der gespeicherte Verlauf mögliche Lücken durch späteres Nachladen aus. Das ist ein zusätzlicher Anwendungspfad und keine Eigenschaft des Pub/Sub-Kanals. [Redis: Pub/Sub](https://redis.io/docs/latest/develop/pubsub/).

## 3. Bestätigungen besitzen einen begrenzten Geltungsbereich

Die Oberfläche unterscheidet zwischen einem erfolgreichen Veröffentlichungsaufruf und einem gespeicherten Datensatz. Diese Unterscheidung folgt aus der verteilten Verarbeitung:

```mermaid
flowchart LR
    A["Lokaler Sendeversuch"] --> B["Publish erfolgreich: published"]
    B --> C["Storage schreibt Datenbank"]
    C --> D["Delivery versucht Live-Weiterleitung"]
    C --> E["Historie ist abrufbar"]
    D --> F["Empfang und Entschlüsselung im Browser"]
```

Das Diagramm zeigt logische Verarbeitungsschritte, keine durchgehend bestätigte Transaktion. Insbesondere ist `published` keine Bestätigung des letzten Schritts. Auch der im Delivery-Code verwendete Name `Delivered` bedeutet nur, dass Redis einen Subscriber meldet; er beweist weder den Empfang über WebSocket noch die erfolgreiche Entschlüsselung oder das Lesen.

RabbitMQ unterscheidet Bestätigungen von Publishern und Consumern. Bei Verbindungsabbrüchen können Wiederholungen entstehen; Anwendungen müssen deren Auswirkungen behandeln. Für ECS folgt daraus, dass eine Nachrichten-ID und idempotente Datenbankoperationen erforderlich sind, ohne dadurch eine globale Exactly-once-Garantie zu erzeugen. [RabbitMQ: Reliability Guide](https://www.rabbitmq.com/docs/reliability).

## 4. Idempotenz und Nebenläufigkeit

Das Gateway weist einer angenommenen Nachricht eine ID zu. Storage verwendet sie als Konfliktschlüssel und ignoriert bereits vorhandene IDs beim Insert. Eine vorhandene Nachricht wird dabei weder ersetzt noch aktualisiert. Das Frontend führt Nachrichten anhand ihrer IDs zusammen. Ein manueller zweiter Sendeversuch erhält dagegen eine neue ID und kann denselben Text als zweite Nachricht speichern. Transportwiederholung und erneute Benutzeraktion sind unterschiedliche Fälle.

Ein weiterer Nebenläufigkeitsfall entsteht, wenn zwei Benutzer gleichzeitig ihre erste Nachricht aneinander senden. Beide Verarbeitungen könnten versuchen, einen privaten Raum anzulegen. Die SQL-Funktion `get_or_create_private_room` bildet aus den sortierten Teilnehmer-IDs denselben transaktionalen Advisory Lock. Innerhalb dieses geschützten Abschnitts wird ein vorhandener Raum gesucht oder ein neuer erstellt.

Die Reihenfolge der Teilnehmer darf dabei keine Rolle spielen: A nach B und B nach A müssen denselben Schutz verwenden. Der Lock schützt den Datenbankvorgang innerhalb dieses vereinbarten Zugriffspfads. Er ist keine globale Sperre über Browser, Broker und alle Dienste.

Belege: [Datenhaltung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Datenhaltung) sowie [SQL-Funktion für private Räume](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Database/Migrations/20260911_get_or_create_private_room.sql).

## 5. Transaktionsgrenzen und Konsistenz

Storage speichert zuerst und sendet anschließend an die Delivery-Queue. Der Datenbankaufruf und der Brokeraufruf gehören nicht zu einer gemeinsamen atomaren Transaktion. Stirbt der Prozess zwischen beiden Schritten, kann die Nachricht gespeichert sein, obwohl noch kein Live-Signal weitergeleitet wurde. Eine erneute Verarbeitung kann den Sendeschritt wiederholen und dadurch ein weiteres Live-Ereignis auslösen.

Die Umsetzung begrenzt solche Auswirkungen durch Nachrichten-IDs, das Ignorieren bereits gespeicherter IDs, Client-Zusammenführung und Historienabruf. Ein transaktionales Outbox-Verfahren, das Datenänderung und später zu sendenden Auftrag gemeinsam sichert, ist im untersuchten Pfad nicht eingerichtet.

Die verschiedenen Ansichten können sich deshalb zeitweise unterscheiden und werden über Live-Ereignisse beziehungsweise erneute Historienabrufe angeglichen. Diese Angleichung setzt erreichbare Dienste und tatsächlich erfolgende Abrufe voraus. Eine unbegrenzte Zusage, dass jeder Client ohne weitere Aktivität irgendwann jeden Zustand erhält, wäre zu weitgehend.

Beleg: [Storage-Consumer](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/QueueReceiver.cs), [API und Kommunikation](https://github.com/EVA-ECS/projekt-dokumentation/wiki/API-und-Kommunikation).

## 6. Ereignisreihenfolge

Zeitstempel und Nachrichten-ID ermöglichen eine stabile Darstellung und Cursor-Paginierung. Sie stellen jedoch keine globale kausale Uhr dar. Parallel arbeitende Consumer, Wiederholungen und unterschiedliche Netzlaufzeiten können die beobachtete Ankunftsreihenfolge beeinflussen. Im Mehrgateway-Betrieb sind zusätzlich die voneinander unabhängigen Uhren der Instanzen zu berücksichtigen.

ECS implementiert keine Lamport-Uhr, keine Vektoruhr und keinen globalen Konsens über alle Chat-Ereignisse. Für den aktuellen privaten Verlauf wird nach Zeitstempel und ID geordnet. Aus dieser Sortierung allein lässt sich nicht beweisen, dass eine Nachricht ursächlich vor einer anderen entstanden ist.

## 7. Skalierbarkeit und Verfügbarkeit

Die fachliche Aufteilung ermöglicht es grundsätzlich, einzelne Verarbeitungsschritte getrennt zu betreiben. Mehrere Consumer können Arbeit aus einer Queue übernehmen. MassTransit begrenzt die parallele Verarbeitung in Storage; Delivery verwendet zusätzlich einen eigenen begrenzten Worker-Pool. Höhere Workerzahlen beseitigen jedoch keine Engpässe in Broker, Netzwerk oder Datenbank. Ohne Messung lässt sich keine optimale Einstellung angeben.

Seit dem 6. Oktober 2026 lassen sich Gateway, UserService, Storage und Delivery über `docker compose up --scale ...` mehrfach starten. Die festen Containernamen dieser Dienste und der direkte Gateway-Hostport sind entfernt. Das Frontend adressiert Traefik, der neue HTTP-Anfragen und WebSocket-Verbindungen auf die Gateway-Instanzen verteilt. Eine offene WebSocket-Verbindung bleibt bei ihrem Gateway.

Die Verbindungstabelle bleibt lokal. Delivery veröffentlicht ohne Gateway-Mapping auf dem gemeinsamen Kanal `gateway:delivery`, auch wenn Presence fehlt. Redis verteilt jedes Live-Ereignis an alle abonnierten Gateways; nur eine Instanz mit lokalem Ziel-Socket kann an diese Verbindung senden. Das unterscheidet sich von den konkurrierenden RabbitMQ-Consumern: Mehrere Storage-/Delivery-Instanzen teilen die Queuearbeit, während alle Gateway-Subscriber den Broadcast erhalten. Für diesen Pfad ist keine zentrale Zuordnung nötig. Instanzübergreifende Sitzungsersetzung ist weiterhin nicht implementiert.

Die Anwendungsinstanzen sind damit horizontal skalierbar. Dies beseitigt die übrigen Ausfallpunkte nicht: RabbitMQ, Redis, Traefik und der gemeinsame Host werden nicht repliziert. Ein Gateway-Ausfall beendet dessen Sockets; Wiederverbindung und Nachladen sind gesondert zu prüfen. Auch Broadcast-Aufwand, Datenbanklast und tatsächlich erreichbarer Durchsatz benötigen Messungen.

Belege: [Compose und skalierbare Dienste](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/docker-compose.yaml), [Gateway-Subscriber](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/RedisDeliverySubscriber.cs), [Delivery-Router](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Routing/RedisDeliveryRouter.cs), [Start und Mehrgateway-Nachweis](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb#6-mehrere-gateways-und-worker-starten).

## 8. Sicherheit über Dienstgrenzen

Authentifizierung klärt die Benutzeridentität; Autorisierung begrenzt erlaubte Aktionen und Datenzugriffe; Verschlüsselung schützt den Inhalt. Diese Aufgaben ergänzen sich. Ein gültiges Token darf keinen Zugriff auf fremde Verläufe begründen, und verschlüsselter Inhalt macht Transportverschlüsselung oder einen Schutz der Sitzung nicht überflüssig.

Der E2EE-Ansatz reduziert die Notwendigkeit, dem Backend Nachrichtenklartext anzuvertrauen. Das System bleibt auf korrekt ausgelieferten Clientcode und ein korrektes Public-Key-Verzeichnis angewiesen. Schlüsselverlust zeigt außerdem einen Zielkonflikt: Ein Server, der den privaten Schlüssel nicht besitzt, kann ihn nicht ohne zusätzliche Wiederherstellungsmechanismen zurückgeben. Das genaue Vertrauensmodell steht unter [Sicherheit und E2EE](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Sicherheit-und-E2EE).

## Fachliches Ergebnis

Der aktuelle Stand illustriert vor allem asynchrone Verarbeitung, unterschiedliche Zustandsorte, lokale Transaktionsgrenzen, Nebenläufigkeit und den Unterschied zwischen flüchtiger Live-Kommunikation und persistentem Verlauf. Der offene Mehrknoten- und Ausfallnachweis ist ein klar abgegrenzter nächster Schritt. Er sollte mit messbaren Kriterien geführt werden, statt aus der Anzahl der eingesetzten Technologien auf Skalierbarkeit zu schließen.
