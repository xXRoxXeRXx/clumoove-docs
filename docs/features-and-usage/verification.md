---
id: verification
title: Checksummen-Verifizierung & Berichte
sidebar_position: 4
---

# 3-Wege-Hashprüfung & CSV-Export

Zur Gewährleistung absoluter Datenintegrität führt Clumoove nach jeder Übertragung eine kryptografische Checksummenprüfung durch.

## 3-Wege-Hashberechnung

1. **Quell-Prüfsumme**: Ein `io.TeeReader` berechnet während des Datenstreams im RAM in Echtzeit den Hash der Quelldatei (SHA-1, MD5, SHA-256, QuickXor oder HIDRIVE je nach Provider).
2. **Ziel-Prüfsumme**: Nach dem Upload fragt der Worker die Ziel-Prüfsumme ab (z. B. OneDrive QuickXor, HiDrive `chash`).
3. **Fallback auf Dateigröße**: Wo Hash-Vergleiche zwischen unterschiedlichen Anbietern nicht möglich sind (z. B. Nextcloud/WebDAV/MagentaCLOUD/Seafile/MEGA ohne vergleichbaren Hash), schlägt die Prüfung nicht fehl, sondern wechselt automatisch auf den **Dateigrößen- und Existenzabgleich**. ETags gelten dabei niemals als Integritätsnachweis.

## Automatische Post-Transfer-Verifizierung

Ein Worker-Hintergrundscheduler (`RunChecksumVerifier`) führt alle 10 Sekunden eine automatische Verifizierung für Migrationen und Sync-Jobs im Status `VERIFYING` durch. PostgreSQL-Lease-/Generation-Fencing stellt sicher, dass jeder Verifizierungs-Pass Single-Writer über mehrere Worker-Prozesse hinweg ist.

## CSV-Migration-Report

Nach Abschluss einer Migration kannst du im Dashboard einen detaillierten **CSV-Prüfbericht** herunterladen (`GET /api/migration/{id}/report`).
- Enthalten sind alle fehlgeschlagenen Übertragungen und Verzeichnis-Indexierungs-Fehler.
- Formel-Zeichen (`=`, `+`, `-`, `@`, Tab, CR) werden serverseitig automatisch neutralisiert (Zellen-Präfix), um Spreadsheet-Formel-Injection in Excel/Calc zu verhindern.