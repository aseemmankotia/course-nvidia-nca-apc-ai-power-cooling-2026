## Chapter 8: Monitoring, Maintenance and Leak Response — Practice Questions

**Q1.** A liquid-cooled GPU rack's leak detection rope sensor at the base of the cabinet triggers an alarm on the DCIM dashboard. The on-site operator holds an NCA-APC-level role (no hands-on repair authorization). What is the CORRECT first action?

A) Open the rack door and visually locate the leak source before doing anything else
B) Ignore the alarm until a second sensor confirms it, to avoid a false-positive shutdown
C) Immediately isolate the affected CDU loop using the emergency shutoff valve if trained to do so, then escalate to the certified liquid cooling technician per the incident procedure
D) Power cycle the rack PDU to reset the sensor and clear the alert

<details>
<summary>Answer</summary>

**Correct: C**

The operator's defined scope is safe isolation (if within their authorized procedure) plus escalation — not diagnosis or repair. Leak events require fast containment to prevent equipment damage, followed by handoff to qualified personnel.

**Why the others are wrong:**
- Opening the rack and visually inspecting delays containment and may expose the operator to electrical/fluid hazards outside their role scope
- Waiting for a second confirming sensor risks coolant damage to GPUs/electronics — leak alarms are treated as real until proven otherwise
- Power cycling the PDU does not address the leak and could worsen electrical risk near fluid

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** A monitoring dashboard shows GPU inlet coolant temperature trending upward over several hours with no corresponding rise in rack power draw. According to the fault-awareness-versus-repair principle tested on the exam, what should the operator do?

A) Flag the anomaly as a potential flow/CDU issue and escalate to facilities/thermal engineering, without attempting physical correction
B) Re-seat the coolant manifold quick-disconnects to try to fix the flow restriction
C) Drain and refill the coolant loop to see if the problem resolves
D) Disregard it since power draw hasn't changed, meaning the workload is unaffected

<details>
<summary>Answer</summary>

**Correct: A**

An operator's job is pattern recognition and escalation, not physical remediation of cooling infrastructure. A temperature rise without power rise suggests reduced flow/CDU efficiency — a facilities-level fault.

**Why the others are wrong:**
- Re-seating connectors is hands-on repair work outside the certified operator's authorized scope
- Draining/refilling the loop is a qualified-technician task with safety and warranty implications
- Ignoring the trend risks thermal throttling or hardware damage before power draw changes

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A data center is being designed for AI training workloads requiring no more than approximately 1.6 hours of unplanned downtime per year. Which Uptime Institute tier classification should the facility target?

A) Tier I
B) Tier II
C) Tier III
D) Tier IV

<details>
<summary>Answer</summary>

**Correct: C**

Tier III facilities (concurrently maintainable, N+1 redundancy) are rated at 99.982% availability, equating to approximately 1.6 hours of downtime per year.

**Why the others are wrong:**
- Tier I (99.671%) allows roughly 28.8 hours of downtime per year — far more than required
- Tier II (99.741%) allows roughly 22 hours of downtime per year — still too much
- Tier IV (99.995%, ~26 minutes/year) exceeds the stated requirement and implies 2N fault-tolerant infrastructure, which is a higher tier than needed

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** Which role is appropriate for replacing a clogged particulate filter in a rack-level CDU (Coolant Distribution Unit), according to standard operations handbook practice tested by NCA-APC?

A) A certified liquid-cooling maintenance technician, following the vendor's documented procedure
B) The GPU operator, as part of routine daily checks
C) Any data center staff member available at the time
D) The software/NOC monitoring team remotely via the DCIM dashboard

<details>
<summary>Answer</summary>

**Correct: A**

Consumable replacement in liquid cooling loops (filters, coolant, O-rings) is a hands-on maintenance task requiring vendor-specific training and certification — outside the awareness-level operator scope.

