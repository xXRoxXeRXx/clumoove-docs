---
id: onedrive
title: OneDrive Personal Setup
sidebar_position: 4
---

# OneDrive Personal

Clumoove unterstützt Datei-Migrationen und Synchronisationen für persönliche Microsoft-Konten (OneDrive Personal).

:::info Hinweis
OneDrive-Geschäftskonten (SharePoint, Microsoft 365 Work & School) sowie geteilte Ordner-Verknüpfungen werden nicht unterstützt. Kalender und Kontakte stehen für OneDrive nicht zur Verfügung.
:::

## Entwickler-Einrichtung: App in Microsoft Entra registrieren

:::warning Hinweise zu privaten Microsoft-Konten
Falls beim Erstellen von App-Registrierungen in Microsoft Entra die Meldung angezeigt wird, dass Anwendungen außerhalb eines Verzeichnisses nicht zugelassen sind, wird ein (kostenloses) Entra-Verzeichnis benötigt:
1. Melde dich bei [azure.microsoft.com/free](https://azure.microsoft.com/free/) für ein kostenloses Azure-Konto an.
2. Dadurch wird ein Standardverzeichnis zugewiesen, in dem App-Registrierungen erstellt werden können.
3. Alternativ kann das [Microsoft 365 Developer Program](https://developer.microsoft.com/microsoft-365/dev-program) genutzt werden.
:::

### Schritt 1: App registrieren
1. Öffne das [Microsoft Entra Admin Center](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).
2. Klicke auf **Neue Registrierung**.
3. Name: `Clumoove Migration`.
4. Unterstützte Kontotypen: **Nur persönliche Microsoft-Konten** oder **Konten in einem beliebigen Organisationsverzeichnis und persönliche Microsoft-Konten**.
5. Umleitungs-URI (Web): `http://localhost:8001/api/oauth/callback` (oder `https://your-domain.com/api/oauth/callback`).
6. Klicke auf **Registrieren**.

### Schritt 2: Geheimen Clientschlüssel erstellen
1. Öffne **Zertifikate & Geheimnisse**.
2. Klicke auf **Neuer geheimer Clientschlüssel**.
3. Beschreibung: `Clumoove Server Key`.
4. Kopiere den erzeugten Wert des Schlüssels.

### Schritt 3: API-Berechtigungen konfigurieren
Unter **API-Berechtigungen** müssen folgende delegierte Berechtigungen aktiviert sein:
- `openid`
- `profile`
- `Files.ReadWrite`
- `offline_access`
- `User.Read`

### Schritt 4: Zugangsdaten in Clumoove hinterlegen

1. Melde dich als Administrator an und öffne **Administration > System > OAuth-Anbieter**.
2. Wähle **OneDrive**.
3. Trage die **Application (client) ID** im Feld *Client ID* und den Wert des geheimen Schlüssels im Feld *Client Secret* ein.
4. Klicke auf **Speichern**. Die Daten werden verschlüsselt in der Datenbank abgelegt.

Die Redirect-URI wird in derselben Ansicht angezeigt (`<schema>://<host>/api/oauth/callback`).

### Fehlerbehebung: `unauthorized_client`

Der Fehler *"The client does not exist or is not enabled for consumers"* weist darauf hin, dass die registrierte Anwendung nicht für persönliche Konten freigegeben ist.

1. Öffne in der App-Registrierung den Bereich **Authentication** und stelle sicher, dass unter **Supported account types** persönliche Konten erlaubt sind.
2. Prüfe unter **Authentication > Web**, ob die Weiterleitungs-URI exakt mit der in Clumoove angezeigten URI übereinstimmt.
3. Überprüfe Client ID und Secret in den Einstellungen von Clumoove.
4. Persönliche Vault-Ordner werden übersprungen, da eine interaktive Entsperrung im Hintergrund nicht möglich ist.

## Verbindung herstellen

1. Öffne **Verbindung hinzufügen > OneDrive Personal**.
2. Klicke auf **Mit Microsoft verbinden**.
3. Melde dich mit deinem persönlichen Microsoft-Konto an und gewähre den Zugriff.

### Prüfsummen und Verifizierung

OneDrive stellt `quickXorHash`-Prüfsummen bereit. Beim Übertragen zwischen verschiedenen Anbietern wechselt Clumoove auf einen Dateigrößen- und Modifikations-Abgleich.