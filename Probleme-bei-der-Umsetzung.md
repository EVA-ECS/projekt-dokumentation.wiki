# Herausforderungen bei der Umsetzung

Die wichtigsten Herausforderungen lagen an den Übergängen zwischen den Services: gemeinsame Datenverträge, Konfiguration, Schlüsselverwaltung und die Frage, wann eine Nachricht als erfolgreich verarbeitet gilt. Die folgenden Punkte unterscheiden vorhandene Lösungen und weiterhin offene Grenzen. Eine nicht belegte Meeting-, Zeit- oder Fehlerhistorie wird daraus nicht erfunden.

## 1. Gemeinsame Verträge und Paket-Zugriff

Gateway, Storage und Delivery müssen dasselbe Nachrichtenformat verstehen. Gateway und Delivery verwenden ein benachbartes Contracts-Projekt; Storage verwendet ein privates NuGet-Paket. Dadurch hängen Builds von unterschiedlichen Bezugswegen ab.

**Konkreter Befund:** Beim erneuten Testlauf am 04.10.2026 konnten die Storage-Tests wegen HTTP 401 beim Paket-Restore nicht starten. Der frühere Wiki-Bericht dokumentiert einen erfolgreichen Lauf mit 21 Storage-Fällen. Das zeigt, dass reproduzierbare Tests neben Testcode auch nachvollziehbare Paketberechtigungen benötigen.

**Lerneffekt:** Versionen, Build-Kontexte und Paket-Zugänge gemeinsam dokumentieren. Ein beliebiges Upgrade der Contracts-Version ist kein Ersatz für Kompatibilitätsprüfung. Siehe [Technologien](Technologien-und-Programmiersprachen) und [Testergebnisse](Unit-Tests-und-Coverage).

## 2. Konfiguration über mehrere Dienste hinweg

Im Container bezeichnet `localhost` den jeweiligen Container. Zusätzlich müssen .NET-Konfigurationsnamen und Redis-Schlüsselpräfixe exakt zusammenpassen. Die geprüfte Delivery-Konfiguration enthält `localhost` und `presence:`, während der Gateway-Pfad `eva-chat:online:` verwendet. Die Compose-Variable `RABBITMQ_HOST` wird im Delivery-Options-Binding nicht automatisch zu `RabbitMQ:Host`.

**Grenze:** Ohne passende zusätzliche Overrides ist ein funktionierender Live-Pfad aus den eingecheckten Dateien nicht ableitbar. Bestehende lokale Overrides wurden nicht als Teil eines reproduzierbaren Gesamtlaufs nachgewiesen.

**Lerneffekt:** Konfiguration ist Teil der Anwendung. Einen Dienst erfolgreich zu bauen oder einen Health-Endpunkt zu erreichen, prüft noch nicht die vollständige Nachrichtenkette. Ein konkreter Korrekturvorschlag steht unter [Dockerumgebung](Dockerumgebung); er wird nicht als bereits angewendeter Fix ausgegeben.

## 3. Asynchrone Verarbeitung und verständliche Statuswerte

Ein erfolgreicher Gateway-Publish, ein Datenbank-Commit und die Anzeige beim Empfänger sind verschiedene Ereignisse. Storage wartet deshalb seine Speicherung ab, bevor es an Delivery weitergibt. Eine gemeinsame Transaktion zwischen Datenbank und RabbitMQ ist jedoch nicht implementiert.

**Vorhandene Lösung:** `published` bezeichnet nur die Broker-Veröffentlichung. History und Nachrichten-ID helfen beim Nachladen und Zusammenführen; ein Timeout bleibt `unconfirmed`.

**Grenze:** Daraus folgen keine Lesequittung, keine garantierte Live-Zustellung und keine globale Exactly-once-Garantie. Unit-Tests prüfen ausgewählte Reihenfolgen und Fehler; reale Broker-/Datenbankausfälle wurden nicht durch Integrationstests nachgewiesen.

