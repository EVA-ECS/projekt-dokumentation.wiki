# Technologien und Entscheidungen

EVA-ECS kombiniert ein Webfrontend mit getrennten Diensten für Zugang, Benutzerverwaltung, Speicherung und Zustellung. Dieses Kapitel ordnet die im Quellstand erkennbaren Entscheidungen ein. Die Begründungen erläutern ihre heutige Wirkung und Abwägung; sie behaupten keine nachträglich rekonstruierte Entscheidungshistorie. Die vollständigen Abläufe stehen unter [Systemarchitektur](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Systemarchitektur) und [Verteilte Systeme im Projekt](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Verteilte-Systeme-im-Projekt).

## Eingesetzter Technologiestand

Die folgende Tabelle nennt deklarierte Versionen beziehungsweise Paketbereiche der untersuchten Projektdateien. Sie ist keine Aussage über die jeweils neueste verfügbare Version oder über eine bereits laufende Produktionsumgebung.

| Bereich | Technologie im Projekt | Aufgabe |
|---|---|---|
| Frontend | Expo `^57.0.25`, React `19.2.3`, React Native `0.86.2`, React Native Web `~0.21.0` | Gemeinsame UI-Komponenten und Webausgabe |
| Navigation und Sprache | Expo Router `~57.0.23`, TypeScript `~6.0.3` | Routengruppen, Sitzungsnavigation und Typprüfung |
| Clientkryptografie | Web Crypto, IndexedDB | ECDH/AES-GCM und lokale Aufbewahrung der Browseridentität |
| Backend | C#, .NET 8, ASP.NET Core beziehungsweise .NET Worker | HTTP-/WebSocket-Dienste und Hintergrundverarbeitung |
| Gateway-Weiterleitung | YARP `2.3.0` | Weiterleitung konfigurierter API-Routen an den UserService |
| Nachrichtenverarbeitung | MassTransit/RabbitMQ `8.3.6` | Brokeranbindung, Consumer, Wiederholungen und Parallelität |
| Präsenz und Routing | Redis mit StackExchange.Redis | Kurzlebige Präsenzinformationen und Pub/Sub-Zustellung zum Gateway |
| Identität und Datenhaltung | Supabase Auth und Supabase REST/PostgreSQL | Konten, Schlüsselverzeichnis, Räume und verschlüsselte Nachrichten |
| Containerbetrieb | Docker/Compose, Traefik, nginx | Zusammensetzung der Dienste, Einstieg ins Backend und Auslieferung des statischen Frontends |
| Prüfwerkzeuge | Jest/Jest Expo, Testing Library, Playwright sowie .NET-Testprojekte | Komponenten-, Logik- und Integrationsprüfungen; Ausführungsnachweise separat dokumentiert |

Die konkreten Versionen sind in den Projektdateien nachprüfbar: [Frontend](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/package.json), [Gateway](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Gateway.csproj), [UserService](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/UserService.csproj), [Storage-Service](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Storage-Service.csproj) und [Delivery-Service](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Delivery-Service.csproj).

## Entscheidung 1: Webfrontend mit Expo und React Native

Das Frontend trennt die sichtbare Chatoberfläche, Sitzungsverwaltung, Nachrichtenlogik, API-Zugriffe und Kryptografie. Expo Router entscheidet anhand des Sitzungszustands zwischen Ladeansicht, Anmeldung/Registrierung und angemeldetem Chatbereich. React-Komponenten bilden sowohl die breite Zweispaltenansicht als auch die kompakte Ansicht ab.

Der Containerbuild exportiert das Frontend statisch für Web und liefert es mit nginx aus. Im laufenden Frontendcontainer muss deshalb kein Node-Entwicklungsserver betrieben werden. Die Gateway-Adresse wird beim Export über `EXPO_PUBLIC_GATEWAY_URL` in die Webanwendung übernommen; ein anderer Endpunkt verlangt einen entsprechend konfigurierten neuen Build.

