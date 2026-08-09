---
id: installation
title: Installation & Docker Compose
sidebar_position: 2
---

# Installation & Docker Compose

Clumoove wird primär als Docker-Container-Stack betrieben. Ein vollständiges Setup besteht aus PostgreSQL, Redis, dem API-Gateway, Migration-Workern und der Frontend-SPA.

## Voraussetzungen

- **Docker** Engine >= 20.10 & **Docker Compose** v2
- Mindestens **2 GB RAM** und **2 CPU-Kerne**
- Netzwerkanbindung zu deinen Quell- und Ziel-Cloud-Speichern

## 1. Repository klonen & vorbereiten

```bash
git clone https://github.com/xXRoxXeRXx/clumoove.git
cd clumoove
cp .env.example .env
```

## 2. Umgebungsvariablen konfigurieren (`.env`)

Generiere zwei voneinander unabhängige, zufällige Schlüssel:

```bash
# Linux/macOS
openssl rand -base64 32
```

Trage die erforderlichen Werte in deine `.env` ein:

```env
# ERFORDERLICH: AES-256-GCM Verschlüsselungsschlüssel für Cloud-Passwörter & Tokens.
# Jede Länge wird akzeptiert (intern per SHA-256 auf 32 Byte normalisiert).
ENCRYPTION_SECRET_KEY=DeinGenerierterBase64Schluessel=

# ERFORDERLICH: HMAC-Schlüssel für JWT-Sitzungen (MUST differ from ENCRYPTION_SECRET_KEY).
# MUSS mindestens 32 Bytes lang sein.
JWT_SECRET_KEY=DeinZweiterGenerierter32ByteBase64Schluessel=

# ERFORDERLICH: Starkes, einzigartiges Redis-Passwort (kein Default-/Schwachwert).
REDIS_PASSWORD=EinStarkesEinzigartigesPasswort999!

# PostgreSQL-Zugangsdaten (nur für Docker Compose). Für öffentlich erreichbare
# Hosts MUSS ein starkes Passwort gesetzt sein (postgres:postgres wird verweigert).
DB_USER=postgres
DB_PASSWORD=EinStarkesPostgresPasswort
```

### Optionale Variablen

```env
# Lokaler Dateisystem-Speicher (Host-Verzeichnis wird in den Container gemountet).
LOCAL_STORAGE_HOST_PATH=./local-storage

# Setze auf 1, wenn die API hinter einem vertrauenswürdigen Reverse-Proxy (Nginx/Traefik/Caddy) läuft.
# Erforderlich für korrekte IP-Erkennung & HTTPS-Header-Validierung.
TRUSTED_PROXY=0

# SSRF-Schutz: Auf 1 setzen, um ausgehende Verbindungen zu privaten RFC1918-Netzwerken zu blocken.
# Default 0 erlaubt Selbst-Hosting / interne Server im LAN.
MIGRATION_BLOCK_PRIVATE=0

# Produktions-API-Origin für das Frontend. Leer lassen für Same-Origin-Reverse-Proxy.
# Muss ein reiner Origin sein (z. B. https://api.example.com).
CLUMOOVE_API_URL=

# Erlaubte CORS-Origin für Produktions-API-Requests (z. B. https://clumoove.example.com).
CORS_ALLOWED_ORIGIN=

# Frontend-Basis-URL (für E-Mail-Links / Reset-Flows).
FRONTEND_URL=http://localhost:5173

# Max parallele Worker-Tasks pro Prozess (Default: 50 prod, 16 dev).
MAX_THREADS=50

# Max Dauer (Minuten) für BFS-Quell-Indexierung (Default: 60).
INDEXING_TIMEOUT_MINUTES=60
```

:::danger Startup-Verweigerung (Sicherheitsvertrag)
API-Server und Worker **verweigern den Start**, wenn:
- `ENCRYPTION_SECRET_KEY` fehlt (beide Prozesse);
- `JWT_SECRET_KEY` fehlt, **kürzer als 32 Bytes** ist oder mit `ENCRYPTION_SECRET_KEY` identisch ist (nur API);
- `REDIS_PASSWORD` fehlt oder ein bekannter Schwachwert ist (`redis_secret`, `dev_redis_secure_pass_999`);
- die Datenbank-DSN `postgres:postgres@` auf einem öffentlich erreichbaren Host verwendet wird.

Konfiguriere daher immer starke, einzigartige Werte.
:::

:::note OAuth-Anbieter werden im Web-UI konfiguriert
Die Client-Credentials für Google, OneDrive, Dropbox und HiDrive werden **nicht** über Umgebungsvariablen gesetzt. Ein Administrator trägt sie nach der Erstinstallation unter **Administration → System → OAuth-Anbieter** ein (verschlüsselt in der Tabelle `instance_oauth_providers` abgelegt). Die OAuth-Redirect-URI ist immer `<schema>://<host>/api/oauth/callback` und wird in der Admin-Oberfläche schreibgeschützt angezeigt. Siehe dazu die jeweiligen Anbieter-Seiten sowie [Ersteinrichtung](./initial-setup.md).
:::

## 3. Container starten

```bash
docker compose up -d
```

Nach dem Start erreichst du:
- **Clumoove Web App**: `http://localhost:3001`
- **API Backend**: `http://localhost:8001`

Die Container-Ports werden in `docker-compose.yml` zugeordnet (Frontend `3001:3000`, API `8001:8000`). PostgreSQL und Redis sind nur intern erreichbar und nicht am Host veröffentlicht.