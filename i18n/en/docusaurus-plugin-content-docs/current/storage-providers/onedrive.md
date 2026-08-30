---
id: onedrive
title: OneDrive Personal
sidebar_position: 4
---

# OneDrive Personal

Clumoove supports files for personal Microsoft accounts, including shortcuts to shared folders. SharePoint and work or school accounts are unsupported, as are calendars and contacts.

## Configure the Microsoft app

In Microsoft Entra, create a confidential web application for personal Microsoft accounts. Copy the callback URL shown in **Administration → System → OAuth providers** exactly as its web redirect URI. Configure the delegated `openid`, `profile`, `offline_access`, `User.Read`, and `Files.ReadWrite` permissions.

Then enter the client ID and client secret for **OneDrive** in the admin area. They are stored encrypted.

## Connect

Choose **OneDrive Personal** in Connections and complete the Microsoft OAuth dialog. Personal Vault is skipped because it requires an interactive unlock that cannot happen in a background job.

OneDrive exposes a QuickXor hash which Clumoove uses when it is comparable with the source hash; otherwise verification falls back to existence and size.
