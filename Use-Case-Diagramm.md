# Use-Case-Diagramm

## Zentrale Akteure

- nicht authentifizierter Benutzer
- authentifizierter Benutzer
- Supabase Auth
- Backend-Infrastruktur

```mermaid
flowchart LR
    Guest[Nicht authentifizierter Benutzer]
    User[Authentifizierter Benutzer]

    UC1((Registrieren))
    UC2((Anmelden))
    UC3((Abmelden))
    UC4((Nutzer anzeigen))
    UC5((Public Key veröffentlichen))
    UC6((Public Key abrufen))
    UC7((Nachricht senden))
    UC8((Nachricht empfangen))
    UC9((Verlauf laden))
    UC10((Presence aktualisieren))

    Guest --> UC1
    Guest --> UC2
    User --> UC3
    User --> UC4
    User --> UC5
    User --> UC6
    User --> UC7
    User --> UC8
    User --> UC9
    User --> UC10
```

## Beschreibung

### Registrieren / Anmelden
Der Benutzer authentifiziert sich über die Gateway-API. Die eigentliche Authentifizierung wird vom UserService an Supabase delegiert.

### Public Keys
Nach erfolgreicher Anmeldung erzeugt bzw. lädt das Frontend seine E2EE-Identität und synchronisiert ausschließlich den öffentlichen Schlüssel.

### Nachricht senden
Der Klartext wird lokal verschlüsselt. Erst danach wird der Ciphertext an das Gateway übertragen.

### Nachricht empfangen
Die Nachricht erreicht das zuständige Gateway über Delivery-Service und Redis und wird über WebSocket an den Client weitergegeben. Die Entschlüsselung erfolgt lokal.

### Verlauf laden
Der Client lädt gespeicherte Ciphertexte über den Gateway-History-Endpunkt und entschlüsselt sie lokal.
