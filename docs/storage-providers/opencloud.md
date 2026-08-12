---
id: opencloud
title: OpenCloud (oCIS)
sidebar_position: 3
---

# OpenCloud / ownCloud Infinite Scale

[OpenCloud](https://github.com/opencloud-eu/opencloud) (ownCloud Infinite Scale) wird über WebDAV für Datei-Migrationen unterstützt.

:::note Nur Dateien
OpenCloud unterstützt ausschließlich Dateien (`files`). Kalender und Kontakte stehen für OpenCloud nicht zur Verfügung.
:::

## Voraussetzungen

- Eine laufende OpenCloud-Instanz mit erreichbarem WebDAV-Endpunkt (`/dav/spaces` oder `/remote.php/webdav/`)
- Ein App-Passwort oder Bearer-Token aus den Benutzereinstellungen
- HTTPS ist erforderlich (unverschlüsseltes HTTP wird abgewiesen)

## 1. App-Passwort oder Token erstellen

1. Melde dich in deiner OpenCloud-Instanz an.
2. Öffne **Benutzereinstellungen > Sicherheit**.
3. Erstelle ein App-Passwort oder generiere ein Token (Bearer).
4. Kopiere den erzeugten Wert.

## 2. Verbindung in Clumoove anlegen

Öffne **Verbindung hinzufügen > OpenCloud**:

| Formularfeld | Beschreibung | Beispiel |
|---|---|---|
| **Server URL** | HTTPS-URL der OpenCloud-Instanz | `https://cloud.example.com` |
| **Benutzername** | Benutzername (kann bei Bearer-Token leer bleiben) | `admin` |
| **Passwort** | App-Passwort oder Bearer-Token | `xxxx-xxxx-xxxx` |

Der WebDAV-Pfad (`/dav/spaces` oder `/remote.php/webdav/`) wird automatisch erkannt. Die Server-Adresse wird vor dem Verbindungsaufbau auf unzulässige Adressen geprüft.

## Verifizierung

Die Integritätsprüfung erfolgt über den Vergleich der Dateigröße (`size_only`).