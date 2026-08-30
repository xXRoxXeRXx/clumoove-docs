---
id: notifications
title: Notification channels
sidebar_position: 8
---

# Notifications and outbox

Clumoove can notify you about completed, partially successful, or failed migrations, syncs, backups, and restores.

## Supported channels

- Email through the centrally configured instance mailer
- Gotify
- ntfy
- Telegram
- Discord

Under **Settings → Notifications**, enable and test the personal channels you need. Email is available when an administrator has configured the instance mailer; the user email preference can explicitly disable it.

Workers deliver messages through a durable database outbox. Each channel retries independently, so a temporarily unreachable service does not block other notifications.
