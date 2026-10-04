# Quellen und untersuchte Versionen

## Was wurde geprüft?

Stand: **04.10.2026**. Grundlage sind das aktuell geklonte Wiki, die sechs `feature-Unit-Tests`-Branches, der Docker-`dev`-Stand, die drei bereitgestellten Kollegenentwürfe und die ursprüngliche Projektskizze. Die Anwendungslogik unterscheidet sich in den geprüften Test-Branches gegenüber `origin/dev` nicht durch neue Features; die Änderungen betreffen Tests, Testabhängigkeiten, Dokumentation und Build-Ausschlüsse.

Der Ausgangsstand des Wikis war `36d5acbecaf331289a7d889bd29054c5e9cd9d4a`, einschließlich der neueren Unit-Test-Seite und der Projektbezeichnung ECS. Eine zwischengespeicherte Websiteansicht zeigte noch ältere Inhalte; maßgeblich war das Git-Wiki.

Die Prüfung ersetzt keine Live-Abnahme: Produktives Supabase-Schema/RLS, ein vollständiger Compose-Start und Integrations-/End-to-End-Tests wurden dabei nicht ausgeführt. Die Unit-Test-Wiederholung und der vorhandene ältere Testbericht werden auf [Unit-Tests und Coverage](Unit-Tests-und-Coverage) getrennt geführt.

## Festgehaltene Repository-Stände

