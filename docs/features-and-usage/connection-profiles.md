---
id: connection-profiles
title: Gespeicherte Verbindungen
sidebar_position: 2
---

# Gespeicherte Verbindungen verwenden

Eine gespeicherte Verbindung enthält Anbieter, Endpunkt und Zugangsdaten für einen Speicher. Sie kann als Quelle oder Ziel in Migrationen, Syncs, Backups und Wiederherstellungen wiederverwendet werden.

## Verbindung anlegen und prüfen

1. Öffne **Einstellungen → Verbindungen** und wähle **Neue Verbindung**.
2. Gib einen beschreibenden Namen ein, wähle den Anbieter und fülle die anbieterabhängigen Felder aus.
3. Speichere und verwende **Verbindung testen**, bevor du die Verbindung produktiv einsetzt.

Clumoove speichert Geheimnisse AES-256-GCM-verschlüsselt. Listenansichten zeigen keine Kennwörter, Tokens oder Schlüssel. Ein Profil gehört nur seinem Besitzer; andere Konten können es weder lesen noch verwenden.

## OAuth-Verbindungen und Änderungen

Google, OneDrive Personal, Microsoft 365 (OneDrive & Outlook), Microsoft SharePoint, Dropbox, Box und HiDrive werden über den OAuth-Dialog verbunden. Der Administrator muss den jeweiligen OAuth-Client zuvor unter **Administration → System** einrichten (alle drei Microsoft-Einstiege nutzen gemeinsam die dort hinterlegte Microsoft-Entra-App). Clumoove erneuert gültige Refresh-Tokens automatisch vor Ablauf; wenn ein Anbieter die Berechtigung widerruft, autorisiere die Verbindung erneut.

Ein bestehendes Profil darfst du bearbeiten, testen oder löschen. Historische und bereits angelegte Jobs bewahren ihre verschlüsselte Zugangsdatenkopie, sodass das Entfernen eines Profils sie nicht rückwirkend unbrauchbar macht.
