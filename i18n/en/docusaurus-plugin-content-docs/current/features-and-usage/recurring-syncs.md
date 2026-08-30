---
id: recurring-syncs
title: Recurring syncs and schedules
sidebar_position: 4
---

# Recurring sync jobs and schedules

Sync jobs repeatedly compare selected files and folders. They do not support calendars or contacts; Immich cannot be used for sync.

## Mode and conflicts

- **One-way sync:** changes from the source determine the target state.
- **Two-way sync:** changes are compared in both directions. For concurrently changed objects, choose to use the source state, preserve both states by renaming, or skip the conflict.
- **Delete propagation:** optional and disabled by default. It propagates deletions to the other side. An incomplete scan stops the run instead of inferring deletions from uncertain data.

## Interval, performance, and overlap

The UI offers 5, 15, or 30 minutes and 1, 6, or 24 hours. Each job supports 1–16 threads and 0–1000 Mbps; `0` is unlimited. Thread and bandwidth values can be changed while a run is active.

A job never starts twice. If it is `RUNNING`, `INDEXING`, `VERIFYING`, or paused due to a connection failure at the next due time, the scheduler skips that occurrence. After a successful run, statistics and the new comparison baseline are stored together.

## Edit existing jobs

Edit an `IDLE` job in the sync dashboard to change paths, target directory, direction, delete propagation, conflict strategy, or interval. Those changes reset the comparison baseline, so the next run builds a fresh one. Change credentials in the saved connection instead, or create a new job.
