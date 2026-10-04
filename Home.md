# ECS – Verteiltes Echtzeit-Chat-System im Modul EVA

<img width="1254" height="1254" alt="ECS-Logo" src="https://github.com/user-attachments/assets/c856fd5f-f7e8-4b2a-b1cb-11646b5e10cf" />

ECS ist unser studentisches Projekt im Modul **Entwicklung verteilter Applikationen (EVA)**. Im Mittelpunkt steht ein privater Browserchat: Benutzer melden sich an, tauschen verschlüsselte Nachrichten aus und laden ihren gespeicherten Verlauf. Getrennte Services übernehmen Benutzerverwaltung, Gateway-Kommunikation, Speicherung und Zustellung.

## Ziel und aktueller Stand

Die ursprüngliche Projektskizze sieht mindestens zwei Chat-Server mit Kommunikation über einen Broker vor. Der geprüfte Code konkretisiert den Chat als private 1:1-Kommunikation mit Ende-zu-Ende-Verschlüsselung. Das eingecheckte Standard-Compose betreibt **ein Gateway**. Ein Nachweis für zwei Chatknoten und deren Zusammenspiel fehlt; eine abgestimmte Änderung dieses Muss-Ziels ist nicht dokumentiert. Der [Soll-Ist-Abgleich](Anforderungsanalyse) hält diese Unterscheidung fest.

| Bereich | Aktueller Stand |
|---|---|
| Anwendung | Anmeldung, Nutzerliste, privater Versand, Live-Empfang, Chatverlauf und browsergebundene E2EE im Quellcode vorhanden |
| Architektur | Gateway, UserService, Storage und Delivery; RabbitMQ, Redis und Supabase als Abhängigkeiten |
| Betrieb | Dockerfiles und Compose vorhanden; ein Gateway, offene Konfigurations- und Reproduktionsfragen |
| Unit-Tests | Sechs Test-Branches. Bericht vom 03.10.: 239 bestanden; Wiederholung vom 04.10.: 218 in fünf Repos bestätigt, Storage-Restore mit HTTP 401 blockiert |
| Integration und End-to-End | **Nicht durchgeführt.** Vorhandene Testdateien sind kein erfolgreicher Gesamtnachweis |

Die technischen Aussagen beziehen sich auf die [festgehaltenen Revisionen](Quellen). „Im Code vorhanden“ bedeutet nicht automatisch „mit echten Diensten nachgewiesen“. Die Testzahlen und ihre unterschiedliche Herkunft stehen auf [Unit-Tests und Coverage](Unit-Tests-und-Coverage).

## Der rote Faden

1. **Was wollen wir erreichen?** [Stakeholder](Stakeholder), [Anforderungen und Soll-Ist-Abgleich](Anforderungsanalyse), [Anwendungsfälle](Use-Case-Diagramm).
2. **Wie ist es umgesetzt?** [Systemarchitektur](Systemarchitektur), [Technologien](Technologien-und-Programmiersprachen), [Nachrichtenfluss](Nachrichtenfluss), [API](API-und-Kommunikation), [Datenhaltung](Datenhaltung), [Authentifizierung und E2EE](Sicherheit-und-E2EE).
3. **Wie wird es betrieben und geprüft?** [Docker](Dockerumgebung), [Konfiguration](Zugaenge-und-Konfiguration), [Testkonzept](Testkonzept), [Unit-Test-Ergebnisse](Unit-Tests-und-Coverage).
4. **Was lernen wir daraus?** [Herausforderungen](Probleme-bei-der-Umsetzung), [Fazit und Ausblick](Fazit-und-Ausblick), [offene Arbeiten](Offene-Punkte-und-Empfehlungen).

Ergänzend: [Architekturentscheidungen und Theoriebezug](Architekturentscheidungen-und-Vorlesungsbezug), [Diagramme](UML-und-Anforderungsdiagramme), [Quellen und Versionsstand](Quellen).

## Nachrichtenfluss in einem Satz

Das Gateway veröffentlicht das verschlüsselte Event; Storage speichert es und gibt es danach an Delivery weiter; Delivery nutzt Redis, damit das Gateway den Empfänger über WebSocket erreicht. Die Antwort `published` bestätigt nur das Publish, keine Speicherung und keine Anzeige beim Empfänger. Der vollständige Ablauf steht auf [Nachrichtenfluss](Nachrichtenfluss).

## Repositories und Dokumentationsstand

Anwendung und Tests liegen in `Frontend`, `Gateway`, `UserService`, `Storage-Service`, `Delivery-Service` und `Contracts`; `Docker` enthält die gemeinsame Laufzeitkonfiguration. Das Wiki gehört zu `projekt-dokumentation`.

**Stand: 04.10.2026.** Diese Überarbeitung gleicht das vorhandene Wiki und die drei bereitgestellten Kollegenentwürfe mit dem Code ab. Neuere Unit-Test-Dokumentation wurde erhalten und um den Wiederholungslauf ergänzt. Anwendungscode, Cloud-Daten und Betriebs-Konfiguration wurden dabei nicht verändert.
