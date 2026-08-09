---
id: dropbox
title: Dropbox Setup
sidebar_position: 5
---

# Dropbox Setup & OAuth App

Clumoove supports file migrations and sync jobs to and from Dropbox.

## Developer Setup: Create App in Dropbox App Console

### Step 1: Create Dropbox App
1. Open the [Dropbox App Console](https://www.dropbox.com/developers/apps).
2. Click **Create app**.
3. Choose **Scoped access**.
4. Access Type: **Full Dropbox** (Access to all folders in the Dropbox account).
5. App Name: `Clumoove-Migration-[YourID]`.
6. Click **Create App**.

### Step 2: Configure Permissions (Scopes)
Navigate to the **Permissions** tab and enable the following checkboxes:
- `files.metadata.read`
- `files.metadata.write`
- `files.content.read`
- `files.content.write`
- `account_info.read`

Click **Submit** at the bottom to save your changes.

### Step 3: Add Redirect URI & Copy Keys
1. Go back to the **Settings** tab.
2. Scroll to **OAuth 2 > Redirect URIs**.
3. Add your Clumoove redirect URI (e.g., `http://localhost:8001/api/oauth/callback` locally or `https://your-domain.com/api/oauth/callback` in production) and click **Add**.
4. Copy the **App key** and **App secret**.

### Step 4: Configure Client Credentials in Clumoove

OAuth credentials are **not** configured via environment variables. An administrator enters them in the Web UI:

1. As an Administrator, navigate to **Administration → System → OAuth Providers**.
2. Select the **Dropbox** card.
3. Enter the **App Key** in the *Client ID* field and the **App Secret** in the *Client Secret* field.
4. Click **Save**. The credentials are stored encrypted with AES-256-GCM in the database.

The redirect URI is displayed as read-only in the same view and always matches `<schema>://<host>/api/oauth/callback`.

---

## Establishing a Connection in Clumoove

1. In Clumoove, click **Add Connection > Dropbox**.
2. Click **Connect to Dropbox**.
3. Authorize access in the pop-up window.
