## Chapter 9: Electrical and Mechanical Hazards, PPE, and Knowing Your Boundary — Practice Questions

**Q1.** A data center technician is assigned to replace a failed PDU breaker. The breaker panel is confirmed de-energized, locks and tags are applied by the technician's own padlock, and a zero-energy check has not yet been performed. What is the correct NEXT step before touching any conductor?

A) Proceed with the breaker replacement since the panel is already locked and tagged
B) Verify absence of voltage using a rated meter at the actual point of work (try-test)
C) Remove the lock briefly to re-check panel labeling, then reapply it
D) Call the facilities manager to authorize work since locks are already in place

<details>
<summary>Answer</summary>

**Correct: B**

LOTO is not complete until a zero-energy verification (try-test) is performed at the actual point of work with a properly rated meter — lock/tag alone does not guarantee zero energy.

**Why the others are wrong:**
- Lock and tag only isolates the source; it does not confirm the circuit is actually de-energized at the work point
- Removing a lock mid-procedure breaks LOTO integrity and reintroduces hazard exposure
- Authorization was already granted when LOTO was applied; the missing step is verification, not re-authorization

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** While servicing a liquid-cooled AI server rack, a technician notices coolant leaking near an open electrical connection at the rear of the rack. What should the technician do FIRST?

A) Continue the repair quickly to stop the leak before it reaches the connection
B) De-energize and apply LOTO to the affected equipment, then escalate per the facility's electrical safety procedure
C) Use a dry cloth to wipe the coolant away while the equipment stays energized
D) Document the leak and finish the originally scheduled task first

<details>
<summary>Answer</summary>

**Correct: B**

Liquid near an energized electrical connection is an immediate electrical hazard; the correct response is to de-energize/isolate the equipment and escalate, not to work around the hazard.

**Why the others are wrong:**
- Working near the leak while energized risks shock or arc flash
- Wiping coolant near live connections without de-energizing is unsafe and does not address root hazard
- Delaying the hazard response to finish an unrelated task violates escalation priority for active hazards

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A junior operations technician is asked by a vendor engineer to open an electrical cabinet rated above the technician's authorized voltage boundary to 'just take a quick look.' What is the correct action?

A) Decline and escalate to a qualified/authorized person per the facility's work authorization policy
B) Open the cabinet briefly since it is only a visual inspection, not hands-on work
C) Open it only if the vendor engineer supervises in person
D) Perform the task since the vendor requested it and time is limited

<details>
<summary>Answer</summary>

**Correct: A**

Authorization boundaries exist regardless of task duration or who is requesting the work; any task outside one's authorized scope must be escalated to a qualified/authorized person.

**Why the others are wrong:**
- Opening an electrical cabinet above one's qualification, even briefly, is outside the authorization boundary
- Vendor supervision does not substitute for the technician's own authorization level
- Urgency or vendor pressure does not override authorization limits

</details>

---

**Q4.** Which PPE combination is BEST suited for a technician performing hands-on maintenance inside an energized electrical panel classified in a higher arc-flash risk category?

A) Standard cotton coveralls and safety glasses
B) Arc-rated clothing matched to the panel's incident energy category, face shield/hood, insulated gloves, and voltage-rated tools
C) Liquid-cooling leak-response gloves and goggles
D) A hard hat and steel-toe boots only

<details>
<summary>Answer</summary>

**Correct: B**

Arc-flash PPE must be selected to match the incident energy category of the task, including arc-rated clothing, face/head protection, insulated gloves, and voltage-rated tools.

**Why the others are wrong:**
- Cotton is not arc-rated and can ignite, worsening injury in an arc flash
- Leak-response gloves are designed for chemical/coolant exposure, not electrical arc protection
- Hard hat and boots alone do not address arc-flash thermal or shock hazards

</details>

---

**Q5.** A technician must handle a leaking dielectric coolant line on an immersion-cooling system (no exposed energized conductors involved). Which PPE is MOST appropriate?

A) Chemical-resistant gloves, safety goggles/face shield, and a fluid-resistant apron or coverall appropriate for the coolant
B) Full arc-flash rated suit and insulated voltage-rated gloves
C) Standard leather work gloves and a hard hat only
D) No PPE needed since dielectric coolant is non-conductive

<details>
<summary>Answer</summary>

**Correct: A**

A liquid-handling task without energized conductor exposure calls for chemical/fluid-exposure PPE matched to the coolant's safety data sheet, not electrical arc-flash PPE.

**Why the others are wrong:**
- Arc-flash PPE is unnecessary overkill for a non-electrical fluid task and does not protect against chemical exposure as well as proper fluid-handling PPE
- Leather gloves may not resist the specific coolant chemical and offer no eye/face protection
- Non-conductivity does not eliminate skin/eye irritation or slip hazards — PPE is still required per the SDS

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q6.** Before performing energized electrical work that cannot be de-energized (e.g., diagnostic testing), which document must be completed and approved?

A) An Energized Electrical Work Permit (EEWP) authorizing the specific task and required PPE
B) A general facility visitor badge request
C) A standard change-management ticket with no safety review
D) A verbal approval from any available coworker

<details>
<summary>Answer</summary>

**Correct: A**

Work on energized equipment that cannot be de-energized requires a formal Energized Electrical Work Permit documenting justification, hazard analysis, and required PPE/boundaries.

**Why the others are wrong:**
- A visitor badge has no relation to electrical work authorization
- A generic change ticket without safety review does not meet energized-work permit requirements
- Verbal approval from a non-qualified coworker does not satisfy formal permit and hazard-analysis requirements

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q7.** In a standard lockout/tagout sequence, which step occurs immediately AFTER applying locks and tags to isolation points?

A) Notify affected employees that work is complete
B) Release or control any stored/residual energy, then verify zero energy state
C) Remove the locks to test equipment function
D) Begin the maintenance task immediately

<details>
<summary>Answer</summary>

**Correct: B**

After lock/tag application, stored energy (capacitors, springs, pressure) must be released or controlled, followed by a zero-energy verification before any work begins.

**Why the others are wrong:**
- Notification of completion happens after the job, not right after lockout application
- Removing locks to test function defeats the purpose of LOTO and is done only at job completion with proper restoration steps
- Starting work before verifying zero energy skips a mandatory safety step

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q8.** What does the 'arc-flash boundary' represent in electrical safety terminology?

A) The maximum distance a tool can be stored from an electrical panel
B) The distance from an electrical hazard at which incident energy could cause a just-curable burn if an arc flash occurs, requiring PPE within that distance
C) The physical fence line around a data center's electrical substation
D) The minimum cable bend radius allowed near high-voltage equipment

<details>
<summary>Answer</summary>

**Correct: B**

The arc-flash boundary is the approach distance at which a person without proper PPE could receive a second-degree burn from an arc flash; within this boundary, arc-rated PPE is required.

**Why the others are wrong:**
- Tool storage distance is unrelated to arc-flash boundary definitions
- A substation fence line is a physical security boundary, not a calculated incident-energy boundary
- Cable bend radius is a mechanical/electrical installation spec, unrelated to personnel hazard boundaries

</details>

---

