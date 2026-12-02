# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** Frontline driver
- **Primary metric:** In-app route completion rate: % of assigned routes drivers complete in the app without switching to a manual process.
- **Moment of misery:** Core actions can be hard to find; long Android stop lists can crash mid-route. Offline mode may not make stop lists available, leaving rural drivers without route information. Route reassignments can take 8–15 minutes to reach drivers, without a push notification. Completion takes multiple taps; proof-of-delivery uploads can fail silently on weak connections.
- **Guardrail:** Crash-free route completion rate — the percentage of started routes completed without the app crashing.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 1 | 2 | Fill-In | Later | Streamlines compliance, but doesn’t help drivers recover their next stop after connection loss. |
| B2 Smart Daily Report Auto-Fill | 1 | 4 | Time Sinker | Cut | Automates reporting, not route continuity; AI implementation and validation are hard to justify for this pilot. |
| B3 Shift Handoff Wizard | 1 | 2 | Fill-In | Later | Saves handoff time, but doesn’t address the driver’s route-access failure or primary metric. |
| B4 Mobile-First Coordinator Dashboard | 2 | 4 | Time Sinker | Cut | Benefits coordinators, but is broad and doesn’t ensure drivers can see the next stop offline. |
| B5 Step Progress Indicator | 1 | 1 | Fill-In | Next | Low effort, but showing workflow progress does not prevent route loss or app crashes. |
| B6 Driver Alert Notifications | 4 | 3 | Major Project | Now | Route-change alerts could reduce delays and help drivers act on current instructions; notifications alone won’t restore a route when offline or prevent crashes. |
| B7 Contextual AI ETA Display | 1 | 4 | Time Sinker | Cut | Predictive ETAs don’t address route availability or crash-free completion; current adoption is only 11%. |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut | Supports manager oversight, not the frontline driver’s ability to complete the route in-app. |
| B9 Compliance Audit Trail Export | 1 | 2 | Fill-In | Later | Helps with audits but has little direct impact on route completion reliability. |
| B10 In-App Coordinator Training | 1 | 2 | Fill-In | Later | Trains coordinators, while the specified failure is drivers losing route access. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B6 Driver Alert Notifications**, Route-change alerts could reduce delays and help drivers act on current instructions; notifications alone won’t restore a route when offline or prevent crashes.

### NEXT, GA Release (weeks 5-8)
- **B5 Step Progress Indicator**, Low effort, but showing workflow progress does not prevent route loss or app crashes.

### LATER, backlog
- **B1 One-Click Compliance Checklist**, Streamlines compliance, but doesn’t help drivers recover their next stop after connection loss.
- **B3 Shift Handoff Wizard**, Saves handoff time, but doesn’t address the driver’s route-access failure or primary metric.
- **B9 Compliance Audit Trail Export**, Helps with audits but has little direct impact on route completion reliability.
- **B10 In-App Coordinator Training**, Trains coordinators, while the specified failure is drivers losing route access.

### ✂ Cut List
- **B2 Smart Daily Report Auto-Fill**, Automates reporting, not route continuity; AI implementation and validation are hard to justify for this pilot.
- **B4 Mobile-First Coordinator Dashboard**, Benefits coordinators, but is broad and doesn’t ensure drivers can see the next stop offline.
- **B7 Contextual AI ETA Display**, Predictive ETAs don’t address route availability or crash-free completion; current adoption is only 11%.
- **B8 Fleet Analytics Manager View**, Supports manager oversight, not the frontline driver’s ability to complete the route in-app.
