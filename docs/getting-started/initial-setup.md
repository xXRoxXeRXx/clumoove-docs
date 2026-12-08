---
id: initial-setup
title: Ersteinrichtung und Administrator-Setup
sidebar_position: 3
---

# Ersteinrichtung und Administrator-Setup

Solange kein Benutzer existiert, zeigt Clumoove beim ersten Aufruf die Einrichtung des ersten Administratorkontos an.

## Erstes Administratorkonto

Gib E-Mail-Adresse, Benutzername und ein Passwort mit mindestens 12 und höchstens 72 Bytes an. Nach dem erfolgreichen Anlegen ist die Ersteinrichtung dauerhaft geschlossen. Weitere Konten werden anschließend durch Administratoren in der Benutzerverwaltung angelegt und verwaltet.

:::warning Einmalig
Der Einrichtungsendpunkt kann nach dem ersten Konto nicht erneut verwendet werden. Lösche nicht einfach Datenbanktabellen, um die Einrichtung zu wiederholen.
:::

## Zwei-Faktor-Authentifizierung

Für Administratorkonten ist TOTP-2FA besonders empfehlenswert.

1. Öffne **Profil & Sicherheit** und starte die 2FA-Einrichtung.
2. Scanne den QR-Code mit einer Authenticator-App.
3. Bestätige den sechsstelligen Code und bewahre die Einmal-Wiederherstellungscodes offline auf.

Nach fünf fehlgeschlagenen TOTP-Versuchen sperrt Clumoove weitere Versuche für 15 Minuten.

## E-Mail und OAuth zentral einrichten

Unter **Administration → System** verwaltest du den Instanz-Mailer und die OAuth-Anbieter. SMTP-Daten sowie OAuth-Client-Geheimnisse werden verschlüsselt in der Datenbank gespeichert; `SMTP_*`- oder OAuth-Client-Umgebungsvariablen werden nicht verwendet.

- SMTP muss TLS oder STARTTLS mit TLS 1.2+ verwenden. Teste die Verbindung vor dem Speichern.
- Für Google, Microsoft (OneDrive Personal, Microsoft 365 & SharePoint), Dropbox, Box und HiDrive trägst du Client-ID und Client-Secret im Admin-Bereich ein.
- Die OAuth-Redirect-URI ist fest: `<scheme>://<host>/api/oauth/callback`. Übernimm genau den dort angezeigten Wert in die Anbieter-Konsole.
