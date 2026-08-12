---
id: installation
title: Installation und Docker Compose
sidebar_position: 2
---

# Installation und Docker Compose

Clumoove wird in Docker-Containern betrieben. Ein Setup besteht aus PostgreSQL, Redis, dem API-Gateway, Migration-Workern und der Frontend-Oberfläche.

## Voraussetzungen

- Docker Engine ab Version 20.10 und Docker Compose v2
- Mindestens 2 GB RAM und 2 CPU-Kerne
- Netzwerkanbindung zu den Quell- und Zielspeichern

## 1. Repository klonen und vorbereiten

```bash
git clone https://github.com/xXRoxXeRXx/clumoove.git
cd clumoove
cp .env.example .env
```

## 2. Umgebungsvariablen konfigurieren (`.env`)

Erzeuge zwei voneinander unabhängige, zufällige Schlüssel:

```bash
# Linux/macOS
openssl rand -base64 32
```

Trage die Werte in die Datei `.env` ein:

```env
# AES-256-GCM-Verschlüsselungsschlüssel für Passwörter und Tokens.
# Jede Länge wird akzeptiert (intern per SHA-256 auf 32 Byte normalisiert).
ENCRYPTION_SECRET_KEY=DeinGenerierterBase64Schluessel=

# HMAC-Schlüssel für JWT-Sitzungen (muss sich von ENCRYPTION_SECRET_KEY unterscheiden).
# Muss mindestens 32 Bytes lang sein.
JWT_SECRET_KEY=DeinZweiterGenerierter32ByteBase64Schluessel=

# Redis-Passwort (kein Standardwert).
REDIS_PASSWORD=EinStarkesEinzigartigesPasswort999!

# PostgreSQL-Zugangsdaten (nur für Docker Compose). Bei öffentlich erreichbaren
# Hosts muss ein sicheres Passwort gesetzt sein (postgres:postgres wird verweigert).
DB_USER=postgres
DB_PASSWORD=EinStarkesPostgresPasswort
```

### Optionale Variablen

```env
# Lokaler Dateisystem-Speicher (Host-Verzeichnis wird in den Container gemountet).
LOCAL_STORAGE_HOST_PATH=./local-storage

# Auf 1 setzen, wenn die API hinter einem Reverse-Proxy (z. B. Nginx, Traefik, Caddy) läuft.
# Erforderlich für korrekte IP-Erkennung und HTTPS-Header-Validierung.
TRUSTED_PROXY=0

# SSRF-Schutz: Auf 1 setzen, um ausgehende Verbindungen zu privaten RFC1918-Netzwerken zu blockieren.
# Standard 0 erlaubt Selbsthosting und interne Server im lokalen Netzwerk.
MIGRATION_BLOCK_PRIVATE=0

# Produktions-API-Origin für das Frontend. Leer lassen für Same-Origin-Reverse-Proxy.
# Muss eine vollständige URL sein (z. B. https://api.example.com).
CLUMOOVE_API_URL=

# Erlaubte CORS-Origin für API-Anfragen in Produktion (z. B. https://clumoove.example.com).
CORS_ALLOWED_ORIGIN=

# Frontend-Basis-URL für E-Mail-Links.
FRONTEND_URL=http://localhost:5173

# Maximale Anzahl paralleler Worker-Tasks pro Prozess (Standard: 50 in Produktion, 16 in Entwicklung).
MAX_THREADS=50

# Maximale Dauer in Minuten für die Ordner-Indexierung (Standard: 60).
INDEXING_TIMEOUT_MINUTES=60
```

:::danger Startbedingungen
API-Server und Worker starten nicht, wenn:
- `ENCRYPTION_SECRET_KEY` fehlt.
- `JWT_SECRET_KEY` fehlt, kürzer als 32 Bytes ist oder mit `ENCRYPTION_SECRET_KEY` identisch ist.
- `REDIS_PASSWORD` fehlt oder ein bekannter Standardwert ist.
- die Datenbank-Verbindung `postgres:postgres@` auf einem öffentlich erreichbaren Host verwendet wird.
:::

:::note OAuth-Anbieter im Web-Interface konfigurieren
Die Zugangsdaten für Google, OneDrive, Dropbox und HiDrive werden nicht über Umgebungsvariablen gesetzt. Administratoren tragen sie nach der Erstinstallation unter **Administration > System > OAuth-Anbieter** ein. Die Zugangsdaten werden verschlüsselt in der Datenbank abgelegt. Die OAuth-Redirect-URI lautet `<schema>://<host>/api/oauth/callback` und wird in der Verwaltungsoberfläche angezeigt. Details dazu stehen in der [Ersteinrichtung](./initial-setup.md).
:::

## 3. Container starten

```bash
docker compose up -d
```

Nach dem Start sind folgende Dienste erreichbar:
- Web-Oberfläche: `http://localhost:3001`
- API-Backend: `http://localhost:8001`

Die Container-Ports sind in `docker-compose.yml` definiert (Frontend `3001:3000`, API `8001:8000`). PostgreSQL und Redis sind nur intern für die Container erreichbar.