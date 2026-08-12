---
id: local-storage
title: Local Storage (Lokaler Speicher)
sidebar_position: 12
---

# Lokaler Dateisystem-Speicher

Clumoove kann Dateien direkt auf dem lokalen Dateisystem des Servers lesen und schreiben.

:::note Eigenschaften und Einschränkungen
- Isolierung: Unter Unix/Linux arbeitet der lokale Speicher strikt innerhalb des Stammverzeichnisses `LOCAL_STORAGE_ROOT/users/<user-id>`. Pfadabweichungen und symbolische Links außerhalb dieses Verzeichnisses sind unterbunden.
- Freischaltung in der Benutzeroberfläche: Die Option **Local Storage** steht zur Verfügung, sobald `LOCAL_STORAGE_ROOT` in der Umgebungskonfiguration gesetzt ist.
- Windows-Hosts: Schreibvorgänge auf dem lokalen Dateisystem sind unter Windows derzeit eingeschränkt.
- Ressourcen-Typen: Es werden ausschließlich Dateien unterstützt (`files`). Kalender und Kontakte sind nicht verfügbar.
:::

## Konfiguration

Das Stammverzeichnis im Container (`LOCAL_STORAGE_ROOT=/clumoove`) ist vorgegeben. Über die `.env` wird der Pfad auf dem Host-System definiert:

```env
# Host-Verzeichnis, das im Container eingebunden wird.
# Beispiel (Windows): LOCAL_STORAGE_HOST_PATH=D:/clumoove-data
# Beispiel (Linux):   LOCAL_STORAGE_HOST_PATH=/srv/clumoove-data
LOCAL_STORAGE_HOST_PATH=./local-storage
```

Nach einem Neustart der Container steht **Local Storage** in den Verbindungseinstellungen zur Auswahl. Zugriffe sind auf das Verzeichnis des jeweiligen Benutzerkontos beschränkt.