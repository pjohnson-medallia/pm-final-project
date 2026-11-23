# Velocity: Future-State Dispatcher Journey

**Persona:** Mid-shift dispatcher at a mid-size 3PL
**Goal:** Get route changes to drivers in time for them to act on, and keep an accurate live picture of every stop.

```
 ONE SHIFT, ONE REROUTE ────────────────────────────────────────────────────────▶

   ① SPOT IT            ② REROUTE IT          ③ HAND IT OFF         ④ CLOSE THE LOOP
  ┌──────────────┐     ┌──────────────┐      ┌──────────────┐      ┌──────────────┐
  │ Live board   │ ──▶ │ One screen,  │ ──▶  │ Push to the  │ ──▶  │ Stop done,   │
  │ flags the    │     │ under 30 sec │      │ driver, seen │      │ board updates│
  │ disruption   │     │              │      │ in seconds   │      │ live         │
  └──────────────┘     └──────────────┘      └──────────────┘      └──────────────┘
   Feels: confident     Feels: in control     Feels: certain        Feels: caught up
   Replaces:            Replaces:             Replaces:             Replaces:
   "Can't trust         Menus inside          WhatsApp repost +     Rebuilding the
   the board"           menus                 15-minute wait        shift from chat
```

---

**1. Spot It**
- **User Action:** Glances at the live board → sees the disruption the moment it happens.
- **Internal State:** Trusts the board → stops double-checking with drivers over WhatsApp.
- **Pain Point Addressed:** Status reflects reality → no more 20–60 minute lag (BUG-2072, UXR-09).

**2. Reroute It**
- **User Action:** Drags stops to a new driver on one screen → done in under 30 seconds.
- **Internal State:** Feels in control → no hunting through menus mid-shift.
- **Pain Point Addressed:** Enterprise layers moved out of the way → core action is up front (BUG-2079, UXR-04).

**3. Hand It Off**
- **User Action:** Confirms the change → driver gets a push notification within seconds.
- **Internal State:** Sees "Driver acknowledged" → no need to repost in the group chat.
- **Pain Point Addressed:** Instant delivery and confirmation → replaces the 8–15 minute delay (BUG-2044, UXR-02).

**4. Close the Loop**
- **User Action:** Driver marks the stop delivered → the board updates live.
- **Internal State:** Ends the shift caught up → hands over straight from the platform.
- **Pain Point Addressed:** Platform becomes the record again → WhatsApp is no longer "the real system."

---

## 3 Competitive Advantages over the Manual Workaround

1. **Enter it once:** one entry replaces platform-plus-WhatsApp double entry, saving minutes on every reroute.
2. **Confirmed delivery:** a targeted push with acknowledgment replaces hoping the right driver read the group chat.
3. **One source of truth:** live data stays in the platform, which keeps reporting accurate and protects renewals.

---

## Gap to Flag

The value proposition is about simplification (moving enterprise layers out of the way), but the persona's sharpest pain is latency. Stage 3 only works if the 8–15 minute delay and missing push notification (BUG-2044) are fixed. Stage 1 only works if the 20–60 minute board lag (BUG-2072) is fixed. A one-screen reroute in under 30 seconds still leaves the driver going the wrong way for 15 minutes. Name speed of change delivery in the value proposition, or reviewers may point out the mismatch.
