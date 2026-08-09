---
id: immich
title: Immich (Fotos & Videos)
sidebar_position: 12
---

# Immich Foto- & Videospeicher

[Immich](https://immich.app/) ist eine selbstgehostete Lösung für Fotos und Videos. Clumoove ermöglicht es, Medien direkt aus deiner Immich-Bibliothek zu migrieren oder abzusichern.

:::info Bibliotheksbasierter Virtueller Provider
Immich wird als flache Medien-Bibliothek ohne klassische Ordner-Hierarchie angebunden. Es unterstützt virtuelle `/Timeline`- und `/Albums`-Quellverzeichnisse zum Durchsuchen. Immich-Ziele erlauben **kein direktes Überschreiben, kein atomares Umbenennen und keine Ordner-Löschungen**, da Immich hochgeladene Assets anhand ihrer Prüfsumme indiziert. Nativ wird bei vorhandenen Bildern/Videos die `SKIP`-Duplikatstrategie angewendet. Ein einzelner Ziel-Ordner wird auf ein Immich-Album abgebildet; verschachtelte Zielverzeichnisse werden nicht unterstützt.
:::

:::warning Nur für Einzel-Migrationen
Immich wird **nur als Ziel für einmalige Migrationen** unterstützt (Datei-Upload). Sync-Jobs mit Immich als Ziel werden abgewiesen (`IMMICH_SYNC_UNSUPPORTED`). Kalender und Kontakte sind nicht verfügbar.
:::

## 1. API-Schlüssel in Immich erstellen

1. Logge dich in deine Immich-Instanz ein.
2. Gehe oben rechts auf **Account Settings > API Keys**.
3. Klicke auf **New API Key**.
4. Beschreibung: `Clumoove Migration`.
5. Kopiere den erzeugten API-Schlüssel.

## 2. Verbindung in Clumoove anlegen

1. Wähle **Verbindung hinzufügen > Immich**.
2. **Server URL**: `https://immich.example.com` (**HTTPS erforderlich**).
3. **API Key**: Der in Schritt 1 erstellte Schlüssel im Passwortfeld (kein Benutzername).

Die Serveradresse wird SSRF-validiert (Loopback/Link-Local blockiert).

## Verifizierung
Immich-Assets werden über ihre Asset-ID plus Base64-SHA-1-Prüfsumme verifiziert (normalisiert als `SHA1:<hex>`), mit einem Asset-ID-Größen-Fallback. ETags dienen dabei niemals als Integritätsnachweis.