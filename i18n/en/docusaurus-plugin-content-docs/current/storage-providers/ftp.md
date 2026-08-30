---
id: ftp
title: FTPS network storage
sidebar_position: 14
---

# FTPS network storage

Clumoove accepts FTPS only, never plaintext FTP. Credentials must not be part of the server URL.

## Supported connection forms

| Mode | Exact URL |
|---|---|
| Explicit TLS (FTP-ES) | `ftp://host:21?tls=explicit` |
| Implicit TLS | `ftps://host:990` |

Choose **FTPS** in Connections and enter the URL, username, and password. Normal CA and hostname validation remains enabled; custom certificate authorities and disabling certificate validation are unsupported.

## Operational notes

- For passive data channels, Clumoove prefers EPSV. With PASV, it uses the validated control-connection host and only the port announced by the server.
- Containers need outbound access to port 21 or 990 and the FTPS server's configured passive port range. No incoming Docker ports are needed.
- FTPS does not expose a portable file hash, so Clumoove verifies existence and size after transfer.
