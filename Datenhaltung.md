# Datenhaltung

## Datenbank

Für das verteilte Chat-System wird eine relationale Datenbank verwendet. Sie speichert Benutzer, Chats, Chat-Mitglieder und Nachrichten dauerhaft.

Die Datenbank stellt sicher, dass Nachrichten auch nach einem Neustart des Systems erhalten bleiben. Durch eindeutige IDs können Benutzer, Chats und Nachrichten miteinander verbunden werden.

## Datenmodell

Die wichtigsten Entitäten sind:

Tabelle       | Beschreibung
--            | --
Benutzer      | Speichert Benutzername und Anmeldedaten.
Chat          |Repräsentiert einen privaten Chat oder Gruppenchat.
Chat-Mitglied | Ordnet Benutzer einem Chat zu.
Nachricht     |Speichert den Inhalt, den Absender und den Zeitpunkt einer Nachricht.

Ein Benutzer kann an mehreren Chats teilnehmen. Ein Chat kann mehrere Benutzer und mehrere Nachrichten enthalten.

## ER-Diagramm

> Grafik einfügen.

## Datenbankschema


Tabelle       | Beschreibung
--            | --
Benutzer      | Speichert die registrierten Benutzer.
Chat          | Speichert private Chats und Gruppenchats.
Chat_Mitglied | Ordnet Benutzer den jeweiligen Chats zu.
Nachricht     | Speichert Nachrichten mit Absender, Inhalt und Zeitstempel.

## Wichtige Anforderungen

- **Konsistenz:** Nachrichten und Mitgliedschaften müssen korrekt gespeichert werden.
- **Verfügbarkeit:** Die Daten sollen auch beim Ausfall eines Servers erreichbar bleiben.
- **Skalierbarkeit:** Das System muss eine wachsende Zahl von Benutzern und Nachrichten verarbeiten können.
- **Datenschutz:** Passwörter und personenbezogene Daten müssen geschützt werden.
- **Datensicherung:** Regelmäßige Backups verhindern einen dauerhaften Datenverlust.