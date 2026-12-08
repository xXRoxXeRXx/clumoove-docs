---
id: connection-profiles
title: Saved connections
sidebar_position: 2
---

# Use saved connections

A saved connection contains the provider, endpoint, and credentials for a storage account. Reuse it as a source or destination in migrations, sync jobs, backups, and restores.

## Create and test a connection

1. Open **Settings → Connections** and choose **New connection**.
2. Give it a descriptive name, select the provider, and complete its provider-specific fields.
3. Save it, then use **Test connection** before relying on it in a production job.

Clumoove encrypts secrets with AES-256-GCM. Lists never reveal passwords, tokens, or keys. A profile belongs only to its owner; other accounts cannot read or use it.

## OAuth connections and changes

Google, OneDrive Personal, Microsoft 365 (OneDrive & Outlook), Microsoft SharePoint, Dropbox, Box, and HiDrive use the OAuth dialog. An administrator must first configure the provider client in **Administration → System** (all three Microsoft entry points share the configured Microsoft Entra app). Clumoove refreshes valid refresh tokens before expiry; re-authorize a connection if the provider revokes access.

You can edit, test, or delete a profile. Existing and historical jobs retain their encrypted credential snapshot, so removing a profile does not retroactively make them unusable.
