---
id: smb-sftp
title: SMB und SFTP Netzwerkspeicher
sidebar_position: 11
---

# SMB und SFTP Netzwerkspeicher

Clumoove unterstützt Windows-Freigaben über SMB/CIFS und SSH-Dateiserver über SFTP. Beide Anbieter übertragen nur Dateien und verifizieren anschließend Existenz und Größe.

## SFTP

Beim Anlegen einer SFTP-Verbindung gib Host, Port, Benutzername sowie Passwort oder Schlüssel an. Zusätzlich ist ein vertrauenswürdiger SHA-256-Host-Key-Fingerprint Pflicht, im Format `SHA256:<base64>` wie von `ssh-keygen` ausgegeben. Clumoove pinnt diesen Fingerprint und lehnt jede SSH-Verbindung mit einem anderen Server-Schlüssel ab.

Beziehe den Fingerprint über einen vertrauenswürdigen Administrationskanal, nicht aus einer unbestätigten ersten Verbindung.

## SMB / CIFS

Gib Server, Freigabename, Benutzername und Passwort ein. Clumoove verlangt SMB-Nachrichtensignierung und lehnt Server ab, die sie nicht aushandeln können. SMB3-Verschlüsselung wird verwendet, wenn Server oder Freigabe sie verlangen; sie kann jedoch nicht allein vom Client erzwungen werden. Verwende SMB deshalb nur in vertrauenswürdigen Netzen oder erzwinge Verschlüsselung serverseitig.