Die Wahl bietet eine Grundlage für mehrere Oberflächen, der aktuelle Funktionsumfang ist dennoch browsergebunden. Insbesondere Web Crypto und IndexedDB werden direkt über `window` verwendet. Vor einer nativen App wären eine geeignete Kryptografieintegration, Schlüsselaufbewahrung und Plattformtests erforderlich. Native Startskripte oder die Verwendung von SecureStore für Tokens belegen diese Erweiterung nicht.

Quellbelege: [Navigation](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/app/_layout.tsx), [Webexport und Auslieferung](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/Dockerfile), [API-Konfiguration](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/utils/api-client.ts) und [Browserabhängigkeit der Kryptografie](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/e2ee/e2ee.ts).

## Entscheidung 2: Gemeinsamer Clientzugang über mehrere Gateways

Das Frontend verwendet eine konfigurierte Gateway-Basisadresse, im aktuellen Compose-Aufbau `http://localhost`. Traefik verteilt HTTP-Anfragen und neue WebSocket-Verbindungen auf mehrere Gateway-Container. Dort liegen das Senden von Nachrichten und der History-Zugriff; YARP leitet die konfigurierten Benutzer- und Authentifizierungsrouten weiter. Backendadressen und einzelne Gateway-Instanzen müssen damit nicht im Client bekannt sein.

Der gemeinsame Zugang vereinfacht den Clientvertrag. Seit dem 6. Oktober 2026 sind die festen Containernamen der skalierbaren Dienste und der direkte Gateway-Hostport entfernt. Eine bestehende WebSocket-Verbindung bleibt auf ihrer Instanz; ein Ausfall trennt deren Sockets. Redis-Broadcast ermöglicht die Weiterleitung an lokal verbundene Empfänger über Gateway-Grenzen hinweg. Traefik bleibt eine einzelne vorgeschaltete Instanz; ein störungsfreier Failover ist gesondert nachzuweisen.

