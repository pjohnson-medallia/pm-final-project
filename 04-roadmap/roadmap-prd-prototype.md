# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

**Initiative:** RouteLogic Velocity · **Persona:** mid-size 3PL dispatcher (fleet coordinator)
**Primary metric (M3):** coordinator daily time lost to manual workarounds, 31 → ≤22 min · **Guardrail:** Core Dispatch CSAT ≥ 4.1
**Team / cycle:** 2 eng + 1 designer + 1 CS lead · 4-week pilot, 3 accounts · **Cycle goal:** cut compliance friction

Quadrants: Value 4–5 = high value; Effort 1–2 = low effort. Quick Win = high value + low effort · Major Project = high value + high effort · Fill-In = low value + low effort · Time Sinker = low value + high effort.

**Lead bet this cycle: the Mobile-First Coordinator Dashboard (B4).** It is the one backlog item that touches all three of the coordinator's biggest time sinks at once (dispatch, compliance, handoff) and puts them 2 taps away, so coordinators can run the shift from the yard or the road instead of falling back to WhatsApp on their phone. v1 includes the core of Driver Alert Notifications (B6): a push to the driver on every route change and a visible driver acknowledgment, because that is the moment of misery (BUG-2044). The rest of B6 (compliance-flag alerts) stays in Next.

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B4a | Mobile-First Coordinator Dashboard (v1: live stop status, reassign in < 30 sec, driver push + acknowledgment) | 5 | 5 | Major Project | 20 Adjacent | Now | Coordinators already run the shift from their phone via WhatsApp; v1 closes the full reroute loop there, replacing the 8–15 min silent delay (BUG-2044) with a confirmed push. |
| B4 | Mobile-First Coordinator Dashboard (full: compliance checklist on mobile, handoff, all accounts) | 5 | 5 | Major Project | 20 Adjacent | Next | Completes the mobile shift: compliance and handoff from the phone once v1 proves coordinators adopt it. |
| B1a | One-Click Compliance Checklist (v1: pre-filled form for the top check types) | 5 | 2 | Quick Win | 70 Core | Now | Compliance is the largest single workaround gap (14.6 vs 3.0 min, +11.6 of the 31 min/day); narrowed to the top checks and desktop-only so it fits beside B4a. |
| B1 | One-Click Compliance Checklist (full rollout: all check types, rules engine) | 5 | 4 | Major Project | 70 Core | Next | Finishes the compliance win across all accounts once the pilot holds the 48% completion guardrail. |
| B6 | Driver Alert Notifications (remainder: compliance-flag alerts, alert preferences) | 4 | 2 | Quick Win | 70 Core | Next | Route-change push and acknowledgment ship inside B4a; this extends the same push channel to compliance flags so drivers fix issues before coordinators chase them. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | 70 Core | Later | Handoff is 11.3 vs 4.5 min with 31% completion, but full B4 brings handoff to mobile; build the wizard inside it rather than separately. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 20 Adjacent | Later | Useful for regulators and admins, not the coordinator's daily minutes; easier once B1 captures structured compliance data. |
| B10 | In-App Coordinator Training | 3 | 2 | Fill-In | 70 Core | Later | Helps new coordinators ramp, but the persona's pain is board reliability, not knowing where things are. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | 70 Core | Later | Cosmetic; coordinators already know the workflow (Dispatch Board 91% adoption), so it won't move workaround time. |
| B2 | Smart Daily Report Auto-Fill | 3 | 3 | Time Sinker | 10 Explore | Cut | Auto-filling from a board that lags 20–60 min (BUG-2072) produces wrong reports; the real record still lives in WhatsApp. |
| B7 | Contextual AI ETA Display | 2 | 3 | Time Sinker | 10 Explore | Cut | ETAs built on stop status that is 20–60 min stale won't be trusted; 11% adoption reflects that, not discoverability. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Serves managers, not the dispatcher persona; admin reporting is already a strength (UXR-10) and won't cut coordinator minutes. |

