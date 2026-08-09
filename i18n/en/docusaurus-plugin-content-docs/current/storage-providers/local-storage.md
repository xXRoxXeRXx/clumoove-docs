---
id: local-storage
title: Local Storage (Server Path)
sidebar_position: 10
---

# Local Server Storage (Local Storage)

Clumoove enables direct migration to or from a local directory on the server (e.g., mounted NAS shares or local hard drives).

:::info For Self-Hosted Servers Only
This feature is primarily useful for **Self-Hosted instances** to attach local hard drives, Docker volumes, or system SMB/NFS mounts from the host machine as a source or destination.
:::

## Configuration

The container-internal root directory `LOCAL_STORAGE_ROOT=/clumoove` is predefined in `docker-compose.yml`. You only control the host path mounted into the container via `.env`:

```env
# Host directory mounted as /clumoove into the container.
# Example (Windows): LOCAL_STORAGE_HOST_PATH=D:/clumoove-data
# Example (Linux):   LOCAL_STORAGE_HOST_PATH=/srv/clumoove-data
LOCAL_STORAGE_HOST_PATH=./local-storage
```

After restarting the containers, **Local Storage** is available for selection in the connection form. The user ID is retrieved from JWT claims or the persisted job owner; a local provider without this scope is rejected.
