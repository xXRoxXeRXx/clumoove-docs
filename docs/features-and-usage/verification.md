---
id: verification
title: Checksummen-Verifizierung und Berichte
sidebar_position: 7
---

# Datenintegrität und CSV-Berichte

Bei vergleichbaren Anbieter-Hashes vergleicht Clumoove drei Werte: Quelle, den während des Streams berechneten Hash und den vom Ziel gemeldeten Hash. Dabei kommen je nach Anbieter SHA-1, MD5, SHA-256, Dropbox Content Hash, QuickXor oder der HiDrive-Hash zum Einsatz.

Nextcloud, OpenCloud, WebDAV, MagentaCLOUD, Seafile, S3, SMB, SFTP, FTPS und MEGA liefern keinen vergleichbaren Zielhash; dort prüft Clumoove Existenz und Dateigröße. ETags gelten nicht als Integritätsnachweis. Details stehen in der [Anbieterübersicht](../storage-providers/index.md).

Nach dem Transfer läuft die Verifizierung automatisch. Bei Migrationen und Syncs erscheint anschließend ein CSV-Bericht mit fehlgeschlagenen Aufgaben und Indexierungsfehlern. Clumoove entschärft Formelzeichen am Anfang von CSV-Zellen, damit Dateinamen und Serverfehler nicht als Tabellenformeln ausgeführt werden.
