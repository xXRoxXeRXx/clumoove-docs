---
id: local-storage
title: Local Storage
sidebar_position: 15
---

# Local filesystem storage

Local Storage provides every user an isolated area on the server. It requires no URL, username, or password, and supports files only.

On Unix-like hosts, Clumoove confines every access to `LOCAL_STORAGE_ROOT/users/<user-id>` and prevents path escapes and symlink-replacement races. Do not create a connection without an authenticated user context.

## Configuration

The Compose files set `LOCAL_STORAGE_ROOT=/clumoove` inside the containers. Use `.env` to choose the host directory to mount:

```env
# Windows: D:/clumoove-data
# Linux:   /srv/clumoove-data
LOCAL_STORAGE_HOST_PATH=./local-storage
```

After restarting containers, **Local Storage** is available in Connections. It is not a general server filesystem view: each user sees only their own namespace.

:::warning Windows
Mutating Local Storage operations are deliberately unavailable on Windows until equivalent handle-based protection exists.
:::
