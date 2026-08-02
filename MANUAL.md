# Manpower Portal ,  Operations Manual

**Owner:** Julian Chow
**Version:** 2026.05.30
**Review cadence:** Quarterly (operating procedure), annually (retention policy)
**Aligned to:** COPC CX Standard (WFM disciplines; Data Management, item 2.2)

This is the single source of truth for the Manpower Portal: what it is, how to run it day to day, how to set up and maintain Google Sheets sync, and how data is retained. Keep it in the repo alongside `index.html`.

**Contents**

- Part A ,  Operating procedure
- Part B ,  Sync setup and maintenance
- Part C ,  Data retention policy
- Appendix A ,  Emergency procedures
- Appendix B ,  Document change log

**File map**

| File | Role |
|---|---|
| `index.html` | The planner. Single-page web app, hosted on GitHub Pages. |
| `2026-05-19-sync-apps-script.txt` | Google Apps Script backend, deployed as a Web App. Stores all state as a JSON blob in cell A1 of a `Data` sheet. |
| `MANUAL.md` | This document. |

---

# Part A ,  Operating procedure

## A1. What this tool is

A single-page web app that tracks daily attendance, leave entitlements, action plans, and operational performance for the Send Ops team. Hosted as a static page on GitHub Pages, password-protected, with Google Sheets as the shared data store.

It is not a payroll system. It is not a contact-centre platform. It is a workforce planning and audit tool aligned to COPC WFM disciplines.

## A2. Who does what

| Role | Responsibility |
|---|---|
| **Ops Lead** (you) | Logs daily attendance, runs weekly review, owns action plans, reviews data quality |
| **Manager** | Reviews monthly review pack, approves action closures, audits attrition |
| **Team members** | Inform Ops Lead of leave/MC immediately for accurate logging |
| **Tool admin** (you) | Pushes HTML updates to GitHub; rotates GitHub token quarterly |

## A3. Daily workflow

**Every workday morning, ~9:00 SGT:**

