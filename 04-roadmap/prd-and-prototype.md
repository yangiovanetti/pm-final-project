# Driver Alert Notifications, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Frontline Driver

## 1. The Big Picture
- **Vision:** To reduce missed route changes for frontline drivers by delivering timely, actionable alerts that open the latest route in RouteLogic Velocity.
- **Press release:** Today, RouteLogic Velocity introduced a Driver Alert Notifications pilot for three customer accounts. When dispatch changes a driver’s route, the driver receives an alert and can open the current route in the app—making it easier to act on updates without relying on calls or messaging.
- **Success metric:** In-app route completion rate: percentage of assigned routes completed in RouteLogic Velocity without switching to a manual process.
- **Guardrail:** Crash-free route completion rate: percentage of started routes completed without the app crashing. It must not decline from the pre-pilot baseline.

## 2. The Details
### User stories
- As a frontline driver, I want to be alerted when dispatch changes my route so that I can act on current instructions.
- As a frontline driver, I want to open the latest route from the alert so that I don’t follow outdated directions.
### Screens to build
- Entry — Assigned Route: Show the driver’s route and any new route-change alert.
- Core — Route Change Alert: Show that the route changed and when.
- Confirmation — Updated Route: Open the latest route and confirm it is current.
### Functional requirements
- The system must:
- Show a route-change alert when dispatch publishes a change to the driver’s assigned route.
- Show the route-change timestamp in the alert.
- Show no sensitive stop details in the lock-screen alert.
- Open the affected route when the driver taps the alert.
- Display the latest route version when an alert has been superseded.
- Record alert-sent and alert-opened events in the prototype.
- Display a clear offline state; do not imply an alert was delivered while the driver was offline.
### Smart behaviors (Situation → Outcome)
- If dispatch publishes a route change → show an alert for the assigned driver.
- If the driver taps the alert → open the latest version of the route.
- If the alert is superseded by a newer change → show the current route, not stale instructions.
- If the driver is offline → show that alert delivery is unavailable; do not imply the route is updated.
### Technical constraints
- Prototype only: React useState with mock driver, route, and alert data; simulate route changes in the interface.
- No external API calls, database, backend, live push service, or dispatch-system integration.
- Do not claim offline route access or guaranteed alert delivery; those are outside this prototype’s scope.

## 3. The Logistics
### Features out
- One-Click Compliance Checklist
- Shift Handoff Wizard
- Compliance Audit Trail Export
- In-App Coordinator Training
- Smart Daily Report Auto-Fill
- Contextual AI ETA Display
- Mobile-First Coordinator Dashboard
- Fleet Analytics Manager View
- Login, settings, and alert history
### Edge cases & safety guard
- No route change: Show “No route updates”; don’t create an alert.
- Superseded alert: Open the latest route; never present an outdated route as current.
- Driver offline: Indicate that alert delivery or route freshness cannot be confirmed.
- Missing or invalid route data: Show an error; never invent stops, changes, or timestamps.
### Decision log
- imulated alerts, not live push or dispatch integrations → keeps the prototype focused on the three-screen driver flow.
- Latest-route view, not alert history or settings → focuses on helping drivers act on the current route.
### Evals
- Situation match: ≥90% of test scenarios show the correct driver, route, and update.
- Time-on-task: ≥90% of test drivers open the latest route within 10 seconds of tapping an alert.
- Safety: 100% of offline and superseded-alert tests avoid presenting unconfirmed or outdated information as current.

## MoSCoW scope
- **Must:** Driver Alert Notifications
- **Should:** Step Progress Indicator
- **Could:** ·
- **Won't (now):** One-Click Compliance Checklist; Shift Handoff Wizard; Compliance Audit Trail Export; In-App Coordinator Training; Smart Daily Report Auto-Fill; Contextual AI ETA Display; Mobile-First Coordinator Dashboard; Fleet Analytics Manager View

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
