# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Fleet Dispatcher, responsible for coordinating drivers and managing delivery operations in real time.
- **Goal , what this user is ultimately trying to achieve:** Ensure the right driver is executing the right work at the right time by making operational decisions that take effect immediately across the fleet.
- **Friction / moment of misery , the specific pain blocking their goal:** The dispatcher reassigns a route to respond to a real-time operational issue, but the change takes 8-15 minutes to reach the driver. During that delay, the driver continues following outdated instructions, forcing the dispatcher to switch to WhatsApp or phone calls to prevent mistakes.
- **Current workaround , the external tool or manual process they rely on (M2):** The external tools: 
WhatsApp, sends urgent route changes, reassignment instructions, and operational updates directly to drivers.. Phone Calls, Confirms drivers received changes, clarifies instructions, and resolves issues when route updates cannot be trusted. SMS/Text Messages, Provides backup communication when drivers are not responsive on WhatsApp or when immediate confirmation is needed.

The process: 
1. Reassign the route in the platform
The dispatcher updates the route or stop assignment within the dispatch system.
2. Open WhatsApp and contact the driver
Because the dispatcher does not trust the route update to arrive immediately, they switch to WhatsApp and send a message explaining the change.
3. Call or text the driver if no response is received
To ensure the driver sees the update quickly, the dispatcher often follows up with a phone call or SMS.
4. Wait for driver acknowledgment
The dispatcher confirms the driver has received, understood, and will act on the new instructions.
5. Monitor both systems
The dispatcher tracks the official route in the platform while also monitoring WhatsApp conversations and call outcomes to ensure the change is actually being executed.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must solve the risk of losing operational market leadership by addressing dispatchers’ need to act in seconds, not switch between tools to get work done.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For our enterprise customers, we will re-establish RouteLogic as the system operators rely on every minute of the day because our greatest competitive risk is not missing features, but becoming too complex to be the operational platform customers choose to run their business.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Yes, but only partially. The snapshot supports the idea that coordinators are surrounded by features they don’t use daily, but low daily adoption alone doesn’t prove those features burden them; some may be intended for other roles. The 42% daily adoption of Shift Scheduling among coordinators supports M2, suggesting a gap between the tools provided and those used in daily operations. It’s a signal of friction, not proof of its cause.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** Yes—the workflow data supports the M2 workaround. Route assignment takes 8.2 minutes versus a 4-minute benchmark, and only 48% proceed to log compliance checks. Completion falls to 31% for shift handoff and 18% for the daily report. These drop-offs and delays are consistent with a dispatcher abandoning RouteLogic’s workflow and switching to a faster manual channel, such as WhatsApp or a phone call.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** The clearest match is Coordinators × Compliance: 2.2/5—the lowest coordinator score, consistent with the workflow’s sharp drop-off at compliance checks. It supports broader friction, though it doesn’t directly measure route-update delays.

The urgency is clear: coordinator NPS fell 30 points, from +18 to −12, while manual-workaround time rose to 31 minutes a day. That reinforces M1’s warning that frontline friction is eroding trust and putting retention at risk.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** The dispatcher makes an urgent route change, but can't trust that the driver has received it, forcing them to leave the platform and manually chase the driver through WhatsApp or phone calls. "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system."
— Fleet Dispatcher, mid-size 3PL (UXR-02)
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** 69% of coordinators abandon the workflow after route assignment, and manual workarounds cost 31 minutes per day (up from about 9). These support the friction and bypass, but the files don’t directly measure how long urgent route changes take to reach drivers.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Fleet Dispatcher, responsible for coordinating drivers and managing delivery operations in real time. Ensure the right driver is executing the right work at the right time by making operational decisions that take effect immediately across the fleet.  The dispatcher reassigns a route to respond to a real-time operational issue, but the change takes 8-15 minutes to reach the driver. During that delay, the driver continues following outdated instructions, forcing the dispatcher to switch to WhatsApp or phone calls to prevent mistakes.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** This initiative removes the delay and uncertainty between a dispatcher changing a route and the driver receiving it, eliminating the need to chase updates through WhatsApp or phone.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Dispatchers make urgent route changes in RouteLogic and trust drivers will receive them promptly, rather than chasing them through WhatsApp or phone. More reliable in-platform operations should strengthen frontline adoption and customer confidence, supporting renewals and expansion while reducing churn risk.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** The share of route changes acknowledged by drivers in RouteLogic within 1 minute, without a follow-up call or WhatsApp message. Track it alongside median dispatch-to-driver acknowledgment time.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Enterprise renewal rate must not decline. Protect the value existing customers rely on—especially Manager Reporting CSAT, currently 4.5/5—while improving frontline workflows.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** Test for 4–6 weeks across at least 3 customer accounts and 500 route changes.

Scale: ≥90% of changes acknowledged in RouteLogic within 1 minute, with fewer manual follow-ups and no material drop in manager satisfaction.

Pivot: Acknowledgment improves but misses the 90% target, or workarounds persist.

Kill: No meaningful improvement after the pilot, or the change harms core operations.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on dispatcher feedback that route changes take 8–15 minutes to reach drivers, BUG-2044’s lack of change notifications, and evidence of workflow abandonment and 31 minutes lost daily to workarounds, I believe that making route changes promptly visible and acknowledged in RouteLogic for fleet dispatchers will reduce median dispatch-to-driver acknowledgment time by at least 90%, as measured against the pilot baseline. I will protect enterprise renewal rate and make a go/no-go decision after 4–6 weeks, using at least 500 route changes across 3 customer accounts.

