---
id: verification
title: Checksummen-Verifizierung und Berichte
sidebar_position: 4
---

# 3-Wege-Hashprüfung und CSV-Export

Zur Prüfung der Datenintegrität führt Clumoove nach Übertragungen eine Prüfsummenprüfung durch.

## 3-Wege-Hashberechnung

1. Quell-Prüfsumme: Berechnet den Hash der Quelldatei während des Datenstreams im Arbeitsspeicher (SHA-1, MD5, SHA-256, QuickXor oder HIDRIVE-Hash, je nach Anbieter).
2. Ziel-Prüfsumme: Fragt nach dem Upload die Prüfsumme beim Zielspeicher ab (z. B. OneDrive QuickXor oder HiDrive `chash`).
3. Fallback auf Dateigröße: Falls Prüfsummen zwischen verschiedenen Anbietern nicht vergleichbar sind (wie bei Nextcloud, WebDAV, MagentaCLOUD, Seafile oder MEGA), wird die Dateigröße und Existenz verglichen. ETags werden nicht als Prüfsumme gewertet.

## Automatische Verifizierung

Der Verifizierungsdienst (`RunChecksumVerifier`) prüft alle 10 Sekunden Migrationen und Sync-Jobs im Status `VERIFYING`. Eine Datenbanksperre stellt sicher, dass jeder Durchlauf nur von einem Worker ausgeführt wird.

## CSV-Prüfbericht

Nach Abschluss einer Migration steht im Dashboard ein CSV-Prüfbericht zum Download bereit (`GET /api/migration/{id}/report`):
- Enthält alle fehlgeschlagenen Übertragungen und Indexierungsfehler.
- Formel-Zeichen (`=`, `+`, `-`, `@`, Tab, CR) werden am Zellenanfang entschärft, um Formelinjektionen in Tabellenkalkulationen zu verhindern.