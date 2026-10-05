# Benutzerhandbuch

EVA-ECS bietet im aktuellen Stand einen privaten Textchat zwischen zwei angemeldeten Personen. Die Weboberfläche unterstützt Registrierung, Anmeldung, die Auswahl anderer Konten, verschlüsselten Nachrichtenversand und das Nachladen gespeicherter Gespräche. Diese Anleitung beschreibt die vorhandenen Funktionen; Betriebsaufbau und Start stehen unter [Installation und Betrieb](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Installation-und-Betrieb).

## Voraussetzungen

Für den Chat wird ein Browser benötigt, der Web Crypto und IndexedDB bereitstellt. Der Verschlüsselungscode prüft beide Funktionen vor dem Verbindungsaufbau. Obwohl das Frontend auf Expo und React Native aufbaut und native Startskripte enthält, ist damit keine funktionsfähige native E2EE-App nachgewiesen: Der aktuelle Verschlüsselungspfad verwendet ausdrücklich Browser-APIs.

Jedes Konto ist an seinen zunächst verwendeten Browser und dessen Profil beziehungsweise gespeicherte Websitedaten gebunden. Für eine Vorführung mit zwei Personen eignen sich zwei dauerhaft getrennte Browserprofile. Nach der erstmaligen Einrichtung müssen die jeweiligen Konten im selben Profil weiterbenutzt werden. Das Löschen der Websitedaten oder ein neues Profil entfernt beziehungsweise ersetzt den benötigten privaten Schlüssel nicht auf kontrollierte Weise; es gibt derzeit keine Wiederherstellung.

## Konto erstellen und anmelden

1. Die bereitgestellte Weboberfläche öffnen und **Registrieren** auswählen.
2. E-Mail-Adresse, Passwort und die Wiederholung des Passworts eingeben.
3. **Konto erstellen** auswählen. Die Oberfläche prüft ausgefüllte Felder und übereinstimmende Passwörter. Der UserService verlangt ein Passwort mit mindestens sechs Zeichen; zusätzliche Vorgaben können von der Authentifizierungsinstanz kommen.
4. Die angezeigte Rückmeldung beachten. Wenn eine E-Mail-Bestätigung erforderlich ist, diese vor der Anmeldung abschließen.
5. Über **Zur Anmeldung** zurückkehren und mit E-Mail-Adresse und Passwort anmelden.

Nach erfolgreicher Anmeldung wird die Chatansicht geöffnet. Die Anwendung stellt eine gespeicherte Sitzung beim nächsten Öffnen wieder her und versucht, ablaufende Zugangstokens zu erneuern. Eine erfolgreiche Anmeldung allein bedeutet noch nicht, dass Verschlüsselung und Chatverbindung bereit sind: Der Hinweis unter dem Eingabefeld zeigt zunächst **E2EE-Schlüssel wird vorbereitet …** und anschließend die lokale Verschlüsselung vor dem Senden an.

Quellbelege: [Registrierung](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/app/register.tsx), [Anmeldung](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/app/sign-in.tsx), [Sitzungsverwaltung](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/auth/auth-context.tsx) und [Validierung der Kontodaten](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Models/ApiContracts.cs).

## Gespräch auswählen

Die Seitenleiste zeigt andere bestätigte Konten mit ihrer E-Mail-Adresse als Anzeigename und ihrem Online-/Offline-Status. Das eigene Konto erscheint dort nicht. Die Liste wird beim Öffnen und anschließend ungefähr alle 30 Sekunden aktualisiert. Es handelt sich um ein gemeinsames Nutzerverzeichnis, nicht um eine individuell freigegebene Kontaktliste.

Ein Klick auf einen Eintrag öffnet das private Gespräch. Auf breiten Fenstern stehen Liste und Gespräch nebeneinander. Bei einer Fensterbreite unter 760 Pixeln wechseln sie sich ab; **Zur Chatliste** führt zurück zur Auswahl. Diese Anpassung an kleine Bildschirme beschreibt die Weboberfläche und ist kein Nachweis einer nativen mobilen App.

Der Online-Status beruht auf Verbindungsinformationen des Systems. Er kann verzögert sein und sagt nicht aus, dass die Person gerade den Chat liest. Nachrichten an ein offline angezeigtes Konto können gespeichert und später aus dem Verlauf geladen werden. Voraussetzung für die Verschlüsselung ist, dass dieses Konto bereits seinen öffentlichen Schlüssel veröffentlicht hat. Dazu muss es den Chat zuvor erfolgreich im vorgesehenen Browser geöffnet haben.

