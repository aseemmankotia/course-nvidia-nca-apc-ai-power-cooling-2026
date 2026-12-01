# Answer Key — Practice Test 2

**Q1. Correct: B**

Isolating and pressure-testing the facility-side loop before coupling to compute trays confirms field connections and workmanship are leak-free without risking GPU hardware if a leak is found.

---

**Q2. Correct: D**

A tripped shock/tilt indicator signals potential internal damage not visible externally; standard practice is to quarantine the unit and engage the vendor for inspection/RMA before it enters the install sequence.

---

**Q3. Correct: B**

Confirming correct phase rotation/voltage and proper torque on plug-in unit connections prevents miswiring and loose-connection hot spots before any load is applied.

---

**Q4. Correct: C**

An insulation resistance (megger) test detects insulation breakdown or unintended shorts to ground that continuity or visual checks cannot reveal, making it the standard pre-energization safety test.

---

**Q5. Correct: D**

Commissioning is the technical verification that installed systems operate as designed; acceptance testing is the formal, often contractual, confirmation that performance targets are met, serving as the gate before operational handoff.

---

**Q6. Correct: B**

Proper equipment bonding and verified grounding continuity must be established before any circuit is energized, to protect personnel and equipment from fault currents and arc-flash hazards.

---

**Q7. Correct: C**

Standard commissioning practice isolates compute hardware from the loop using blanking plates/dummy connectors so the secondary loop can be pressure- and leak-tested at operating pressure without risking coolant exposure to GPU trays; trays are only connected once the loop is verified leak-free.

---

**Q8. Correct: D**

Unsealed penetrations through containment roof panels create air leakage paths that compromise cold-aisle containment integrity, allowing hot/cold air mixing; this shows up as pressure differential and temperature anomalies during airflow commissioning checks.

---

**Q9. Correct: D**

Commissioning acceptance criteria require proving redundant cooling paths function correctly under failure conditions, with documented results, before operations accepts ownership of the system.

---

**Q10. Correct: B**

2N provides two complete, independently sized power paths each capable of carrying the full load, so the failure of one path — UPS, PDU, and distribution together — has zero impact on uptime.

---

**Q11. Correct: A**

Transformers step voltage up or down via electromagnetic induction, converting utility high voltage to the lower voltage used in facility distribution.

---

**Q12. Correct: C**

A 120kW load far exceeds what low-voltage single circuits can supply; high-density three-phase busway systems feeding multiple redundant PDU taps are the standard approach for GPU rack densities.

---

**Q13. Correct: C**

The combination of high per-GPU thermal design power and dense packing of multiple GPUs per server is the primary driver of the large power delta versus CPU-only racks.

---

**Q14. Correct: A**

N = 3 modules (3 x 500kW = 1500kW) are required to carry the full load. N+1 adds one additional module as a spare, for 4 modules total, so a single module failure still leaves the load fully covered.

---

**Q15. Correct: A**

Switchgear houses the breakers and protective devices that isolate faults and route power at the facility level, between the transformer and downstream equipment.

---

**Q16. Correct: C**

2N provides two completely independent, full-capacity power paths. Taking one path down for maintenance leaves the other path still carrying the entire load at full redundancy margin — this is the definition of 'concurrently maintainable' infrastructure (aligned with Tier IV-style design), which is exactly what the scenario requires.

---

**Q17. Correct: A**

Busway systems are designed to carry high-amperage feeds overhead and tap off into rack PDUs sized for the actual rack load, which is the standard approach for supporting GPU rack densities far beyond what legacy branch-circuit PDUs were designed for.

---

**Q18. Correct: B**

A CDU hydraulically isolates the facility water loop from the technology cooling loop via a heat exchanger, while also providing filtration, pressure regulation, and leak/flow monitoring to protect sensitive cold-plate hardware from facility-side water quality and pressure variations.

---

**Q19. Correct: D**

An RDHx mounts on the rear of the existing rack and uses chilled liquid to cool the hot air exiting the servers, requiring no modification to internal server components — ideal for a non-invasive interim retrofit.

---

**Q20. Correct: A**

Approach temperature is the fixed offset the CDU's heat exchanger maintains between facility and technology loop supply. At a constant 7°C approach, 40°C facility water yields ~47°C technology supply, exceeding the 45°C cold-plate limit and risking thermal throttling or shutdown.

---

**Q21. Correct: B**

Rack-scale AI systems like NVL72 configurations can draw well over 100 kW per rack, far beyond what even high-performance air cooling can dissipate, making direct-to-chip liquid cooling a practical requirement rather than an optimization.

---

**Q22. Correct: B**

Dripless (dry-break) QDs are engineered to seal both sides of the connection automatically upon disconnect, preventing coolant from spilling onto live hardware — the specific safety-critical property for connect/disconnect operations.

---

**Q23. Correct: C**

Even with liquid cooling handling the majority of the heat load, the residual air-cooled component heat still requires proper hot/cold aisle containment to prevent air mixing and maintain cooling efficiency and reliable delta-T management.

---

**Q24. Correct: C**

The CDU sits between the facility water loop (primary/FWS) and the technology cooling loop (secondary/TCS) that feeds the cold plates. Its internal heat exchanger transfers heat from the clean, pressure-regulated, filtered TCS loop into the FWS without mixing fluids, protecting the cold plates from facility water contaminants, particulates, and pressure swings.

---

**Q25. Correct: A**

