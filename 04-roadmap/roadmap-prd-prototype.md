# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Initiative:** RouteLogic Velocity · **Persona:** mid-size 3PL dispatcher (fleet coordinator)
**Primary metric (M3):** coordinator daily time lost to manual workarounds, 31 → ≤22 min · **Guardrail:** Core Dispatch CSAT ≥ 4.1
**Team / cycle:** 2 eng + 1 designer + 1 CS lead · 4-week pilot, 3 accounts · **Cycle goal:** cut compliance friction

Quadrants: Value 4–5 = high value; Effort 1–2 = low effort. Quick Win = high value + low effort · Major Project = high value + high effort · Fill-In = low value + low effort · Time Sinker = low value + high effort.

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist (v1: pre-filled form for the most common checks) | 5 | 3 | Major Project | 70 Core | Now | Compliance is the largest single workaround gap (14.6 vs 3.0 min, +11.6 of the 31 min/day); a v1 fits the 4-week pilot. |
| B1 | One-Click Compliance Checklist (full rollout: all check types, rules engine, all accounts) | 5 | 4 | Major Project | 70 Core | Next | Finishes the compliance win once the pilot proves median time drops without hurting the 48% completion guardrail. |
| B6a | Driver Alert Notifications (v1: push on route reassignment + "Driver acknowledged" on board) | 5 | 2 | Quick Win | 70 Core | Now | Hits the moment of misery directly: replaces the 8–15 min silent delay (BUG-2044) and the WhatsApp repost. |
| B6 | Driver Alert Notifications (full: compliance-flag alerts, alert preferences) | 4 | 2 | Quick Win | 70 Core | Next | Extends the same push channel to compliance flags so drivers fix issues before the coordinator chases them. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | 70 Core | Next | Handoff is 11.3 vs 4.5 min with 31% completion; saves ~6.8 min/day but depends on an accurate board (BUG-2072). |
| B4 | Mobile-First Coordinator Dashboard | 4 | 5 | Major Project | 20 Adjacent | Later | High value but a new channel the 2-engineer team can't build in this cycle; revisit after core sync and compliance land. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | 70 Core | Later | Cosmetic; coordinators already know the workflow (Dispatch Board 91% adoption), so it won't move workaround time. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 20 Adjacent | Later | Useful for regulators and admins, not the coordinator's daily minutes; easier once B1 captures structured compliance data. |
| B10 | In-App Coordinator Training | 3 | 2 | Fill-In | 70 Core | Later | Helps new coordinators ramp, but the persona's pain is board reliability, not knowing where things are. |
| B2 | Smart Daily Report Auto-Fill | 3 | 3 | Time Sinker | 10 Explore | Cut | Auto-filling from a board that lags 20–60 min (BUG-2072) produces wrong reports; the real record still lives in WhatsApp. |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 10 Explore | Cut | ETAs built on stop status that is 20–60 min stale won't be trusted; 11% adoption reflects that, not discoverability. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Serves managers, not the dispatcher persona; admin reporting is already a strength (UXR-10) and won't cut coordinator minutes. |

### Now

_This cycle: 4-week pilot with 3 accounts. One major project (first shippable version) plus one quick win._

- **B1a · One-Click Compliance Checklist v1** (Major Project, 70 Core). **Ships:** a pre-filled compliance form for the most common check types, populated from vehicle and driver records, where the coordinator confirms or fixes exceptions only. Built by 1 engineer + the designer; the CS lead onboards the 3 pilot accounts. **Ships by:** end of week 3, leaving week 4 to measure. **Done when:** pilot coordinators' median compliance time is ≤ 6 min (from 14.6), compliance completion stays at or above 48%, and Core Dispatch CSAT stays ≥ 4.1.
- **B6a · Driver Alert Notifications v1** (Quick Win, 70 Core). **Ships:** a push notification to the driver app on every route reassignment, plus a "Driver acknowledged" status on the Live Dispatch Board. Built by 1 engineer. **Ships by:** end of week 2. **Done when:** ≥ 90% of pilot route changes reach the driver in under 1 minute (from 8–15, BUG-2044), the in-app acknowledgment rate has a baseline, and pilot coordinators report fewer WhatsApp reposts in the week-4 CS check-in.

### Next

_The next one to two cycles. Scoped, not committed._

- **B1 · Compliance Checklist full rollout:** extend the pre-filled form to all check types and all accounts, with a rules engine for account-specific requirements.
- **B6 · Driver Alerts full:** add compliance-flag alerts and per-account alert preferences on the push channel built in B6a.
- **B3 · Shift Handoff Wizard:** guided handoff built on the board's live status (requires the stop-status lag fix for BUG-2072) to cut handoff from 11.3 to ~4.5 min.

### Later

_The 10% explore bets and the rest of the backlog. Fill-Ins are distractions this quarter._

- **B4 · Mobile-First Coordinator Dashboard.** **Outcome:** coordinators run dispatch, compliance and handoff from a phone in 2 taps. **Requested by:** backlog request from coordinator and ops stakeholders; echoes "my frontline people use maybe 5% of it and can't find that 5%" (UXR-04).
- **B9 · Compliance Audit Trail Export.** **Outcome:** admins produce a regulatory audit PDF in one click from structured B1 data. **Requested by:** enterprise compliance and admin users (backlog).
- **B10 · In-App Coordinator Training.** **Outcome:** new coordinators get productive in their first shift. **Requested by:** onboarding pain in research ("nobody can onboard on this in a day," UXR-08, a driver quote applied to coordinators).
- **B5 · Step Progress Indicator.** **Outcome:** coordinators see where they are in the dispatch workflow. **Requested by:** internal design/backlog suggestion; no user research asks for it.

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B2 | Smart Daily Report Auto-Fill | Time Sinker. Auto-filling from a board that lags 20–60 min (BUG-2072) would produce confidently wrong reports. Revisit only after stop-status lag is under 2 min. |
| B7 | Contextual AI ETA Display | Time Sinker. Predictions built on stale stop status won't be trusted; surfacing them inline won't fix 11% adoption. Revisit after the sync fix. |
| B8 | Fleet Analytics Manager View | Time Sinker. Serves managers, not the dispatcher persona; admin reporting is already strong (UXR-10) and this does nothing for coordinator workaround time. |

### Now lane mix (70 / 20 / 10)

**Now: 100% Core / 0% Adjacent / 0% Explore** (2 of 2 items are 70 Core: B1a, B6a).
This is deliberately all-Core: the pilot is fixing the existing dispatch and compliance workflow that coordinators already rely on. No 10% Explore bet scored Value 4–5, so none earned the second Now slot. Across the full scored backlog (12 rows), the mix is 7 Core / 3 Adjacent / 2 Explore, with both Explore bets cut until board data is reliable enough to support them.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
