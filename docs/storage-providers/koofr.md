---
id: koofr
title: Koofr
sidebar_position: 8
---

# Koofr Personal Cloud

Koofr verwendet einen festen öffentlichen Endpunkt. Selbst gehostete, White-Label- oder kompatible Koofr-Endpunkte sowie eine manuelle Mount-Auswahl werden nicht unterstützt.

## Verbindung anlegen

1. Erstelle in deinem Koofr-Konto ein App-Passwort.
2. Wähle in Clumoove **Koofr** als Anbieter.
3. Gib E-Mail-Adresse oder Benutzername sowie das App-Passwort ein und speichere die Verbindung.

Clumoove ermittelt automatisch den primären Mount des Kontos. Die Verbindung benötigt keine benutzerdefinierte Server-URL.

## Besonderheiten

Koofr behandelt Dateinamen ohne Groß-/Kleinschreibungsunterscheidung. Für `OVERWRITE` wird direkt in den Zielnamen geschrieben, da eine atomare Förderung eines temporären Objekts nicht garantiert ist. Koofr liefert einen normalisierten MD5-Hash, den Clumoove zur Verifizierung verwenden kann.
