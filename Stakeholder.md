# Stakeholderanalyse

## 1. Einleitung

Die Stakeholderanalyse verbindet die fachlichen Erwartungen an das System mit den daraus abgeleiteten funktionalen und nichtfunktionalen Anforderungen.

Für EVA sind insbesondere diejenigen Gruppen relevant, die das System benutzen, betreiben, entwickeln, sicherheitstechnisch bewerten oder im Hochschulkontext betreuen.

## 2. Stakeholder

| Stakeholder | Interesse | Relevante Anforderungen |
|---|---|---|
| Endbenutzer | sichere, schnelle und zuverlässige Kommunikation | Echtzeitkommunikation, E2EE, Verlauf, Verfügbarkeit |
| Administratoren / DevOps | stabiler und nachvollziehbarer Betrieb | Healthchecks, Containerisierung, Skalierbarkeit, Logging |
| Entwicklerteam | klare Servicegrenzen und Wartbarkeit | Modularität, Tests, APIs, Dokumentation |
| Datenschutz- und Sicherheitsverantwortliche | Schutz personenbezogener Kommunikation | JWT, RLS, E2EE, Secret-Management |
| Projektbetreuer / Hochschule | nachvollziehbare technische Umsetzung | Architekturbegründung, Tests, Dokumentation |

## 3. Endbenutzer

Endbenutzer erwarten, dass Nachrichten schnell zugestellt, bei Bedarf wieder geladen und vor unbefugtem Mitlesen geschützt werden. Daraus ergeben sich insbesondere WebSocket-Kommunikation, persistente Speicherung und Ende-zu-Ende-Verschlüsselung.

## 4. Administratoren / DevOps

Diese Gruppe benötigt reproduzierbare Deployments, Healthchecks und klar getrennte Infrastrukturkomponenten. Docker Compose, Traefik, Redis und RabbitMQ adressieren diese Anforderungen.

## 5. Entwicklerteam

Die Aufteilung in Gateway, UserService, Storage-Service und Delivery-Service reduziert Verantwortungsüberschneidungen. Gemeinsame Contracts definieren die Nachrichtenstruktur zwischen Services.

## 6. Datenschutz und Sicherheit

Da EVA private Kommunikationsdaten verarbeitet, müssen Authentifizierung, Autorisierung, Datenbankzugriff und Kryptografie getrennt betrachtet werden. Der private E2EE-Schlüssel verbleibt auf dem Client; Backend-Secrets dürfen nicht öffentlich dokumentiert werden.

## 7. Projektbetreuer / Hochschule

Neben der Funktionalität sind Nachvollziehbarkeit, wissenschaftliche Begründung und Testbarkeit relevant. Das Wiki dokumentiert deshalb nicht nur Technologien, sondern auch Datenflüsse, Grenzen und offene Punkte.

## 8. Wissenschaftliche Grundlage

Die Stakeholderanalyse orientiert sich an etablierten Arbeiten des Requirements Engineerings, insbesondere an Sharp, Finkelstein und Galal (1999), Khan et al. (2022) sowie ISO/IEC/IEEE 29148:2018.
