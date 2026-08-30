---
id: webdav
title: Generisches WebDAV
sidebar_position: 16
---

# Generisches WebDAV

Verwende den generischen WebDAV-Anbieter für Server, die nicht bereits als Nextcloud, OpenCloud oder MagentaCLOUD einen eigenen Eintrag besitzen.

## Verbindung anlegen

1. Wähle **WebDAV** als Anbieter.
2. Gib die vollständige HTTPS-URL zum WebDAV-Stamm ein, zum Beispiel `https://cloud.example.com/remote.php/dav/files/name/`.
3. Hinterlege Benutzername und Passwort oder ein vom Server unterstütztes App-Passwort.
4. Speichere und teste die Verbindung.

:::warning HTTPS ist erforderlich
Unverschlüsseltes HTTP, URL-Zugangsdaten und automatische Redirects werden abgelehnt. Prüfe die richtige, direkt erreichbare HTTPS-URL beim Betreiber.
:::

WebDAV verarbeitet Dateien. ETags sind keine vergleichbaren Inhaltsprüfsummen; nach einem Transfer prüft Clumoove daher Existenz und Größe.
