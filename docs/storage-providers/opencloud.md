---
id: opencloud
title: OpenCloud (oCIS)
sidebar_position: 3
---

# OpenCloud / ownCloud Infinite Scale

[OpenCloud](https://github.com/opencloud-eu/opencloud) (ownCloud Infinite Scale / oCIS) wird als WebDAV-basierter Cloud-Speicher für Datei-Migrationen unterstützt.

:::note Nur Dateien
OpenCloud unterstützt ausschließlich **Dateien** (`files`). CalDAV/Kalender und CardDAV/Kontakte sind für OpenCloud nicht verfügbar.
:::

## Voraussetzungen

- Eine laufende OpenCloud-Instanz mit erreichbarem WebDAV-Endpunkt (`/dav/spaces` oder `/remote.php/webdav/`)
- Ein **App-Passwort** oder ein **Bearer-Token** (Maschinen-Token) aus den OpenCloud-Benutzereinstellungen
- **HTTPS** ist zwingend erforderlich (unverschlüsseltes HTTP wird abgewiesen)

## 1. App-Passwort / Token in OpenCloud erstellen

1. Logge dich in deine OpenCloud-Instanz ein.
2. Öffne deine **Benutzereinstellungen → Sicherheit**.
3. Erstelle ein **App-Passwort** oder generiere ein **Maschinen-Token** (Bearer).
4. Kopiere den Token-Wert.

## 2. Verbindung in Clumoove anlegen

Öffne in Clumoove das Formular **Verbindung hinzufügen** und wähle **OpenCloud**:

| Formularfeld | Beschreibung | Beispiel |
|---|---|---|
| **Server URL** | HTTPS-URL deiner OpenCloud-Instanz | `https://cloud.example.com` |
| **Benutzername** | Dein OpenCloud-Benutzername (leer lassen bei reiner Bearer-Token-Nutzung) | `admin` |
| **Passwort** | App-Passwort **oder** Bearer-Token (wenn Benutzername leer bleibt, wird das Passwortfeld als Bearer-Token interpretiert) | `xxxx-xxxx-xxxx` |

Clumoove erkennt automatisch den WebDAV-Pfad (`/dav/spaces` bzw. `/remote.php/webdav/`). Die Zieladresse wird SSRF-validiert (Loopback/Link-Local werden blockiert).

## Verifizierung
OpenCloud liefert keine vergleichbaren kryptografischen Datei-Hashes, daher erfolgt die Integritätsprüfung über **Dateigrößen- und Existenzabgleich** (`size_only`).