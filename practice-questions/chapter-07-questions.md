## Chapter 7: CDUs, Manifolds, Rear-Door Heat Exchangers and Containment — Practice Questions

**Q1.** A data center operator is deploying GPU racks with direct-to-chip liquid cooling. The racks require isolation between the building's chilled water loop and the technology cooling loop that feeds the cold plates, along with pumping, filtration, and leak monitoring for that secondary loop. Which component provides this function?

A) Rear-door heat exchanger
B) Coolant Distribution Unit (CDU)
C) Computer Room Air Handler (CRAH)
D) Hot aisle containment panel

<details>
<summary>Answer</summary>

**Correct: B**

The CDU is the component that hydraulically and thermally isolates the facility water system (FWS) from the technology cooling system (TCS) loop, while providing pumps, heat exchangers, filtration, and leak/flow monitoring for the rack-facing loop.

**Why the others are wrong:**
- A rear-door heat exchanger cools exhaust air at the rack rear using facility or chilled water directly — it does not isolate/pump a secondary liquid loop for cold plates.
- A CRAH conditions room air using chilled water and has no role in a direct-to-chip liquid loop.
- Containment panels only separate hot and cold air streams; they have no cooling or pumping function.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** A facility uses rear-door heat exchangers (RDHx) on its GPU racks instead of direct-to-chip cooling. Which statement correctly describes how an RDHx removes heat?

A) It cools server exhaust air as it passes through a liquid-cooled coil mounted on the back of the rack before it enters the room
B) It attaches cold plates directly to the GPU and CPU die to conduct heat into a liquid loop
C) It submerges the entire server chassis in dielectric fluid
D) It uses compressed refrigerant pumped directly into the server chassis

<details>
<summary>Answer</summary>

**Correct: A**

RDHx units are air-to-liquid heat exchangers mounted on the rear of the rack; hot exhaust air from the servers passes through the coil and is cooled before re-entering the room, which captures the heat without touching components directly.

**Why the others are wrong:**
- That describes direct-to-chip cooling, a different approach with much higher heat-capture efficiency for high-TDP chips.
- That describes immersion cooling, not RDHx.
- RDHx uses chilled/facility water, not direct refrigerant injection into the chassis.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A design team must distribute liquid coolant from a single row-based CDU to twelve adjacent GPU racks. Which component is responsible for splitting the supply and return flow to each rack?

A) The facility water loop pump skid
B) A rear-door heat exchanger fan wall
C) The power distribution unit (PDU)
D) A horizontal and/or vertical manifold system with per-rack quick disconnects

<details>
<summary>Answer</summary>

**Correct: D**

Manifolds (often a horizontal manifold run along the row feeding vertical in-rack manifolds) split a single CDU's supply/return into multiple branch circuits, each terminating in quick-disconnect (QD) fittings at the rack or node level.

**Why the others are wrong:**
- The facility pump skid only moves water to the CDU, not to individual racks.
- RDHx fan walls condition air, they don't distribute liquid between racks.
- PDUs distribute electrical power, unrelated to coolant distribution.

</details>

---

**Q4.** A cluster planned for GB200 NVL72-class racks has an estimated per-rack thermal load in the 120-140 kW range, almost entirely from direct liquid-cooled compute trays. Which cooling approach is appropriate for this density?

A) Passive rear-door heat exchangers only
B) Direct-to-chip liquid cooling fed by rack or row-based CDUs
C) Standard hot/cold aisle air cooling with no liquid loop
D) Free air cooling with outside air economizers only

<details>
<summary>Answer</summary>

**Correct: B**

Rack densities above roughly 80-100 kW exceed what passive RDHx or air cooling can practically remove; direct-to-chip cold plates fed by in-rack or row CDUs are the standard approach for GB200 NVL72-class density.

**Why the others are wrong:**
- Passive RDHx units typically top out well below 120-140 kW per rack and cannot handle this density alone.
- Pure air cooling cannot remove heat at this density without extreme airflow that is impractical.
- Outside air economization alone cannot address concentrated high-density liquid-cooled compute loads.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q5.** An operations team is placing leak-detection sensors in a new liquid-cooled GPU row. Which set of locations reflects correct leak-sensor placement practice?

