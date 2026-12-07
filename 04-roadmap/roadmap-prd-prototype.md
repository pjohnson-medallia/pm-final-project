# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Initiative:** RouteLogic Velocity · **Persona:** mid-size 3PL dispatcher (fleet coordinator)
**Primary metric (M3):** coordinator daily time lost to manual workarounds, 31 → ≤22 min · **Guardrail:** Core Dispatch CSAT ≥ 4.1
**Team / cycle:** 2 eng + 1 designer + 1 CS lead · 4-week pilot, 3 accounts · **Cycle goal:** cut compliance friction

Quadrants: Value 4–5 = high value; Effort 1–2 = low effort. Quick Win = high value + low effort · Major Project = high value + high effort · Fill-In = low value + low effort · Time Sinker = low value + high effort.

**Lead bet this cycle: the Mobile-First Coordinator Dashboard (B4).** It is the one backlog item that touches all three of the coordinator's biggest time sinks at once (dispatch, compliance, handoff) and puts them 2 taps away, so coordinators can run the shift from the yard or the road instead of falling back to WhatsApp on their phone. Driver Alert Notifications (B6) move to Next.

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B4a | Mobile-First Coordinator Dashboard (v1: live board status + compliance checklist on mobile, 2 taps) | 5 | 4 | Major Project | 20 Adjacent | Now | Coordinators already run the shift from their phone via WhatsApp; putting the board and compliance there competes with the workaround where it lives. |
| B4 | Mobile-First Coordinator Dashboard (full: dispatch actions, handoff, all accounts) | 5 | 5 | Major Project | 20 Adjacent | Next | Completes the mobile shift: reassign routes and hand off from the phone once v1 proves coordinators adopt it. |
| B1a | One-Click Compliance Checklist (v1: pre-filled form for the top check types) | 5 | 2 | Quick Win | 70 Core | Now | Compliance is the largest single workaround gap (14.6 vs 3.0 min, +11.6 of the 31 min/day); narrowed to the top checks so it fits beside B4a. |
| B1 | One-Click Compliance Checklist (full rollout: all check types, rules engine) | 5 | 4 | Major Project | 70 Core | Next | Finishes the compliance win across all accounts once the pilot holds the 48% completion guardrail. |
| B6 | Driver Alert Notifications (push on route change + driver acknowledgment, then compliance flags) | 4 | 2 | Quick Win | 70 Core | Next | Addresses the 8–15 min silent delay (BUG-2044); deprioritized behind the mobile dashboard this cycle, first in line next. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | 70 Core | Later | Handoff is 11.3 vs 4.5 min with 31% completion, but full B4 brings handoff to mobile; build the wizard inside it rather than separately. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 20 Adjacent | Later | Useful for regulators and admins, not the coordinator's daily minutes; easier once B1 captures structured compliance data. |
| B10 | In-App Coordinator Training | 3 | 2 | Fill-In | 70 Core | Later | Helps new coordinators ramp, but the persona's pain is board reliability, not knowing where things are. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | 70 Core | Later | Cosmetic; coordinators already know the workflow (Dispatch Board 91% adoption), so it won't move workaround time. |
| B2 | Smart Daily Report Auto-Fill | 3 | 3 | Time Sinker | 10 Explore | Cut | Auto-filling from a board that lags 20–60 min (BUG-2072) produces wrong reports; the real record still lives in WhatsApp. |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 10 Explore | Cut | ETAs built on stop status that is 20–60 min stale won't be trusted; 11% adoption reflects that, not discoverability. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Serves managers, not the dispatcher persona; admin reporting is already a strength (UXR-10) and won't cut coordinator minutes. |

### Now

_This cycle: 4-week pilot with 3 accounts. One major project (first shippable version) plus one quick win._

- **B4a · Mobile-First Coordinator Dashboard v1** (Major Project, 20 Adjacent). **Ships:** a mobile coordinator view with two things 2 taps from launch: live stop status from the Live Dispatch Board and the compliance checklist (using the B1a pre-filled form). Read and confirm only; route reassignment stays on desktop for v1. Built by 1 engineer + the designer; the CS lead recruits coordinators at the 3 pilot accounts. **Ships by:** end of week 3, leaving week 4 to measure. **Done when:** ≥ 60% of pilot coordinators use the mobile view at least once per shift in week 4, pilot coordinators report fewer WhatsApp status checks at the week-4 CS check-in, and Core Dispatch CSAT stays ≥ 4.1.
- **B1a · One-Click Compliance Checklist v1** (Quick Win, 70 Core). **Ships:** a pre-filled compliance form for the top check types, populated from vehicle and driver records, where the coordinator confirms or fixes exceptions only. Works on desktop and inside B4a. Built by 1 engineer. **Ships by:** end of week 2, so B4a can embed it in week 3. **Done when:** pilot median compliance time is ≤ 6 min (from 14.6) and compliance completion stays at or above 48%.

**Risk to watch:** with B6 in Next, the moment of misery (route changes taking 8–15 min to reach the driver, BUG-2044) is not fixed this cycle. The mobile view also depends on board status that lags 20–60 min (BUG-2072); if pilot coordinators don't trust it on mobile either, pull B6 forward.

### Next

_The next one to two cycles. Scoped, not committed._

- **B4 · Mobile Dashboard full:** add route reassignment and shift handoff to the mobile view and roll it out to all accounts.
- **B6 · Driver Alert Notifications:** push to the driver on every route change with a "Driver acknowledged" status on the board, then compliance-flag alerts.
- **B1 · Compliance Checklist full rollout:** extend the pre-filled form to all check types and accounts, with a rules engine for account-specific requirements.

### Later

_The 10% explore bets and the rest of the backlog. Fill-Ins are distractions this quarter._

- **B3 · Shift Handoff Wizard.** **Outcome:** coordinators hand off a shift in ~4.5 min from an accurate board, built into the full mobile dashboard. **Requested by:** handoff funnel data (11.3 vs 4.5 min, 31% completion) and the night-shift dispatcher (UXR-09).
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

**Now: 50% Core / 50% Adjacent / 0% Explore** (B1a is 70 Core; B4a is 20 Adjacent).
The Adjacent share is above the 20% target because the lead bet takes the core workflow to a new channel (mobile). B1a keeps half the lane on the core compliance fix. No 10% Explore bet scored Value 4–5, so none earned a Now slot. Across the full scored backlog (12 rows), the mix is 6 Core / 4 Adjacent / 2 Explore, with both Explore bets cut until board data is reliable enough to support them.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
