---
id: dropbox
title: Dropbox Setup
sidebar_position: 5
---

# Dropbox Setup & OAuth App

Clumoove unterstützt Datei-Migrationen und Synchronisationen von und zu Dropbox.

## Entwickler-Einrichtung: App in der Dropbox App Console erstellen

### Schritt 1: Dropbox App anlegen
1. Öffne die [Dropbox App Console](https://www.dropbox.com/developers/apps).
2. Klicke auf **Create app**.
3. Wähle **Scoped access**.
4. Access Type: **Full Dropbox** (Zugriff auf alle Ordner im Dropbox-Konto).
5. App Name: `Clumoove-Migration-[DeineID]`.
6. Klicke auf **Create App**.

### Schritt 2: Permissions (Scopes) konfigurieren
Navigiere zum Reiter **Permissions** und aktiviere folgende Häkchen:
- `files.metadata.read`
- `files.metadata.write`
- `files.content.read`
- `files.content.write`
- `account_info.read`

Klicke unten auf **Submit**, um die Änderungen zu speichern.

### Schritt 3: Redirect URI eintragen & Keys kopieren
1. Gehe zurück zum Reiter **Settings**.
2. Scrolle zu **OAuth 2 > Redirect URIs**.
3. Füge deine Clumoove-Redirect-URI hinzu (z. B. `http://localhost:8001/api/oauth/callback` lokal bzw. `https://your-domain.com/api/oauth/callback` in der Produktion) und klicke auf **Add**.
4. Kopiere **App key** und **App secret**.

### Schritt 4: Client Credentials in Clumoove hinterlegen

Die OAuth-Credentials werden **nicht** über Umgebungsvariablen konfiguriert. Ein Administrator trägt sie in der Web-Oberfläche ein:

1. Navigiere als Administrator zu **Administration → System → OAuth-Anbieter**.
2. Wähle die Karte **Dropbox**.
3. Trage **App Key** in das Feld *Client ID* und **App Secret** in das Feld *Client Secret* ein.
4. Klicke auf **Speichern**. Die Credentials werden mit AES-256-GCM verschlüsselt in der Datenbank abgelegt.

Die Redirect-URI wird in derselben Ansicht schreibgeschützt angezeigt und entspricht immer `<schema>://<host>/api/oauth/callback`.

---

## Verbindung in Clumoove herstellen

1. Klicke in Clumoove auf **Verbindung hinzufügen > Dropbox**.
2. Klicke auf **Mit Dropbox verbinden**.
3. Autorisiere den Zugriff im geöffneten Fenster.