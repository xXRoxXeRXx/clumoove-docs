---
id: onedrive
title: OneDrive Personal Setup
sidebar_position: 4
---

# OneDrive Personal

Clumoove unterstützt die Datei-Migration und Synchronisation für **persönliche Microsoft-Konten** (OneDrive Personal).

:::info Hinweis
OneDrive Geschäftskonten (SharePoint / Microsoft 365 Work & School) werden nicht unterstützt. unterstützt werden ausschließlich persönliche Microsoft-Konten sowie Datei- und Ordnerstrukturen des Konto-Inhabers. CalDAV/Kalender und CardDAV/Kontakte sind für OneDrive nicht verfügbar. SharePoint und geteilte Ordner-Shortcuts werden nicht migriert.
:::

## Entwickler-Einrichtung: Azure / Microsoft Entra App Registrierung

:::warning Hinweis zu persönlichen Microsoft-Konten (Azure Tenant erforderlich)
Falls du beim Aufrufen von Entra ID mit einem privaten Microsoft-Konto (`@outlook.com`, `@hotmail.com`) die Meldung *"Die Möglichkeit, Anwendungen außerhalb eines Verzeichnisses zu erstellen, ist veraltet"* siehst, benötigt dein Konto ein zugewiesenes (kostenloses) Azure Entra ID-Verzeichnis:
1. Registriere dich einmalig unter [azure.microsoft.com/free](https://azure.microsoft.com/free/) für das kostenlose Azure-Konto (die Nutzung von Entra ID für App-Registrierungen ist dauerhaft kostenlos).
2. Dein Konto erhält dadurch ein **Standardverzeichnis** (Default Directory). Anschließend kannst du wie gewohnt App-Registrierungen erstellen.
3. Alternativ kannst du dem kostenlosen [Microsoft 365 Developer Program](https://developer.microsoft.com/microsoft-365/dev-program) beitreten.
:::

### Schritt 1: App im Azure Portal registrieren
1. Öffne das [Microsoft Entra Admin Center (Azure Portal)](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps/ApplicationsListBlade).
2. Klicke auf **Neue Registrierung**.
3. Name: `Clumoove Migration`.
4. Unterstützte Kontotypen: **Nur persönliche Microsoft-Konten (Personal Microsoft accounts only)** oder **Konten in einem beliebigen Organisationsverzeichnis und persönliche Microsoft-Konten**.
5. Umleitungs-URI (Web):
   `http://localhost:8001/api/oauth/callback` (bzw. `https://your-domain.com/api/oauth/callback`).
6. Klicke auf **Registrieren**.

### Schritt 2: Client Secret generieren
1. Gehe im linken Menü zu **Zertifikate & Geheimnisse**.
2. Klicke auf **Neuer geheimer Clientschlüssel**.
3. Beschreibung: `Clumoove Server Key`.
4. Kopiere den erzeugten **Wert (Value)** sofort (wird nur einmal angezeigt!).

### Schritt 3: API-Berechtigungen (Scopes) konfigurieren
Unter **API-Berechtigungen** müssen folgende delegierte Berechtigungen aktiviert sein:
- `openid` (Anmeldung)
- `profile` (Basisprofil)
- `Files.ReadWrite` (Dateien lesen und schreiben)
- `offline_access` (Refresh-Tokens für automatische Token-Rotation)
- `User.Read` (Profilinformationen lesen)

### Schritt 4: Client Credentials in Clumoove hinterlegen

Die OAuth-Credentials werden **nicht** über Umgebungsvariablen konfiguriert. Ein Administrator trägt sie in der Web-Oberfläche ein:

1. Navigiere als Administrator zu **Administration → System → OAuth-Anbieter**.
2. Wähle die Karte **OneDrive**.
3. Trage die **Application (client) ID** (nicht die Object ID) in das Feld *Client ID* und den Secret-**Wert** (nicht die Secret ID) in das Feld *Client Secret* ein.
4. Klicke auf **Speichern**. Die Credentials werden mit AES-256-GCM verschlüsselt in der Datenbank abgelegt.

Die Redirect-URI wird in derselben Ansicht schreibgeschützt angezeigt und entspricht immer `<schema>://<host>/api/oauth/callback`.

### Fehlerbehebung: `unauthorized_client`

Die Meldung *"The client does not exist or is not enabled for consumers"* bedeutet, dass die registrierte Anwendung nicht für persönliche Microsoft-Konten freigegeben ist. Clumoove verwendet absichtlich die Microsoft-Authority `consumers` und kann keine reinen Unternehmens- oder Schulkonto-Registrierungen verwenden.

1. Öffne in der App-Registrierung **Authentication** und prüfe unter **Supported account types**, dass **Personal Microsoft accounts only** oder **Accounts in any organizational directory and personal Microsoft accounts** ausgewählt ist.
2. Prüfe unter **Authentication > Web**, dass die Weiterleitungs-URI exakt der in Clumoove angezeigten Redirect-URI entspricht (inklusive Protokoll, Domain, Port und Pfad).
3. Stelle sicher, dass in **Administration → System → OAuth-Anbieter → OneDrive** die korrekte **Application (client) ID** und der Secret-**Wert** hinterlegt sind.
4. Persönliche Vault-Ordner werden erkannt und übersprungen, da ihr interaktiver Unlock in einem Hintergrund-Job nicht möglich ist.

---

## Benutzernutzung in Clumoove

1. Navigiere in Clumoove zu **Verbindung hinzufügen > OneDrive Personal**.
2. Klicke auf **Mit Microsoft verbinden**.
3. Melde dich mit deinem persönlichen Microsoft-Konto an und gewähre den Zugriff.
4. Das Konto steht nun für Einzel-Migrationen sowie Ein- und Zwei-Wege-Syncs zur Verfügung.

### Prüfsummen & Verifizierung
OneDrive stellt Microsoft-spezifische `quickXorHash`-Prüfsummen bereit. Clumoove führt den Abgleich automatisch über einen **Dateigrößen- & Modifikations-Fallback** durch, um falsche Hash-Fehlermeldungen beim Transfer zwischen verschiedenen Anbietern zu vermeiden.