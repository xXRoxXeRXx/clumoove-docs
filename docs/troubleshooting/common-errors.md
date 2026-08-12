---
id: common-errors
title: Fehlercodes und Behebung
sidebar_position: 1
---

# Fehlercodes und Behebung

Das Backend von Clumoove gibt bei Fehlern maschinenlesbare `error_code`-Werte zurück. Das Frontend übersetzt diese über `translateApiError` in die gewählte Sprache. Unbekannte Codes fallen auf `errors.UNKNOWN` zurück.

## Authentifizierung und Konten

| Fehlercode | Bedeutung | Behebung |
|---|---|---|
| `UNAUTHORIZED` | Anmeldedaten fehlen, Token abgelaufen oder ungültig | Neu anmelden oder Access-Token erneuern. |
| `CREDENTIALS_INVALID` | E-Mail oder Passwort ungültig | Zugangsdaten prüfen. Nach 5 Fehlversuchen folgt `USER_DISABLED` (15 Minuten Sperre). |
| `USER_DISABLED` | Konto gesperrt (5 fehlgeschlagene Anmeldungen/2FA-Versuche oder administrative Sperre) | 15 Minuten warten oder Administrator kontaktieren. |
| `FORBIDDEN` | Zugriff verweigert (unzureichende Rolle) | Berechtigung prüfen. |
| `RATE_LIMITED` | Zu viele Anfragen | Einigen Minuten warten und erneut versuchen. |
| `SETUP_ALREADY_COMPLETED` | Initiales Admin-Setup wurde bereits durchgeführt | Ersteinrichtungs-Formular ist deaktiviert. |
| `REGISTRATION_DISABLED` | Selbstregistrierung ist deaktiviert | Administrator um Kontoerstellung bitten. |

## OAuth und Verbindungen

| Fehlercode | Bedeutung | Behebung |
|---|---|---|
| `OAUTH_PROVIDER_MISSING` | OAuth-Anbieter noch nicht konfiguriert | Unter **Administration > System > OAuth-Anbieter** Client ID und Secret eintragen. |
| `OAUTH_PROVIDER_UNKNOWN` | Unbekannter OAuth-Anbieter | Auswahl prüfen. |
| `OAUTH_ORIGIN_UNTRUSTED` | OAuth-Callback-Origin nicht erlaubt | CORS-Herkunft prüfen und Redirect-URI im Entwicklerportal abgleichen. |
| `REFRESH_TOKEN_INVALID` | OAuth-Refresh-Token abgelaufen oder widerrufen | Verbindung neu autorisieren. |
| `REFRESH_TOKEN_MISSING` | OAuth-Refresh-Token fehlt | OAuth-Autorisierung erneut durchführen. |
| `SOURCE_URL_INVALID` / `TARGET_URL_INVALID` | Server-URL ungültig oder per SSRF-Schutz blockiert | Gültige externe HTTPS-Serveradresse angeben. |
| `SOURCE_CONNECTION_FAILED` / `TARGET_CONNECTION_FAILED` | Verbindungsaufbau fehlgeschlagen | URL, Zugangsdaten und Netzwerkverbindung prüfen. |
| `SEAFILE_AUTH_FAILED` | Seafile-Authentifizierung fehlgeschlagen | Benutzername, Passwort oder API-Token prüfen. |
| `MEGA_MFA_UNSUPPORTED` | MEGA-Konto mit MFA wird nicht unterstützt | MEGA-Konto ohne MFA verwenden. |
| `PROVIDER_UNSUPPORTED` | Anbieter nicht unterstützt | Unterstützten Speicheranbieter wählen. |

## Migrationen und Sync-Jobs

| Fehlercode | Bedeutung | Behebung |
|---|---|---|
| `MIGRATION_NOT_OWNED` | Zugriff auf fremde Migration verweigert | Mit dem passenden Konto anmelden. |
| `MIGRATION_INVALID_STATE` | Migration befindet sich im falschen Status | Status beachten (z. B. eine bereits laufende Migration nicht erneut starten). |
| `MIGRATION_NOT_FOUND` | Migration existiert nicht oder gehört einem anderen Konto | ID prüfen. |
| `SYNC_NOT_FOUND` | Sync-Job existiert nicht oder gehört einem anderen Konto | ID prüfen. |
| `SYNC_INVALID_STATE` | Sync-Job kann im aktuellen Status nicht geändert werden | Laufenden Sync-Job anhalten und dann bearbeiten. |
| `SYNC_INTERVAL_INVALID` | Sync-Intervall unzulässig | Erlaubte Werte: 5, 15, 30, 60, 360 oder 1440 Minuten. |
| `SYNC_DIRECTION_INVALID` | Sync-Richtung ungültig | Nur `one_way` oder `two_way`. |
| `NO_SOURCE_PATHS` | Keine Quelldateien oder Ordner ausgewählt | Mindestens einen Ordner oder eine Datei auswählen. |
| `THREADS_OUT_OF_RANGE` | Thread-Anzahl außerhalb von 1 bis 16 | Wert zwischen 1 und 16 wählen. |
| `BANDWIDTH_OUT_OF_RANGE` | Bandbreitenlimit außerhalb von 0 bis 1000 Mbps | Wert zwischen 0 und 1000 wählen. |
| `CONFLICT_STRATEGY_INVALID` | Konfliktstrategie ungültig | Nur `SKIP`, `OVERWRITE` oder `RENAME`. |

## Eingaben und Validierung

| Fehlercode | Bedeutung | Behebung |
|---|---|---|
| `INVALID_BODY` | Anfrage-Inhalt ungültig oder zu groß | Formulardaten prüfen. |
| `MISSING_REQUIRED_FIELDS` | Pflichtfelder fehlen | Alle erforderlichen Felder ausfüllen. |
| `EMAIL_ALREADY_EXISTS` | E-Mail bereits registriert | Andere E-Mail-Adresse verwenden. |
| `PASSWORD_TOO_SHORT` | Passwort zu kurz | Mindestens 12 Zeichen verwenden. |
| `INVALID_RESOURCE_TYPE` | Ressourcen-Typ ungültig | Nur `files`, `calendars` oder `contacts`. |

:::tip Automatische Token-Erneuerung
Ein Hintergrunddienst (`RunOAuthRotationDaemon`) erneuert OAuth-Refresh-Tokens für Google, Dropbox, OneDrive und HiDrive automatisch vor ihrem Ablauf. Der Fehler `REFRESH_TOKEN_INVALID` tritt meist nur auf, wenn die Berechtigung im Konto des Anbieters manuell widerrufen wurde.
:::

:::note Übersicht der Codes
Dies ist eine Auswahl der im Normalbetrieb auftretenden Codes. Die vollständige Liste der Fehlercodes ist im Backend (`APIErrorCode`) definiert.
:::