---
id: onedrive
title: OneDrive Personal Setup
sidebar_position: 4
---

# OneDrive Personal

Clumoove supports file migration and synchronization for **personal Microsoft accounts** (OneDrive Personal).

:::info Note
OneDrive work/school accounts (SharePoint / Microsoft 365 Work & School) are not supported. Supported scope is strictly restricted to personal Microsoft accounts and the directory structures of the account owner. CalDAV/calendars and CardDAV/contacts are not available for OneDrive. SharePoint and shared folder shortcuts are not migrated.
:::

## Developer Setup: Azure / Microsoft Entra App Registration

:::warning Note for Personal Microsoft Accounts (Azure Tenant Required)
If you sign in to Entra ID with a personal Microsoft account (`@outlook.com`, `@hotmail.com`) and see the message *"The ability to create applications outside of a directory is deprecated"*, your account requires an assigned (free) Azure Entra ID directory:
1. Sign up for a free Azure account at [azure.microsoft.com/free](https://azure.microsoft.com/free/). (Entra ID app registration remains completely free of charge).
2. Your account will automatically receive a **Default Directory**. After that, you can create app registrations as usual.
3. Alternatively, join the free [Microsoft 365 Developer Program](https://developer.microsoft.com/microsoft-365/dev-program) to get a free developer sandbox directory.
:::

### Step 1: Register App in Azure Portal
1. Open the [Microsoft Entra Admin Center (Azure Portal)](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).
2. Click **New registration**.
3. Name: `Clumoove Migration`.
4. Supported account types: **Personal Microsoft accounts only** or **Accounts in any organizational directory and personal Microsoft accounts**.
5. Redirect URI (Web):
   `http://localhost:8001/api/oauth/callback` (or `https://your-domain.com/api/oauth/callback`).
6. Click **Register**.

### Step 2: Generate Client Secret
1. Go to **Certificates & secrets** in the left menu.
2. Click **New client secret**.
3. Description: `Clumoove Server Key`.
4. Copy the generated secret **Value** immediately (it is shown only once!).

### Step 3: Configure API Permissions (Scopes)
Under **API permissions**, enable delegated scopes:
- `openid` (sign-in)
- `profile` (basic profile)
- `Files.ReadWrite` (read and write files)
- `offline_access` (refresh tokens for automatic token rotation)
- `User.Read` (read profile information)

### Step 4: Configure Client Credentials in Clumoove

OAuth credentials are **not** configured via environment variables. An administrator enters them in the Web UI:

1. As an Administrator, navigate to **Administration → System → OAuth Providers**.
2. Select the **OneDrive** card.
3. Enter the **Application (client) ID** (not the Object ID) in the *Client ID* field and the Secret **Value** (not the Secret ID) in the *Client Secret* field.
4. Click **Save**. The credentials are stored encrypted with AES-256-GCM in the database.

The redirect URI is displayed as read-only in the same view and always matches `<schema>://<host>/api/oauth/callback`.

### Troubleshooting: `unauthorized_client`

The message *"The client does not exist or is not enabled for consumers"* means that the registered application is not enabled for personal Microsoft accounts. Clumoove intentionally uses Microsoft's `consumers` authority and cannot use registrations restricted to work or school accounts.

1. Open **Authentication** in the app registration and verify under **Supported account types** that **Personal Microsoft accounts only** or **Accounts in any organizational directory and personal Microsoft accounts** is selected.
2. Under **Authentication > Web**, verify that the redirect URI exactly matches the redirect URI shown in Clumoove (including scheme, domain, port, and path).
3. Ensure that the correct **Application (client) ID** and secret **Value** are configured in **Administration → System → OAuth Providers → OneDrive**.
4. Personal Vault folders are detected and skipped because interactive unlocking is not possible during background jobs.

---

## User Workflow in Clumoove

1. In Clumoove, navigate to **Add Connection > OneDrive Personal**.
2. Click **Connect to Microsoft**.
3. Sign in with your personal Microsoft account and grant access.
4. The account is now available for single migrations as well as one-way and two-way syncs.

### Checksums & Verification
OneDrive provides Microsoft-specific `quickXorHash` checksums. Clumoove automatically performs matching via a **file size & modification timestamp fallback** to avoid false hash mismatch errors during transfers between different storage providers.
