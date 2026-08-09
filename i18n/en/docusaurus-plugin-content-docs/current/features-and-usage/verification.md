---
id: verification
title: Integrity Verification & Reports
sidebar_position: 4
---

# Integrity Verification & Audit Reports

To guarantee absolute data integrity, Clumoove performs a three-stage verification process after every file transfer and provides detailed audit reports.

## 3-Way Hash Calculation

1. **Source Checksum**: An `io.TeeReader` calculates the source file hash in real time during data streaming in RAM (SHA-1, MD5, SHA-256, QuickXor, or HIDRIVE depending on the provider).
2. **Target Checksum**: After the upload completes, the worker queries the target checksum (e.g., OneDrive QuickXor, HiDrive `chash`).
3. **File Size Fallback**: Where hash comparisons between different providers are impossible (e.g., Nextcloud/WebDAV/MagentaCLOUD/Seafile/MEGA without comparable hashes), verification does not fail, but automatically falls back to **file size and existence matching**. ETags are never used as proof of integrity.

## Automatic Post-Transfer Verification

A background worker scheduler (`RunChecksumVerifier`) runs every 10 seconds to execute automatic verification for migrations and sync jobs in `VERIFYING` status. PostgreSQL lease/generation fencing ensures that each verification pass is single-writer across multiple worker processes.

## CSV Migration Report

After a migration completes, you can download a detailed **CSV audit report** from the dashboard (`GET /api/migration/{id}/report`).
- Includes all failed file transfers and directory indexing errors.
- Formula characters (`=`, `+`, `-`, `@`, Tab, CR) are automatically neutralized server-side (cell prefixing) to prevent spreadsheet formula injection in Excel/Calc.
