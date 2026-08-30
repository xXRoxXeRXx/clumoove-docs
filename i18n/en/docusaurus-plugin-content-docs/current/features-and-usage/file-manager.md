---
id: file-manager
title: File manager
sidebar_position: 6
---

# File manager for saved connections

The file manager opens only your saved connections. It is not a way to use arbitrary server addresses or credentials ad hoc.

## Manage files

Open **File manager** from the dashboard or a saved connection. Depending on the provider capabilities, you can browse directories, download files, view previews, create folders, and upload files. The screen exposes only operations that the selected profile supports safely.

Downloads receive a short-lived one-time ticket. Remote paths and credentials never appear in URLs or browser history. Uploads are exact-length streams, per-user limited, and do not enter the transfer queue.

## Limits

Not every provider supports every file-manager action. Immich is read-only in the file manager. Local Storage mutations are deliberately unavailable on Windows. Upload conflict choices apply only when the relevant provider supports that operation.
