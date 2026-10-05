# Anforderungen und Anwendungsfälle

[Zur Startseite](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Home)

Dieses Kapitel beschreibt den fachlichen Umfang der vorhandenen Anwendung. Die Kennungen dienen der Zuordnung zu Tests und zum Zielabgleich. „Im Code umgesetzt“ ist kein pauschaler Nachweis, dass jede Kombination aus Client, Konfiguration und externer Infrastruktur erfolgreich betrieben wurde.

## Funktionale Anforderungen

| ID | Anforderung | Umsetzungsstand und Einschränkung |
| --- | --- | --- |
| FA-01 | Benutzer können ein Konto registrieren und sich anmelden. | Oberfläche und Authentifizierungspfad über Gateway, UserService und Supabase vorhanden; E-Mail-Bestätigung hängt von der Supabase-Konfiguration ab. |
| FA-02 | Sitzungen können erneuert und lokal beendet werden. | Access-/Refresh-Token-Verwaltung vorhanden. Abmelden löscht die lokale Sitzung, aber nicht die lokale E2EE-Identität. |
| FA-03 | Angemeldete Benutzer können andere Benutzer als Gesprächspartner auswählen. | Verzeichnis mit E-Mail-Adresse und Anwesenheitsinformation; kein Kontaktfreigabeprozess. |
| FA-04 | Nachrichten werden im Browser vor dem Versand verschlüsselt. | ECDH/AES-GCM für private Gespräche; verwendbare lokale Schlüssel und öffentlicher Schlüssel des Gegenübers sind Voraussetzung. |
| FA-05 | Private Nachrichten werden per WebSocket angenommen und asynchron verarbeitet. | Gateway erzeugt Nachrichten-ID und Zeitstempel und veröffentlicht das Ereignis über RabbitMQ. |
| FA-06 | Eine Nachricht wird vor der vorgesehenen Live-Zustellung gespeichert. | Storage schreibt in Supabase und leitet danach an die Delivery-Queue weiter. Beide Schritte bilden keine gemeinsame Transaktion. |
| FA-07 | Online-Benutzer erhalten gespeicherte Nachrichten über ihre Verbindung. | Delivery prüft Routing/Anwesenheit; Redis und Gateway übernehmen die Live-Weiterleitung. Ein bestätigter Empfang im Browser wird nicht als eigenes Protokoll geführt. |
| FA-08 | Benutzer können ihren Gesprächsverlauf seitenweise laden. | Authentifizierter Verlauf mit Cursor; Entschlüsselung im Browser. Die erforderlichen Zugriffsregeln müssen in Supabase eingerichtet sein. |
| FA-09 | Verbindungsabbrüche werden erkennbar und Wiederverbindungen versucht. | Automatische Versuche vorhanden. Ein durch einen anderen Tab ersetzter Tab verbindet sich nicht automatisch erneut. |
| FA-10 | Die Oberfläche zeigt den Bearbeitungsstand einer Nachricht. | Unter anderem Senden, an die Warteschlange übergeben, gespeichert und unbestätigt; keine Lesequittung. |

## Qualitätsanforderungen

| ID | Qualitätsziel | Konkretisierung im Projekt |
| --- | --- | --- |
| QA-01 | Nachvollziehbare Verantwortlichkeiten | Dienste und Protokolle haben abgegrenzte Aufgaben; das gemeinsame Ereignisformat wird dokumentiert. |
| QA-02 | Vertraulichkeit des Nachrichteninhalts | Server benötigen keinen Klartext; Vertrauen in ausgelieferten Browsercode und Schlüsselverzeichnis bleibt erforderlich. |
| QA-03 | Kontrollierter Zugriff | Gültige Benutzeridentität, Prüfung von Sender/Empfänger und Datenbankregeln; keine fremde Historie allein durch Änderung einer URL. |
| QA-04 | Konsistente Verarbeitung bei Wiederholung | Nachrichten-ID, Ignorieren bereits gespeicherter IDs und Zusammenführung im Client verringern Duplikate; keine Ende-zu-Ende-Exactly-once-Garantie. |
| QA-05 | Wiederaufnahme nach Unterbrechung | Gespeicherte Historie kann nachgeladen werden; Live-Ereignisse über Redis sind nicht dauerhaft gepuffert. |
| QA-06 | Reproduzierbarkeit | Versionierte Komponenten, explizite Konfiguration, Setup- und Testanleitung; fehlendes Basisschema und unterschiedliche Konfigurationsnamen sind dokumentierte Grenzen. |
| QA-07 | Skalierung und Ausfallsicherheit | Ursprüngliche Projektziele; in der aktuellen Einzel-Gateway-Konfiguration nicht vollständig nachgewiesen. |

