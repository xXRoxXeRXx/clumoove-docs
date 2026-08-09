---
id: common-errors
title: Fehlercodes & Referenz
sidebar_position: 1
---

# Fehlercodes Referenz (API Error Codes)

Das Backend von Clumoove gibt bei Fehlern stets **maschinenlesbare `error_code`-Strings** zurück (niemals Klartext-Fehlermeldungen). Das Frontend übersetzt diese via `translateApiError` in die vom Nutzer gewählte Sprache. Unbekannte Codes fallen auf `errors.UNKNOWN` zurück.

## Authentifizierung & Konten

| Fehlercode | Bedeutung | Behebung |
|---|---|---|
| `UNAUTHORIZED` | Anmeldedaten fehlen, Token abgelaufen oder ungültig | Neu anmelden bzw. Access-Token erneuern. |
| `CREDENTIALS_INVALID` | E-Mail/Passwort ungültig | Zugangsdaten prüfen. Nach 5 Fehlversuchen folgt `USER_DISABLED` (15 Min). |
| `USER_DISABLED` | Konto gesperrt (5 fehlgeschlagene Logins/2FA-Versuche oder adminseitig deaktiviert) | 15 Minuten warten bzw. Admin kontaktieren. |
| `FORBIDDEN` | Zugriff verweigert (z. B. Rolle reicht nicht aus) | Berechtigung prüfen. |
| `RATE_LIMITED` | Zu viele Anfragen im Zeitfenster | Einige Minuten warten und erneut versuchen. |
| `SETUP_ALREADY_COMPLETED` | Initiales Admin-Setup wurde bereits durchgeführt | Bootstrap-Formular ist deaktiviert. |
| `REGISTRATION_DISABLED` | Selbstregistrierung ist deaktiviert | Admin bitten, ein Konto anzulegen. |

## OAuth & Verbindungen

| Fehlercode | Bedeutung | Behebung |
|---|---|---|
| `OAUTH_PROVIDER_MISSING` | OAuth-Provider ist noch nicht adminseitig konfiguriert | Unter **Administration → System → OAuth-Anbieter** Client ID/Secret hinterlegen. |
| `OAUTH_PROVIDER_UNKNOWN` | Unbekannter OAuth-Provider | Provider-Auswahl prüfen. |
| `OAUTH_ORIGIN_UNTRUSTED` | OAuth-Callback-Origin nicht vertrauenswürdig | CORS/Ursprung konfigurieren bzw. Redirect-URI im Developer-Portal prüfen. |
| `REFRESH_TOKEN_INVALID` | OAuth-Refresh-Token abgelaufen oder widerrufen | Verbindung über **Erneut verbinden** neu autorisieren. |
| `REFRESH_TOKEN_MISSING` | OAuth-Refresh-Token fehlt | OAuth-Autorisierung erneut durchführen. |
| `SOURCE_URL_INVALID` / `TARGET_URL_INVALID` | Provider-URL ungültig oder SSRF-blockiert (Loopback/Link-Local/privat bei `MIGRATION_BLOCK_PRIVATE=1`) | Gültige externe HTTPS-Serveradresse angeben. |
| `SOURCE_CONNECTION_FAILED` / `TARGET_CONNECTION_FAILED` | Verbindungsaufbau zur Quelle/Ziel fehlgeschlagen | URL/Zugangsdaten/Netzwerk prüfen. |
| `SEAFILE_AUTH_FAILED` | Seafile-Authentifizierung fehlgeschlagen | Seaflow-Benutzer/Passwort bzw. API-Token prüfen. |
| `MEGA_MFA_UNSUPPORTED` | MEGA-Konto mit MFA wird nicht unterstützt | MFA-deaktiviertes MEGA-Konto verwenden. |
| `PROVIDER_UNSUPPORTED` | Provider nicht in der Whitelist | Unterstützten Provider wählen. |

## Migrationen & Sync-Jobs

| Fehlercode | Bedeutung | Behebung |
|---|---|---|
| `MIGRATION_NOT_OWNED` | Zugriff auf fremde Migration verweigert | Als Eigentümer anmelden. |
| `MIGRATION_INVALID_STATE` | Migration befindet sich nicht im erforderlichen Status | Status-Lebenszyklus beachten (z. B. nicht `RUNNING` starten). |
| `MIGRATION_NOT_FOUND` | Migration existiert nicht oder gehört anderem Nutzer | ID/Eigentümerschaft prüfen. |
| `SYNC_NOT_FOUND` | Sync-Job existiert nicht oder gehört anderem Nutzer | ID/Eigentümerschaft prüfen. |
| `SYNC_INVALID_STATE` | Sync-Job kann in aktuellem Status nicht geändert werden | Laufenden Sync anhalten, dann bearbeiten. |
| `SYNC_INTERVAL_INVALID` | Sync-Intervall nicht erlaubt | Erlaubte Werte: 5, 15, 30, 60, 360 oder 1440 Minuten. |
| `SYNC_DIRECTION_INVALID` | Sync-Richtung ungültig | Nur `one_way` oder `two_way`. |
| `NO_SOURCE_PATHS` | Keine Quelldateien/Ordner ausgewählt | Mindestens einen Ordner/Datei im Browser wählen. |
| `THREADS_OUT_OF_RANGE` | Thread-Anzahl außerhalb 1–16 | Wert im zulässigen Bereich wählen. |
| `BANDWIDTH_OUT_OF_RANGE` | Bandbreitenlimit außerhalb 0–1000 Mbps | Wert im zulässigen Bereich wählen. |
| `CONFLICT_STRATEGY_INVALID` | Konfliktstrategie ungültig | Nur `SKIP`, `OVERWRITE` oder `RENAME`. |

## Eingaben & Validierung

| Fehlercode | Bedeutung | Behebung |
|---|---|---|
| `INVALID_BODY` | Request-Body ungültig oder zu groß | Formulardaten prüfen und erneut senden. |
| `MISSING_REQUIRED_FIELDS` | Pflichtfelder fehlen | Alle Pflichtfelder ausfüllen. |
| `EMAIL_ALREADY_EXISTS` | E-Mail bereits registriert | Andere E-Mail verwenden. |
| `PASSWORD_TOO_SHORT` | Passwort zu kurz | Passwort-Richtlinie (mind. 12 Zeichen) beachten. |
| `INVALID_RESOURCE_TYPE` | Ressourcen-Typ ungültig | Nur `files`, `calendars`, `contacts`. |

:::tip Automatische Token-Rotation
Ein Hintergrund-Daemon (`RunOAuthRotationDaemon`) rotiert OAuth-Refresh-Tokens für Google, Dropbox, OneDrive und HiDrive automatisch vor ihrem Ablauf. Ein `REFRESH_TOKEN_INVALID` tritt in der Praxis nur auf, wenn die Autorisierung vom Nutzer im Drittanbieter-Konto manuell widerrufen wurde.
:::

:::note Vollständige Liste
Dies ist eine Auswahl der häufigsten Codes. Die vollständige Enum der maschinenlesbaren Codes lebt im Backend (`APIErrorCode`). Nicht jeder interne Code wird im normalen Nutzungsfluss erwartet.
:::