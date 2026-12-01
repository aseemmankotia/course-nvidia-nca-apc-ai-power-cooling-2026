## Chapter 1: AI Factory Fundamentals: Why GPU Data Centers Are Different — Practice Questions

**Q1.** A company is migrating a workload from traditional 1U/2U CPU servers to a rack of NVIDIA GB200 NVL72 systems for LLM training. Rack power draw rises from roughly 8 kW to approximately 120 kW. Which infrastructure change is MANDATORY, not optional, at this density?

A) Add more CRAC (Computer Room Air Conditioner) units to the room
B) Switch to liquid cooling (direct-to-chip or immersion)
C) Space the racks further apart to improve airflow
D) Increase the number of perforated floor tiles

<details>
<summary>Answer</summary>

**Correct: B**

Air cooling becomes physically impractical above roughly 20-30 kW per rack because the volume of air required to remove the heat exceeds what standard CRAC/CRAH systems and floor plenums can deliver. GPU racks in the 100+ kW range require direct-to-chip or immersion liquid cooling to keep silicon within thermal limits.

**Why the others are wrong:**
- More CRAC units address air volume but not the fundamental density ceiling of air as a heat-transfer medium at 100+ kW/rack
- Rack spacing improves airflow marginally but cannot compensate for a 15x increase in heat load
- Perforated tiles increase airflow delivery slightly but do not solve the underlying physics limit of air cooling at this density

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** Which of the following BEST defines an 'AI factory' as distinct from a traditional data center?

A) A purpose-built facility where compute, power, cooling, and networking are co-designed as one integrated system to produce AI output (tokens/intelligence) at scale
B) A data center that only hosts virtual desktop infrastructure (VDI) workloads
C) Any data center that contains at least one GPU server
D) A cloud region dedicated exclusively to storage services

<details>
<summary>Answer</summary>

**Correct: A**

An AI factory treats compute, power, cooling, and networking as interdependent subsystems engineered together to maximize throughput of AI output, analogous to a manufacturing plant producing a product (in this case, tokens/inference or trained models) rather than hosting general-purpose IT services.

**Why the others are wrong:**
- VDI workloads are a traditional enterprise IT use case, not the defining trait of an AI factory
- Containing a single GPU server does not change the facility's design philosophy or qualify it as an AI factory
- Storage-only regions lack the compute-dense, power/cooling-co-designed profile that defines an AI factory

</details>

---

**Q3.** An architect must design a new facility for sustained AI training workloads with racks drawing 80-130 kW each. Which combination of building blocks should be prioritized FIRST in the design?

A) Networking fabric only, since GPU-to-GPU bandwidth is the sole bottleneck
B) Power delivery and liquid cooling capacity, sized to the rack density, before finalizing compute layout
C) Storage capacity, since AI training is primarily storage I/O bound
D) Office space and administrative facilities surrounding the data hall

<details>
<summary>Answer</summary>

**Correct: B**

At 80-130 kW/rack, power delivery (PDUs, transformers, UPS sizing) and liquid cooling infrastructure (CDUs, piping) are the hard physical constraints that must be solved before compute layout and networking topology are finalized, because retrofitting power/cooling after racks are placed is far more disruptive than at traditional densities.

**Why the others are wrong:**
- Networking matters a great deal but is not the first physical constraint — power and cooling gate whether the racks can even operate at target density
- Storage I/O matters for data pipeline performance but is not the primary building-block constraint tested for AI factory design
- Office/admin space is unrelated to the core AI factory building blocks tested on the exam

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** A traditional enterprise data center rack typically draws how much power compared to a modern GPU AI training rack (e.g., GB200 NVL72-class)?

A) Traditional rack: ~50 kW vs GPU rack: ~60 kW
B) Traditional rack: ~100 kW vs GPU rack: ~10 kW
C) Traditional rack: ~5-10 kW vs GPU rack: ~100-130 kW
D) Both are approximately equal at ~20 kW

<details>
<summary>Answer</summary>