A) Only inside the CDU reservoir
B) Only at the facility chiller plant
C) Drip pans/under manifold connections, CDU basin, and raised-floor areas beneath quick-disconnect fittings
D) Only inside the GPU baseboard management controller (BMC) firmware

<details>
<summary>Answer</summary>

**Correct: C**

Leak sensors are placed at the most probable failure points: under manifold/QD connections, in CDU drip trays or basins, and on the floor beneath rack plumbing, so a leak is caught close to its source before it spreads.

**Why the others are wrong:**
- Monitoring only the CDU reservoir misses leaks at rack-level connections, the most common failure point.
- The chiller plant is far upstream of the technology loop and won't detect a rack-level leak in time.
- BMC firmware monitors electrical/thermal telemetry of the server, not physical coolant leaks.

</details>

---

**Q6.** A facility wants to avoid downtime if a single CDU fails. Which design pattern addresses this requirement?

A) Deploying CDUs in an N+1 or 2N redundant configuration so a failed unit can be isolated while others carry the load
B) Running all racks from a single CDU sized at exactly the row's peak load
C) Relying on rear-door heat exchangers as the sole backup to any CDU
D) Reducing GPU clock speeds whenever a CDU alarms

<details>
<summary>Answer</summary>

**Correct: A**

N+1 or 2N CDU redundancy allows a failed or serviced unit to be valved off while remaining units continue circulating coolant, avoiding a cooling outage and the compute shutdown that would follow.

**Why the others are wrong:**
- A single CDU at exactly peak load has no failover path and causes an outage on failure.
- RDHx is a different cooling technology, not a failover for a CDU-fed direct-to-chip loop.
- Throttling clocks is a reactive mitigation, not a redundancy design pattern, and doesn't prevent loss of cooling.

</details>

---

**Q7.** A new liquid-cooled GPU row is ready for commissioning. What is the correct sequence before ramping GPUs to full power?

A) Energize GPUs to full load first, then verify cooling is functioning under real thermal stress
B) Skip leak testing if the installation used factory-assembled manifolds
C) Establish and verify facility and technology cooling loops, confirm CDU operation and leak tests pass, then ramp power incrementally while monitoring temperatures
D) Power on racks and cooling simultaneously with no staged verification

<details>
<summary>Answer</summary>

**Correct: C**

Cooling must be validated (flow, pressure, leak tests, CDU setpoints) before significant electrical load is applied; power is then ramped in stages while thermal telemetry is monitored to avoid thermal runaway or damage from an undetected cooling fault.

**Why the others are wrong:**
- Applying full power before validating cooling risks thermal damage if the loop is not functioning correctly.
- Leak testing is required regardless of assembly method; factory fittings can still fail or be damaged in transit/installation.
- Simultaneous, unstaged power-up removes the ability to catch a cooling fault before it affects hardware.

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q8.** A facility still uses air cooling for networking and storage racks alongside direct-to-chip liquid-cooled GPU racks in the same room. Which practice improves efficiency for the air-cooled portion?

A) Eliminating all airflow management since liquid cooling handles the room
B) Running CRAH units at the lowest possible fan speed regardless of rack intake temperature
C) Implementing hot aisle/cold aisle containment to prevent hot exhaust air from mixing with cold supply air
D) Placing cold aisle doors permanently open to maximize airflow mixing

<details>
<summary>Answer</summary>

**Correct: C**

Hot/cold aisle containment physically separates hot exhaust from cold supply air even in mixed liquid/air environments, preventing recirculation and bypass air, which improves cooling efficiency and allows higher chilled water temperatures.

**Why the others are wrong:**
- Air-cooled equipment still needs managed airflow even when adjacent racks are liquid-cooled; room cooling is not purely passive.
- Fan speed should respond to actual rack intake temperature, not be fixed low regardless of load.
- Open containment doors cause hot/cold air mixing, reducing cooling efficiency, the opposite of the intended design.

</details>

---

