---
id: smb-sftp
title: SMB und SFTP Netzwerkspeicher
sidebar_position: 10
---

# SMB und SFTP Netzwerkspeicher

Clumoove unterstützt das Anbinden von Windows-Freigaben (SMB/CIFS) sowie Linux- und Unix-Servern über SFTP.

## SFTP (Secure File Transfer Protocol)

Beim Verbindungsaufbau prüft Clumoove den SSH Host-Key-Fingerprint (SHA-256), um Verbindungen zu verifizieren.

| Formularfeld | Beschreibung | Beispiel |
|---|---|---|
| **Server Host** | Hostname oder IP-Adresse | `sftp.example.com` oder `192.168.1.50` |
| **Port** | SSH-Port (Standard: 22) | `22` |
| **Benutzername** | SSH-Benutzername | `backupuser` |
| **Passwort** | SSH-Passwort | `••••••••` |
| **Host Key Fingerprint** | Vertrauenswürdiger SHA-256-Fingerprint | `SHA256:abc123xyz...` |

## SMB / CIFS (Windows-Freigabe und NAS)

| Formularfeld | Beschreibung | Beispiel |
|---|---|---|
| **Server Host** | IP-Adresse oder Servername | `nas.local` oder `192.168.1.100` |
| **Share Name** | Name der SMB-Freigabe | `data` oder `shared` |
| **Benutzername** | SMB-Benutzername | `smbuser` |
| **Passwort** | SMB-Passwort | `••••••••` |
