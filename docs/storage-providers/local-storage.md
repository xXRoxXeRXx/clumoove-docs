---
id: local-storage
title: Local Storage (Lokaler Speicher)
sidebar_position: 12
---

# Lokaler Dateisystem-Speicher (Local Storage)

Clumoove kann Dateien direkt auf dem lokalen Server-Dateisystem lesen und schreiben.

:::note Mandanten-Isolierung & Plattform-Hinweise
- **Tenant-Isolierung**: Auf Unix/Linux-Hosts arbeitet der lokale Provider strikt innerhalb des konfigurierten Stammverzeichnisses `LOCAL_STORAGE_ROOT/users/<user-id>`. Der Zugriff erfolgt über Root-verankerte, komponentenweise `openat`/`O_NOFOLLOW` Traversierung. Pfad-Eskalationen und Symlink-Races werden dadurch vollständig unterbunden.
- **Sichtbarkeit in der Benutzeroberfläche**: Die Option **Local Storage** wird in der Benutzeroberfläche erst freigeschaltet (`local_storage_enabled` in `/api/settings`), wenn `LOCAL_STORAGE_ROOT` konfiguriert ist. Ist die Variable nicht gesetzt, bleibt die Option im UI verborgen und `NewProvider("local")` schlägt fehl.
- **Windows Host-Einschränkung**: Schreib- und Mutationsoperationen auf dem lokalen Dateisystem sind auf Windows-Hosts nicht verfügbar, bis eine entsprechende handle-relative Implementierung vorliegt.
- **Ressourcen-Typen**: Es werden ausschließlich **Dateien** unterstützt (`files`). Kalender und Kontakte sind nicht anwendbar.
:::

## Konfiguration

Das container-interne Stammverzeichnis `LOCAL_STORAGE_ROOT=/clumoove` ist in `docker-compose.yml` vorgegeben. Du steuerst lediglich den Host-Pfad, der in den Container gemountet wird, über die `.env`:

```env
# Host-Verzeichnis, das als /clumoove in den Container gemountet wird.
# Beispiel (Windows): LOCAL_STORAGE_HOST_PATH=D:/clumoove-data
# Beispiel (Linux):   LOCAL_STORAGE_HOST_PATH=/srv/clumoove-data
LOCAL_STORAGE_HOST_PATH=./local-storage
```

Nach dem Neustart der Container steht **Local Storage** im Verbindungs-Formular zur Auswahl bereit. Die Benutzer-ID wird aus den JWT-Ansprüchen bzw. dem persistierten Job-Besitzer bezogen; ein lokaler Provider ohne diesen Scope wird abgewiesen.