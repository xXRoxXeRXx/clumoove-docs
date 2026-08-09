---
id: google-drive
title: Google Drive Setup
sidebar_position: 3
---

# Google Drive (Google Workspace & Personal)

Clumoove supports Google Drive for file migrations, Google Calendar, and Google Contacts.

## Developer Setup: Create OAuth 2.0 Credentials in GCP

As an administrator or self-host operator, you must create a Google Cloud Application once.

### Step 1: Create a Project in Google Cloud Console
1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Click **Select a Project > New Project**.
3. Enter a name (e.g., `Clumoove Migration`) and click **Create**.

### Step 2: Enable Required APIs
Navigate to **APIs & Services > Library** and enable the following APIs:
- **Google Drive API**
- **Google Calendar API**
- **People API** (for contacts)

### Step 3: Configure OAuth Consent Screen
1. Go to **APIs & Services > OAuth consent screen**.
2. Select **External** (or Internal for Google Workspace) and click **Create**.
3. Enter Application name (`Clumoove`) and a user support email.
4. In the **Scopes** step, add the following scopes:
   - `https://www.googleapis.com/auth/drive.file`
   - `https://www.googleapis.com/auth/calendar`
   - `https://www.googleapis.com/auth/contacts`

### Step 4: Create OAuth Client ID
1. Go to **APIs & Services > Credentials**.
2. Click **Create Credentials > OAuth client ID**.
3. Application type: **Web application**.
4. Authorized Redirect URIs:
   `http://localhost:8001/api/oauth/callback` (or your server domain `https://your-domain.com/api/oauth/callback`).
5. Click **Create** and copy the **Client ID** and **Client Secret**.

### Step 5: Configure Client Credentials in Clumoove

OAuth credentials are **not** configured via environment variables. An administrator enters them in the Web UI:

1. As an Administrator, navigate to **Administration → System → OAuth Providers**.
2. Select the **Google Drive** card.
3. Enter the **Client ID** and **Client Secret** in the respective fields.
4. Click **Save**. The credentials are stored encrypted with AES-256-GCM in the database.

The redirect URI is displayed as read-only in the same view and always matches `<schema>://<host>/api/oauth/callback`.

---

## User Workflow in Clumoove

1. In Clumoove, go to **Add Connection > Google Drive**.
2. Click **Connect to Google**.
3. Confirm the OAuth consent dialog from Google.
4. Upon successful authorization, the account appears in your connections list.