**Correct: C**

Traditional air-cooled enterprise racks typically run 5-10 kW. A fully populated GB200 NVL72 rack-scale system draws roughly 120 kW, representing more than a 10x density increase — this gap is the core reason AI factories require fundamentally different power and cooling design.

**Why the others are wrong:**
- This reverses or compresses the gap — traditional racks are not near 50 kW and GPU racks are not capped near 60 kW
- This inverts the relationship entirely; GPU racks draw far more power than traditional racks, not less
- Equal power draw ignores the entire premise of why AI factories require different infrastructure

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q5.** Which statement about the relationship between power, cooling, networking, and compute in an AI factory is MOST accurate?

A) They are independent subsystems that can be scaled or upgraded separately without affecting each other
B) Only compute and networking are interdependent; power and cooling are facility-level concerns handled separately
C) Cooling is irrelevant as long as power delivery is sized correctly
D) They are tightly interdependent: increasing GPU compute density raises power draw, which raises heat output, which dictates cooling method, which in turn constrains rack layout and networking cable lengths

<details>
<summary>Answer</summary>

**Correct: D**

AI factory design is a closed-loop system: GPU density drives power requirements, power consumption becomes heat that must be removed, the cooling method (air vs. liquid) determines physical rack spacing and density, and that spacing in turn affects networking topology and cable/fiber run lengths for GPU interconnects like NVLink and InfiniBand.

**Why the others are wrong:**
- Treating subsystems as independent ignores the cascading physical dependencies tested throughout this domain
- Power and cooling are not purely facility-level afterthoughts — they directly gate achievable compute density
- Cooling is never irrelevant; inadequate cooling causes thermal throttling regardless of power delivery sizing

</details>

---

**Q6.** On the NCA-APC exam, the 'AI Factory Fundamentals' domain represents approximately what percentage of total exam weight?

A) 50%
B) 14%
C) 5%
D) 30%

<details>
<summary>Answer</summary>

**Correct: B**

AI Factory Fundamentals is weighted at approximately 14% of the total NCA-APC exam, making it a moderate-weight domain — important to master but not the largest single section.

**Why the others are wrong:**
- 50% would make this the dominant domain, which is inconsistent with the published exam blueprint
- 5% understates the domain's weight significantly
- 30% overstates the domain's weight relative to other tested domains

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q7.** A facilities team is selecting a cooling approach for a new GPU hall where racks will average 40-50 kW. Which option is the BEST choice given typical air-cooling limits?

A) Continue with standard CRAC-based air cooling with no modifications
B) Remove rack doors entirely to maximize airflow
C) Reduce GPU count per rack to zero to avoid the issue
D) Begin transitioning to liquid cooling (direct-to-chip), since this density approaches the practical ceiling for air cooling

<details>
<summary>Answer</summary>

**Correct: D**

Air cooling becomes increasingly impractical in the 20-30+ kW/rack range due to airflow volume and hot/cold aisle limitations. At 40-50 kW, liquid cooling (direct-to-chip) is the industry-standard recommended approach to maintain reliable thermal headroom.

**Why the others are wrong:**
- Standard CRAC air cooling without modification cannot reliably dissipate 40-50 kW/rack heat loads
- Removing rack doors is not a recognized or sufficient solution and introduces safety/airflow management issues
- Reducing GPU count defeats the purpose of the AI factory design and is not a cooling solution

</details>

---

**Q8.** Which of the following is NOT one of the four major physical building blocks of an AI factory as tested on the exam?

A) Compute
B) Marketing
C) Cooling
D) Networking

<details>
<summary>Answer</summary>

**Correct: B**

The four major building blocks tested are compute, power, cooling, and networking — the physical and infrastructural systems that must be co-designed to deliver AI output at scale.

**Why the others are wrong:**
- Compute is a core building block (GPUs, servers)
- Cooling is a core building block, critical at high power densities
- Networking is a core building block connecting GPUs and nodes

</details>

---

