---
id: google-drive
title: Google Drive Setup
sidebar_position: 3
---

# Google Drive (Google Workspace und Personal)

Clumoove unterstützt Datei-Migrationen, Google Kalender und Google Kontakte.

## Entwickler-Einrichtung: OAuth 2.0 Credentials in der GCP erstellen

Für die Verbindung ist einmalig eine Google Cloud Anwendung erforderlich.

### Schritt 1: Projekt in der Google Cloud Console anlegen
1. Öffne die [Google Cloud Console](https://console.cloud.google.com/).
2. Klicke auf **Projekt auswählen > Neues Projekt**.
3. Gib einen Projektnamen ein (z. B. `Clumoove Migration`) und klicke auf **Erstellen**.

### Schritt 2: APIs aktivieren
Öffne **APIs & Dienste > Bibliothek** und aktiviere folgende APIs:
- Google Drive API
- Google Calendar API
- People API (für Kontakte)

### Schritt 3: OAuth-Zustimmungsbildschirm konfigurieren
1. Öffne **APIs & Dienste > OAuth-Zustimmungsbildschirm**.
2. Wähle **Extern** (oder **Intern** bei Google Workspace) und klicke auf **Erstellen**.
3. Gib den Anwendungsnamen (`Clumoove`) und eine Support-E-Mail ein.
4. Füge unter **Berechtigungen (Scopes)** folgende Scopes hinzu:
   - `https://www.googleapis.com/auth/drive.file`
   - `https://www.googleapis.com/auth/calendar`
   - `https://www.googleapis.com/auth/contacts`

### Schritt 4: OAuth Client-ID erstellen
1. Öffne **APIs & Dienste > Anmeldedaten**.
2. Klicke auf **Anmeldedaten erstellen > OAuth-Client-ID**.
3. Anwendungstyp: **Webanwendung**.
4. Autorisierte Weiterleitungs-URIs:
   `http://localhost:8001/api/oauth/callback` (oder `https://your-domain.com/api/oauth/callback`).
5. Klicke auf **Erstellen** und kopiere **Client-ID** und **Client-Geheimnis**.

### Schritt 5: Zugangsdaten in Clumoove hinterlegen

1. Melde dich als Administrator an und öffne **Administration > System > OAuth-Anbieter**.
2. Wähle **Google Drive**.
3. Trage **Client-ID** und **Client-Geheimnis** ein.
4. Klicke auf **Speichern**. Die Daten werden verschlüsselt in der Datenbank abgelegt.

Die Redirect-URI wird in derselben Ansicht angezeigt (`<schema>://<host>/api/oauth/callback`).

## Verbindung herstellen

1. Öffne in Clumoove **Verbindung hinzufügen > Google Drive**.
2. Klicke auf **Mit Google verbinden**.
3. Bestätige die Autorisierung bei Google.