Die sichtbaren Schaltflächen **Neuen Chat starten** und **Weitere Optionen** besitzen im aktuellen Stand keine hinterlegte Aktion. Gespräche werden durch die Auswahl einer Person aus der Liste geöffnet.

Quellbelege: [Chatoberfläche](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/components/chat-workspace.tsx) und [Nutzerverzeichnis](https://github.com/EVA-ECS/UserService/blob/cbb8937834f0666d4088ba8ee7d5aee583ccdc2f/Services/UserDirectoryService.cs).

## Nachrichten schreiben und den Status verstehen

Eine Nachricht in **Nachricht schreiben …** eingeben und über die Pfeilschaltfläche senden. Im Browser sendet auch **Enter**; **Shift + Enter** erzeugt einen Zeilenumbruch. Leere Nachrichten werden nicht gesendet. Das Eingabefeld ist auf 4.000 Zeichen begrenzt. Während der Verschlüsselung und Übergabe wird ein erneuter Versand über die Oberfläche gesperrt.

Eigene Nachrichten erscheinen zunächst vorläufig im Gespräch. Der Status unterscheidet die einzelnen Verarbeitungsschritte:

| Anzeige | Bedeutung |
|---|---|
| **Wird gesendet …** | Die Nachricht wurde lokal vorbereitet und an die bestehende Verbindung übergeben. Die Gateway-Antwort steht noch aus. |
| **An Warteschlange übergeben** | Das Gateway hat die Veröffentlichung beim Nachrichtenbroker bestätigt. Das bestätigt weder die Speicherung noch das Lesen beim Gegenüber. |
| **Gespeichert** | Die eigene Nachricht wurde beim Laden des gespeicherten Verlaufs übernommen. Es gibt keine gesonderte Live-Speicherbestätigung an den Sender. |
| **Versand nicht bestätigt** | Beispielsweise nach Verbindungsabbruch, Fehlerrückmeldung oder 15 Sekunden ohne Bestätigung ist das Ergebnis unklar. Die Nachricht kann trotzdem verarbeitet worden sein. |

Eigene Nachrichten können bis zum nächsten Laden des Verlaufs **An Warteschlange übergeben** anzeigen, obwohl sie bereits gespeichert sind. Der Live-Pfad nach der Speicherung liefert die Nachricht an den Empfänger, jedoch keine zusätzliche Speicherbestätigung an den Sender.

Für **Versand nicht bestätigt** erfolgt keine automatische Wiederholung. Nach Wiederherstellung der Verbindung den Verlauf prüfen, bevor derselbe Text manuell erneut gesendet wird. Eine erneute manuelle Nachricht erhält eine neue Identität und kann deshalb zusätzlich zur bereits gespeicherten Nachricht erscheinen. Der Chat bietet keine Empfangs- oder Lesebestätigungen.

Quellbelege: [Versand und Wiederverbindung](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/chat/use-private-chat.ts), [Statusanzeige](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/components/chat-workspace.tsx) und [Speicherung vor Weiterleitung](https://github.com/EVA-ECS/Storage-Service/blob/0f07b58591af94ddf49db39aa6b65c843871e30b/QueueReceiver.cs).

## Verlauf und ungelesene Nachrichten

Beim Öffnen eines Gesprächs sowie nach einer Wiederverbindung lädt das Frontend den aktuellen Verlauf und entschlüsselt ihn lokal. Eine Seite enthält bis zu 50 Nachrichten. Sind ältere Einträge vorhanden, erscheint **Ältere Nachrichten laden**. Bei einem Ladefehler kann der Verlauf über **Erneut versuchen** erneut angefordert werden.

Live-Nachrichten und geladene Nachrichten werden anhand ihrer Nachrichten-ID zusammengeführt und zeitlich sortiert. Vorläufige eigene Einträge können beim Eintreffen des gespeicherten Originals ersetzt werden. Ein fehlender Eintrag während eines Speicherfehlers ist dennoch kein Beweis, dass die Nachricht endgültig verloren ist: Die asynchrone Verarbeitung kann noch ausstehen.

Ein Zähler in der Liste kennzeichnet neu eingegangene Live-Nachrichten für ein gerade nicht sichtbares Gespräch. Auch ein nicht fokussiertes oder verborgenes Browserfenster zählt hierbei als nicht sichtbar. Beim sichtbaren Öffnen des Gesprächs wird der lokale Zähler zurückgesetzt. Das System erfasst damit eine Anzeigeentscheidung im aktuellen Frontend, keinen nachgewiesenen Lesevorgang der Person. Historiennachrichten werden ohne Ungelesenmarkierung geladen; der Zähler wird weder dauerhaft noch geräteübergreifend synchronisiert.

Quellbelege: [Verlauf, lokale Zähler und Zusammenführung](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/chat/use-private-chat.ts), [Zusammenführungsregeln](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/chat/messages.ts) und [Erkennung des aktiven Fensters](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/chat/use-app-active.ts).

## Abmelden und mehrere Fenster

**Abmelden** beendet die lokale Sitzung und führt zur Anmeldeseite zurück. Die lokale Sitzung wird auch dann entfernt, wenn die serverseitige Abmeldung nicht erreichbar ist. Der private E2EE-Schlüssel bleibt in IndexedDB erhalten, damit derselbe Browser nach erneuter Anmeldung frühere Nachrichten entschlüsseln kann. Abmelden ist deshalb kein Löschen der Browseridentität und kein Löschen des serverseitigen Verlaufs.

Das Gateway hält pro Konto eine aktive WebSocket-Verbindung. Öffnet dasselbe Konto eine weitere Verbindung, wird die vorherige mit einer entsprechenden Meldung beendet. Das ersetzte Fenster verbindet sich nicht automatisch erneut. Ein zusätzlicher Tab im selben Browserprofil teilt zwar dessen gespeicherte Schlüssel, erhält dadurch aber keine parallele Chatverbindung. Ein anderes Browserprofil scheitert bereits an der fehlenden passenden E2EE-Identität.

Quellbelege: [Abmeldung](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/auth/auth-context.tsx), [lokale Schlüssel](https://github.com/EVA-ECS/Frontend/blob/997473027ca2ff89c09d1af6e23185716e34ae60/chat-app/src/e2ee/e2ee.ts) und [Verbindungsregister](https://github.com/EVA-ECS/Gateway/blob/5428d7f33a0fa122aa1a52ab471fa16523fc6dd8/Services/WebSocketConnectionRegistry.cs).

## Häufige Meldungen

| Meldung oder Situation | Einordnung und Vorgehen |
|---|---|
| **E2EE benötigt Web Crypto und IndexedDB.** | Der Browser stellt die benötigten Funktionen in dieser Umgebung nicht bereit. Die konfigurierte Webumgebung und die Browserfreigaben prüfen. |
| **Der Schlüssel dieses Kontos gehört zu einem anderen Browser.** | Im aktuellen Profil fehlt der zum Konto passende Schlüssel oder es liegt ein anderer vor. Den ursprünglichen Browser mit erhaltenen Websitedaten verwenden. Ein Passwortwechsel stellt den Schlüssel nicht wieder her. |
| Für einen Nutzer wurde noch kein Public Key veröffentlicht. | Das Gegenüber muss seinen Chat einmal erfolgreich öffnen, bevor verschlüsselte Nachrichten an dieses Konto möglich sind. |
| **Chatserver nicht erreichbar** oder **Verbindung unterbrochen** | Die Anwendung versucht gewöhnlich nach zwei Sekunden erneut eine Verbindung aufzubauen. Nicht bestätigte Nachrichten werden dabei nicht automatisch erneut gesendet. |
| **Dieses Fenster wurde durch eine andere Anmeldung ersetzt.** | Das neuere Fenster verwenden; das ersetzte Fenster versucht keine automatische Wiederverbindung. |
| **Nachricht nicht lesbar: Schlüssel fehlt oder Inhalt wurde verändert.** | Die Entschlüsselung ist fehlgeschlagen. Das kann an nicht passenden Schlüsseln oder beschädigtem Inhalt liegen; die Anzeige unterscheidet die Ursache nicht zuverlässig. |
| Nutzerliste oder Verlauf nicht verfügbar | Die Sitzung und die Erreichbarkeit der beteiligten Dienste prüfen; beim Verlauf den angebotenen erneuten Ladeversuch verwenden. |

Gruppenchats, Dateianhänge, Suchfunktion, bearbeitbare Profile, das Löschen oder Bearbeiten von Nachrichten sowie eine Bedienoberfläche zur Schlüsselwiederherstellung gehören nicht zum implementierten Funktionsumfang.

Weiterführend: [Sicherheit und E2EE](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Sicherheit-und-E2EE), [API und Kommunikation](https://github.com/EVA-ECS/projekt-dokumentation/wiki/API-und-Kommunikation), [Grenzen und Ausblick](https://github.com/EVA-ECS/projekt-dokumentation/wiki/Grenzen-und-Ausblick).
