# Testkonzept und Qualitätssicherung

Um die Zuverlässigkeit, Sicherheit und Skalierbarkeit des verteilten E2EE-Chat-Systems zu gewährleisten, wird eine mehrstufige Teststrategie angewendet. Diese orientiert sich am Modell der klassischen Testpyramide (vgl. Vocke 2018) und kombiniert automatisierte Testverfahren auf unterschiedlichen Abstraktionsebenen. 

Ein zentrales Qualitätsziel der Entwicklung ist das Erreichen einer **Testabdeckung (Test Coverage) von $\ge$ 80 %** über die gesamte Codebasis der Microservices.

## 1. Testabdeckung
Die Metrik der Testabdeckung dient als quantitativer Indikator für die Qualitätssicherung. Anvisiert wird eine *Statement-* und *Branch-Coverage* (Zweigabdeckung) von mindestens 80 %. 
* **Warum 80 %?** Dieser Wert stellt in der Praxis einen optimalen Kompromiss dar (vgl. Fowler 2012). Er erzwingt die Abdeckung aller geschäftskritischen Logiken (Kryptographie, Authentifizierung, Routing) und Fehlerpfade (Exception Handling), ohne dass exponentiell steigender Aufwand für triviale Getter/Setter oder Boilerplate-Code entsteht.
* **Messung:** Die Messung erfolgt automatisiert innerhalb der CI/CD-Pipeline (Continuous Integration). Code-Commits, die die Abdeckung unter diesen Schwellenwert senken, werden vom System (z. B. via SonarQube oder sprachspezifischen Tools wie Istanbul/Jest, JaCoCo, coverage.py) abgelehnt.

---

## 2. Die Test-Ebenen

Das System wird auf drei isolierten Ebenen getestet:

### 2.1 Unit-Tests
Auf dieser Ebene werden isolierte Funktionen und Klassen unabhängig vom restlichen System getestet. Externe Abhängigkeiten (Datenbanken, RabbitMQ) werden durch **Mocks** oder **Stubs** simuliert.
* **Fokus:** Validierungslogik, Passwort-Hashing, JWT-freie Session-Generierung.
* **Kryptographie-Fokus:** Die mathematischen Ver- und Entschlüsselungsfunktionen sowie die Signatur-Generierung/Prüfung werden intensiv mit Unit-Tests validiert. Hierbei wird das Prinzip des *Negative Testing* angewendet: Es wird explizit getestet, ob das System bei einer manipulierten digitalen Signatur oder einem falschen Public Key den Zugriff wie erwartet strikt verweigert.

### 2.2 Integrationstests
Da die Microservice-Architektur stark von externen Diensten (Redis, RabbitMQ, Datenbank) abhängt, müssen die Schnittstellen zwischen dem Code und diesen Infrastruktur-Komponenten getestet werden.
* **Methodik (Testcontainers):** Statt Mocks zu verwenden, wird für die Integrationstests das Framework *Testcontainers* (Testcontainers 2024) eingesetzt. Dieses fährt während des Testlaufs temporäre, echte Docker-Container (z. B. eine leere Redis- oder RabbitMQ-Instanz) hoch.
* **Testszenarien:**
  * Schreibt der *Auth Service* die generierte Session-ID korrekt in den hochgefahrenen Redis-Container und setzt die TTL (Time-to-Live) richtig?
  * Werden Nachrichten vom *Chat-Gateway* korrekt an den RabbitMQ-Exchange übergeben und landen sie in der `storage.queue` und `delivery.queue`?