Quellbelege: [Compose und Traefik-Routing](https://github.com/EVA-ECS/Docker/blob/dd6b37501d575c05d28460ce0bb6f084e88df6f9/docker-compose.yaml), [Gateway-Start und YARP-Registrierung](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Program.cs) sowie [lokales Verbindungsregister](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/WebSocketConnectionRegistry.cs).

## Entscheidung 3: HTTP für Abrufe, WebSocket für Live-Kommunikation

Kontofunktionen, Nutzerliste, öffentliche Schlüssel und Verlauf werden als HTTP-Aufrufe verarbeitet. Für ausgehende Chatnachrichten, Live-Ereignisse und Präsenz-Heartbeats hält der Client einen WebSocket offen. Zusätzlich besitzt das Gateway einen HTTP-Sendeendpunkt; die vorhandene Oberfläche verwendet den WebSocket-Pfad.

Damit erhalten Abrufe klar abgegrenzte Anfragen und Antworten, während neue Chatereignisse ohne ständiges Nachfragen eintreffen können. Dafür benötigt der Client eine eigene Zustandsmaschine für Verbindungsaufbau, Abbruch, Wiederverbindung und unklare Versandergebnisse. Ein erfolgreiches `send()` auf dem WebSocket ist noch kein Speichernachweis. Die Oberfläche bildet diese Unterscheidung durch mehrere Nachrichtenstatus ab.

Die Nutzerliste wird weiterhin alle 30 Sekunden per HTTP aktualisiert. Präsenzanzeige und eingehende Nachrichten verwenden somit bewusst unterschiedliche Aktualisierungswege. Eine lückenlos aktuelle Präsenz oder ein umfassendes Push-Protokoll für alle Zustandsänderungen ergibt sich daraus nicht.

Quellbelege: [API-Client](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/utils/api-client.ts), [WebSocket-Lebenszyklus](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/chat/use-private-chat.ts) und [Chatendpunkte](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Controllers/ChatController.cs).

## Entscheidung 4: Asynchrone Verarbeitung über RabbitMQ und MassTransit

Das Gateway veröffentlicht Chatereignisse, die Storage-Verarbeitung speichert sie und leitet sie anschließend an die Delivery-Warteschlange weiter. MassTransit übernimmt die Brokerintegration und konfigurierbare Consumerparallelität. Für die Storage-Warteschlange werden Prefetch und parallele Verarbeitung anhand der Workeranzahl konfiguriert; bei Fehlern sind Wiederholungen vorgesehen.

Die asynchrone Grenze entkoppelt den Annahmezeitpunkt einer Nachricht vom Zeitpunkt ihrer Speicherung und Live-Zustellung. Die Konsequenz ist ein mehrstufiges Erfolgskonzept: Eine Brokerbestätigung darf nicht als Datenbankbestätigung oder Lesebestätigung dargestellt werden. Dieses Verhalten ist in der Statusanzeige des Frontends umgesetzt.

Wiederholte Verarbeitung muss verträglich sein. Der Storage-Service schreibt mit der Nachrichten-ID als Konfliktschlüssel und ignoriert bereits vorhandene IDs. Diese Maßnahme begrenzt doppelte Datenbankeinträge bei erneuter Verarbeitung desselben Ereignisses. Sie ist keine Ende-zu-Ende-Garantie für Exactly-once-Zustellung: Die separate Datenbankspeicherung und Weiterleitung bilden im gezeigten Consumer keine gemeinsame Transaktion. Auch eine manuell erneut gesendete Nachricht kann eine neue ID erhalten.

Quellbelege: [Storage-Consumerkonfiguration](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Program.cs), [Speichern und Weiterleiten](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/QueueReceiver.cs) und [idempotenter Datenbankeintrag](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/SupabaseChatMessageStore.cs).

## Entscheidung 5: Redis für kurzlebige Präsenz und Routing

Redis übernimmt schnelle Zugriffe auf Präsenzinformationen und dient als Pub/Sub-Verbindung zwischen Delivery-Service und Gateway. Persistente Nachrichten bleiben Aufgabe der Datenbank. Dadurch erhalten Verbindungszustand und Gesprächshistorie getrennte Lebenszyklen.

Diese Trennung verlangt einen Wiederanlaufpfad: Eine während fehlender Live-Verbindung nicht zugestellte Nachricht muss über die gespeicherte Historie verfügbar bleiben. Das Frontend lädt deshalb beim Auswählen eines Gesprächs und beim Wiederverbinden dessen Verlauf. Delivery veröffentlicht ohne Gateway-Mapping auf dem gemeinsamen Kanal `gateway:delivery`, auch bei fehlender Presence. Alle Gateway-Subscriber erhalten das Ereignis und prüfen ihre lokalen Sockets. Ohne erreichbare Zielverbindung bleibt die History der Wiederabrufweg.

Präsenz ist damit eine zeitabhängige Information. Eine vorhandene Redis-Markierung beweist weder eine aktuell erreichbare Person noch den Empfang einer einzelnen Nachricht. Broadcast macht den Mehrgateway-Pfad unabhängig von einer zentralen Benutzer-Gateway-Zuordnung, erzeugt aber pro Nachricht Arbeit auf jeder Instanz. Start und Prüfung über zwei verschiedene Gateways sind unter [Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb#6-mehrere-gateways-und-worker-starten) beschrieben.

Quellbelege: [Redis-Routingkonfiguration](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Configuration/RedisOptions.cs), [Offline-Behandlung](https://github.com/EVA-ECS/Delivery-Service/blob/5960dca083c9e13b9c7c7611fb291bb26e2501e0/Processing/DeliveryMessageProcessor.cs) und [Nachladen im Frontend](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/chat/use-private-chat.ts).

## Entscheidung 6: Supabase für Identität und persistente Daten

Supabase stellt die externe Authentifizierung und die REST-Schnittstelle zur PostgreSQL-Datenhaltung bereit. Der UserService kapselt Authentifizierungsaufrufe, das Nutzerverzeichnis und die öffentlichen Schlüssel. Der Storage-Service schreibt Nachrichten und fordert über eine Datenbankfunktion den privaten Raum für ein Kontopaar an.

Die Raumfunktion prüft die beteiligten Profile und sperrt die Erzeugung anhand eines unabhängig von der Senderichtung gebildeten Kontopaarschlüssels innerhalb der Transaktion. Parallele erste Nachrichten sollen dadurch denselben privaten Raum verwenden. Dieses Beispiel zeigt, dass die Aufteilung auf Dienste eine Koordination gemeinsamer Dateninvarianten in der Datenbank nicht überflüssig macht.

Der History-Pfad verwendet den Nutzertoken, während administrative Kontenoperationen und Storage-Schreibzugriffe privilegierte Serverzugänge benötigen. Daraus entsteht eine Grenze zwischen nutzerbezogenem Zugriff und vertrauenswürdiger Hintergrundverarbeitung. Zugleich bleibt Supabase eine externe Betriebsabhängigkeit: Eine erreichbare lokale Containerlandschaft allein reicht für Anmeldung und Speicherung nicht aus.

Quellbelege: [Supabase-Auth-Anbindung](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Services/SupabaseAuthClient.cs), [Raumfunktion und Transaktionssperre](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/Database/Migrations/20260911_get_or_create_private_room.sql) und [History mit Nutzerberechtigung](https://github.com/EVA-ECS/Gateway/blob/31b3996fd328e4b64d0f27cbb4a39a00242e07ce/Services/SupabaseChatHistoryStore.cs).

## Entscheidung 7: Inhaltsverschlüsselung im Client

Die Verschlüsselung findet vor dem Eintritt in die verteilte Backendverarbeitung statt. Gateway, Warteschlangen, Speicher- und Zustelldienst können deshalb dieselbe verschlüsselte Nutzlast transportieren, ohne den Nachrichtentext für ihre Fachaufgabe zu benötigen. Die Verschlüsselungslogik ist im Frontend zentral gekapselt.

Der aktuelle Ansatz verwendet langfristige ECDH-Identitäten, einen paarweise abgeleiteten AES-GCM-Schlüssel und einen zufälligen IV pro Nachricht. Diese überschaubare Umsetzung ermöglicht den vorhandenen Zwei-Personen-Chat, bringt aber eine feste Bindung an das Browserprofil und Vertrauen in das zentrale Schlüsselverzeichnis mit sich. Schlüsselverlust, Rotation, Mehrgerätebetrieb, Forward Secrecy und unabhängige Identitätsprüfung werden dadurch nicht gelöst. Die genaue Einordnung steht unter [Sicherheit und E2EE](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Sicherheit-und-E2EE).

Quellbeleg: [Kryptografiemodul](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/e2ee/e2ee.ts).

## Auswirkungen auf die Weiterentwicklung

Die vorhandenen Grenzen lassen sich den jeweiligen Entscheidungen zuordnen: Weitere Geräte benötigen einen tragfähigen Schlüssellebenszyklus; der implementierte Mehrgateway-Pfad benötigt einen protokollierten Lauf über unterschiedliche Instanzen und Last-/Ausfallmessungen; strengere Zustellzusagen benötigen zusätzliche Protokoll- und Konsistenzmechanismen. Horizontale Skalierung der Anwendungscontainer ist umgesetzt, während diese weitergehenden Nachweise und Erweiterungen offen bleiben.

Die vorhandenen Tests und ihre tatsächlich ausgeführten Prüfungen werden unter [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung) getrennt von den Architekturabsichten dokumentiert. Konkrete Betriebsparameter stehen unter [Konfiguration](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Konfiguration); offene Erweiterungen sind unter [Grenzen und Ausblick](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Grenzen-und-Ausblick) zusammengefasst.
