# Answer Key — Practice Test 1

**Q1. Correct: C**

A triggered shock or tilt indicator must be documented with evidence (photos) and reported to the manufacturer/carrier before further handling, preserving the ability to file a valid damage claim and avoiding further disturbance to potentially damaged internal components.

---

**Q2. Correct: D**

Standard integration sequence requires the rack to be mechanically secured and leveled first, followed by power distribution connection, then liquid cooling connections with leak verification, and finally cable management, all completed before any power-on or bring-up occurs.

---

**Q3. Correct: C**

A pressure/leak test on the manifold and CDU connection, confirming stable pressure over time, verifies the loop is sealed before it is connected to sensitive GPU tray cold plates, which is standard commissioning practice to protect hardware.

---

**Q4. Correct: D**

Bring-up should start by energizing upstream power distribution and confirming correct voltage and phase balance at the rack level, ensuring the power path is safe and correctly configured before individual GPU servers are powered on.

---

**Q5. Correct: A**

Acceptance testing confirms that the newly installed and commissioned system actually meets the contracted performance, power draw, and thermal specifications, providing the basis for formally accepting the system into production operations.

---

**Q6. Correct: A**

A proper handoff package includes commissioning test results, as-built documentation reflecting the actual installed configuration, and a clear record of any outstanding issues, giving operations the information needed to safely assume ownership of the system.

---

**Q7. Correct: B**

Pressure and leak testing the piping before it is connected to compute trays confirms the loop is sealed and sound, preventing a coolant leak from reaching live electronics once connections are made — a core commissioning safeguard in liquid-cooled AI factories.

---

**Q8. Correct: C**

Receiving procedures require inspecting for transit damage and reconciling contents against the order before the equipment is moved or installed, catching shortages or damage before it becomes a commissioning problem downstream.

---

**Q9. Correct: B**

Leaving service loops, properly securing cables to relieve strain, and respecting minimum bend radius protects conductors from damage and allows future rack moves or maintenance without re-pulling power whips.

---

**Q10. Correct: A**

2N means two fully independent, parallel power infrastructures (separate utility feeds, UPS, PDUs, and distribution), each sized to carry 100% of the critical load. This allows an entire path to be shut down for maintenance while the other path alone continues supporting full load with zero capacity loss.

---

**Q11. Correct: A**

Busway systems run high-current conductors overhead or underfloor along a row and support plug-in tap-off boxes at flexible intervals, making them ideal for distributing power to racks whose positions or counts may change — a common layout in GPU-dense AI factories.

---

**Q12. Correct: C**

The GB200 NVL72 rack-scale liquid-cooled system is designed around roughly 120kW per rack, reflecting the much higher power density of dense GPU accelerator systems compared to traditional CPU-based servers.

---

**Q13. Correct: D**

The core driver is compute density: GPU accelerators individually draw far more power than CPUs, and rack-scale AI systems pack dozens of them plus supporting NVLink/switch hardware into a single rack, multiplying total rack power draw well beyond traditional CPU-based servers.

---

**Q14. Correct: D**

The UPS contains batteries (or other short-term energy storage) that instantly take over the load the moment utility power is lost, bridging the gap until the generator starts and stabilizes, preventing any interruption to the IT load.

---

**Q15. Correct: C**

Utility substations and medium/high-voltage switchgear operate at voltages far above low-voltage rack and distribution equipment, posing severe arc-flash and electrocution risk. Work on this equipment is restricted to personnel with specialized high-voltage electrical safety training and authorization, outside general data center technician duties.

---

**Q16. Correct: C**

2N means the entire power chain is duplicated end-to-end with two fully independent, equally sized paths, so one path can be taken fully offline for maintenance while the other carries 100% of the load with zero shared components.

---

**Q17. Correct: A**

A busway (busbar trunking) is a prefabricated overhead or under-floor conductor system that runs along a row and allows tap-off boxes to feed multiple rack PDUs, reducing cabling complexity in high-density AI deployments.

---

**Q18. Correct: B**

At 80kW per rack, air cooling cannot remove heat fast enough; direct-to-chip (DTC) liquid cooling delivers coolant to cold plates on GPUs/CPUs via a CDU-managed technology cooling loop, which is the standard approach for AI-factory densities.

---

**Q19. Correct: A**

The CDU acts as the interface between the facility water system (FWS) and the technology cooling system (TCS), providing hydraulic isolation, filtration, and precise control of coolant supply temperature and flow to the rack-level cold plates.

---

**Q20. Correct: D**

Warm-water liquid cooling loops for cold plates commonly operate in roughly the 25-40°C supply range, which is warm enough to allow significant hours of free/economizer cooling (reducing chiller reliance) while still keeping GPU junction temperatures within safe limits.

---

**Q21. Correct: B**

RDHx is an air-assist liquid cooling method that mounts a liquid-cooled coil on the rear of the rack to capture hot exhaust air before it enters the room, whereas DTC cold plates make direct conductive contact with the chip/heat spreader to remove heat at the source, enabling much higher density support.

---

**Q22. Correct: D**

Dripless (dry-break) QD fittings rated for the coolant type and pressure, combined with verified alignment before engagement, minimize coolant spillage and prevent air from entering the loop, which is critical for maintaining system integrity and avoiding trapped air that degrades cooling performance.

---

**Q23. Correct: C**

Even in liquid-cooled racks, DTC cold plates typically only capture GPU/CPU die heat; components like VRMs, NICs, and power supplies still reject heat to air, so hot/cold aisle containment and properly sized air cooling remain necessary to manage this residual load.

---

