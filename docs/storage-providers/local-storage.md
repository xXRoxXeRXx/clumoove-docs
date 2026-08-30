---
id: local-storage
title: Local Storage (Lokaler Speicher)
sidebar_position: 15
---

# Lokaler Dateisystem-Speicher

Local Storage stellt jedem Benutzer einen isolierten Bereich auf dem Server bereit. Es benötigt weder URL noch Benutzername noch Passwort und unterstützt ausschließlich Dateien.

Auf Unix-artigen Hosts begrenzt Clumoove jeden Zugriff auf `LOCAL_STORAGE_ROOT/users/<user-id>` und verhindert Pfadausbrüche sowie Symlink-Austauschrennen. Erstelle keine Verbindung ohne den authentifizierten Benutzerkontext.

## Konfiguration

Die Compose-Dateien setzen im Container `LOCAL_STORAGE_ROOT=/clumoove`. Wähle über `.env` das zu mountende Host-Verzeichnis:

```env
# Windows: D:/clumoove-data
# Linux:   /srv/clumoove-data
LOCAL_STORAGE_HOST_PATH=./local-storage
```

Nach dem Neustart steht **Local Storage** in den Verbindungen zur Verfügung. Der Anbieter ist keine allgemeine Server-Dateisystemansicht: Jeder Benutzer sieht nur seinen eigenen Namespace.

:::warning Windows
Verändernde Local-Storage-Operationen sind auf Windows bewusst nicht verfügbar, bis eine gleichwertige handle-basierte Absicherung besteht.
:::