Eine garantierte maximale Latenz, ein bestimmter Durchsatz oder eine prozentuale Verfügbarkeit werden nicht zugesichert. Dafür fehlen reproduzierbare Messreihen unter einer definierten Last und Topologie.

## Übersicht der Benutzerinteraktionen

```mermaid
flowchart LR
    U["Benutzer"]
    subgraph ECS["EVA Chat System: fachliche Benutzerfunktionen"]
        A["Registrieren und anmelden"]
        B["Gesprächspartner auswählen"]
        C["Private Nachricht senden"]
        D["Private Nachricht empfangen"]
        E["Verlauf nachladen"]
        F["Abmelden"]
    end
    U --> A
    U --> B
    U --> C
    U --> D
    U --> E
    U --> F
```

Die Darstellung ist eine Übersicht der Interaktionen, kein formales UML-Use-Case-Diagramm. Interne Komponenten wie RabbitMQ oder Storage sind hier keine Benutzerrollen. Die technische Zusammenarbeit ist in der [Systemarchitektur](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Systemarchitektur) dargestellt.

## UC-01: Konto registrieren und anmelden

**Ziel:** Eine gültige Sitzung erhalten, um geschützte Funktionen zu nutzen.  
**Anforderungen:** FA-01, FA-02, QA-03.

Der Benutzer öffnet die Registrierung, gibt E-Mail-Adresse und Passwort einschließlich Bestätigung ein und sendet das Formular. Nach erfolgreicher Registrierung folgt gegebenenfalls die konfigurierte E-Mail-Bestätigung. Bei der Anmeldung werden die Zugangsdaten über Gateway und UserService von Supabase Auth geprüft. Das Frontend übernimmt die Sitzung und öffnet den geschützten Chatbereich.

Ungültige Eingaben, abgelehnte Zugangsdaten oder eine nicht erreichbare Authentifizierung führen zu einer sichtbaren Fehlermeldung. Sie begründen keine gültige Sitzung. Eine erfolgreiche Anmeldung allein garantiert noch keine verwendbare E2EE-Identität; diese wird getrennt initialisiert und geprüft.

**Prüfbares Ergebnis:** Mit gültiger Sitzung ist der Chatbereich zugänglich; geschützte Serveraufrufe ohne gültiges Token werden abgewiesen.

## UC-02: Gesprächspartner auswählen

**Ziel:** Ein privates Gespräch mit einem anderen Konto öffnen.  
**Voraussetzung:** Gültige Sitzung.  
**Anforderungen:** FA-03, FA-08.

Das Frontend lädt das Benutzerverzeichnis. Der Benutzer wählt einen Gesprächspartner aus. Daraufhin lädt der Client die erste Seite des gemeinsamen Verlaufs und entschlüsselt die verfügbaren Nachrichten. Der private Raum wird intern beim Speichern von Nachrichten ermittelt beziehungsweise angelegt; der Benutzer muss keinen Raum konfigurieren.

Fehlt dem Gesprächspartner ein öffentlicher Schlüssel, ist der verschlüsselte Versand an dieses Konto noch nicht möglich. Eine angezeigte Online-Markierung ist zeitabhängig und kann bei einem Verbindungsabbruch vorübergehend veraltet sein.

**Prüfbares Ergebnis:** Nur das gewählte Gespräch wird angezeigt; ein zunächst leerer Verlauf ist von einem Abruf- oder Entschlüsselungsfehler unterscheidbar.

## UC-03: Private Nachricht senden

**Ziel:** Eine Nachricht für den gewählten Empfänger in den Verarbeitungsfluss übergeben.  
**Voraussetzungen:** Gültige Sitzung, verwendbare WebSocket-Verbindung und Schlüssel beider Beteiligten.  
**Anforderungen:** FA-04 bis FA-06, FA-10, QA-02 und QA-04.

