---
id: faq
title: Häufig gestellte Fragen (FAQ)
sidebar_position: 2
---

# Häufig gestellte Fragen (FAQ)

### Werden Zugangsdaten im Klartext gespeichert?
Nein. Passwörter, WebDAV-Tokens und OAuth-Tokens werden mit AES-256-GCM verschlüsselt in der Datenbank abgelegt und erst vor der Verwendung im Arbeitsspeicher des Workers entschlüsselt.

### Speichert Clumoove Dateien auf der Festplatte zwischen?
Nein. Übertragungen werden direkt im Arbeitsspeicher von der Quelle zum Ziel gestreamt.

### Was passiert bei Verbindungsunterbrechungen?
Worker nutzen eine schrittweise Verzögerung (`10 * 3^versuch` Sekunden) bei Verbindungsproblemen. Nach Wiederherstellung der Verbindung wird die Übertragung automatisch fortgesetzt.

### Kann Clumoove ohne Internetzugang im lokalen Netzwerk betrieben werden?
Ja. Lokaler Speicher, MinIO, SMB, SFTP und lokale Nextcloud-Instanzen funktionieren vollständig im lokalen Netzwerk.