**Q24. Correct: A**

The CDU acts as the isolation point and heat exchanger between the facility water loop and the technology cooling loop (TCL). It uses a plate heat exchanger to transfer heat from the secondary (technology) loop to the primary (facility) loop without mixing fluids, and it regulates flow, pressure, and supply temperature to protect sensitive IT hardware from facility water quality issues.

---

**Q25. Correct: D**

Direct-to-chip cold plates sit on top of GPUs/CPUs and transfer heat directly from the silicon into a liquid coolant loop, bypassing air entirely for the majority of heat load. This allows far greater heat removal density (often 70-100%+ of rack heat load captured directly) than RDHx, which still relies on air moving across server components before being captured at the rack's rear door.

---

**Q26. Correct: C**

Standard liquid-cooling leak response is to isolate the affected segment (valve-off or stop pump flow to that loop), contain the spill, and escalate to facility ops before further action — this limits damage while keeping unaffected equipment running.

---

**Q27. Correct: D**

PUE (total facility power divided by IT equipment power) is the standard efficiency metric tracked in power/thermal telemetry to show how much overhead cooling and power infrastructure consume relative to compute load.

---

**Q28. Correct: C**

Filters are a consumable monitored via differential pressure (or manufacturer-defined intervals); rising pressure drop indicates clogging and reduced airflow, signaling replacement is needed to maintain cooling performance.

---

**Q29. Correct: B**

Standard operations handbook practice is to verify an alarm against other telemetry (corroborating sensors, CDU/BMS data) before taking disruptive action, then escalate per the documented fault-response chain — avoiding both false-positive overreaction and dangerous inaction.

---

**Q30. Correct: B**

N+1 redundancy means the design includes one spare unit beyond the number (N) needed to meet the load, so a single pump failure or maintenance event doesn't interrupt cooling delivery.

---

**Q31. Correct: A**

Tier III is defined as 'concurrently maintainable' — redundant distribution paths allow planned maintenance without downtime, but it lacks full fault tolerance against simultaneous failures, which is reserved for Tier IV.

---

**Q32. Correct: A**

A confirmed leak alert requires immediate isolation of the affected loop to prevent coolant spread to electrical components, combined with escalation per the operations handbook. Normal thermal readings do not rule out an active leak that could worsen or reach live equipment, so proactive isolation and escalation take priority over waiting.

---

**Q33. Correct: D**

Missing lockout/tagout devices mean the isolation step has not been verified or completed. The technician must treat the circuit as energized, halt work, and escalate to authorized personnel responsible for applying and verifying LOTO — this is the core 'know your boundary and escalate' principle tested on the exam.

---

**Q34. Correct: B**

A leak at a liquid-cooling connection is outside an untrained technician's authorization. The correct action is to stop, not touch the fitting, and immediately notify the authorized mechanical/facilities team while following the documented leak-response and escalation procedure.

---

**Q35. Correct: A**

The arc flash boundary is the calculated distance from a potential arc source at which the incident energy level drops to the threshold (commonly 1.2 cal/cm²) that could cause a second-degree burn — inside this boundary, appropriate arc-rated PPE is required.

---

**Q36. Correct: B**

LOTO procedures require that only individuals specifically qualified and authorized under the facility's documented LOTO program for that equipment apply or remove lockout devices — this enforces role boundaries and prevents unauthorized energization or de-energization.

---

**Q37. Correct: C**

PPE selection for work near energized equipment must be based on the documented arc-flash risk assessment (incident energy analysis) specific to that equipment, which determines the required PPE category — this is a core safety compliance concept on the exam.

---

**Q38. Correct: B**

Because the circuit is shared between IT equipment and mechanical cooling infrastructure, cross-team impact must be identified and coordinated beforehand through a formal work permit involving both electrical and mechanical/cooling teams — this reflects the exam's emphasis on handoffs and communication across disciplines.

---

**Q39. Correct: A**

The technician's role boundary is inspection, not hands-on remediation of liquid cooling hardware. The correct action is to contain the hazard minimally (drip pan), avoid making it worse, and escalate immediately to personnel authorized and trained on the CDU/CDU loop so a proper response (isolation, leak assessment, electrical safety check near wetted equipment) happens under the right authorization.

---

**Q40. Correct: D**

AI factories are purpose-built facilities engineered around the extreme power density (often 10x+ traditional racks) and corresponding heat rejection demands of GPU-dense compute, which drives different power, cooling, and networking design decisions throughout the facility.

---

**Q41. Correct: C**

The GB200 NVL72 rack is commonly cited at roughly 120-132 kW per rack, illustrating the power density jump that AI factories must accommodate compared to legacy enterprise racks.

---

**Q42. Correct: A**

Beyond roughly 30-40 kW per rack, air cooling alone generally cannot economically remove heat; direct-to-chip liquid cooling with CDUs is the standard approach for high-density GPU racks in the 80kW+ range.

---

**Q43. Correct: B**

The CDU isolates and regulates the facility water loop from the technology (rack) coolant loop, controlling flow rate, pressure, and temperature to safely deliver cooling to GPU servers.

---

**Q44. Correct: B**

As clusters scale across racks, GPU-to-GPU communication across the fabric (InfiniBand/NVLink-based interconnects) becomes the primary bottleneck for distributed training efficiency, making high-bandwidth, low-latency networking essential.

---

**Q45. Correct: D**

PUE (total facility energy divided by IT equipment energy) is the standard industry metric for measuring how efficiently a data center's power and cooling infrastructure supports its IT load, and it's directly relevant to AI factory design decisions.

---

