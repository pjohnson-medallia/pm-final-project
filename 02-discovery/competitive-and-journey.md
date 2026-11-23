# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A fleet dispatcher at a mid-size 3PL who reassigns routes and tracks driver progress live during a shift.
- **Goal, what is this user ultimately trying to achieve?:** Get route changes to drivers in time for them to act on, and keep an accurate live picture of every stop.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system." (UXR-02). This matches BUG-2044 (Critical): 8–15 minutes for a change to reach the driver, with no push notification. The night-shift dispatcher has the same problem in reverse: "I can't trust the board" (UXR-09). That matches BUG-2072, where completed stops show as "in progress" for 20–60 minutes. With late updates in both directions, the platform can't serve as the live system, so WhatsApp takes its place.
- **External tools, the outside platforms or tools the user is forced to use:** Whatsapp, text, phone
- **The process, the 3 to 5 manual steps the user takes to get the job done:**
  1. Reassign the route in the platform. The platform is still the official record, so the change is made there first (UXR-02: "I reassign a route…").
  2. Post the same change in the WhatsApp group (UXR-02). The app takes 8–15 minutes to deliver it and sends no push notification (BUG-2044), so WhatsApp is the only way to reach the driver in time.
  3. Wait for the driver to acknowledge it in WhatsApp (inferred). The platform gives no sign of whether the driver has seen the change, so confirmation has to come from the chat.
  4. Field incoming driver texts about completed deliveries (UXR-01). Drivers text rather than take three taps (BUG-2055), so delivery confirmations come to the dispatcher's phone instead of the platform.
  5. Mentally reconcile the board with the messages (inferred from UXR-09). The dashboard shows delivered stops as "in progress" for 20–60 minutes (BUG-2072), so the dispatcher keeps the real picture in their head or in the chat history.
  6. Take phone calls when the app crashes (UXR-03, BUG-2031) and read remaining stops to the driver.
- **Core frustration, the exact moment the process feels most “broken”:** The core frustration: the moment right after the dispatcher reassigns a route.

  The dispatcher makes the change in the platform, and nothing visible happens. There's no push notification to the driver (BUG-2044), and the platform shows no sign that the driver has received it. The dispatcher knows the change will take 8–15 minutes to arrive, so the driver is still heading toward the old stops. They either reach for WhatsApp to send the change again, or they wait and watch it fail:

  > "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way." (UXR-02)

  **Why this is the moment that feels most broken**

  - The platform fails at the one job the dispatcher opened it for. Reassigning a route is the core action of live dispatch. The dispatcher does everything right, and the product still doesn't deliver the change in time.
  - The dispatcher can see the failure but can't fix it inside the platform. They know the driver is going the wrong way and have no way to speed the change up or confirm it arrived. That helplessness is what pushes them out to WhatsApp.
  - Every other step in the workaround follows from it. Entering the change twice, waiting for acknowledgment in the chat, and reconciling the board all exist because this one moment broke trust. The night-shift problem ("I can't trust the board," UXR-09) is the same failure in reverse: updates from drivers also arrive too late.
  - The cost is concrete. The driver drives the wrong way, which wastes time and fuel and can mean late deliveries, all caused by a delay the dispatcher could see coming.

  As a one-line Moment of Misery: A dispatcher reassigns a route, gets no confirmation, and knows the driver will spend the next 10–15 minutes driving the wrong way, so they reach for WhatsApp instead of trusting their own platform.
- **The evidence, a specific quote or behavior from the research that proves this:** "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way." (UXR-02)
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/pjohnson-medallia/pm-final-project/blob/main/02-discovery/dispatcher-future-state-journey.md
