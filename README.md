# CurbCue — Milestone 5 High-Fidelity Prototype

**CSCI 4800A Human-Computer Interaction · Fall 2026**
Team: Noah Madelil, Arthur Pacheco, Logan Clark, Aaryan Patel, Vihaan Kesharwani

CurbCue is a concept for accessible pickups in driverless rideshare vehicles. The rider and the car agree on the same physical meeting point (a named entrance and curb), the rider can identify the right car using more than one cue, boarding happens at the rider's pace, and the rider can recover when a curb is blocked without restarting the booking.

## Prototype link

**Live prototype:** https://exearthur.github.io/curbcue-prototype/
**Source file:** [`index.html`](index.html) in this repository

The prototype opens in any web browser with no sign-in, download, or access request.

## Tool and how it runs

- **Built with:** HTML, CSS, and JavaScript in a single self-contained file. All images, fonts, and icons are embedded, so there are no external files or dependencies.
- **Runs in:** any current desktop or mobile browser (Chrome, Safari, Firefox, Edge).
- **To run locally:** download the `.html` file and double-click it. Nothing needs to be installed.
- **Target platform:** iPhone (390 × 844 pt screen).

## How to use it

On a laptop or desktop, the page has three columns:

- **Left:** a short project overview and **"Jump to a moment"** links that go straight to the start of each task flow.
- **Center:** the interactive iPhone screen. **Tap the buttons inside the phone** to move through the app the way a rider would. Use **Back** in the app header to go back a screen.
- **Right:** design notes explaining what the current screen is doing. (Hidden on narrower windows.)

Below the phone, **Start over** resets the walkthrough and **Next screen** steps through all 15 screens in order.

On a phone (screen narrower than 700px), the prototype fills the whole screen like a native app.

## Task flows

| # | Task flow | Screens | Start from |
|---|---|---|---|
| 1 | **Confirm where we'll meet.** Choose a reachable entrance, review it, and confirm that the car is using the same point. | Home → Choose entrance → Review → Confirmed | "Plan the meeting point" |
| 2 | **Find my car.** Follow the car's approach, identify it by roof code, plate, landmark, and an optional light or sound cue. | Approaching → Find your car → Vehicle cue | "Recognize the vehicle" |
| 3 | **Load up and go.** Board at your own pace, then complete start checks before the car moves. | Boarding → Ready to leave → On the way → Arrival → End | "I found the car" on the Find screen |
| 4 | **The pickup plan falls apart.** Report a blocked curb, switch to another entrance, and confirm the new point without starting over. | Blocked curb → New meeting point → New point confirmed → Find your car | "Recover from a blocked curb" |

The **Get help at the curb** option (Boarding screen) and **Contact support** (Blocked curb screen) open a support sheet with message and call options.

## Changes from the lo-fi prototype (Milestone 4)

| Pilot finding (severity) | Change in this prototype |
|---|---|
| T4: "Report a pickup problem" looked like fine print (3) | Replaced with full-width cards marked with a "!" icon ("Pickup point blocked?" / "Something is wrong?") on the approach and Find screens. |
| T3: a 02:30 countdown contradicted "car stays parked" (3) | Countdown removed. Boarding says "There is no automatic countdown," and the car stays stopped until the rider taps **Start ride**. |
| T2: "Play my vehicle cue" implied sound only (2) | Find screen shows separate **Flash roof light** and **Sound cue** buttons, with the selected cue highlighted. |

We also raised the smallest text sizes and darkened gray text to meet a 4.5:1 contrast ratio, since our riders include people with low vision.

## Limitations

- **Simulated data.** The trip, locations (North Hall, Five Points), vehicle 27B, plate, and walking times are hard-coded examples. There is no live ride, map, Waymo connection, or backend.
- **Simulated support.** Message and call support show a confirmation message only. Nothing is sent or called.
- **Sound cue.** Plays a short tone through the device speaker. It needs the volume on and may be silent on some phones in silent mode.
- **Fixed recovery scenario.** The blocked-curb flow always blocks the currently selected entrance and offers the other one. Only two entrances exist.
- **Illustrative images.** Photos of the curb and vehicle are illustrative, not real locations or vehicles.
- **Accessibility not fully validated.** The prototype has not been tested with VoiceOver or other screen readers, and the accessibility features shown (shared meeting point, light and sound cues, boarding without time pressure) would need real-world testing with riders.
