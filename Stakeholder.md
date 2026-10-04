# Stakeholder

| Stakeholder | Erwartung | Konsequenz für Anforderungen und Nachweise |
|---|---|---|
| Chatbenutzer | Private Nachrichten senden, empfangen und wiederfinden | Verständliche Versandzustände, Zugriffsschutz, E2EE, History |
| Entwicklerteam | Verständliche Verantwortlichkeiten und reproduzierbarer Stand | Gemeinsame Verträge, festgehaltene Versionen, Tests, dokumentierte Konfiguration |
| Betreibende des Prototyps | Dienste starten, Fehler erkennen und Daten bewahren | Startanleitung, Secret-Verwaltung, Logs, Umgang mit Broker-Fehlern und Migrationen |
| Lehrende/Prüfende | Nachvollziehbare Anwendung der Konzepte verteilter Systeme | Architekturbegründung, Theoriebezug, Abgrenzung, Testnachweise und Reflexion |
| Personen mit Verantwortung für Datenschutz und Sicherheit | Begrenzter Zugriff auf Nachrichten und Metadaten | JWT-Prüfung, Benutzerfilter, nachzuweisende RLS-Regeln, minimierte Veröffentlichung von Zugangsdaten |

Die Betriebsrolle ist keine implementierte Administratorrolle innerhalb der Chat-Anwendung. Infrastrukturzugänge und Supabase-Verwaltung liegen außerhalb der fachlichen Benutzeroberfläche. Inhaltsmoderation, serverseitiges Lesen der Klartexte und eine eigene Admin-Konsole gehören nicht zum aktuellen Funktionsumfang.

Das Nutzerverzeichnis macht anderen angemeldeten Benutzern bestätigte Konten und deren als Anzeigenamen verwendete E-Mail-Adressen sichtbar. Es handelt sich nicht um eine individuell freigegebene Kontaktliste. Diese Eigenschaft ist für eine Lehrdemo zu erläutern; daraus wird keine allgemeine Datenschutzkonformität abgeleitet.

Die Stakeholdertabelle ist eine projektspezifische Analyse. Sie beansprucht weder eine formale Normkonformität noch eine tatsächlich durchgeführte Befragung aller genannten Gruppen.

Belege: [U](Quellen#u), insbesondere `SupabaseAuthClient.cs` und `UserDirectoryService.cs`; Modulkontext und Projektskizze [P](Quellen#p).

---

[← Projektvorstellung und Zielsetzung](Home) · [Übersicht](Home) · [Anforderungen und Soll-Ist-Abgleich →](Anforderungsanalyse)
