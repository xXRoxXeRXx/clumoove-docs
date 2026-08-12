---
id: dropbox
title: Dropbox Setup
sidebar_position: 5
---

# Dropbox Einrichtung und OAuth-App

Clumoove unterstützt Datei-Migrationen und Synchronisationen von und zu Dropbox.

## Entwickler-Einrichtung: App in der Dropbox Console erstellen

### Schritt 1: Dropbox-App anlegen
1. Öffne die [Dropbox App Console](https://www.dropbox.com/developers/apps).
2. Klicke auf **Create app**.
3. Wähle **Scoped access**.
4. Wähle bei Access Type **Full Dropbox** (Zugriff auf alle Ordner im Konto).
5. Name der App: `Clumoove-Migration-[DeineID]`.
6. Klicke auf **Create App**.

### Schritt 2: Berechtigungen (Scopes) konfigurieren
Öffne den Reiter **Permissions** und aktiviere folgende Optionen:
- `files.metadata.read`
- `files.metadata.write`
- `files.content.read`
- `files.content.write`
- `account_info.read`

Klicke auf **Submit**, um die Änderungen zu speichern.

### Schritt 3: Redirect-URI eintragen und Schlüssel kopieren
1. Öffne den Reiter **Settings**.
2. Scrolle zu **OAuth 2 > Redirect URIs**.
3. Trage die Clumoove-Redirect-URI ein (z. B. `http://localhost:8001/api/oauth/callback` oder `https://your-domain.com/api/oauth/callback`) und klicke auf **Add**.
4. Kopiere den **App key** und den **App secret**.

### Schritt 4: Zugangsdaten in Clumoove hinterlegen

Die OAuth-Zugangsdaten werden im Web-Interface eingetragen:

1. Melde dich als Administrator an und öffne **Administration > System > OAuth-Anbieter**.
2. Wähle **Dropbox**.
3. Trage den **App Key** bei *Client ID* und den **App Secret** bei *Client Secret* ein.
4. Klicke auf **Speichern**. Die Daten werden verschlüsselt in der Datenbank abgelegt.

Die Redirect-URI wird in derselben Ansicht angezeigt (`<schema>://<host>/api/oauth/callback`).

## Verbindung in Clumoove herstellen

1. Klicke in Clumoove auf **Verbindung hinzufügen > Dropbox**.
2. Klicke auf **Mit Dropbox verbinden**.
3. Gewähre den Zugriff im Bestätigungsfenster.