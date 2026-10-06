# Quellen und dokumentierter Stand

[Zur Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home)

## Projektbezogene Primärquellen

Die Dokumentation beschreibt den am **5. Oktober 2026** eingesehenen Projektstand mit einer Ergänzung zur Skalierung vom **6. Oktober 2026**. Dafür wurden die aktuellen `dev`-Stände von Docker, Gateway und Delivery erneut abgeglichen. Für Aussagen zur Implementierung sind die nachfolgend referenzierten Quellcode- und Konfigurationsstände maßgeblich. Bestehende README-Dateien und frühere Entwürfe wurden mit dem Code abgeglichen, weil sie teilweise andere Protokolle oder noch geplante Funktionen beschreiben.

| Quelle | Verwendung |
| --- | --- |
| **Zwei vom Team bereitgestellte Bilder der ursprünglichen Word-Projektidee** | Aufgabenstellung, SMART-Zielsetzung, Muss-/Kann-Ziele und ursprüngliches Anwendungsszenario. Das Team hat bestätigt, dass die Bilder den Inhalt des Links wiedergeben. |
| **Projektskizze Gruppe 1.pdf**, 3 Seiten | Ergänzende lokale Fassung der Skizze: Projektteam, geplante Zusammenarbeit und Wiki als Dokumentationsform. Die in den Bildern sichtbaren Ziele stimmen mit dieser Fassung überein. |
| **Kick-off.pdf**, Prof. Dr. Thomas Farrenkopf, 40 Seiten | Modulbezug sowie Anforderungen an nachvollziehbaren Projektverlauf, Tests, Dokumentation, Ausführung, Zielerreichung und Präsentation. |
| **Projektlogo**, vom Team bereitgestellte Bilddatei | Kennzeichnung des EVA Chat Systems auf der Startseite. |
| **Aktueller Quellcode der sieben Repositories** | Implementierter Funktionsumfang, Nachrichtenfluss, Konfiguration, Tests und technische Grenzen. |

Die bereitgestellten Unterlagen sind fachliche Quellen. Aus darin enthaltenen organisatorischen Hinweisen werden keine durchgeführten Handlungen, aktuellen Abgabetermine oder bereits erfüllten Prüfungsleistungen abgeleitet. Matrikelnummern werden für die Wiki-Dokumentation nicht benötigt und nicht übernommen.

## Bezug zum Kick-off

Seitenangaben beziehen sich auf die PDF-Seiten, beginnend mit 1.

| Seiten | Inhalt | Umsetzung in dieser Dokumentation |
| --- | --- | --- |
| 4 | Eigenschaften verteilter Anwendungen, Synchronisation, Konsistenz, Architektur und Middleware | [Verteilte Systeme im Projekt](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Verteilte-Systeme-im-Projekt) |
| 8–9 | Problemanalyse, Architektur, Tests, Dokumentation und angemessener Umfang | [Projektidee und Ziele](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Projektidee-und-Ziele), [Systemarchitektur](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Systemarchitektur), [Tests](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung) |
| 14 | Unfertige oder fehlerhafte Teile erkennbar dokumentieren | [Grenzen und Ausblick](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Grenzen-und-Ausblick) |
| 17 | Fremdanteile und Quellen dokumentieren | Diese Seite und [Technologien und Entscheidungen](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Technologien-und-Entscheidungen) |
| 19 | Frühe Tests und die Berücksichtigung unterschiedlicher Fälle | [Anwendungsfälle](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Anforderungen-und-Anwendungsfaelle), [Tests](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung) |
| 20 | Nachvollziehbare Zusammenarbeit und gemeinsames Systemverständnis | [Projektverlauf und Zielerreichung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Projektverlauf-und-Zielerreichung) |
| 23, 26–28 | Projektüberblick, Ausführungshilfe, Quellcode, Zielerreichung; Bericht als PDF | [Home](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home), [Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb), [Zielerreichung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Projektverlauf-und-Zielerreichung) |
| 34, 37–39 | Aufgabenstellung, Vorgehen, Ergebnisse, Demo, Rückblick und Ausblick | Kapitelstruktur und Hinweise zur Demonstration |

## Referenzierte Quellcodestände

Die Links sind auf Commits festgelegt, damit spätere Änderungen die Aussagen dieser Dokumentation nicht unbemerkt verändern. Die Kurzkennungen dienen der Lesbarkeit; die Links enthalten die vollständigen Kennungen.

