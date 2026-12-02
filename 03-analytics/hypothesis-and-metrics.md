# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Frontline driver
- **Goal , what this user is ultimately trying to achieve:** Complete the route and keep delivery information accurate, including when connectivity is weak.
- **Friction / moment of misery , the specific pain blocking their goal:**
1. Core actions can be hard to find; long Android stop lists can crash mid-route.
2. Offline mode may not make stop lists available, leaving rural drivers without route information.
3. Route reassignments can take 8–15 minutes to reach drivers, without a push notification.
4. Completion takes multiple taps; proof-of-delivery uploads can fail silently on weak connections.
- **Current workaround , the external tool or manual process they rely on (M2):** Paper manifests, dispatcher calls, and messaging groups (whatsapp)
- **Problem Hook , your one-sentence framing of the business crisis (M1):** When routes are lost mid-run or dispatch changes take 8–15 minutes to reach drivers, frontline teams can’t rely on RouteLogic Velocity as their live source of truth. They fall back to paper, calls, and messaging to keep deliveries moving—adding operational risk and putting adoption and enterprise renewals at risk.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** RouteLogic Velocity will help frontline drivers complete routes with dependable, up-to-date information—even when connectivity is weak—so they can spend less time relying on paper, calls, and messaging to keep deliveries moving.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** No, the moment of misery is more related to the live dispatch board not working well for drivers.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** No, the driver avoid the app because it is unreliable and can crash or go offline.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** For the driver, the scheduling is one of the weakest point and needs to be addressed and is causing the 3.4x increase of avg daily time lost (manual workarounds)

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** 1. Core actions can be hard to find; long Android stop lists can crash mid-route.
2. Offline mode may not make stop lists available, leaving rural drivers without route information.
3. Route reassignments can take 8–15 minutes to reach drivers, without a push notification.
4. Completion takes multiple taps; proof-of-delivery uploads can fail silently on weak connections.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Avg daily time lost (manual workarounds) + Scheduling
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Roal: Driver
Goal: Complete the route and keep delivery information accurate, including when connectivity is weak.
Friction: App is not reliable due to crash for long route, offline connectivity issue, long route update, and task completion failure
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** App reliability for drivers to ensure route and action update on-time and instantly.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Increase of efficiency with less time lost with workaround.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** In-app route completion rate: % of assigned routes drivers complete in the app without switching to a manual process.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Crash-free route completion rate — the percentage of started routes completed without the app crashing.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** 12-week pilot before deciding to scale, pivot, or stop. 

Before launch: Capture a 2-week baseline for route crashes, offline route access, dispatch-update delays, and existing-customer renewals.

During the pilot: Test with representative drivers and routes, including Android devices, long stop lists, and weak-connectivity areas.

Minimum evidence to decide: At least 4 weeks of pilot data and enough completed routes to cover those conditions. If those conditions haven’t been tested, extend the pilot rather than treating missing evidence as success.

Scale if route-loss incidents and update delays improve against baseline, drivers use the app rather than manual backups more often, and renewal rate does not decline.

Pivot if the pilot is used but route loss, delayed updates, or manual workarounds persist.

Stop or pause if the changes worsen route completion or reliability, or renewal rate declines—and investigate before expanding.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on user-reported route crashes, unavailable offline stop lists, delayed dispatch updates, and difficult delivery completion—alongside the data snapshot’s reported 3.4× increase in average daily time lost to manual workarounds and weak scheduling CSAT—I believe that improving route reliability and timely updates for frontline drivers will reduce reliance on manual workarounds and improve scheduling CSAT, as measured by a 2x increase in scheduling CSAT. I will protect existing-customer renewal rate and make a go/no-go decision after a 12-week pilot, using the agreed baseline and pilot evidence