| Kennung | Repository und Commit | Branch / Verwendung |
|---|---|---|
| <a id="g"></a>G | [Gateway, `80f6234`](https://github.com/EVA-ECS/Gateway/tree/80f6234ccc61993fa5a1e204c5f20db1d44dc3d8) | `feature-Unit-Tests`, Code und Tests |
| <a id="u"></a>U | [UserService, `00daf3d`](https://github.com/EVA-ECS/UserService/tree/00daf3dec7efe918419434261305c2d2fe4d7c3d) | `feature-Unit-Tests`, Code und Tests |
| <a id="s"></a>S | [Storage-Service, `8c005ce`](https://github.com/EVA-ECS/Storage-Service/tree/8c005ce20bb98a386c6114b661d2d8436c32fa44) | `feature-Unit-Tests`, Code und Tests |
| <a id="d"></a>D | [Delivery-Service, `701ecd5`](https://github.com/EVA-ECS/Delivery-Service/tree/701ecd5ce4d416e1d2395f11fd472d04d7b2683c) | `feature-Unit-Tests`, Code und Tests |
| <a id="f"></a>F | [Frontend, `26a346b`](https://github.com/EVA-ECS/Frontend/tree/26a346bde300f05855e3cc9d7f3fd2865e6bcee1) | `feature-Unit-Tests`, Code und Tests |
| <a id="k"></a>K | [Contracts, `a407ad1`](https://github.com/EVA-ECS/Contracts/tree/a407ad1f1901395fad6264cc8f59a0e1a1e2052c) | `feature-Unit-Tests`, Code und Tests |
| <a id="c"></a>C | [Docker, `a210ac0`](https://github.com/EVA-ECS/Docker/tree/a210ac0b4225aec54d7e307665341dced7844324) | `dev`, Laufzeitkonfiguration |

Die Feature-Branches müssen gezielt verwendet werden; ihre Existenz ist kein Nachweis eines Merges in `dev`. Gateway und Delivery referenzieren Contracts als Projekt. Storage referenziert das Paket `EVA_ECS.Chat.Contracts` 1.0.1. Die Contracts-Quelle auf dem untersuchten Test-Branch deklariert 2.0.0; Paketversion und Quellcheckout sind deshalb ausdrücklich auseinanderzuhalten. Der aktive `ChatMessageEvent`-Vertrag ist von älteren/alternativen DTOs zu unterscheiden.

## Technische Fundstellen

| Kennung | Fundstelle |
|---|---|
| <a id="g1"></a>G1 | [Gateway/Program.cs](https://github.com/EVA-ECS/Gateway/blob/80f6234ccc61993fa5a1e204c5f20db1d44dc3d8/Program.cs) |
| <a id="g2"></a>G2 | [Gateway/Controllers/ChatController.cs](https://github.com/EVA-ECS/Gateway/blob/80f6234ccc61993fa5a1e204c5f20db1d44dc3d8/Controllers/ChatController.cs) |
| <a id="g3"></a>G3 | [Gateway/Services/ChatManagerService.cs](https://github.com/EVA-ECS/Gateway/blob/80f6234ccc61993fa5a1e204c5f20db1d44dc3d8/Services/ChatManagerService.cs) |
| <a id="g4"></a>G4 | [Gateway/Services/SupabaseChatHistoryStore.cs](https://github.com/EVA-ECS/Gateway/blob/80f6234ccc61993fa5a1e204c5f20db1d44dc3d8/Services/SupabaseChatHistoryStore.cs) |
| <a id="g5"></a>G5 | [Gateway/Services/RedisDeliverySubscriber.cs](https://github.com/EVA-ECS/Gateway/blob/80f6234ccc61993fa5a1e204c5f20db1d44dc3d8/Services/RedisDeliverySubscriber.cs) |
| <a id="g6"></a>G6 | [Gateway/Services/WebSocketConnectionRegistry.cs](https://github.com/EVA-ECS/Gateway/blob/80f6234ccc61993fa5a1e204c5f20db1d44dc3d8/Services/WebSocketConnectionRegistry.cs) |
| <a id="u1"></a>U1 | [UserService/Controllers/AuthController.cs](https://github.com/EVA-ECS/UserService/blob/00daf3dec7efe918419434261305c2d2fe4d7c3d/Controllers/AuthController.cs) |
| <a id="u2"></a>U2 | [UserService/Services/SupabaseAuthClient.cs](https://github.com/EVA-ECS/UserService/blob/00daf3dec7efe918419434261305c2d2fe4d7c3d/Services/SupabaseAuthClient.cs) |
| <a id="s1"></a>S1 | [Storage-Service/QueueReceiver.cs](https://github.com/EVA-ECS/Storage-Service/blob/8c005ce20bb98a386c6114b661d2d8436c32fa44/QueueReceiver.cs) |
| <a id="s2"></a>S2 | [Storage-Service/SupabaseChatMessageStore.cs](https://github.com/EVA-ECS/Storage-Service/blob/8c005ce20bb98a386c6114b661d2d8436c32fa44/SupabaseChatMessageStore.cs) |
| <a id="s3"></a>S3 | [Storage-Service/Database](https://github.com/EVA-ECS/Storage-Service/tree/8c005ce20bb98a386c6114b661d2d8436c32fa44/Database) |
| <a id="d1"></a>D1 | [Delivery-Service/Program.cs](https://github.com/EVA-ECS/Delivery-Service/blob/701ecd5ce4d416e1d2395f11fd472d04d7b2683c/Program.cs) |
| <a id="d2"></a>D2 | [Delivery-Service/Routing/RedisDeliveryRouter.cs](https://github.com/EVA-ECS/Delivery-Service/blob/701ecd5ce4d416e1d2395f11fd472d04d7b2683c/Routing/RedisDeliveryRouter.cs) |
| <a id="f1"></a>F1 | [Frontend/chat-app/src/e2ee/e2ee.ts](https://github.com/EVA-ECS/Frontend/blob/26a346bde300f05855e3cc9d7f3fd2865e6bcee1/chat-app/src/e2ee/e2ee.ts) |
| <a id="f2"></a>F2 | [Frontend/chat-app/src/chat/use-private-chat.ts](https://github.com/EVA-ECS/Frontend/blob/26a346bde300f05855e3cc9d7f3fd2865e6bcee1/chat-app/src/chat/use-private-chat.ts) |
| <a id="f3"></a>F3 | [Frontend/chat-app/Dockerfile](https://github.com/EVA-ECS/Frontend/tree/26a346bde300f05855e3cc9d7f3fd2865e6bcee1/chat-app/Dockerfile) |
| <a id="tg"></a>TG | [Gateway/tests/unit](https://github.com/EVA-ECS/Gateway/tree/80f6234ccc61993fa5a1e204c5f20db1d44dc3d8/tests/unit) |
| <a id="td"></a>TD | [Delivery-Service/tests/unit](https://github.com/EVA-ECS/Delivery-Service/tree/701ecd5ce4d416e1d2395f11fd472d04d7b2683c/tests/unit) |
| <a id="ts"></a>TS | [Storage-Service/tests/unit](https://github.com/EVA-ECS/Storage-Service/tree/8c005ce20bb98a386c6114b661d2d8436c32fa44/tests/unit) |
| <a id="tf"></a>TF | [Frontend/chat-app/tests/unit](https://github.com/EVA-ECS/Frontend/tree/26a346bde300f05855e3cc9d7f3fd2865e6bcee1/chat-app/tests/unit) |

Ergänzend relevant sind `Configuration/RedisRoutingOptions.cs`, `Services/RedisUserPresenceStore.cs` und `appsettings.json` im Gateway, `Services/UserDirectoryService.cs` im UserService sowie `Program.cs`, Migrationen und Test-READMEs der Worker. Die Links fixieren Quellstände; sie beweisen keinen erfolgreichen Betrieb dieser Konfiguration.

## Projektunterlagen und redaktionelle Grundlage

<a id="p"></a>**P – Projektskizze Gruppe 1.pdf:** Drei Seiten; im aktuellen Abgleich gelesen. Seite 1 beschreibt das verteilte Mehrknotensystem und die vorgesehenen Nachweise. Seite 2 definiert M1–M3 und K1–K3 sowie das globale Chatszenario. Seite 3 nennt GitHub-Wiki als Hauptdokumentation. Personenbezogene Prüfungskennungen aus dem Dokument werden nicht in dieses Wiki übernommen.

<a id="w"></a>**W – Bisheriges Wiki:** Git-Stand `36d5acb` mit 18 Markdown-Seiten. Die detaillierte Testseite wurde am 03.10.2026 aktualisiert (Revision `ee14ce2`). Dieser frühere Bericht nennt 239 Tests; beim eigenen Wiederholungslauf am 04.10.2026 wurden 218 bestätigt, Storage war beim Restore blockiert.

**Kollegenentwürfe vom 03.10.2026:** `01_Wiki_ueberarbeitet.md`, `02_Wiki_Aenderungsplan.md` und `03_Offene_Punkte_und_Empfehlungen.md`. Übernommen wurden passende Beschreibungen der aktiven Nachrichtenkette, E2EE, Datenhaltung, Konfigurationsgrenzen sowie die Trennung von Soll, Ist und Nachweis. Überholt waren insbesondere die damaligen Testzahlen, fehlende Testwerkzeuge, Aussagen zu noch nicht vorhandenen UserService-Tests und die alte Wiki-Revision. Diese Angaben wurden nicht unverändert übernommen.

Die Redaktion und der Codeabgleich erfolgten mit Unterstützung von ChatGPT/Codex. Vorhandene Angaben zu Teambeiträgen und KI-Unterstützung der Testumsetzung bleiben auf der [Testdetailseite](Unit-Tests-und-Coverage) erhalten. Es wird keine unabhängige manuelle Prüfung jeder Testzeile behauptet.

## Lehrunterlagen aus dem Kollegenentwurf

Der Entwurf führt `Kick-off.pdf`, „Einführung in verteilte Systeme – Grundlagen und Begriffe“, „Systemarchitekturen“, „Kommunikation“, „REST-basierte Webservices“, „Microservices“, „Skalierbarkeit und Verfügbarkeit“, „Process Automation“ sowie den Fowler-/Lewis-Artikel auf. Diese Vorlesungsdateien lagen für die aktuelle Überarbeitung nicht zur erneuten Prüfung vor. Ihre genauen PDF-Seitenverweise und Aussagen zu Prüfungsmodalitäten werden daher nicht als selbst geprüft wiedergegeben. Insbesondere wird keine Modulpflicht zu 80 % Coverage oder TDD daraus abgeleitet.

## Ergänzende Primärdokumentation

Am 04.10.2026 für die beschriebenen Mechanismen geprüft:

- [Redis Pub/Sub](https://redis.io/docs/latest/develop/pubsub/) – flüchtige Zustellung, keine dauerhafte Nachlieferung.
- [Docker Compose Services](https://docs.docker.com/reference/compose-file/services/) – Dienstkonfiguration und Einschränkungen fester Containernamen.
- [MassTransit Outbox](https://masstransit.massient.com/concepts/outbox) – mögliche Absicherung der DB-/Broker-Grenze, im Projekt nicht eingerichtet.
- [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security) – Bedeutung von Policies und Benutzerkontext.

Die Werkzeugquellen zur Testumsetzung bleiben auf [Unit-Tests und Coverage](Unit-Tests-und-Coverage). Externe Dokumentation erklärt die Werkzeuge; die Projektergebnisse benötigen eigene Code- und Laufbelege.

---

[← Diagramme](UML-und-Anforderungsdiagramme) · [Übersicht](Home)