Direct-to-chip cold plates make direct thermal contact with high-power components like GPUs and CPUs, typically capturing roughly 70-80% of total server heat load into the liquid loop. Components not in direct contact with cold plates — VRMs, memory DIMMs, NICs, storage — still generate heat that must be removed via air, which is why supplemental air cooling (CRAC/CRAH, containment) remains necessary even in liquid-cooled racks.

---

**Q26. Correct: B**

Rising differential pressure across a filter with falling flow is the classic clogging signature. Proactive replacement during a planned window avoids an unplanned low-flow or high-pressure fault later — this is the core operations handbook mindset: act on trending telemetry before it becomes an incident.

---

**Q27. Correct: A**

Leak detection should be placed as close to the source (manifold connections, quick-disconnects, hose runs) as possible. A rope/optical sensor at the rack base catches drips at the point of failure, long before fluid migrates to the floor or evaporates into the air stream.

---

**Q28. Correct: D**

N+1 redundancy only protects uptime if the surviving units are actually capable of absorbing the full load. Before isolating any unit for maintenance, operations must confirm remaining capacity and flow margin cover the current (not just rated) heat load — otherwise the maintenance action itself creates a thermal risk.

---

**Q29. Correct: D**

Availability = MTBF / (MTBF + MTTR) = 8000 / 8004 ≈ 99.95%. This demonstrates the operations principle that both long MTBF and short MTTR contribute to high availability, and that a fast repair process can keep availability high even with real failures occurring.

---

**Q30. Correct: A**

Rising conductivity in an otherwise stable loop is a classic early indicator of dissolved ions from corrosion or contamination entering the fluid, even if pH hasn't shifted yet. The correct handbook response is escalation for lab fluid analysis and inspection of wetted metal components before damage progresses.

---

**Q31. Correct: A**

A row-wide, gradual temperature rise with normal supply temperature points to a flow restriction specific to that row's manifold path (e.g., a partially closed isolation valve or fouled branch), not a node-level hardware issue. Checking row-level flow and valve position is the correct first diagnostic step before disturbing hardware.

---

**Q32. Correct: D**

Leak-detection (conductivity) sensors can be triggered by condensation forming when surfaces drop below the local dew point, which is common when humidity is elevated. The correct operational response is still to isolate the affected loop as a precaution per the documented leak-response procedure, then investigate environmental conditions (dew point/humidity) to confirm the cause before clearing the alarm — never dismiss a leak alarm outright just because pooling isn't visible yet, since leaks can occur inside enclosed manifolds or behind components.

---

**Q33. Correct: C**

Liquid cooling hardware (manifolds, CDUs, fittings) falls under mechanical/facilities authorization. An untrained technician must contain exposure to the hazard and route the issue to the qualified team rather than acting outside their scope.

---

**Q34. Correct: B**

Arc-flash PPE requirements are tied to both the hazard category AND personnel qualification/training. Owning the right PPE doesn't authorize an untrained person to enter the boundary; the task must be deferred to or supervised by qualified personnel.

---

**Q35. Correct: A**

Lockout/tagout on electrical distribution equipment must be performed by personnel qualified and authorized under the facility's LOTO program — this is a core boundary between IT and electrical roles.

---

**Q36. Correct: C**

A pressure fault on mechanical cooling infrastructure is outside IT's authorization. The correct response is to halt affected activity and escalate to the qualified mechanical team, preserving the alarm state for diagnosis.

---

**Q37. Correct: C**

A valid permit-to-work must come from an authorized issuer and explicitly identify the isolation points verified for the specific task — this is what actually confirms it is safe to begin work.

---

**Q38. Correct: C**

Cross-team handoffs involving isolation status must be documented (e.g., signed LOTO transfer) so accountability and current state are unambiguous — verbal-only handoffs are a common root cause of incidents.

---

**Q39. Correct: A**

An unqualified, unauthorized worker must never cross a posted arc-flash boundary during active energized work, regardless of task urgency or PPE availability. The correct action is to stay outside the boundary and escalate through the authorized person controlling that permit/space, maintaining clear cross-team communication and respecting role authorization limits.

---

**Q40. Correct: B**

At ~120kW per rack, heat flux per unit area far exceeds what air can economically carry away. NVIDIA's GB200 NVL72 platform is designed around direct-to-chip liquid cooling, which removes heat at the component level before it even becomes air-based thermal load.

---

**Q41. Correct: D**

"AI Factory" is NVIDIA's specific conceptual framing for a purpose-built facility where compute, networking, power, and cooling are co-designed to produce intelligence (tokens/inference output) at scale, analogous to a manufacturing facility producing a physical product.

---

**Q42. Correct: D**

120kW divided by 10kW is approximately 12x. Understanding this order-of-magnitude jump is foundational to explaining why air cooling, electrical distribution, and facility design assumptions from traditional data centers do not transfer directly to AI factories.

---

**Q43. Correct: A**

AI factory power demand scales from kW per rack to MW per row to tens or hundreds of MW per facility. This aggregate load profile exceeds the capacity assumptions baked into standard commercial utility service, requiring dedicated substations or utility-level coordination — a defining difference from traditional data center buildouts.

---

**Q44. Correct: B**

Roughly 30kW per rack is the commonly referenced point where air cooling starts to require excessive airflow volumes, hot/cold aisle containment limitations are reached, and supplemental or full liquid cooling becomes the practical choice for sustained operation.

---

**Q45. Correct: D**

An AI factory's performance depends on power delivery, cooling, and networking (e.g., NVLink/InfiniBand fabric) scaling in lockstep with GPU compute density. If any one of these lags — insufficient power capacity, inadequate heat removal, or oversubscribed networking — the entire cluster's effective throughput is bottlenecked regardless of GPU count.

---

