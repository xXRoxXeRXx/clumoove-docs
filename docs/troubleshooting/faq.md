---
id: faq
title: Häufig gestellte Fragen (FAQ)
sidebar_position: 2
---

# Häufig gestellte Fragen (FAQ)

### Werden Zugangsdaten im Klartext gespeichert?

Nein. Passwörter, App-Tokens, OAuth- und Sitzungsdaten werden verschlüsselt gespeichert. Für eine Übertragung entschlüsselt Clumoove sie erst im benötigten Prozess und nur für die notwendige Dauer.

### Speichert Clumoove Dateien auf der Festplatte zwischen?

Normale Migrationen und Syncs streamen Dateien direkt durch den Arbeitsspeicher. Backups sind die Ausnahme: Sie speichern bewusst deduplizierte, unveränderliche Pack-Dateien im von dir gewählten Backup-Repository.

### Was passiert bei einer Verbindungsunterbrechung?

Aufgaben werden mit wachsender Wartezeit erneut versucht. Bei anhaltendem Verbindungsverlust pausiert der Job und kann nach erfolgreicher Wiederverbindung fortgesetzt werden. Einzelne Indexierungsfehler erscheinen im Bericht, ohne alle übrigen Pfade zu stoppen.

### Kann ich einen Backup-Snapshot gefahrlos wiederherstellen?

Ja, wenn du die verpflichtende Vorschau prüfst. Sie ist schreibgeschützt und zeigt Konflikte vor dem Start. Erst nach ihrer ausdrücklichen Bestätigung werden Dateien am Ziel geschrieben.

### Kann Clumoove im lokalen Netzwerk betrieben werden?

Ja. Local Storage, SMB, SFTP, MinIO sowie selbst gehostete Nextcloud-, OpenCloud-, WebDAV- und Seafile-Instanzen können intern betrieben werden. Lasse `MIGRATION_BLOCK_PRIVATE=0`, wenn private Netze erreichbar sein müssen; Loopback- und Link-Local-Adressen bleiben immer blockiert.

### Können mehrere Worker gleichzeitig laufen?

Ja. Mehrere Worker teilen sich die PostgreSQL-Aufgabenwarteschlange sicher. Plane ausreichend PostgreSQL-Verbindungen ein und skaliere den Compose-Dienst `migration-worker`.
