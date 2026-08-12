---
id: hidrive
title: STRATO HiDrive Setup
sidebar_position: 6
---

# STRATO HiDrive Einrichtung

STRATO HiDrive wird über die HiDrive REST API per OAuth 2.0 angebunden.

## Entwickler-Einrichtung: App im STRATO Developer Portal erstellen

### Schritt 1: App registrieren
1. Öffne das [STRATO HiDrive Developer Portal](https://dev.hidrive.strato.com/).
2. Melde dich mit deinen Zugangsdaten an.
3. Klicke auf **My Apps > Register New App**.
4. Name der App: `Clumoove Migration`.
5. Redirect-URI: `http://localhost:8001/api/oauth/callback` (oder deine Server-URL `https://your-domain.com/api/oauth/callback`).

### Schritt 2: Berechtigungen und Schlüssel
- Berechtigungen (Scopes): `role_user`, `rw` (Lesen und Schreiben)
- Kopiere **Client ID** (App ID) und **Client Secret**.

### Schritt 3: Zugangsdaten in Clumoove hinterlegen

1. Melde dich als Administrator an und öffne **Administration > System > OAuth-Anbieter**.
2. Wähle **HiDrive**.
3. Trage **Client ID** und **Client Secret** ein.
4. Klicke auf **Speichern**. Die Daten werden verschlüsselt in der Datenbank abgelegt.

Die Redirect-URI wird in derselben Ansicht angezeigt (`<schema>://<host>/api/oauth/callback`).

## Verbindung herstellen

1. Öffne **Verbindung hinzufügen > HiDrive**.
2. Klicke auf **Mit HiDrive verbinden**.
3. Melde dich an und bestatige den Zugriff.