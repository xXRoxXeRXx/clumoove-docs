---
id: ssrf-and-network
title: Netzwerksicherheit und SSRF-Schutz
sidebar_position: 4
---

# Netzwerksicherheit und SSRF-Schutz

Da benutzerdefinierte WebDAV-, Nextcloud-, S3- oder SFTP-Serveradressen angegeben werden können, schützt Clumoove das interne Netzwerk vor Server-Side Request Forgery (SSRF).

## Schutzmechanismen

1. Blockade von Loopback- und Link-Local-Adressen
   `127.0.0.0/8`, `::1` sowie Link-Local-Adressen (`169.254.0.0/16`, einschließlich Cloud-Metadaten `169.254.169.254`) sind gesperrt.

2. DNS-Rebinding-Schutz
   Die Zieladresse wird unmittelbar vor dem Verbindungsaufbau (`egressDialer.DialContext`) erneut aufgelöst und geprüft. Der ursprüngliche Hostname bleibt für TLS-SNI- und Zertifikatsprüfungen erhalten.

3. Blockade privater Netzwerke (`MIGRATION_BLOCK_PRIVATE`)
   Wenn `MIGRATION_BLOCK_PRIVATE=1` in der `.env` eingestellt ist, werden auch private RFC1918-Netzwerke (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) blockiert.
