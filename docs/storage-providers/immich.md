---
id: immich
title: Immich (Fotos und Videos)
sidebar_position: 12
---

# Immich Foto- und Videospeicher

[Immich](https://immich.app/) ist eine selbstgehostete Software für Fotos und Videos. Clumoove ermöglicht die Migration von Medien aus Immich-Bibliotheken.

:::info Bibliotheksbasierter Speicher
Immich ist als Medienbibliothek ohne traditionelle Ordnerstruktur aufgebaut. Zur Auswahl stehen die virtuellen Quellverzeichnisse `/Timeline` und `/Albums`. Immich-Ziele unterstützen kein Überschreiben, kein Umbenennen und kein Löschen von Ordnern, da Dateien anhand ihrer Prüfsumme indiziert werden. Bereits vorhandene Medien werden übersprungen (`SKIP`). Verschachtelte Zielordner werden nicht unterstützt; ein Zielordner entspricht jeweils einem Immich-Album.
:::

:::warning Nur für Einzel-Migrationen
Immich steht nur als Ziel für einmalige Migrationen zur Verfügung. Sync-Jobs mit Immich als Ziel werden nicht unterstützt. Kalender und Kontakte sind nicht verfügbar.
:::

## 1. API-Schlüssel in Immich erstellen

1. Melde dich in deiner Immich-Instanz an.
2. Öffne **Account Settings > API Keys**.
3. Klicke auf **New API Key**.
4. Beschreibung: `Clumoove Migration`.
5. Kopiere den erzeugten API-Schlüssel.

## 2. Verbindung in Clumoove anlegen

1. Öffne **Verbindung hinzufügen > Immich**.
2. Server-URL: `https://immich.example.com` (HTTPS erforderlich).
3. API-Key: Den erzeugten Schlüssel im Passwort-Feld eintragen (Benutzername bleibt leer).

Die Server-Adresse wird vor dem Verbindungsaufbau auf unzulässige Adressen geprüft.

## Verifizierung

Immich-Dateien werden über Asset-IDs und SHA-1-Prüfsummen verifiziert, mit einem Fallback auf Dateigrößen.