---
id: hidrive
title: STRATO HiDrive Setup
sidebar_position: 6
---

# STRATO HiDrive Setup

STRATO HiDrive is supported via the official HiDrive REST API using OAuth 2.0.

## Developer Setup: Create App in STRATO HiDrive Developer Portal

### Step 1: Register App
1. Visit the [STRATO HiDrive Developer Portal](https://dev.hidrive.strato.com/).
2. Log in with your STRATO credentials.
3. Click **My Apps > Register New App**.
4. App Name: `Clumoove Migration`.
5. Redirect URI: `http://localhost:8001/api/oauth/callback` (or your server URL `https://your-domain.com/api/oauth/callback`).

### Step 2: Scopes & Credentials
- **Scope**: `role_user`, `rw` (Read & Write)
- Copy **Client ID** (App ID) and **Client Secret**.

### Step 3: Configure Client Credentials in Clumoove

OAuth credentials are **not** configured via environment variables. An administrator enters them in the Web UI:

1. As an Administrator, navigate to **Administration → System → OAuth Providers**.
2. Select the **HiDrive** card.
3. Enter **Client ID** and **Client Secret** into the respective fields.
4. Click **Save**. The credentials are stored encrypted with AES-256-GCM in the database.

The redirect URI is displayed as read-only in the same view and always matches `<schema>://<host>/api/oauth/callback`.

---

## User Workflow in Clumoove

1. Go to **Add Connection > HiDrive**.
2. Click **Connect to HiDrive**.
3. Enter your STRATO credentials and grant access.
