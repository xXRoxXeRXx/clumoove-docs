---
id: ftp
title: FTPS Netzwerkspeicher
sidebar_position: 14
---

# FTPS Netzwerkspeicher

Clumoove akzeptiert ausschließlich FTPS, niemals Klartext-FTP. Zugangsdaten dürfen nicht Teil der Server-URL sein.

## Unterstützte Verbindungsformen

| Modus | Exakte URL |
|---|---|
| Explizites TLS (FTP-ES) | `ftp://host:21?tls=explicit` |
| Implizites TLS | `ftps://host:990` |

Wähle **FTPS** in den Verbindungen und trage URL, Benutzername und Passwort ein. Die normale CA- und Hostnamenprüfung bleibt aktiv; eigene Zertifizierungsstellen und das Abschalten der Zertifikatsprüfung werden nicht unterstützt.

## Betriebshinweise

- Für passive Datenkanäle bevorzugt Clumoove EPSV. Bei PASV nutzt es die geprüfte Steuerverbindungsadresse und nur den vom Server angekündigten Port.
- Die Container benötigen ausgehenden Zugriff auf Port 21 bzw. 990 sowie den konfigurierten passiven Portbereich des FTPS-Servers. Eingehende Docker-Ports sind dafür nicht nötig.
- FTPS bietet keinen portablen Dateihash. Clumoove prüft deshalb nach der Übertragung Existenz und Größe.
