---
id: mega
title: MEGA (Personal Cloud Drive)
sidebar_position: 8
---

# MEGA Personal Cloud Drive

[MEGA](https://mega.nz/) wird als persönlicher Cloud-Drive-Speicher für Datei-Migrationen unterstützt.

:::note Nur Dateien & persönliche Konten
MEGA unterstützt ausschließlich **Dateien** (`files`) persönlicher Konten (Personal Cloud Drive). Kalender und Kontakte sind nicht verfügbar. Konten mit aktivierter **MFA/2FA werden nicht unterstützt** und beim Verbinden abgewiesen (`MEGA_MFA_UNSUPPORTED`).
:::

## Voraussetzungen

- Ein MEGA-Personal-Konto **ohne** aktivierte Multi-Faktor-Authentifizierung
- MEGA-E-Mail-Adresse und Passwort

## Verbindung in Clumoove anlegen

Öffne in Clumoove das Formular **Verbindung hinzufügen** und wähle **MEGA**:

| Formularfeld | Beschreibung | Beispiel |
|---|---|---|
| **E-Mail** | Deine MEGA-Konto-E-Mail | `user@example.com` |
| **Passwort** | Dein MEGA-Passwort | `••••••••` |

## Technische Besonderheiten

- **Erzwungenes HTTPS**: Alle Verbindungen zu MEGA erfolgen ausschließlich über HTTPS.
- **Sichere Sitzungspersistenz**: Clumoove persistiert eine wiederverwendbare Session-ID sowie das Master-Key-Material verschlüsselt, sodass wiederholte Anmeldungen entfallen.
- **Eindeutige Dateinamen**: MEGA erlaubt mehrere Dateien mit identischem Namen im selben Ordner. Clumoove **lehnt mehrdeutige gleichnamige Geschwister ab**, um Zielkonflikte auszuschließen.
- **Verifizierung**: MEGA stellt keine vergleichbaren Hashes für den Direktabgleich bereit, daher erfolgt die Integritätsprüfung über **Dateigrößenabgleich** (`size_only`).
- **Atomares Überschreiben**: unterstützt (`OVERWRITE` via `.tmp`-Staging und atomarer Promotion).