1. Der Benutzer gibt einen nicht leeren Text mit höchstens 4.000 Zeichen ein.
2. Der Browser verschlüsselt den Text und erzeugt ein versioniertes Envelope.
3. Das Frontend sendet Envelope, Ziel-ID und Anfragenkennung an das Gateway.
4. Das Gateway prüft die Eingabe und die Zuordnung zur angemeldeten Identität, erzeugt eine Nachrichten-ID und veröffentlicht das Ereignis.
5. Das Frontend ordnet die Antwort dem Sendeversuch zu. Storage verarbeitet die Nachricht anschließend unabhängig von der WebSocket-Antwort.

Die Rückmeldung `published` bedeutet, dass der Publish-Aufruf erfolgreich abgeschlossen wurde. Sie beweist weder Datenbankspeicherung noch Empfang oder Lesen. Beim Sender entsteht die Anzeige „Gespeichert“ erst durch Nachladen des gespeicherten Verlaufs; eine eigene Live-Speicherquittung fehlt. Bei fehlender Bestätigung zeigt die Oberfläche einen unbestätigten Zustand. Sie sendet eine unbestätigte Nachricht nicht automatisch erneut; manuelles erneutes Senden kann ein neues fachliches Duplikat erzeugen.

**Prüfbares Ergebnis:** Der Server erhält den verschlüsselten Inhalt und setzt die Senderidentität selbst. Die Oberfläche stellt den tatsächlichen Bestätigungsgrad dar.

## UC-04: Nachricht empfangen und Verlauf wiederherstellen

**Ziel:** Eine Nachricht live oder nachträglich lesen.  
**Voraussetzungen:** Gültige Sitzung und die zum Envelope passende lokale Schlüsselidentität.  
**Anforderungen:** FA-07 bis FA-09, QA-02 bis QA-05.

Nach erfolgreicher Speicherung versucht Delivery die Live-Weiterleitung. Das Gateway sendet das Ereignis an die passende lokale Verbindung. Der Browser prüft die Teilnehmerzuordnung, entschlüsselt die Nachricht und führt sie mit bereits geladenen Einträgen zusammen.

War der Empfänger offline oder ging das Live-Signal verloren, ist der Datenbankverlauf der Wiederaufnahmeweg. Beim Öffnen eines Gesprächs oder nach Wiederverbindung werden gespeicherte Nachrichten nachgeladen; weitere Seiten stehen über die Historienfunktion zur Verfügung. Eine manipulierte oder mit den vorhandenen Schlüsseln nicht entschlüsselbare Nachricht wird als Fehler dargestellt.

**Prüfbares Ergebnis:** Dieselbe gespeicherte Nachrichten-ID erscheint bei überlappendem Live- und Historienabruf nicht doppelt. Das Verfahren setzt erhaltene lokale Schlüssel voraus.

## UC-05: Sitzung beenden

**Ziel:** Die aktuelle lokale Anmeldung beenden.  
**Anforderung:** FA-02.

Die Anwendung versucht eine serverseitige Abmeldung und entfernt ihre lokale Sitzung auch dann, wenn dieser Aufruf scheitert. Die verschlüsselungsrelevanten Schlüssel bleiben erhalten. Das Verhalten eines bereits geöffneten WebSockets und die Laufzeit seiner Authentifizierung sind getrennt von der HTTP-Sitzung zu betrachten; siehe [Sicherheit und E2EE](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Sicherheit-und-E2EE).

## Abgrenzung

Nicht zum aktuellen Benutzerumfang gehören globale oder Gruppenräume, Mitgliedschaftsverwaltung, Dateianhänge, Passwortwiederherstellung in der eigenen Oberfläche, Lesequittungen, Schlüsselwiederherstellung und geräteübergreifende Schlüsselverwaltung. Diese Funktionen werden auch dann nicht als umgesetzt geführt, wenn ältere Entwürfe sie beschreiben.

**Implementierungsbelege:** [Benutzerhandbuch](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Benutzerhandbuch), [API und Kommunikation](https://github.com/EVA-ECS/projekt-dokumentation/wiki/API-und-Kommunikation), [Datenhaltung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Datenhaltung) und [Sicherheit und E2EE](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Sicherheit-und-E2EE) verlinken die maßgeblichen Quellcodedateien. Zugehörige Prüffälle stehen unter [Tests und Qualitätssicherung](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Tests-und-Qualitaetssicherung).