## 4. E2EE und Browserbindung

Die private Identität liegt im Browser. Das schützt den normalen Nachrichtenpfad vor Klartextverarbeitung im Backend, erschwert aber einen Browser- oder Gerätewechsel.

**Vorhandene Lösung:** Das Frontend ersetzt einen bereits veröffentlichten Schlüssel nicht still, wenn der passende lokale private Schlüssel fehlt.

**Grenze:** In einem neuen Browser kann dadurch bereits die normale Initialisierung scheitern. Das betrifft nicht nur alte Nachrichten. Recovery, Multi-Device und ein vollständiges Schlüsselwechselverfahren fehlen. [Sicherheit und E2EE](Sicherheit-und-E2EE) beschreibt diese Grenzen.

## 5. Testtiefe: Unit-Tests allein reichen für den Gesamtpfad nicht

Wir haben die Unit-Tests umgesetzt und durchgeführt. **Integrations- und End-to-End-Tests haben wir nicht durchgeführt.** Damit können wir einzelne Funktionen und Fehlerreaktionen bewerten, aber das Zusammenspiel aller echten Dienste noch nicht vollständig absichern.

Mocks liefern kontrollierte Antworten. Sie zeigen beispielsweise, dass Storage erst nach erfolgreicher Speicherung weiterleitet. Sie beweisen nicht, dass die tatsächliche Datenbank korrekt eingerichtet ist oder dass der Broker Nachrichten nach einem Ausfall richtig erneut zustellt. Auch im Frontend simulierte Eingaben ersetzen keinen vollständigen Browserdurchlauf.

**Lerneffekt:** Ein gemeinsamer Testbefehl und hohe Coverage sind eine gute Grundlage. Die nächste Prüfaufgabe ist ein kleiner, reproduzierbarer echter Systemtest. Vorhandene Playwright-/Anwendungstestdateien müssen dafür zuerst an eine passende Testumgebung angebunden werden. Ursachen wie Zeitdruck oder konkrete Teamprobleme werden hier nicht behauptet, solange das Team sie nicht bestätigt hat.

## 6. Ursprüngliches Ziel und erreichter Umfang

Die Projektskizze verlangt mindestens zwei Chatknoten und Nachrichtenkommunikation zwischen diesen Knoten. Der geprüfte Standardaufbau betreibt ein Gateway; private E2EE und getrennte Verarbeitungsservices sind hinzugekommen.

**Lerneffekt:** Mehr unterschiedliche Services sind nicht dasselbe wie mehrere Instanzen desselben Chat-Servers. M1/M2 bleiben ohne Mehrknotennachweis oder dokumentierte Umfangsänderung offen. Sie werden nicht als optionales Wunschfeature umgedeutet.

## 7. Dokumentation als gemeinsame Schnittstelle

Im alten Wiki standen neue und alte Modelle nebeneinander: doppelte Diagrammseiten, geplante Tickets/Gruppen und aktuelle private Nachrichten. Dazu kamen Testberichte mit unterschiedlichen Ständen.

**Dokumentationslösung:** Ein zentraler Nachrichtenfluss, feste Quellenrevisionen, getrennte Soll-/Ist-/Testaussagen und Verweisseiten für alte Links. Weiter geht es mit [Fazit und Ausblick](Fazit-und-Ausblick); konkrete nächste Arbeiten stehen auf [Offene Punkte](Offene-Punkte-und-Empfehlungen).

Belege: [P](Quellen#p), [C](Quellen#c), [G](Quellen#g), [S](Quellen#s), [D](Quellen#d), [F](Quellen#f), [K](Quellen#k) und [Unit-Test-Bericht](Unit-Tests-und-Coverage).

---

[← Unit-Tests und Coverage](Unit-Tests-und-Coverage) · [Übersicht](Home) · [Fazit und Ausblick →](Fazit-und-Ausblick)