1. Open the planner: [https://julianchow21work.github.io/Manpower-Portal/](https://julianchow21work.github.io/Manpower-Portal/)
2. Enter password
3. Confirm your name (one-time per device) for the audit log
4. Click the current day on the Calendar
5. For each team member, set status: `W` (working) is default; pick `AL`, `MC`, `OIL`, `TRN`, or `OOO` if absent
6. For half-days, click the leave type then `½ AM` or `½ PM`
7. Add a **note** in the field that appears under any leave (e.g. "Headache", "NS appt", "Grandmother checkup") so the reason is on record
8. Click **Save**

**During the day:**

- If someone calls in MC after the day has started, open the day, change their status to `MC`, save
- Auto-syncs to Google Sheets within 800ms

## A4. Weekly workflow

**Every Monday morning:**

1. Open the planner. The system auto-snapshots this week's forecast for accuracy scoring
2. Generate the **Weekly Review Pack** (Dashboard, top right)
3. Send the PDF or print to your manager

**Every Friday afternoon:**

1. Check the Insights tab for MC pattern flags
2. Check the Action Plans tab for any triggers. Close any that are resolved, escalate any that are overdue

## A5. Monthly workflow

**Last working day of the month:**

1. Generate the **Monthly Review Pack** (Dashboard, top right)
2. Review with manager
3. Document any decisions in a closed action plan with closure evidence
4. Verify attrition rate is updated (Headcount tab)

## A6. Logging conventions

### Leave types

- **AL** ,  Annual Leave (planned shrinkage)
- **MC** ,  Medical Cert (unplanned shrinkage)
- **OIL** ,  Off-in-Lieu, comp-off (planned shrinkage)
- **TRN** ,  Training (planned shrinkage; does not count as absence for performance)
- **OOO** ,  Out of Office (planned shrinkage): on-floor-unavailable for reasons that are not leave ,  NS/reservist, off-site, extended internship, etc. Does **not** consume AL/MC entitlement, but counts as a planned absence in coverage and shrinkage.

### Notes

Every leave entry can carry a free-text note (max 200 chars), captured next to the status in the day modal and the Long Leave modal. Notes show as a tooltip (and a small blue dot) on the calendar chip, on the Today panel, and in the day breakdown. They are included in sync, JSON backup, and the CSV export ("Note" column) ,  so the reason behind any absence stays referenceable. Quick Entry captures a note from a trailing bracket, e.g. `Aiman OOO 15/06 (NS appt)`.

### Half-day handling

A half-day counts as 0.5 units in all shrinkage calculations. Use `½ AM` for morning leave (working PM), `½ PM` for afternoon leave (working AM).

### Public holidays

Singapore PHs are pre-loaded. The PH toggle on the day modal can mark a non-standard PH (rare).

## A7. Action plan discipline

**An action plan is required when:**

- Unplanned shrinkage exceeds 10% in any month
- Total shrinkage exceeds 30% in any month
- A single agent triggers an MC pattern flag (≥50% of MC days on same weekday)
- Forecast accuracy drops below 90% for two consecutive weeks

**Each action plan must have:**

- Trigger (what was breached, with the number)
- Root cause category
- Owner (named individual)
- Due date (default 14 days)
- Closure evidence (what was done, what changed)

Closed actions are kept forever as audit trail. Never delete them.

## A8. Metric definitions

Every KPI in the app has a `?` icon. Click it for the formula, target, source, and rationale. The list below is for offline reference.

| Metric | Formula | Target |
|---|---|---|
| Turn-up rate | (capacity − absent units) / capacity × 100 | ≥ 90% |
| Total shrinkage | absent units / capacity × 100 | ≤ 30% |
| Unplanned shrinkage | MC units / capacity × 100 | ≤ 10% |
| Schedule adherence | actual present / expected present × 100 | ≥ 85% |
| Forecast accuracy | 1 − \|forecast − actual\| / forecast × 100 | ≥ 90% |
| 30-day attrition (annualised) | departures in 30d / avg HC × (365/30) × 100 | Indicative only at small headcount |
| 90-day attrition (annualised) | departures in 90d / avg HC × (365/90) × 100 | < 30% |
| 12-month attrition | departures in 365d / avg HC × 100 | < 25% |


Average headcount (avg HC) is time-weighted, reconstructed day by day from the Headcount log's hire and departure events over the window, not the current roster count. Below avg HC 8 the attrition cards lead with the absolute departure count and mark the annualised rate as indicative, because annualising a 30 or 90 day window multiplies single events by up to 12.2x.

## A9. Change control (front-end)

Any change to `index.html` follows this process:

1. Edit locally
2. Test in browser (Brave or Chrome). Verify password unlock works, verify sync is green
3. Use the **⬆ GitHub** button to push (one click, no manual file picking)
4. Wait 30 seconds for GitHub Pages to publish
5. Refresh the live URL and verify
6. Document the change in Appendix B

Before any significant change to `index.html`, commit the current state to git first, git history is the safety net (no archive/ snapshots, ruled 06/07/2026). Back-end change control is in Part B5.

## A10. Calibration (quarterly)

Once a quarter, hold a 30-minute team meeting to:

1. Walk through each metric definition (A8) and confirm everyone reads it the same way
2. Review the past quarter's action plans. Were triggers appropriate, were closures real?
3. Audit attrition reasons. Are the categories being used consistently?
4. Spot-check one random week's logged attendance against actual recollection

Record the meeting outcome as a closed action plan with root cause "calibration".

## A11. Security (operational)

- **Password:** numeric, low-strength. Relies on the GitHub repo being private as primary defence. Rotate annually.
- **GitHub repo:** Private. Confirm visibility under Settings → General → Danger Zone.
- **GitHub PAT:** Used to push HTML updates. Stored in browser localStorage. Treat as a credential, do not share, do not commit to any repo. Rotate every 90 days.
- **Google Sheets Web App URL:** Held in the HTML's Sync Settings. Treat the sync URL as a shared team secret. Keep the repo private.

The full access-control matrix and compliance handling are in Part C3.

---

# Part B ,  Sync setup and maintenance

## B1. How sync works

**Primary store:** Google Sheets, cell A1 of the `Data` tab. The HTML reads from and writes to this on every action. Schema identifier: `send-ops-manpower`.

**Backups:**

- **Daily snapshot:** Auto-written to your browser localStorage, rolling 14-day history
- **Pre-pull snapshot ring:** A short-window safety buffer taken before every remote pull (cap 20), so a bad pull can be rolled back
- **Manual JSON export:** Top bar → Backup. Save a copy at least weekly to a safe location
- **Google Sheets revision history:** Available via Sheets UI → File → Version history

**To restore from backup:**

1. ⚙ Sync Settings → **Restore from snapshot**, pick a point, confirm overwrite, or
2. Top bar → Restore → pick your `.json` file → confirm overwrite

## B2. One-time setup (~10 minutes)

After this, every save in the tracker auto-syncs to your Google Sheet, and any device opening the tracker pulls the latest data on boot.

**What you need:** a Google account, `index.html`, and the Apps Script file `2026-05-19-sync-apps-script.txt`.

### Step 1 ,  Create the Google Sheet

1. Go to [sheets.google.com](https://sheets.google.com) → **+ Blank**
2. Name it something memorable, e.g. `Send Ops · Manpower Data`
3. Leave it empty. The script sets up the `Data` tab automatically.

### Step 2 ,  Open Apps Script

1. In your new sheet: **Extensions → Apps Script**
2. A new tab opens with `Code.gs` showing a default `function myFunction()` placeholder
3. **Select all** the existing code and **delete** it
4. Open `2026-05-19-sync-apps-script.txt` (in this folder), **copy the entire contents**, and **paste** into `Code.gs`
5. Click the **Save** icon (or `Cmd+S`). Name the project anything (e.g. `Send Ops Sync`)

### Step 3 ,  Authorize the script

1. Above the code, click the function dropdown → select **`initOnce`**
2. Click **▶ Run**
3. A popup asks for permission → **Review permissions** → pick your Google account → **Advanced → Go to [project] (unsafe)** → **Allow**
   - The "unsafe" warning is normal because the script is not published. It only runs for you.
4. After it runs, check your sheet: a `Data` tab should appear with `{}` in cell A1.

### Step 4 ,  Deploy as Web App

1. Top right of Apps Script: **Deploy → New deployment**
2. Click the gear → **Web app**
3. Fill in:
   - **Description:** `Send Ops sync v1` (anything)
   - **Execute as:** `Me (your@email)`
   - **Who has access:** `Anyone`
4. Click **Deploy**
5. Copy the **Web app URL** (looks like `https://script.google.com/macros/s/AKfy...XYZ/exec`)
6. Click **Done**

> "Anyone" sounds alarming but it just means anyone *with the URL* can hit your script. The URL is a long random token. Treat it like a password and do not post it publicly.

### Step 5 ,  Plug it into the planner

1. Open `index.html` in your browser
2. Top-left, click the **● Local only** pill (or the **⚙** button)
3. Paste the Web App URL into the field
4. Click **Test Connection**. Should show `✓ Connected · 0 dated entries in sheet`
5. Click **⇩ Push to Sheet** to seed it with any data you already have locally
6. Click **Save**

The pill should now read **● Synced · just now** in green.

## B3. Daily use

- **Editing:** Open the planner, edit normally. Every save auto-pushes to the Sheet shortly after. The pill turns blue (Syncing…) then green (Synced).
- **New device:** Open `index.html` on the other device → ⚙ Sync Settings → paste the same URL → Save. On boot it pulls the latest data automatically.
- **Force refresh:** ⚙ Sync Settings → **⇧ Pull from Sheet** (overwrites your local with remote)
- **Force push:** ⚙ Sync Settings → **⇩ Push to Sheet** (overwrites remote with your local)
- **Disable:** ⚙ Sync Settings → **Disable Sync** (planner falls back to localStorage only)

## B4. Multi-user notes

- **Conflict policy:** the planner now detects conflicts and shows a diff before overwriting. If a push would lose data on either side, you are shown what is lost before you choose Pull or Force. The server also rejects a blind overwrite (a push with no last-seen token against non-empty remote).
- **Auto-pull when safe:** the 45-second background check compares the server's own timestamp against the one this device last saw. If the sheet has moved on and your local copy is clean (last push succeeded, nothing pending), the planner pulls the newer data automatically and shows a toast. The "X just updated the sheet" notice only appears when you have local edits a pull could lose, and dismissing it keeps it dismissed until a newer change lands.
- **Best practice:** if a teammate is also editing, do a manual Pull before you start and a Push after you finish.
- For a high-collaboration setup (5+ simultaneous editors), consider rebuilding the tracker as a native Google Sheet. Conflict handling is cleaner there.

## B5. Re-deploying the Apps Script (back-end change control)

Any change to `2026-05-19-sync-apps-script.txt` requires a re-deployment. **Keep the same URL**, do not create a brand new deployment.

1. Before editing, ensure the current backend script is captured in git (paste it into the repo copy and commit), git history is the safety net (no archive/ snapshots, ruled 06/07/2026)
2. Open Apps Script → paste the new code → Save
3. **Deploy → Manage deployments → ✏ edit (pencil)** → Version: **New version** → **Deploy**
4. The URL stays the same, so no client update is needed
5. Sanity-check: in the planner, ⚙ Sync Settings → Test Connection should be green

## B6. Troubleshooting

**"Sync failed" pill turns red**
→ Click the pill → Test Connection. The error message says why.

**`Authorization required` or `Page not found`**
→ Deployment did not go through. Re-do B2 Step 4. Make sure "Who has access" is **Anyone**, not "Anyone with Google account".

**`Invalid payload`**
→ The HTML and the Apps Script versions do not match. Re-copy the latest `.txt` into Apps Script and redeploy (B5).

**Edited the script and now sync is broken**
→ You need to redeploy. See B5. Editing the code without a new version does nothing.

**I want to delete everything in the sheet and start over**
→ Open the sheet → `Data` tab → cell A1 → replace with `{}` → save. Then in the planner click ⇩ Push to seed a fresh payload.

**Wrong data showing after a teammate edited**
→ Click **Pull latest** on the conflict notification, or ⚙ Sync Settings → ⇧ Pull from Sheet.

---

# Part C ,  Data retention policy

**Effective:** 21/05/2026
**Review cadence:** Annually

## C1. Scope

Covers all data created, stored, or transmitted by the Manpower Portal. Includes attendance records, leave entitlements, headcount events, attrition data, action plans, the changelog audit trail, and operational logs.

Does **not** cover: personal device data outside the app, communications about the data (email, Slack), or third-party reports derived from exports.

## C2. Data inventory

| Data type | Storage | Retention | Justification |
|---|---|---|---|
| Daily attendance (state) | Google Sheets `Data!A1` | **Indefinite** while team is active | Active operational record; required for audit and trend analysis |
| Roster / Agent Contracts | Google Sheets `Data!A1` | **Indefinite** while team is active | Live reference; contract dates needed for compliance |
| Changelog (audit trail) | Google Sheets `Data!A1` (last 500); browser localStorage archive (up to 2,000) | **18 months** active, then archive | COPC requires traceability for changes; 18 months covers typical audit windows |
| Action Plans (open) | Google Sheets `Data!A1` | Until closed + 12 months | Required as evidence of corrective action |
| Action Plans (closed) | Google Sheets `Data!A1` | **3 years** minimum | COPC audit evidence; demonstrates closed-loop quality |
| Headcount log (hires/departures) | Google Sheets `Data!A1` | **3 years** | Attrition reporting baseline; HR record alignment |
| Forecast snapshots | Browser localStorage only | **26 weeks** rolling | Forecast accuracy scoring; older data not needed |
| Daily safety snapshots | Browser localStorage only | **14 days** rolling | Disaster recovery within reasonable window |
| Pre-pull snapshot ring | Browser localStorage only | Last **20** pulls | Short-window rollback for a bad sync pull |
| Manual JSON backups | User's local drive / cloud folder of choice | **1 year minimum** | Final-resort recovery |
| GitHub repo history | github.com | **Indefinite** | Source code provenance |
| GitHub Pages hosting | github.com | While repo exists | Live access |

## C3. Access controls

| Data | Who has access | Method |
|---|---|---|
| Live planner (read + write) | Anyone with GitHub Pages URL + password | Password gate |
| Google Sheet (direct) | Julian Chow only (owner) | Google account |
| Apps Script backend | Julian Chow only | Google account |
| GitHub repo | Julian Chow + invited collaborators | GitHub auth |
| Manual JSON backups | Julian Chow | Local file system |

**Quarterly verification:** Confirm GitHub repo visibility is Private (Settings → General → Danger Zone). Confirm the Google Sheet is not publicly shared. Operational security (password, PAT, sync URL) is in Part A11.

## C4. Deletion

### Active deletions

- **Agent removed from roster:** Their historical attendance entries remain in `state` keyed by agent name. They are no longer in the `AGENTS` array and do not appear in current rendering. Historical data preserved for prior-period reporting.
- **Closed action plan:** Stays in the system as evidence. Deletion requires explicit action via the trash icon and must be justified in writing.
- **Changelog overflow:** When entries exceed 500, the oldest get archived to `BACKUP_HIST_KEY._archive_changelog` (up to 2,000). Anything beyond that is lost on next overflow. This is acceptable because the same data is preserved in Google Sheets revision history.

### End-of-life deletions

When an agent's data is no longer required by any retention rule above:

1. Generate a final export of their entries (CSV)
2. Store in archive folder
3. Manually remove from `state` and `roster` via Google Sheets edit (cell A1 JSON)
4. Document the removal in a closed action plan

### Right-to-erasure requests (PDPA, GDPR-equivalent)

If a former team member requests removal of their personal data:

1. Acknowledge within 7 days
2. Identify all entries (search `state` for their name as a key)
3. Either anonymise (replace name with a generic ID) or fully remove per their preference
4. Confirm completion in writing
5. Document via closed action plan

## C5. Backup verification

**Quarterly:**

1. Open the most recent manual JSON backup
2. Spot-check three entries are intact
3. Verify the Google Sheets revision history goes back at least 30 days
4. Document the verification in a closed action plan

**Annually:**

1. Test a full restore from backup into a fresh browser profile
2. Verify all panes render correctly
3. Document test outcome

## C6. Sensitive data classification

The planner handles the following data classes:

- **Personal Identifiable Information (PII):** Agent names, contract start/end dates, notes
- **Sensitive HR data:** Departure reasons, MC patterns, performance flags via Insights
- **Internal operational data:** Shrinkage targets, attendance numbers, forecast accuracy

This is classed as **Internal ,  Restricted**. Not for public distribution. Not for sharing outside Send Ops without manager approval.

## C7. Incident response

If data is lost, corrupted, or exposed:

1. **Stop further writes immediately.** Close all open browser tabs
2. **Identify the scope.** What data, what time range, what users
3. **Restore from best available source** in this order:
   1. Browser pre-pull snapshot ring or daily snapshot (last 14 days), via ⚙ Sync Settings → Restore from snapshot
   2. Google Sheets revision history (most recent good version)
   3. Most recent manual JSON backup
4. **Document the incident** as a closed action plan with root cause and remediation
5. **If PII was exposed externally:** notify affected individuals within 72 hours per PDPA (Singapore) guidelines

## C8. Audit

The data retention policy is itself auditable. Auditors should be able to verify:

- Retention periods are actually enforced (spot-check changelog age)
- Deleted records have documented justification
- Access controls match the table in C3
- Backup verification is being performed (quarterly cadence)

Audit evidence lives in the Action Plans tab. Closed plans with category `data-retention` document each policy-related event.

## C9. Policy review

See Appendix B for the combined change log.

---

# Appendix A ,  Emergency procedures

**Site is down / page will not load:**

- Use the locally-stored JSON backup from `localStorage` (open browser DevTools → Application → Local Storage → `sops-backup-snap-v1`)
- Or download the most recent JSON from your manual backup folder

**Wrong data showing after a teammate edited:**

- Click the **Pull latest** button on the conflict notification
- Or use ⚙ → Sync Settings → ⇧ Pull from Sheet

**Suspect a bad sync just wiped local edits:**

- Do not push. ⚙ Sync Settings → **Restore from snapshot** → pick the point just before the pull (pre-pull ring)

**Lost GitHub PAT:**

- Generate a new one at [github.com/settings/personal-access-tokens](https://github.com/settings/personal-access-tokens) with Contents read/write on the repo
- Update via ⬆ GitHub → ⚙ → paste new token

**Suspect data corruption:**

- Do not push to GitHub
- Open Google Sheets directly → File → Version history → restore to a known-good point
- Refresh the planner. It pulls the restored data

---

# Appendix B ,  Document change log

| Date | Change | By |
|---|---|---|
| 21/05/2026 | Initial SOP and retention policy written | Julian |
| 30/05/2026 | Merged SYNC-SETUP, OPERATIONS, and DATA-RETENTION into this single manual. Updated filenames (`index.html`, `.txt`). Added pre-pull snapshot ring, conflict-diff, and blind-overwrite rejection to sync notes. | Julian |
| 11/06/2026 | Fixed recurring "Someone just updated the sheet" notice (poll compared a client-clock stamp against the server-clock one, so own pushes looked foreign). Poll now uses the server stamp, auto-pulls when local is clean, and Dismiss sticks per revision. Fixed sync pill flipping from red back to green on the 30s label refresh. Fixed pull not applying action plans and the live/archived agent lists (a stale device could overwrite them on its next push). Added visible build version badge to the top bar (v2026.06.11). | Julian + Claude |
| 12/06/2026 | Four WFM gap closures (v2026.06.12): (1) Floor-strength guard at booking time ,  warns with a confirm dialog when any affected workday would drop to ≤3 staff on floor, in both the modal and Quick Entry; (2) Entitlement proration + carry-over ,  per-agent "Pro-rate first year" tick and "AL carried over" field in Agent Contracts, reflected in Agent Entitlement cards; (3) Insights: added "Total Shrinkage by Day of Week" card (all categories, not MC-only) and "6-Month Shrinkage Trend" card showing total + unplanned % vs targets; (4) Year-close archive flow in the gear menu ,  exports a year's dated entries and changelog to JSON, then prunes them from the live payload, and logs a closed data-retention action plan. | Julian + Claude |
| 06/07/2026 | Metric fixes (v2026.07.06): attrition switched to time-weighted average headcount from the Headcount log (was current roster count, wrong whenever headcount changed mid-window), small-team display leads with absolute departures below avg HC 8, calendar Shrinkage panel now uses the same formula as the Dashboard (per-day active roster, half-days as 0.5 units, was full-day counts over a flat roster), logging a departure now offers one-click archive so the roster and Headcount log cannot desync, Year View mini-calendar now counts half-day statuses, 30-day attrition card got its own tooltip definition. | Julian + Claude |
| | | |
