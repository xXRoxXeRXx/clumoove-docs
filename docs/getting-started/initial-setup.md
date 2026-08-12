---
id: initial-setup
title: Ersteinrichtung und Administrator-Setup
sidebar_position: 3
---

# Ersteinrichtung und Administrator-Setup

Nach der Neuinstallation befindet sich Clumoove im Einrichtungsmodus.

## 1. Erstes Administrator-Konto

Beim ersten Aufruf der Web-Oberfläche (`http://localhost:3001`) fordert Clumoove zur Einrichtung des ersten Administrator-Kontos auf.

Benötigte Angaben:
- E-Mail-Adresse des Administrators
- Passwort (mindestens 12 Zeichen mit Groß- und Kleinbuchstaben, Zahlen und Sonderzeichen)
- Benutzername

:::warning Einmalige Sperre
Sobald das erste Administrator-Konto angelegt ist, wird der Endpunkt `/api/auth/setup-admin` dauerhaft gesperrt (`403 Forbidden`). Weitere Konten können danach im Bereich **Einstellungen > Benutzerverwaltung** angelegt werden.
:::

## 2. Zwei-Faktor-Authentifizierung aktivieren

Die Aktivierung von 2FA für Administrator-Konten ist empfohlen:

1. Öffne **Profil & Sicherheit > 2FA-Einstellungen**.
2. Scanne den QR-Code mit einer Authenticator-App (wie Google Authenticator, 2FAS oder Bitwarden).
3. Gib den 6-stelligen Code ein und bewahre die angezeigten Wiederherstellungscodes an einem sicheren Ort auf.

## 3. E-Mail-Server (SMTP) konfigurieren

Für das Zurücksetzen von Passwörtern, E-Mail-Bestätigungen und Berichte lässt sich der E-Mail-Dienst in der Oberfläche einrichten:

1. Öffne **Admin-Einstellungen > E-Mail-Server (SMTP)**.
2. Trage Server-Adresse, Port (z. B. 587 oder 465), Benutzername, Passwort sowie Absenderadresse und Absendername ein.
3. Prüfe die Einstellungen über **SMTP-Verbindung testen**.
4. Nach dem Speichern wird die Konfiguration verschlüsselt in der Datenbank abgelegt.

:::note Konfiguration in der Benutzeroberfläche
Der E-Mail-Server wird nicht über `SMTP_*`-Umgebungsvariablen in der `.env` eingestellt, sondern direkt im Web-Interface verwaltet.
:::