### 2.3 End-to-End Tests (E2E)
E2E-Tests simulieren das Verhalten echter Nutzer über die grafische Benutzeroberfläche (Frontend) bis tief in das Backend, um den gesamten Systemdurchstich zu validieren.
* **Methodik:** E2E-Frameworks (wie z. B. Cypress (Cypress 2024) oder Playwright) steuern programmatisch zwei separate Browser-Instanzen (Simulierung von Nutzer A und Nutzer B).
* **Test-Ablauf:** 
  1. Nutzer A loggt sich im Browser 1 ein (Session-Cookie wird gesetzt).
  2. Nutzer B loggt sich im Browser 2 ein.
  3. Nutzer A sucht nach Nutzer B, generiert den Chat-Schlüssel, verschlüsselt ihn und sendet eine Testnachricht.
  4. Es wird validiert, ob die Nachricht per WebSocket bei Nutzer B asynchron in Echtzeit aufpoppt und lokal erfolgreich entschlüsselt werden kann.

---

## 3. Spezifische Test-Szenarien für die Systemarchitektur

Aufgrund der Komplexität eines verteilten Chat-Systems werden folgende domänenspezifische Szenarien explizit in die Testautomatisierung aufgenommen:

### 3.1 Concurrency & WebSocket Testing
Da WebSockets zustandsbehaftete, langlebige Verbindungen sind, muss das *Chat-Gateway* auf Nebenläufigkeit (Concurrency) getestet werden.
* **Verbindungsabbruch:** Simulierter Verbindungsverlust des Clients. Das System muss testen, ob Offline-Nachrichten korrekt vom *Storage Service* in der Datenbank geparkt und vom *Delivery Service* bei der nächsten Wiederanmeldung an das Frontend ausgeliefert werden.
* **Message Ordering:** Da Nachrichten asynchron über RabbitMQ verarbeitet werden, muss durch Tests sichergestellt werden, dass die Nachrichten-Reihenfolge (basierend auf Client-Zeitstempeln) im Frontend konsistent bleibt.

### 3.2 Security & Authorization Testing
Die Security-Tests orientieren sich an den Best Practices des Open Web Application Security Project (OWASP o. J.):
* **Session-Hijacking-Prävention:** Es wird getestet, ob API-Requests mit ungültigen, abgelaufenen oder fehlenden HttpOnly-Cookies vom Gateway mit einem `401 Unauthorized` abgewiesen werden.
* **Signatur-Verifizierung:** Es werden automatisierte HTTP-Anfragen direkt an die API geschickt, bei denen der Payload (die verschlüsselte Nachricht) nachträglich verändert wurde, *ohne* die Signatur neu zu berechnen. Das Backend muss diese Anfragen durch die fehlschlagende Prüfung des Public Keys mit einem `403 Forbidden` abweisen.

---

## 4. Test-Automatisierung (CI/CD Pipeline)
Das Testkonzept ist vollständig in den Entwicklungsworkflow integriert:
1. Sobald ein Entwickler neuen Code in das Versionskontrollsystem (z. B. Git) pusht, startet die Pipeline.
2. Die Pipeline führt statische Code-Analysen durch (Linting).
3. Die Unit- und Integrationstests werden parallel in isolierten Docker-Containern ausgeführt.
4. Das Coverage-Tool berechnet die Testabdeckung. Liegt der Wert unter den geforderten 80 %, schlägt die Pipeline fehl (Build Failure) und ein Deployment wird technisch blockiert.


# Quellen
Cypress 2024, Cypress Documentation: End-to-End Testing, Cypress.io, https://docs.cypress.io/ [Zugriffsdatum: 11. Juli 2026].

Fowler, M. 2012, TestCoverage, https://martinfowler.com/bliki/TestCoverage.html [Zugriffsdatum: 11. Juli 2026].

OWASP (o. J.), Web Security Testing Guide (WSTG), OWASP Foundation, https://owasp.org/www-project-web-security-testing-guide/ [Zugriffsdatum: 11. Juli 2026].

Testcontainers 2024, Testcontainers: Getting Started, AtomicJar Inc. / Docker, https://testcontainers.com/getting-started/ [Zugriffsdatum: 11. Juli 2026].

Vocke, H. 2018, The Practical Test Pyramid, https://martinfowler.com/articles/practical-test-pyramid.html [Zugriffsdatum: 11. Juli 2026].