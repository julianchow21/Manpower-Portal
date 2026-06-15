# Manpower Portal (Send Ops HR tracker)

HR / manpower tracker for Send Ops. One of two portals under the Send Services platform (umbrella `CLAUDE.md` one level up).

## Frontend

`index.html`, single-file SPA with a glassmorphism dark UI.

## Backend

`2026-05-19-sync-apps-script.txt`, a Google Apps Script deployed as a Web App. Stores the entire app state as a JSON blob in cell `A1` of a "Data" sheet.

- Web App URL is pasted into the tracker's Sync Settings (⚙ icon)
- Schema identifier: `send-ops-manpower`
- Re-deployments must update the **existing** deployment, not create a new one, to keep the URL stable

## Docs

`MANUAL.md` (this folder) is the single source of truth for operating procedure, sync setup/maintenance, and the data retention policy.