**Why the others are wrong:**
- Operators are trained to be aware of consumable status, not to perform the physical replacement
- Unqualified staff risk improper sealing, contamination, or safety incidents
- DCIM monitoring is software-based and cannot perform a physical filter swap

</details>

---

**Q5.** Which telemetry signal provides the EARLIEST indication of a developing leak in a direct-to-chip liquid cooling loop, before visible fluid appears?

A) Rack-level power consumption (kW)
B) GPU core utilization percentage
C) Pressure differential / flow rate deviation across the cooling loop
D) Ambient room humidity reading from the CRAC unit

<details>
<summary>Answer</summary>

**Correct: C**

A drop in flow rate or an abnormal pressure differential indicates fluid loss or blockage before a drip sensor physically detects pooled coolant, making it the earliest warning telemetry point.

**Why the others are wrong:**
- Power consumption reflects compute load, not cooling loop integrity
- GPU utilization is a workload metric unrelated to coolant leaks
- Ambient humidity changes lag behind an internal loop leak and are a secondary/confirming signal, not the earliest one

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q6.** An NCA-APC-certified operator notices a thermal alert and a moisture sensor alert fire simultaneously on two adjacent racks. The operator is not authorized to perform physical repairs. What is the correct escalation sequence?

A) Investigate and resolve both alerts personally since they are time-critical
B) Wait for the next scheduled maintenance window to report the issue
C) Acknowledge the alerts in the DCIM system, follow the documented leak/thermal incident procedure to isolate if authorized, and escalate to the on-call facilities/cooling engineer immediately
D) Shut down the entire data hall to be safe

<details>
<summary>Answer</summary>

**Correct: C**

Correct operator behavior combines acknowledgment, authorized containment steps only, and immediate escalation through the defined fault path — balancing safety with role boundaries.

**Why the others are wrong:**
- Personally resolving the issue exceeds the operator's authorized scope and certification level
- Waiting for a scheduled window ignores the urgency of combined thermal/leak alerts, risking equipment damage
- A full data hall shutdown is disproportionate and not part of the standard escalation procedure for a two-rack event

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q7.** What is the primary purpose of a power and thermal telemetry dashboard in GPU data center operations, as emphasized in the Operations and Maintenance Awareness domain?

A) To allow operators to remotely reconfigure GPU firmware settings
B) To replace the need for any physical maintenance technicians
C) To provide real-time visibility into power draw, temperature, and cooling metrics so operators can detect anomalies and escalate faults early
D) To calculate billing costs for cloud customers

<details>
<summary>Answer</summary>

**Correct: C**

Telemetry dashboards exist for monitoring and early anomaly/fault detection, enabling timely escalation — the core awareness-level responsibility.

**Why the others are wrong:**
- Firmware reconfiguration is a hands-on engineering task, not a dashboard monitoring function
- Dashboards support, but do not eliminate, the need for qualified technicians
- Billing is a business function unrelated to the operations/maintenance telemetry domain

</details>

---

**Q8.** A facility uses a routine maintenance schedule for its liquid cooling infrastructure. Which statement BEST reflects proper awareness-level understanding of this schedule for an NCA-APC operator?

A) The operator should perform all scheduled maintenance tasks independently to reduce vendor costs
B) Routine maintenance schedules are the sole responsibility of software monitoring tools and require no human awareness
C) Maintenance schedules only apply to air-cooled systems, not liquid cooling
D) The operator should know what maintenance is scheduled and when, verify it was completed via logs/dashboards, and report discrepancies — without performing the maintenance itself

<details>
<summary>Answer</summary>

**Correct: D**

Operations awareness means knowing the maintenance cadence and verifying/reporting status, consistent with the hands-off, escalation-focused operator role.

**Why the others are wrong:**
- Performing maintenance independently contradicts the fault-awareness-vs-hands-on-repair boundary tested on the exam
- Software tools log data but cannot replace human verification and reporting responsibility
- Liquid cooling systems require equally, if not more, rigorous maintenance schedules than air cooling (e.g., filters, coolant quality, CDU pumps)

</details>

---