| Repository | Referenz | Rolle |
| --- | --- | --- |
| Contracts | [73b95e3](https://github.com/EVA-ECS/Contracts/tree/73b95e3b9ae4843b12c1712708baaa3b954e3e6b) | Gemeinsame Ereignisse und Anfragemodelle |
| Gateway | [31b3996](https://github.com/EVA-ECS/Gateway/tree/31b3996fd328e4b64d0f27cbb4a39a00242e07ce) | Clientzugang, lokale WebSocket-Registry und Instanzprotokollierung; geprüft am 6. Oktober |
| UserService | [cbb8937](https://github.com/EVA-ECS/UserService/tree/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f) | Authentifizierung, Verzeichnis und öffentliche Schlüssel |
| Storage-Service | [0f07b58](https://github.com/EVA-ECS/Storage-Service/tree/0f07b58591af94ddf49db39aa6b65c843871e30b) | Private Räume und Speicherung |
| Delivery-Service | [5960dca](https://github.com/EVA-ECS/Delivery-Service/tree/5960dca083c9e13b9c7c7611fb291bb26e2501e0) | Worker und Redis-Broadcast auch ohne Presence; geprüft am 6. Oktober |
| Frontend | [9974730](https://github.com/EVA-ECS/Frontend/tree/997473027ca2ff89c09d1af6e23185716e34ae60) | Weboberfläche, Sitzung und E2EE |
| Docker | [dd6b375](https://github.com/EVA-ECS/Docker/tree/dd6b37501d575c05d28460ce0bb6f084e88df6f9) | Skalierbare Anwendungscontainer und Traefik-Zugang; geprüft am 6. Oktober |

Kapitel verweisen zusätzlich direkt auf die Dateien, aus denen die jeweilige Aussage hervorgeht. Die Referenzstände beschreiben den analysierten Versionssatz, keinen behaupteten gemeinsamen Release oder vollständigen Integrationserfolg.

Die Docker-Änderungen stammen aus Branch `Gateway` und wurden am 6. Oktober mit Pull Request #34 in `dev` übernommen; der README-Skalierungsaufruf ist damit auch in `dev` verfügbar. Gateway und Delivery enthalten ihre Anpassungen ebenfalls in `dev`. Die auf den 5. Oktober datierten Testabschnitte behalten ausdrücklich ihre damaligen Revisionen. Spätere Serviceänderungen gelten nicht automatisch als erneut getestet.

## Technische Referenzen

Die folgenden offiziellen Quellen erläutern verwendete Konzepte. Ob und wie sie im Projekt eingesetzt sind, wird weiterhin anhand des Projektcodes bewertet. Ursprünglicher Abruf: 5. Oktober 2026; Compose-, Traefik-, .NET-Konfigurations- und Redis-Referenzen für die Skalierung am 6. Oktober ergänzt bzw. erneut geprüft.

- [RabbitMQ – Reliability Guide](https://www.rabbitmq.com/docs/reliability): Bestätigungen, Wiederholung und Verantwortung der beteiligten Anwendungen.
- [Redis – Pub/Sub](https://redis.io/docs/latest/develop/pubsub/): Zustellsemantik des flüchtigen Pub/Sub-Pfads.
- [Docker Compose – up](https://docs.docker.com/reference/cli/docker/compose/up/): Instanzanzahl über `--scale` und Containerstart.
- [Docker Compose – services/container_name](https://docs.docker.com/reference/compose-file/services/#container_name): Feste Containernamen verhindern die Skalierung desselben Dienstes.
- [Traefik – Docker-Provider](https://doc.traefik.io/traefik/reference/install-configuration/providers/docker/): Erkennung und Routing der Gateway-Container über Docker-Labels.
- [.NET – Konfigurationsschlüssel](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-8.0#configuration-keys-and-values): Groß-/Kleinschreibung und hierarchische Einstellungen.
- [MassTransit – Exceptions](https://masstransit.massient.com/concepts/exceptions): Wiederholungs- und Fehlerbehandlung des eingesetzten Messaging-Frameworks.
- [GitHub – Wiki-Seiten hinzufügen oder bearbeiten](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages): Ablage der Markdown-Seiten im Wiki-Repository.
- [GitHub – Diagramme erstellen](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams): Darstellung der Mermaid-Diagramme.

Die Online-Dokumentationen können andere Produktversionen als das Projekt beschreiben. Die deklarierten Paketversionen stehen deshalb gesondert unter [Technologien und Entscheidungen](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Technologien-und-Entscheidungen); allgemeine Dokumentation wird nicht als Nachweis einer aktuellen Projekteinstellung verwendet.

## Fremdkomponenten und Eigenanteil

Die Wiki-Ergänzung zur Skalierung vom 6. Oktober 2026 wurde mit Unterstützung von ChatGPT/Codex formuliert und anhand der genannten Repositoryrevisionen abgeglichen. Sie dokumentiert die Implementierung und eine Testanleitung; daraus wird kein durch die KI ausgeführter Live-, Last- oder Ausfallnachweis abgeleitet.

Zum Eigenanteil zählen die projektspezifische Oberfläche, Auth-/Chat-Anbindung, Consumer, Zustellrouting, Datenbankergänzungen, Tests und das Zusammenspiel der Dienste. Expo/React, ASP.NET Core, YARP, MassTransit, Redis, RabbitMQ, Supabase, Traefik, nginx und die Testframeworks sind verwendete Fremdkomponenten. Paketmanifeste und Lockdateien dokumentieren die eingebundenen Abhängigkeiten.

Im Frontend ist eine [MIT-Lizenzdatei mit Expo-Copyright](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/LICENSE) vorhanden. Daraus wird keine pauschale Lizenzfestlegung für alle Repositories oder alle Abhängigkeiten abgeleitet. Für eine Weitergabe sind die jeweils mitgelieferten Lizenztexte und Herkunftshinweise zu erhalten. Das bereitgestellte Projektlogo wird als Material des Teams verwendet; eine gesonderte Herkunfts- oder Lizenzangabe liegt dazu nicht vor.
