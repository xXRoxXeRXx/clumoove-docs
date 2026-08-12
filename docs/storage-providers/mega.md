---
id: mega
title: MEGA (Personal Cloud Drive)
sidebar_position: 8
---

# MEGA Personal Cloud Drive

[MEGA](https://mega.nz/) wird für Datei-Migrationen persönlicher Konten unterstützt.

:::note Einschränkungen
MEGA unterstützt ausschließlich Dateien (`files`). Kalender und Kontakte stehen nicht zur Verfügung. Konten mit aktivierter Zwei-Faktor-Authentifizierung (MFA/2FA) werden derzeit nicht unterstützt (`MEGA_MFA_UNSUPPORTED`).
:::

## Voraussetzungen

- Ein MEGA-Konto ohne aktivierte Multi-Faktor-Authentifizierung
- E-Mail-Adresse und Passwort des MEGA-Kontos

## Verbindung in Clumoove anlegen

Öffne **Verbindung hinzufügen > MEGA**:

| Formularfeld | Beschreibung | Beispiel |
|---|---|---|
| **E-Mail** | E-Mail-Adresse des MEGA-Kontos | `user@example.com` |
| **Passwort** | Passwort des MEGA-Kontos | `••••••••` |

## Technische Besonderheiten

- Alle Verbindungen zu MEGA erfolgen über HTTPS.
- Sitzungsinformationen und Schlüsselmaterial werden verschlüsselt gespeichert, sodass erneute Anmeldungen vermieden werden.
- Bei gleichnamigen Dateien im selben Verzeichnis werden Konflikte vermieden, indem mehrdeutige Eintragsnamen übersprungen werden.
- Die Integritätsprüfung erfolgt über den Vergleich der Dateigröße (`size_only`).
- Atomares Überschreiben (`OVERWRITE`) wird unterstützt.