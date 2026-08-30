---
id: installation
title: Installation und Docker Compose
sidebar_position: 2
---

# Installation und Docker Compose

Ein Clumoove-Stack besteht aus PostgreSQL, Redis, API, mindestens einem Worker und der Weboberfläche. PostgreSQL und Redis werden nicht auf Host-Ports veröffentlicht.

## Voraussetzungen

- Docker Engine und Docker Compose v2
- mindestens 2 CPU-Kerne und 2 GB RAM für einen kleinen Testbetrieb
- Netzwerkzugriff vom API- und Worker-Container auf die verwendeten Speicheranbieter

## 1. Repository und Schlüssel vorbereiten

```bash
git clone https://github.com/xXRoxXeRXx/clumoove.git
cd clumoove
cp .env.example .env
openssl rand -base64 32 # zweimal ausführen
```

Trage zwei unterschiedliche Zufallswerte und sichere Datenbank- und Redis-Passwörter in `.env` ein:

```env
ENCRYPTION_SECRET_KEY=<erster-zufallswert>
JWT_SECRET_KEY=<anderer-zufallswert>
REDIS_PASSWORD=<starkes-einzigartiges-passwort>
DB_PASSWORD=<starkes-postgresql-passwort>
```

API und Worker verweigern den Start ohne wirksamen Verschlüsselungs- bzw. Redis-Schlüssel. Die API verlangt zusätzlich einen mindestens 32 Byte langen JWT-Schlüssel, der nicht dem Verschlüsselungsschlüssel entspricht.

## 2. Optionale Konfiguration

| Variable | Zweck |
|---|---|
| `LOCAL_STORAGE_HOST_PATH` | Host-Verzeichnis für den isolierten Local-Storage-Anbieter |
| `TRUSTED_PROXY=1` | Nur hinter einem vertrauenswürdigen Reverse Proxy, der eingehende `X-Forwarded-*`-Header bereinigt |
| `MIGRATION_BLOCK_PRIVATE=1` | Sperrt zusätzlich Verbindungen zu RFC1918-/ULA-Netzen; für interne Self-Hosted-Speicher normalerweise `0` lassen |
| `CLUMOOVE_API_URL` | Origin einer getrennten Produktions-API, z. B. `https://api.example.com`; für Same-Origin-Proxy leer lassen |
| `CORS_ALLOWED_ORIGIN` | Passende SPA-Origin bei einer getrennten Produktions-API |
| `MAX_THREADS` | Maximale parallele Worker-Aufgaben pro Prozess (Produktion standardmäßig 50, Entwicklung 16) |
| `MAX_BACKUP_PACK_WRITERS` / `MAX_RESTORE_PACK_READERS` | Worker-Limits von 1 bis 4 für Backup-Packs bzw. vollständige Pack-Lesevorgänge |

Die OAuth-Anbieter werden nach der Installation im Admin-Bereich konfiguriert, nicht über `.env`.

## 3. Container starten

```bash
# Produktion: lokale Produktions-Images bauen
docker compose up --build -d

# Entwicklung: Go-Hot-Reload und Vite-HMR
docker compose -f docker-compose.dev.yml up --build -d
```

Danach ist die Weboberfläche unter `http://localhost:3001` und die API unter `http://localhost:8001` erreichbar. Für mehrere Worker kannst du den Dienst skalieren, etwa mit `docker compose up --scale migration-worker=4 -d`; passe bei Bedarf `POSTGRES_MAX_CONNECTIONS` an.

## Reverse Proxy und HTTPS

Bei einer produktiven Veröffentlichung setze HTTPS am Reverse Proxy durch und setze `TRUSTED_PROXY=1`. Bleibt `CLUMOOVE_API_URL` leer, proxyt das Frontend `/api` same-origin. Bei einer separaten API-Origin muss `CLUMOOVE_API_URL` genau diese Origin enthalten und `CORS_ALLOWED_ORIGIN` auf die öffentliche SPA-Origin zeigen.
