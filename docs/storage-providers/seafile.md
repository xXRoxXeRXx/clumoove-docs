---
id: seafile
title: Seafile
sidebar_position: 7
---

# Seafile (Self-Hosted Cloud)

[Seafile](https://www.seafile.com/) wird über die Seafile Web API v2.1 angebunden und unterstützt reine Datei-Migrationen und Synchronisationen ohne Zwischenspeicherung auf der Festplatte (Zero Disk Retention).

:::note Nur Dateien & kein atomares Überschreiben
Seafile unterstützt ausschließlich **Dateien** (`files`). Kalender und Kontakte sind nicht verfügbar. Da Seafile kein atomares Promoten (`.tmp` → final) unterstützt, lädt Clumoove bei `OVERWRITE` direkt auf den finalen Pfad hoch.
:::

## Voraussetzungen

- Eine laufende Seafile-Instanz (CE oder Pro)
- Entweder **Benutzername + Passwort** oder ein **API-Token**
- **HTTPS** ist zwingend erforderlich (unverschlüsseltes HTTP wird abgewiesen)

## 1. API-Token in Seafile erstellen (optional)

Statt Benutzername/Passwort kannst du einen API-Token verwenden:

1. Logge dich in deine Seafile-Instanz ein.
2. Öffne **Einstellungen → API Tokens**.
3. Generiere einen neuen Token und kopiere ihn.

## 2. Verbindung in Clumoove anlegen

Öffne in Clumoove das Formular **Verbindung hinzufügen** und wähle **Seafile**:

| Formularfeld | Beschreibung | Beispiel |
|---|---|---|
| **Server URL** | HTTPS-URL deiner Seafile-Instanz | `https://seafile.example.com` |
| **Benutzername** | Seafile-Benutzername (leer lassen bei Token-Nutzung) | `admin` |
| **Passwort** | Seafile-Passwort **oder** API-Token (wenn Benutzername leer bleibt) | `xxxx...` |

## Technische Besonderheiten

- **Account-Token-Cache**: Worker teilen sich einen In-Memory-Token-Cache pro Server/Account. Bei `429 Too Many Requests` wird der `Retry-After`-Wert des Servers beachtet, bevor eine erneute Authentifizierung erfolgt. Tokens werden nicht persistiert und bei `401`/`403` verworfen.
- **SSRF-Schutz**: Die Serveradresse wird SSRF-validiert. Server-issued Download-/Upload-Links nutzen einen eigenen host-gepinnten, SSRF-validierten Client (CDN-/Objektspeicher-Hosts funktionieren), ohne das Account-Token cross-origin weiterzugeben.
- **Verifizierung**: Seafile exponiert Objekt-IDs, keine vergleichbare SHA-1-Datei-Prüfsumme, daher erfolgt die Integritätsprüfung über **Dateigrößen- und Existenzabgleich** (`size_only`).