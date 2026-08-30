---
id: onedrive
title: OneDrive Personal
sidebar_position: 4
---

# OneDrive Personal

Clumoove unterstützt Dateien für persönliche Microsoft-Konten, einschließlich Verknüpfungen zu freigegebenen Ordnern. SharePoint sowie Work- und School-Konten werden nicht unterstützt; Kalender und Kontakte ebenfalls nicht.

## Microsoft-App einrichten

Erstelle unter Microsoft Entra eine vertrauliche Webanwendung für persönliche Microsoft-Konten. Übernimm die in **Administration → System → OAuth-Anbieter** angezeigte Callback-URL exakt als Web-Redirect-URI. Konfiguriere die delegierten Berechtigungen `openid`, `profile`, `offline_access`, `User.Read` und `Files.ReadWrite`.

Hinterlege anschließend Client-ID und Client-Secret im Admin-Bereich bei **OneDrive**. Die Angaben werden verschlüsselt gespeichert.

## Verbindung herstellen

Wähle **OneDrive Personal** in den Verbindungen und schließe den Microsoft-OAuth-Dialog ab. Personal Vault wird übersprungen, weil dessen interaktive Entsperrung nicht in einem Hintergrundjob erfolgen kann.

OneDrive liefert einen QuickXor-Hash, den Clumoove verwendet, wenn er mit dem Quellhash vergleichbar ist; sonst fällt die Prüfung auf Existenz und Größe zurück.
