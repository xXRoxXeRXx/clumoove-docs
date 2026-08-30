---
id: notifications
title: Benachrichtigungskanäle
sidebar_position: 8
---

# Benachrichtigungen und Outbox

Clumoove kann über abgeschlossene, teilweise erfolgreiche oder fehlgeschlagene Migrationen, Syncs, Backups und Wiederherstellungen informieren.

## Unterstützte Kanäle

- E-Mail über den zentral vom Administrator eingerichteten Instanz-Mailer
- Gotify
- ntfy
- Telegram
- Discord

Unter **Einstellungen → Benachrichtigungen** aktivierst und testest du die gewünschten persönlichen Kanäle. E-Mail ist verfügbar, wenn ein Instanz-Mailer eingerichtet wurde; die persönliche E-Mail-Präferenz kann sie ausdrücklich deaktivieren.

Die Worker liefern Nachrichten über eine dauerhafte Datenbank-Outbox. Jeder Kanal wird unabhängig erneut versucht, sodass ein vorübergehend nicht erreichbarer Dienst keine anderen Benachrichtigungen blockiert.