### Now

_This cycle: 4-week pilot with 3 accounts. One major project (first shippable version) plus one quick win._

- **B4a · Mobile-First Coordinator Dashboard v1** (Major Project, 20 Adjacent; includes the core of B6). **Ships:** a mobile coordinator view with (1) live stop status, 2 taps from launch, with a "last updated" time and a stale flag after 5 min; (2) reassign a stop or route on one screen in under 30 seconds; (3) a push to the driver on every route change; (4) Sent → Delivered → Acknowledged status per change, on mobile and the desktop board; (5) a warning with one-tap Resend or Call driver if there is no acknowledgment within 2 min. Built by 1 engineer + the designer (mobile view) and 1 engineer (push and acknowledgment); the CS lead recruits coordinators at the 3 pilot accounts. **Ships by:** end of week 3, leaving week 4 to measure. **Done when:** ≥ 90% of pilot route changes reach the driver in under 1 minute (from 8–15, BUG-2044), median reassignment on mobile takes under 30 seconds, ≥ 60% of pilot coordinators use the mobile view at least once per shift in week 4, and Core Dispatch CSAT stays ≥ 4.1.
- **B1a · One-Click Compliance Checklist v1** (Quick Win, 70 Core). **Ships:** a pre-filled compliance form for the top check types on desktop, populated from vehicle and driver records, where the coordinator confirms or fixes exceptions only. Built by the push-and-acknowledgment engineer once that work is done. **Ships by:** end of week 2 (mobile access comes with full B4 in Next). **Done when:** pilot median compliance time is ≤ 6 min (from 14.6) and compliance completion stays at or above 48%.

**Risk to watch:** scope is tight for 2 engineers in 4 weeks. If B4a slips, B1a moves to Next first; the push and acknowledgment never get cut, because they are the moment of misery. Stop status still depends on the 20–60 min board lag (BUG-2072); the stale flag makes that visible, but the sync fix itself is engineering work outside this pilot.

### Next

_The next one to two cycles. Scoped, not committed._

- **B4 · Mobile Dashboard full:** add the compliance checklist (B1a form) and shift handoff to the mobile view and roll it out to all accounts.
- **B6 · Driver Alerts remainder:** add compliance-flag alerts and per-account alert preferences on the push channel built in B4a.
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

**Title:** Velocity Mobile Coordinator Dashboard v1: Reroute and Confirm (B4a, with B6 core)
**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype

### 1. The Big Picture

**Vision:** A fleet coordinator can reroute a driver from their phone and know within a minute that the driver has the change, so WhatsApp stops being "the real system."

**Press Release:**

> *RouteLogic Velocity puts the reroute loop in the coordinator's pocket.* Coordinators at mid-size 3PLs told us the same story: "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way." Today a route change takes 8–15 minutes to reach the driver, with no notification and no sign it arrived, so coordinators repost every change in a WhatsApp group and lose 31 minutes a day to workarounds. The new Velocity mobile dashboard lets a coordinator pick a stop, pick a driver and confirm on one screen in under 30 seconds, from the yard, the dock or the road.
>
> The driver gets a push notification in under a minute, and the coordinator watches the change move from Sent to Delivered to Acknowledged. If the driver hasn't acknowledged within 2 minutes, the dashboard says so and offers one-tap Resend or Call driver, so there's no reason to open WhatsApp to ask "did you get it?" Every stop shows when it was last updated, and anything older than 5 minutes is flagged as stale, so coordinators know which statuses they can trust.

**Success Metrics:**
- **Primary:** coordinator daily time lost to manual workarounds falls from 31 min toward ≤ 22 min (early-read target ≤ 27 min). Leading indicators: ≥ 90% of route changes reach the driver in < 1 min (from 8–15, BUG-2044); median mobile reassignment < 30 sec.
- **Guardrail:** Core Dispatch CSAT stays ≥ 4.1.

### 2. The Details

