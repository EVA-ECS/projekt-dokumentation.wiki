# Stakeholderanalyse

## 1. Einleitung

Die Entwicklung komplexer Softwaresysteme beginnt nicht mit der Auswahl geeigneter Technologien oder der Definition einer Systemarchitektur, sondern mit der Identifikation der Personen und Organisationen, die das System nutzen, betreiben oder von dessen Eigenschaften betroffen sind. Diese Personen oder Gruppen werden im Requirements Engineering als **Stakeholder** bezeichnet.

Die frühzeitige Identifikation relevanter Stakeholder bildet einen wesentlichen Bestandteil des Requirements Engineerings, da funktionale und nichtfunktionale Anforderungen aus deren Bedürfnissen, Zielen und Erwartungen abgeleitet werden. Werden relevante Stakeholder nicht berücksichtigt, besteht die Gefahr, dass wichtige Anforderungen unvollständig erhoben werden und das entwickelte System die tatsächlichen Bedürfnisse seiner späteren Nutzer oder Betreiber nicht erfüllt.

Sharp, Finkelstein und Galal (1999) betonen, dass eine angemessene, rechtzeitige und effektive Einbindung relevanter Stakeholder von zentraler Bedeutung für den Requirements-Engineering-Prozess ist. Gleichzeitig weisen die Autoren darauf hin, dass die Identifikation aller relevanten Stakeholder in der wissenschaftlichen Literatur häufig weniger Beachtung erhält als nachgelagerte Bereiche wie die Anforderungserhebung oder die Analyse unterschiedlicher Sichtweisen. Dadurch besteht die Gefahr, dass wichtige Interessengruppen übersehen und daraus resultierende Anforderungen nicht berücksichtigt werden.

Eine aktuelle Systematic Literature Review bestätigt diese Erkenntnisse. Khan et al. (2022) zeigen, dass die systematische Identifikation relevanter Stakeholder maßgeblich zur Qualität der erhobenen Anforderungen beiträgt und die Zufriedenheit der späteren Endanwender verbessert. Gleichzeitig verdeutlicht die Studie, dass bis heute keine allgemein gültige Methode zur Stakeholderidentifikation existiert und diese daher an das jeweilige Projekt angepasst werden muss.

Für das vorliegende Projekt wird die Stakeholderanalyse auf Grundlage des Projektziels sowie der bestehenden Systemarchitektur durchgeführt. Ziel der Analyse ist es, die relevanten Interessengruppen des verteilten Echtzeit-Chat-Systems systematisch zu identifizieren, deren Erwartungen an das System zu beschreiben und diese mit der bestehenden Anforderungsanalyse in Beziehung zu setzen. Dadurch wird nachvollziehbar, weshalb bestimmte funktionale und nichtfunktionale Anforderungen für das System notwendig sind und welche Stakeholder diese Anforderungen begründen.

Die Stakeholderanalyse ersetzt dabei nicht die bestehende Anforderungsanalyse, sondern ergänzt diese um die fachliche Begründung der zugrunde liegenden Anforderungen. Sie bildet somit die Verbindung zwischen Projektziel, Anforderungsanalyse und Systemarchitektur.

---

## 2. Wissenschaftliche Grundlage

Stakeholder werden im Requirements Engineering als Personen, Gruppen oder Organisationen verstanden, die Einfluss auf ein Softwaresystem besitzen oder selbst von dessen Entwicklung beziehungsweise Nutzung betroffen sind. Ihre Anforderungen bilden die Grundlage für die spätere Spezifikation funktionaler und nichtfunktionaler Systemeigenschaften.

Sharp, Finkelstein und Galal (1999) beschreiben die Identifikation relevanter Stakeholder als einen grundlegenden Schritt des Requirements Engineerings. Sie stellen fest, dass zwar zahlreiche Arbeiten Beispiele oder Kategorien von Stakeholdern nennen, jedoch nur wenige Ansätze eine systematische Identifikation der tatsächlich relevanten Stakeholder eines konkreten Softwaresystems unterstützen. Dadurch können Anforderungen unvollständig erhoben werden oder wichtige Interessengruppen unberücksichtigt bleiben.

Die Ergebnisse der Systematic Literature Review von Khan et al. (2022) bestätigen diese Aussage. Die Autoren analysieren verschiedene Verfahren zur Stakeholderidentifikation und zeigen, dass eine systematische Identifikation relevanter Stakeholder die Qualität der Anforderungen verbessert, Projektrisiken reduziert und wesentlich zur Zufriedenheit späterer Endanwender beiträgt. Darüber hinaus wird deutlich, dass unterschiedliche Stakeholdergruppen unterschiedliche Anforderungen an dasselbe Softwaresystem stellen und deshalb bereits zu Beginn eines Softwareprojekts berücksichtigt werden sollten.

Auch die internationale Norm ISO/IEC/IEEE 29148 beschreibt Requirements Engineering als einen strukturierten Prozess zur Ermittlung, Dokumentation und Verwaltung von Anforderungen. Dabei bilden die Bedürfnisse der Stakeholder den Ausgangspunkt für die spätere Spezifikation von Systemanforderungen sowie deren Nachverfolgbarkeit während des gesamten Entwicklungsprozesses.

Für das verteilte Echtzeit-Chat-System bedeutet dies, dass die identifizierten Stakeholder die Grundlage für die später definierten funktionalen Anforderungen (z. B. Echtzeitkommunikation, Ende-zu-Ende-Verschlüsselung oder Gruppenverwaltung) sowie die nichtfunktionalen Anforderungen (z. B. Skalierbarkeit, Sicherheit oder Ausfallsicherheit) bilden.


## Literaturverzeichnis 

Sharp, H., Finkelstein, A. & Galal, G. 1999, 'Stakeholder Identification in the Requirements Engineering Process', Proceedings of the Tenth International Workshop on Database and Expert Systems Applications (DEXA '99), IEEE Computer Society, Florence, Italy, S. 387–391, DOI: 10.1109/DEXA.1999.795198.

Khan, F. M., Khan, J. A., Niazi, I. K., Almasoud, A. S., Abdelmaboud, A. & Hamza, M. A. M. 2022, 'A Comparative Systematic Analysis of Stakeholder's Identification Methods in Requirements Elicitation', IEEE Access, Bd. 10, S. 30982–31011, DOI: 10.1109/ACCESS.2022.3152073.

ISO/IEC/IEEE 2018, *ISO/IEC/IEEE 29148:2018 Systems and software engineering — Life cycle processes — Requirements engineering*, ISO/IEC/IEEE Standard, <https://www.iso.org/standard/72089.html> [Zugriffsdatum: 2. August 2026].