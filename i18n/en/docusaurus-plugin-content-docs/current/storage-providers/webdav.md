---
id: webdav
title: Generic WebDAV
sidebar_position: 16
---

# Generic WebDAV

Use the generic WebDAV provider for servers that do not already have a dedicated Nextcloud, OpenCloud, or MagentaCLOUD entry.

## Create a connection

1. Select **WebDAV** as the provider.
2. Enter the complete HTTPS URL for the WebDAV root, for example `https://cloud.example.com/remote.php/dav/files/name/`.
3. Enter the username and password, or an app password supported by the server.
4. Save and test the connection.

:::warning HTTPS is required
Plain HTTP, URL credentials, and automatic redirects are rejected. Ask the operator for the correct directly reachable HTTPS URL.
:::

WebDAV transfers files. ETags are not comparable content checksums, so Clumoove validates existence and size after a transfer.