**User Stories**

1. **As a** coordinator away from my desk, **I want** to see every stop's live status and how fresh it is, **so that** I know which drivers need attention without asking in WhatsApp.
   - *Acceptance:* the live stops list opens in ≤ 2 taps from launch; each stop shows status, driver and "updated X min ago"; any stop not updated in > 5 min shows a Stale flag.
2. **As a** coordinator handling a late driver, **I want** to move a stop to another driver on one screen, **so that** the reroute takes less time than typing it into WhatsApp.
   - *Acceptance:* from tapping a stop to confirming takes ≤ 3 taps and a median < 30 sec; drivers who are off shift are disabled and say why; the confirm button names the stop and the new driver.
3. **As a** coordinator who just rerouted a driver, **I want** to see when the driver received and acknowledged the change, **so that** I don't have to repost it in WhatsApp or call to check.
   - *Acceptance:* the change shows Sent → Delivered → Acknowledged with a time for each step; with no acknowledgment after 2 min, a warning appears with Resend and Call driver; Acknowledged is shown only when the driver app sends an acknowledgment.

**Screens to Build**

| # | Screen | Role | UI elements |
|---|---|---|---|
| 1 | **Live Stops** | Entry point | Header with coordinator's shift and theme toggle · summary chips (Late, Stale, Awaiting ack) · stop list grouped by driver: stop name, ETA window, status chip (En route / Late / Delivered), "updated X min ago," Stale flag after 5 min, Awaiting ack badge · tap a stop to reassign · banner for the last confirmed change |
| 2 | **Reassign Stop** | Feature core | Stop card (address, time window, current driver, status) · driver picker: name, stops remaining, on/off shift, last-seen time; off-shift drivers disabled with a reason · elapsed timer (target < 30 s) · primary button "Send to [driver]" · Cancel |
| 3 | **Change Tracker** | Success / confirmation | Change summary (stop, from → to) · three-step tracker Sent → Delivered → Acknowledged, each with a time · 2-min no-ack warning with Resend and Call driver · "Not delivered: driver app offline" state · reassignment time result ("12 s, under 30 s target") · Back to Live Stops |

**Functional Requirements** (from MUST HAVE)

1. **FR1 · Reach:** the Live Stops list opens in ≤ 2 taps from app launch.
2. **FR2 · Freshness:** every stop shows its last update time; stops not updated for > 5 min show a Stale flag (matches the M3 early-read target of < 5 min status lag).
3. **FR3 · Reassign speed:** reassigning a stop takes ≤ 3 taps from the stop list, with a median < 30 sec in testing.
4. **FR4 · Push:** every confirmed reassignment sends a push to the new driver, delivered in < 1 min for ≥ 90% of changes (from 8–15 min, BUG-2044).
5. **FR5 · Acknowledgment trail:** each change shows Sent, Delivered and Acknowledged with times, on mobile and on the desktop Live Dispatch Board.
6. **FR6 · No-ack warning:** if a change isn't acknowledged within 2 min, the coordinator sees a warning with one-tap Resend and Call driver.
7. **FR7 · Truthful status:** Delivered and Acknowledged appear only from driver-app events, never inferred or predicted.

**Smart Behaviors**

| Situation | Outcome |
|---|---|
| A stop hasn't updated in > 5 min | Show a Stale flag and "updated X min ago"; count it in the Stale summary chip. |
| A stop is past its ETA window and not delivered | Status chip turns Late and the stop moves to the top of its driver group. |
| Coordinator opens Reassign on a stop | Start the elapsed timer; list on-shift drivers first, sorted by fewest stops remaining. |
| Coordinator picks an off-shift driver | The option is disabled, labeled "Off shift," and can't be sent. |
| Push isn't delivered within 60 s | Show "Not delivered: driver app offline" with Call driver as the primary action. |
| Delivered but not acknowledged within 2 min | Show the no-ack warning with Resend and Call driver; keep the Awaiting ack badge on Live Stops. |
| Coordinator taps Resend | Send the push again, restart the 2-min timer and log the resend time. |
| Driver acknowledges | Mark Acknowledged with time, clear the Awaiting ack badge and show a confirmation banner on Live Stops. |
| A stop already has an unacknowledged change | Reassign shows "Change pending with [driver]" and asks the coordinator to confirm before sending a second change. |

