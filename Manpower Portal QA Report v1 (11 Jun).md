# Manpower Portal QA Report v1 (11 Jun)

**Scope:** Send Operations Planner v2026.06.11, benchmarked against production-grade WFM and shrinkage-tracking practice (Calabrio, Assembled, Verint-class tools, contact-centre WFM discipline, Singapore employment rules).
**Method:** full feature and data-linkage inventory of `index.html`, compared against current industry guidance (sources at the end).
**Date:** 11/06/2026

---

## 1. What already aligns with production practice

| Area | Portal today | Verdict |
|:---|:---|:---:|
| Shrinkage taxonomy | Planned (AL, OIL, TRN) vs unplanned (MC), total and per-category %, half-day units | Aligned |
| Shrinkage targets | ≤30% total, ≤10% unplanned | Aligned, industry average is 30 to 35%, top performers 20 to 25% |
| Forecast accuracy loop | Weekly Monday snapshot, variance vs actual, ≥90% target | Aligned, this is the standard forecast-to-actual discipline |
| Action plan register | Auto-triggered on threshold breach, owner, due date, closure evidence, never deleted | Aligned, stronger than many small-team setups |
| Attrition | 30/90/365-day annualised, hire and departure log | Aligned |
| Audit trail | Per-edit changelog with user attribution, sync audit log, diagnostics suite | Aligned |
| Data safety | Daily snapshots, pre-pull ring, conflict diff, blind-overwrite rejection | Aligned, unusually good for a single-file tool |
| Absence pattern flags | Day-of-week MC clustering (≥50% same weekday), rolling 30d MC rate | Partially aligned, see Gap 3 |

The fundamentals an ops manager is accountable for (shrinkage, turn-up, forecast accuracy, attrition, corrective action) are all present, correctly formulated, and linked end to end (calendar feeds entitlements, shrinkage feeds action triggers, headcount feeds attrition, snapshots feed accuracy).

## 2. Gaps found, prioritised

### Gap 1 — No floor-strength guard at booking time (high value, low cost)

Production WFM blocks or warns on leave approvals that breach minimum staffing. The portal computes floor strength per day and shows it on the calendar, but nothing warns at the moment of entry. You can approve AL in the day modal or quick entry that silently drops the floor below 5 (or stacks onto an existing MC) and only notice later.
**Recommendation:** on save (modal and quick entry), check the affected days and warn before committing when a day would fall below minimum floor, with a one-click proceed. The data linkage already exists, only the warning is missing.

### Gap 2 — No entitlement proration or carry-over (high value, medium cost)

Singapore Employment Act practice: first-year AL is prorated by completed months of service (months ÷ 12 × entitlement), sick leave is prorated in the first 6 months, and unused statutory AL carries forward up to 12 months for Part IV employees. The portal stores a flat AL/MC figure per agent even though contract start dates are already in the roster. Mid-year joiners and interns therefore show inflated balances.
**Recommendation:** auto-prorate first-year entitlement from the contract start date (with a manual override), and show a year-end carry-over line. Flag this as compliance-relevant.

### Gap 3 — Insights are MC-only and short-window (medium value, low cost)

Best practice is to analyse at least 6 months of shrinkage by day-of-week and season, since shrinkage characteristically spikes on Mondays and Fridays. The portal's Insights tab covers MC only, by weekday, with a 30-day per-agent rate.
**Recommendation:** extend Insights with an all-shrinkage day-of-week view and a 6-month monthly trend line so Monday/Friday and seasonal patterns are visible.

### Gap 4 — Sync payload has a hard 50KB ceiling with no archive flow (medium value, medium cost)

The whole dataset lives in one Google Sheets cell capped at 50,000 characters. The app warns at 80% and hard-refuses past 49.5KB, but offers no built-in way to slim down. A second year of data plus a long changelog will hit this wall, and at that point sync simply stops.
**Recommendation:** add a "close the year" flow that exports a full year archive to JSON, prunes pre-archive attendance and changelog from the live payload, and logs the archival as a closed action plan (matching the retention policy in MANUAL part C).

### Gap 5 — Noted, deliberately not recommended for build

- **Intraday or shift-level adherence:** production tools track interval-level adherence. Day-level is appropriate at this team size, revisit if the team works shifts
- **Leave request and approval workflow:** standard in production self-service WFM. With one Ops Lead logging everything, an approval loop adds friction without control
- **Role-based access:** single password, honour-system identity. Acceptable while the user base is you plus a reviewing manager, revisit before adding more editors
- **Hidden shrinkage** (meetings, system time, rework): industry tracks a third category beyond planned/unplanned. At day-level granularity this is not measurable here, treat in 1:1s instead
- **Proactive notifications:** production tools push alerts. The weekly review cadence in MANUAL A4 covers this at current scale
- **BMOR tab:** still a placeholder, fill or remove when its scope is decided

## 3. Fixed during this QA pass (v2026.06.11)

- Recurring "Someone just updated the sheet" notice: the poll compared a client-clock stamp against a server-clock one, so the app's own pushes looked like foreign edits, and Dismiss did not persist. Poll now uses the server stamp, auto-pulls when local is clean, and Dismiss sticks per revision
- Sync pill no longer flips from red (failed) back to green on the 30-second label refresh
- Pulls now apply action plans and the live and archived agent lists, closing a silent-overwrite hole where a stale device pushed old copies back to the sheet
- Visible build version badge added to the top bar (the live site was found to be roughly two weeks behind the local file, the badge makes that visible at a glance)

## 4. Recommended build order

1. Floor-strength guard at booking time (Gap 1)
2. Entitlement proration and carry-over (Gap 2)
3. Insights extension to all shrinkage and 6-month trend (Gap 3)
4. Year-close archive flow (Gap 4), can wait until the payload warning first appears

## Sources

- [Contact Center Workforce Management: 11 Best Practices for 2026](https://cxfoundation.com/blog/contact-center-workforce-management)
- [A Comprehensive Guide to Shrinkage in the Contact Center (Community WFM)](https://blog.communitywfm.com/definitive-guide-shrinkage-contact-center)
- [Shrinkage Planning and Optimization (WFM Labs)](https://wiki.wfmlabs.org/wiki/Shrinkage_Planning_and_Optimization)
- [7 Workforce Management Benchmarks to Manage Call Center Shrinkage (Northridge Group)](https://northridgegroup.com/optimizing-your-workforce-through-call-center-shrinkage-management/)
- [MOM: Annual leave eligibility and entitlement](https://www.mom.gov.sg/employment-practices/leave/annual-leave/eligibility-and-entitlement)
- [Carry Forward Annual Leave Singapore: 2026 Rules (QuickHR)](https://quickhr.co/resources/blog/carry-forward-annual-leave-singapore-2026-guide)
- [Calabrio Workforce Management product page](https://www.calabrio.com/products/workforce-management/)
- [Real-Time Adherence Software (Calabrio)](https://www.calabrio.com/products/workforce-management/real-time-adherence-software/)
- [Finding the best WFM software (Assembled)](https://www.assembled.com/page/finding-the-best-wfm-software-choices-criteria-and-more)
