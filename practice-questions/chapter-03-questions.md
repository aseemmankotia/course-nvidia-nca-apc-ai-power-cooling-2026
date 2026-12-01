## Chapter 3: Integration, Commissioning and Handoff to Operations — Practice Questions

**Q1.** A data center team has just connected the quick-disconnect (QD) fittings on a new GPU rack's liquid-cooling manifold. Before introducing facility coolant into the loop, what should be done FIRST?

A) Power on the GPUs to verify thermal sensors respond
B) Fill the loop directly with coolant and visually inspect for drips over 24 hours
C) Torque all QD fittings to the maximum rated spec and skip pressure testing to save time
D) Pressurize the loop with an inert gas (e.g., dry nitrogen) and perform a leak-decay test

<details>
<summary>Answer</summary>

**Correct: D**

A dry pressure/leak-decay test with inert gas confirms joint and fitting integrity before any coolant (or power) is introduced, preventing coolant exposure to electronics if a leak exists.

**Why the others are wrong:**
- Powering GPUs before verifying the cooling loop is sealed risks thermal failure or coolant contact with live electronics
- Filling directly with coolant before a dry test means any leak introduces liquid into the rack instead of harmless gas
- Skipping pressure testing is a commissioning shortcut that violates acceptance gate requirements

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** A technician needs to connect a power whip from an overhead busway plug-in unit to a new rack PDU. What is the correct safety sequence?

A) De-energize (lock out/tag out) the busway tap-off box, make all whip connections, then re-energize and verify voltage
B) Connect the whip to the PDU first, then energize the busway tap-off box
C) Leave the busway live since plug-in units are designed for hot connection
D) Energize the whip at the PDU end first to test continuity, then connect to the busway

<details>
<summary>Answer</summary>

**Correct: A**

Standard electrical safety and commissioning practice requires LOTO on the busway tap-off, completion of the whip connection, then controlled re-energization with voltage/phase verification.

**Why the others are wrong:**
- Connecting to the PDU before the busway is isolated risks energizing an incomplete circuit
- Some plug-in units are rated for hot-tap, but exam standard practice for commissioning still requires de-energized connection and verification
- Testing continuity on an energized whip before full connection is a shock/arc-flash hazard

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** Which acceptance test is performed at the customer's data center, validating that fully integrated power, cooling, networking, and compute subsystems operate together under simulated production load before operations handoff?

A) Factory Acceptance Test (FAT)
B) Burn-in test
C) Unit functional test
D) Integrated Systems Test (IST)

<details>
<summary>Answer</summary>

**Correct: D**

IST validates the complete, interconnected system (power, cooling, network, compute) on-site under representative load as the final acceptance gate before handoff to operations.

**Why the others are wrong:**
- FAT occurs at the factory/vendor site before shipment, not on integrated on-site systems
- Burn-in is a duration-based stress/soak test, typically run as part of or after IST, not the integration validation itself
- Unit functional tests validate individual components in isolation, not the integrated system

</details>

---

**Q4.** During bring-up of a new AI cluster row, which power-on sequence is correct?

A) Compute nodes, network switches, cooling, facility power
B) Facility power, cooling infrastructure, network fabric, compute nodes
C) Network fabric, compute nodes, facility power, cooling infrastructure
D) All subsystems simultaneously to minimize downtime

<details>
<summary>Answer</summary>

**Correct: B**

Bring-up proceeds from facility-level dependencies inward: facility power must be stable first, cooling must be running before heat-generating loads are applied, then network fabric, then compute — each stage validated before the next.

**Why the others are wrong:**
- Powering compute before cooling risks thermal damage or shutdown under load
- Network and compute cannot be validated without stable upstream power and cooling
- Simultaneous power-on bypasses staged validation gates and risks inrush/overload events

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q5.** After the Integrated Systems Test, several minor items remain — a mislabeled cable, a loose cosmetic panel, and one non-critical alarm threshold misconfigured. What is the correct commissioning action?

A) Fail the entire acceptance and restart commissioning from the beginning
B) Log the items on a punch list, resolve them, and obtain sign-off before final handoff
C) Ignore them since they are non-critical and proceed directly to operations handoff
D) Hand off to operations immediately and let the operations team fix them ad hoc

<details>
<summary>Answer</summary>

**Correct: B**

A punch list formally tracks outstanding deficiencies found during acceptance testing; items must be resolved (or formally waived) and verified before final sign-off and handoff, even if non-critical.

**Why the others are wrong:**
- Restarting commissioning entirely is unnecessary for minor deficiencies
- Ignoring punch-list items breaks the formal acceptance gate process required before handoff
- Deferring fixes to operations without documentation undermines the handoff process and accountability

</details>

---

**Q6.** Which of the following BEST describes the purpose of cable management standards (bend radius, labeling, routing separation) applied during installation?

A) They are purely cosmetic requirements with no operational impact
B) They ensure signal integrity, airflow, and serviceability, and prevent damage from excessive bending or improper power/data separation
C) They are only required for fiber optic cabling, not copper
D) They are optional recommendations not evaluated during commissioning

<details>
<summary>Answer</summary>

**Correct: B**

Proper bend radius prevents signal loss or fiber damage, correct routing preserves airflow and cold-aisle containment, and power/data separation prevents electromagnetic interference — all verified during installation inspection.

**Why the others are wrong:**
- Cable management directly affects signal integrity and airflow, not just appearance
- Bend radius and separation rules apply to copper and power cabling as well as fiber
- Cable management compliance is typically checked as part of the installation inspection/punch-list process

</details>

---

**Q7.** A rack of GPU servers uses dripless quick-disconnect (QD) fittings on the liquid-cooling manifold. What is the primary benefit of this fitting type during installation and maintenance?

A) They permanently bond the hose to the manifold, preventing any future disconnection
B) They eliminate the need for any leak testing after connection
C) They are only used for air-cooling, not liquid-cooling systems
D) They allow connection/disconnection with minimal coolant spillage, reducing risk to adjacent electronics during service

<details>
<summary>Answer</summary>

**Correct: D**

Dripless QD fittings seal both sides automatically on disconnect, minimizing coolant loss and contamination risk when servicing or swapping liquid-cooled trays — critical in live data center environments.

**Why the others are wrong:**
- QDs are designed for repeated connect/disconnect cycles, not permanent bonding
- Leak testing is still required after any connection is made or broken, regardless of fitting type
- QD fittings are specifically a liquid-cooling component, not used in air-cooling

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q8.** What does a formal 'handoff to operations' in a data center commissioning process require?

A) Completed acceptance testing, resolved/waived punch-list items, and delivery of documentation (as-builts, test records, runbooks) with formal sign-off
B) Verbal confirmation from the installation team that the room 'looks ready'
C) Only the completion of the power-on sequence
D) Operations team begins managing the site informally without documentation while remaining issues are resolved later

<details>
<summary>Answer</summary>

**Correct: A**

Formal handoff requires a documented, signed acceptance package — completed tests, resolved deficiencies, and operational documentation — establishing accountability transfer from installation/commissioning to operations.

**Why the others are wrong:**
- Verbal confirmation provides no auditable record and does not satisfy acceptance gates
- Power-on alone does not validate system performance or document resolution of defects
- Informal transfer without documentation creates operational risk and is not a valid commissioning gate

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