**Technical Constraints (what not to build)**
- No external APIs: driver pushes, delivery and acknowledgment are simulated with timers inside the prototype.
- No login: the prototype opens already signed in as one coordinator on one shift.
- `useState` only: all data lives in one in-memory state object; no backend, database, local storage of data or routing library. (The theme preference is the only thing saved.)
- Single self-contained HTML file with inline CSS and JS; no frameworks or CDNs.
- Mobile-first layout (~390 px wide), usable on desktop.

### 3. The Logistics

**Features Out** (from WON'T HAVE)
- Shift handoff on mobile (B3, full B4).
- Compliance-flag alerts to drivers and per-account alert preferences (rest of B6).
- In-app chat with drivers.
- Coordinator offline mode.
- AI predictive ETAs (B7) and manager analytics (B8).
- Also deferred (SHOULD/COULD, not in v1): compliance checklist on mobile, filters, undo, driver quick replies, end-of-shift summary, alert sounds.

**Edge Cases**
- **Driver app offline:** the push isn't delivered within 60 s, so the tracker shows "Not delivered" and promotes Call driver instead of waiting.
- **Driver never acknowledges:** the 2-min warning fires; Resend restarts the timer; the Awaiting ack badge stays on Live Stops until it resolves.
- **Off-shift or unavailable driver:** disabled in the picker with the reason shown, so the change can't be sent to someone who won't see it.
- **Double reassignment:** a stop with a pending change warns before a second change is sent, so drivers don't get conflicting instructions.
- **Stale data:** a stale stop can still be reassigned, but the Stale flag stays visible so the coordinator decides knowing the status may be old (BUG-2072).
- **Safety / hallucination guard:** the dashboard never shows Delivered or Acknowledged unless the driver app reported it, never predicts acknowledgment, and never reassigns a stop without the coordinator tapping Send. A false "Acknowledged" would send a driver the wrong way with the coordinator believing otherwise, which is exactly the moment of misery.

**Decision Log**
1. **Compliance checklist on mobile demoted from Must to Should.** It's a big part of the 31 minutes (14.6 vs 3.0 min), but it doesn't address the moment of misery, and including it would overload 2 engineers in 4 weeks. B1a ships on desktop this cycle; mobile compliance comes with full B4 in Next.
2. **No in-app chat; Resend and Call driver instead.** Chat would rebuild WhatsApp inside the product and double the scope. The coordinator needs certainty that the change landed, not a conversation, and the acknowledgment trail gives that.

**Evals**
1. **Status accuracy (safety):** in 50 scripted runs covering acknowledged, offline and no-response drivers, 100% of Delivered and Acknowledged states match a driver-app event, with 0 false acknowledgments.
2. **Time-on-task:** in moderated tests with 5 pilot coordinators, median time from tapping a stop to Send is < 30 sec, and ≥ 4 of 5 finish without help.
3. **Safety trigger:** in 20 simulated no-acknowledgment cases, the no-ack warning fires in 100% of cases within 2 min ± 5 sec, and the offline state appears in 100% of undelivered cases within 60 sec ± 5 sec.

## Wireframes / prototype

**Prototype:** [04-roadmap/prototype.html](prototype.html), a single-file, high-fidelity prototype of the three PRD screens (Live Stops → Reassign Stop → Change Tracker).

It shows a coordinator rerouting a late stop from mobile in under 30 seconds and watching the driver push go from Sent to Delivered to Acknowledged. It also covers the 2-minute no-ack warning (Resend / Call driver) and the offline driver case that replace the WhatsApp repost.
