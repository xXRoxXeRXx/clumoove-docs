---
id: ftp
title: FTPS Netzwerkspeicher
sidebar_position: 13
---

# FTPS Netzwerkspeicher

Clumoove unterstützt Datei-Migrationen und Synchronisationen über FTPS (FTP mit TLS/SSL).

:::warning Verschlüsselung erforderlich
Es werden ausschließlich verschlüsselte FTPS-Verbindungen unterstützt (explizites oder implizites TLS). Unverschlüsseltes FTP ohne TLS wird abgewiesen. Zugangsdaten in der Server-URL (`user:pass@`) werden nicht akzeptiert.
:::

## Verbindungsoptionen

1. Explizites TLS (FTP-ES)
   - URL-Format: `ftp://host:21?tls=explicit` (oder eigener Port)
   - Baut eine FTP-Verbindung auf und wechselt per `AUTH TLS` zur Verschlüsselung.
2. Implizites TLS (FTPS)
   - URL-Format: `ftps://host:990` (oder eigener Port)
   - Die Verbindung wird ab dem Verbindungsaufbau verschlüsselt.

## Verbindungseinstellungen in Clumoove

Öffne **Verbindung hinzufügen > FTPS**:

| Formularfeld | Beschreibung | Beispiel |
|---|---|---|
| **Server URL** | FTPS-URL mit Protokoll und TLS-Parameter | `ftp://ftp.example.com:21?tls=explicit` oder `ftps://ftp.example.com:990` |
| **Benutzername** | FTP-Benutzername | `ftpuser` |
| **Passwort** | FTP-Passwort | `••••••••` |

## Eigenschaften

- Verbindungen werden gegen DNS-Rebinding geschützt. Passive Datenverbindungen nutzen vorrangig EPSV.
- Da FTP keine einheitlichen Prüfsummen bietet, erfolgt die Integritätsprüfung über die Dateigröße.
- Atomares Überschreiben (`OVERWRITE`) wird unterstützt (Upload in temporäre Datei mit anschließender Umbenennung).
- Es werden ausschließlich Dateien unterstützt (`files`). Kalender und Kontakte sind nicht verfügbar.