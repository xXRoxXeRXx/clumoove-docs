---
id: ftp
title: FTPS Netzwerkspeicher
sidebar_position: 13
---

# FTPS Netzwerkspeicher

Clumoove unterstützt Datei-Migrationen und Synchronisationen von und zu **FTPS-Servern** (FTP über TLS/SSL).

:::warning Nur sichere FTPS-Verbindungen
Aus Sicherheitsgründen unterstützt Clumoove **ausschließlich verschlüsselte FTPS-Verbindungen** (explizites oder implizites TLS). Unverschlüsseltes Plain-FTP ohne TLS wird strikt abgewiesen. URL-UserInfo (`user:pass@` in der URL) wird nicht akzeptiert.
:::

## Unterstützte Verbindungstypen

1. **Explizites TLS (FTP-ES / FTPS)**:
   - **URL-Format**: `ftp://host:21?tls=explicit` (oder benutzerdefinierter Port, z. B. `ftp://ftp.example.com:2121?tls=explicit`)
   - **Verhalten**: Baut zunächst eine Standard-FTP-Verbindung auf und schaltet per `AUTH TLS` sofort auf TLS-Verschlüsselung um.
2. **Implizites TLS (FTPS)**:
   - **URL-Format**: `ftps://host:990` (oder benutzerdefinierter Port, z. B. `ftps://ftp.example.com:990`)
   - **Verhalten**: Die Verbindung wird ab dem ersten Byte über TLS verschlüsselt.

## Verbindungseinstellungen in Clumoove

Wähle **Verbindung hinzufügen > FTPS**:

| Formularfeld | Beschreibung | Beispiel |
|---|---|---|
| **Server URL** | Vollständige FTPS-URL mit Protokoll und TLS-Parameter | `ftp://ftp.example.com:21?tls=explicit` oder `ftps://ftp.example.com:990` |
| **Benutzername** | FTP-Benutzername | `ftpuser` |
| **Passwort** | FTP-Passwort | `••••••••` |

---

## Sicherheits- & Netzwerk-Features

- **Egress-Dialer & DNS-Rebinding-Schutz**: Passive Datenverbindungen (PASV / EPSV) nutzen den DNS-rebinding-sicheren Egress-Dialer. EPSV wird bevorzugt; PASV verwendet ausschließlich den validierten Kontroll-Host mit dem angekündigten Port, nie die angekündigte Adresse. Standard-CA-Validierung mit Hostname/SNI; Zertifikats-Bypasses oder eigene CAs sind nicht erlaubt.
- **Integritätsprüfung**: Da FTP kein portable, standardisiertes Prüfsummenverfahren (Hash) bietet, erfolgt die Verifizierung nach dem Upload über den **Dateigrößen-Abgleich** (`size_only`).
- **Atomares Überschreiben**: unterstützt (`OVERWRITE` via temporärer Datei und atomarer Umbenennung).
- **Ressourcen-Typen**: Es werden ausschließlich **Dateien** unterstützt (`files`). Kalender und Kontakte sind nicht verfügbar.