---
tags:
- google-maps-timeline
- timeline-json
- android
- samsung-galaxy-s24
- daily-notes
- mileage-tracking
- workflow-guide
---
# Google Maps Timeline Export & Daily Note Integration Guide

## Overview
Daily Note mileage and location visits are **not** pulled from Google Takeout. Because Google moved Timeline storage on-device, the automation reads your **on-device Android `Timeline.json` export** stored in Google Drive:

- **Expected File Path**: `G:\Google Drive (260611)\Timeline_Exxports\Timeline.json`
- **Integrator Script**: `g:\Documents\_Antigravity Sandbox\Workflow Automations\timeline_mileage_integrator.py`
- **Supplementary Photo GPS Script**: `g:\Documents\_Antigravity Sandbox\Workflow Automations\build_photo_gps_timeline.py` (scans `G:\Photos` for EXIF GPS coordinates)

---

## How to Export `Timeline.json` on Samsung Galaxy S24 (Android / One UI)

1. Open **Settings** → **Location** → **Location services** → **Timeline**
   *(Alternative: Open **Google Maps** → tap your profile icon → **Your Timeline** → **⋮** → **Location & privacy settings**)*.
2. Tap **Export Timeline data**.
3. Save or upload the exported `Timeline.json` file to your Google Drive **`Timeline_Exxports`** folder, replacing the existing `Timeline.json` at:
   `G:\Google Drive (260611)\Timeline_Exxports\Timeline.json`

---

## Backfilling Daily Notes After Exporting
Once Google Drive finishes syncing the updated `Timeline.json` to your PC:

1. Run `timeline_mileage_integrator.py` (or ask Antigravity to run `timeline_mileage_integrator` for the desired date range).
2. The script parses `semanticSegments` in `Timeline.json`, calculates daily driving mileage and chronological place visits, and injects/updates the `## 🚗 Google Maps Timeline — Mileage & Locations` section in your Daily Notes.
