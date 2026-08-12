---
id: notifications
title: Benachrichtigungskanäle
sidebar_position: 5
---

# Benachrichtigungskanäle und Outbox

Der Benachrichtigungsdienst von Clumoove informiert automatisch über den Abschluss oder Fehler bei Migrationen und Synchronisationen.

## Unterstützte Kanäle

Folgende 5 Kanäle stehen zur Verfügung:

1. E-Mail (SMTP)
   - Versendet Berichte und Warnungen an die im Benutzerkonto hinterlegte Adresse.
   - Der SMTP-Server wird in den Admin-Einstellungen konfiguriert (`instance_smtp_settings`).
2. Gotify
   - Sendet Push-Benachrichtigungen an einen Gotify-Server.
   - Benötigt Server-URL und App-Token.
3. ntfy
   - Sendet Nachrichten an einen ntfy-Server oder ein Thema (Topic).
   - Benötigt Server-URL und Topic-Name (optional Auth-Token).
4. Telegram
   - Sendet Nachrichten in Telegram-Gruppen oder Chats.
   - Benötigt Bot API-Token und Chat-ID.
5. Discord
   - Sendet formatierte Meldungen in einen Discord-Kanal.
   - Benötigt Discord-Webhook-URL.

## Einrichtung im Benutzerprofil

1. Öffne in der Oberfläche **Einstellungen > Benachrichtigungen**.
2. Aktiviere die gewünschten Kanäle.
3. Trage die erforderlichen Zugangsdaten, URLs oder IDs ein.
4. Prüfe die Konfiguration über **Test-Benachrichtigung senden**.
5. Speichere die Einstellungen.

:::info Datenbank-Outbox
Meldungen werden in einer Datenbank-Warteschlange (Outbox) gespeichert und vom Worker eigenständig zugestellt. Dadurch gehen Benachrichtigungen auch bei vorübergehenden Netzwerkausfällen nicht verloren.
:::
