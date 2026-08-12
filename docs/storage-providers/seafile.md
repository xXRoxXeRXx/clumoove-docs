---
id: seafile
title: Seafile
sidebar_position: 7
---

# Seafile (Self-Hosted Cloud)

[Seafile](https://www.seafile.com/) wird über die Web API v2.1 für Datei-Migrationen und Synchronisationen angebunden.

:::note Nur Dateien
Seafile unterstützt ausschließlich Dateien (`files`). Kalender und Kontakte sind nicht verfügbar. Da Seafile kein atomares Umbenennen unterstützt, erfolgt der Upload bei `OVERWRITE` direkt auf den Zielpfad.
:::

## Voraussetzungen

- eine Seafile-Instanz (CE oder Pro)
- Benutzername und Passwort oder ein API-Token
- HTTPS ist erforderlich (unverschlüsseltes HTTP wird abgewiesen)

## 1. API-Token in Seafile erstellen (optional)

Alternativ zu Benutzername und Passwort kann ein API-Token verwendet werden:

1. Melde dich in deiner Seafile-Instanz an.
2. Öffne **Einstellungen > API Tokens**.
3. Erzeuge einen neuen Token und kopiere ihn.

## 2. Verbindung in Clumoove anlegen

Öffne **Verbindung hinzufügen > Seafile**:

| Formularfeld | Beschreibung | Beispiel |
|---|---|---|
| **Server URL** | HTTPS-URL der Seafile-Instanz | `https://seafile.example.com` |
| **Benutzername** | Benutzername (kann bei Token-Nutzung leer bleiben) | `admin` |
| **Passwort** | Seafile-Passwort oder API-Token | `xxxx...` |

## Technische Besonderheiten

- Worker verwalten Authentifizierungs-Tokens im Arbeitsspeicher. Bei Drosselungen (`429 Too Many Requests`) wird der `Retry-After`-Wert des Servers beachtet.
- Server-Adressen werden vor dem Verbindungsaufbau geprüft.
- Die Integritätsprüfung erfolgt über den Vergleich der Dateigröße (`size_only`).