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

---

# 3. Stakeholderanalyse

Auf Grundlage des Projektziels, der bestehenden Systemarchitektur sowie der wissenschaftlichen Literatur wurden die relevanten Stakeholder des verteilten Echtzeit-Chat-Systems identifiziert. Die Analyse orientiert sich an den Empfehlungen von Sharp et al. (1999) sowie Khan et al. (2022), wonach Stakeholder frühzeitig identifiziert werden sollten, um funktionale und nichtfunktionale Anforderungen vollständig und nachvollziehbar ableiten zu können.

Für das vorliegende Projekt wurden fünf zentrale Stakeholdergruppen identifiziert.

| Stakeholder | Interesse am System | Daraus resultierende Anforderungen |
|-------------|---------------------|------------------------------------|
| **Endbenutzer** | Sichere, schnelle und zuverlässige Kommunikation | Echtzeitkommunikation, Ende-zu-Ende-Verschlüsselung, Gruppenchats, Offline-Synchronisation, Integrität der Nachrichten |
| **Systemadministratoren / DevOps** | Stabiler Betrieb, Überwachung und Skalierbarkeit | Hohe Verfügbarkeit, horizontale Skalierung, Monitoring, Wartbarkeit |
| **Entwicklerteam** | Klare Systemstruktur und einfache Erweiterbarkeit | Modulare Microservices, dokumentierte Schnittstellen, Testbarkeit |
| **Datenschutz- und Sicherheitsverantwortliche** | Schutz personenbezogener Daten und sicherer Nachrichtenaustausch | Verschlüsselung, sichere Authentifizierung, Zugriffskontrolle, Datenschutz |
| **Projektbetreuer / Hochschule** | Wissenschaftlich nachvollziehbare Umsetzung des Projekts | Dokumentation, Begründung der Architekturentscheidungen, Testbarkeit |

## Endbenutzer

Die Endbenutzer stellen die wichtigste Stakeholdergruppe des Systems dar. Sie erwarten eine zuverlässige Echtzeitkommunikation sowie den Schutz ihrer persönlichen Nachrichten vor unbefugtem Zugriff. Darüber hinaus soll das System auch bei temporären Verbindungsabbrüchen eine spätere Synchronisation der Nachrichten ermöglichen.

Aus diesen Anforderungen ergeben sich insbesondere die funktionalen Anforderungen an Echtzeitkommunikation, Ende-zu-Ende-Verschlüsselung, digitale Signaturen, Gruppenverwaltung sowie Offline-Synchronisation.

## Systemadministratoren / DevOps

Administratoren sind für den Betrieb und die Wartung des Systems verantwortlich. Ihr Interesse liegt insbesondere in einer stabilen und skalierbaren Systemarchitektur, welche Lastspitzen verarbeiten und Ausfälle einzelner Komponenten möglichst kompensieren kann.

Hieraus ergeben sich vor allem nichtfunktionale Anforderungen hinsichtlich Skalierbarkeit, Wartbarkeit, Verfügbarkeit und Fehlerbehandlung.

## Entwicklerteam

Das Entwicklerteam benötigt eine klar strukturierte Softwarearchitektur mit eindeutig definierten Verantwortlichkeiten der einzelnen Microservices. Eine modulare Architektur erleichtert zukünftige Erweiterungen sowie die Wartung einzelner Komponenten.

Daraus ergeben sich insbesondere Anforderungen hinsichtlich Modularität, Dokumentation, Testbarkeit und klar definierter Schnittstellen zwischen den einzelnen Diensten.

## Datenschutz- und Sicherheitsverantwortliche

Da das Chat-System personenbezogene Kommunikationsdaten verarbeitet, besitzen Datenschutz und Informationssicherheit eine besondere Bedeutung. Ziel ist es, dass ausschließlich berechtigte Kommunikationspartner Nachrichten lesen können und private Schlüssel niemals das Endgerät verlassen.

Hieraus ergeben sich Anforderungen an Ende-zu-Ende-Verschlüsselung, sichere Authentifizierung, Zugriffskontrolle sowie den Schutz personenbezogener Daten.

## Projektbetreuer / Hochschule

Da das System im Rahmen eines Hochschulprojekts entwickelt wird, stellen auch die Projektbetreuer eine relevante Stakeholdergruppe dar. Neben der technischen Funktionalität wird insbesondere Wert auf eine nachvollziehbare Dokumentation, wissenschaftlich begründete Architekturentscheidungen sowie eine überprüfbare Implementierung gelegt.

Diese Anforderungen spiegeln sich vor allem in einer strukturierten Dokumentation, einer begründeten Architektur sowie einer nachvollziehbaren Anforderungsanalyse wider.

---

# 4. Zusammenhang mit der Anforderungsanalyse

Die identifizierten Stakeholder bilden die fachliche Grundlage für die in der Anforderungsanalyse definierten funktionalen und nichtfunktionalen Anforderungen. Während die Stakeholderanalyse beschreibt, **wer** Anforderungen an das System stellt und **warum** diese entstehen, konkretisiert die Anforderungsanalyse diese Erwartungen in überprüfbare Systemanforderungen.

Die folgende Tabelle zeigt beispielhaft den Zusammenhang zwischen den identifizierten Stakeholdern und den daraus resultierenden Anforderungen.

| Stakeholder | Funktionale Anforderungen | Nichtfunktionale Anforderungen |
|-------------|--------------------------|--------------------------------|
| **Endbenutzer** | Echtzeitkommunikation, Benutzerverwaltung, Gruppenverwaltung, E2EE, Nachrichtenzustellung | Sicherheit, Datenschutz, Performance |
| **Systemadministratoren / DevOps** | Monitoring, Systembetrieb | Skalierbarkeit, Wartbarkeit, Verfügbarkeit |
| **Entwicklerteam** | Klare Servicegrenzen | Modularität, Testbarkeit, Erweiterbarkeit |
| **Datenschutz- und Sicherheitsverantwortliche** | Authentifizierung, Zugriffskontrolle | Vertraulichkeit, Integrität |
| **Projektbetreuer / Hochschule** | Dokumentation | Nachvollziehbarkeit, Qualitätssicherung |

Die in der Anforderungsanalyse definierten funktionalen Anforderungen zur Echtzeitkommunikation, Authentifizierung, Benutzerverwaltung, Ende-zu-Ende-Verschlüsselung sowie Nachrichtenpersistenz lassen sich somit unmittelbar auf die Bedürfnisse der Endbenutzer und Systembetreiber zurückführen. Gleichzeitig begründen die Interessen der Administratoren und Entwickler die nichtfunktionalen Anforderungen hinsichtlich Skalierbarkeit, Wartbarkeit, Sicherheit und Testbarkeit.

Die Stakeholderanalyse ergänzt damit die bestehende Anforderungsanalyse um die fachliche Herleitung der Anforderungen und stellt den Zusammenhang zwischen Projektziel, Anforderungen und Systemarchitektur her.