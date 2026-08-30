---
id: immich
title: Immich (Fotos und Videos)
sidebar_position: 13
---

# Immich Foto- und Videospeicher

[Immich](https://immich.app/) ist ein Medienanbieter für Dateien in einmaligen Migrationen. Es kann Quelle oder Ziel sein, nicht jedoch Sync-Quelle/-Ziel, Backup-Quelle/-Ziel oder Wiederherstellungsziel.

## Besonderheiten

Als Quelle stehen die virtuellen Bereiche `/Timeline` und `/Albums` bereit. Als Ziel entspricht ein einzelner Zielordner einem Immich-Album; verschachtelte Zielordner sind nicht verfügbar.

Immich erkennt Duplikate nativ. Bereits vorhandene Medien werden übersprungen. `OVERWRITE`, `RENAME` und Löschen stehen nicht zur Verfügung. Die Verifizierung nutzt Asset-ID und den Immich-Checksum-Wert (SHA-1) mit Größen-Fallback.

## Verbindung anlegen

1. Erstelle in Immich unter **Account Settings → API Keys** einen API-Schlüssel.
2. Wähle in Clumoove **Immich**.
3. Gib die HTTPS-Server-URL und den API-Schlüssel im Passwortfeld ein; das Benutzername-Feld bleibt leer.
4. Speichere und teste die Verbindung.

Die Server-Adresse wird vor jeder Verbindung gegen unzulässige Ziele geprüft. Klartext-HTTP wird abgelehnt.
