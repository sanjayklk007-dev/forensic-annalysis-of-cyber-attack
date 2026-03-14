# SENTINEL-X Cyber Attack Forensics Dashboard

A single-page cyber forensics dashboard for analyzing web server logs and visualizing suspicious activity.

## Overview

`cyber_forensics.html` is a frontend-only security dashboard that simulates a SOC-style interface for:

- parsing uploaded log files
- detecting attack patterns (SQLi, XSS, brute force, DDoS, anomaly)
- scoring and classifying threat severity
- exploring IP intelligence and event evidence
- exporting analysis artifacts

## Features

- Multi-page UI:
  - Dashboard
  - Upload Logs
  - Attack Events
  - IP Intel
  - ML Models
  - Forensic Report
  - Config
- Attack hunting workflow:
  - filter by vector/severity
  - free-text search (IP/payload)
  - sort modes (latest, confidence, risk, IP)
- Threat insights panel with quick metrics
- Dynamic charting with Chart.js
- Configurable thresholds persisted in browser `localStorage`
- CSV export for events/IPs
- JSON incident bundle export
- Keyboard shortcuts:
  - `Ctrl + K` focus search
  - `Alt + 1..7` navigate pages

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Chart.js (CDN)

## Quick Start

### Option 1: Open directly

Open `cyber_forensics.html` in a browser.

### Option 2: Run via local static server (recommended)

Using `http-server`:

```bash
npx http-server . -p 5500 -c-1
```

Then open:

`http://127.0.0.1:5500/cyber_forensics.html`

## File Structure

- `cyber_forensics.html` - complete UI, styles, and logic

## Notes

- This is a frontend simulation dashboard, not a production SIEM.
- Backend actions shown in UI (database save, PDF generation, webhook checks) are simulated in client logic.
- `.gz` file parsing is currently not enabled in-browser.

## License

No license has been specified yet.
