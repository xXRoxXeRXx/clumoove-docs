---
id: initial-setup
title: Initial setup and administrator setup
sidebar_position: 3
---

# Initial setup and administrator setup

While no user exists, Clumoove presents the initial administrator-account setup on first visit.

## First administrator account

Enter an email address, username, and password of at least 12 and no more than 72 bytes. Once created successfully, initial setup is permanently closed. Administrators subsequently create and manage additional accounts in user management.

:::warning One-time operation
The setup endpoint cannot be used after the first account exists. Do not delete database tables simply to run setup again.
:::

## Two-factor authentication

TOTP 2FA is particularly recommended for administrator accounts.

1. Open **Profile & security** and begin 2FA setup.
2. Scan the QR code with an authenticator app.
3. Confirm the six-digit code and keep the one-time recovery codes offline.

After five failed TOTP attempts, Clumoove locks further attempts for 15 minutes.

## Set up email and OAuth centrally

In **Administration → System**, manage the instance mailer and OAuth providers. SMTP credentials and OAuth client secrets are stored AES-256-GCM encrypted in PostgreSQL; `SMTP_*` and OAuth-client environment variables are not used.

- SMTP must use TLS or STARTTLS with TLS 1.2+. Test the connection before saving.
- Enter the client ID and secret for Google, Microsoft (OneDrive Personal, Microsoft 365 & SharePoint), Dropbox, Box, and HiDrive in the admin area.
- The OAuth redirect URI is fixed: `<scheme>://<host>/api/oauth/callback`. Copy exactly the displayed value to the provider console.
