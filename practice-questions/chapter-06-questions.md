## Chapter 6: Air vs Liquid Cooling: Why Density Demands a Change — Practice Questions

**Q1.** A facility currently uses standard air cooling and hot/cold aisle containment, supporting racks up to roughly 20-30kW. New AI training racks will draw 80kW each. What is the correct conclusion?

A) Air cooling cannot efficiently remove heat at this density; direct-to-chip liquid cooling is required
B) Increasing CRAC airflow (CFM) is sufficient to remove 80kW of heat per rack
C) Lowering the cold aisle setpoint by a few degrees resolves the density problem
D) Adding more perforated floor tiles eliminates the need for liquid cooling

<details>
<summary>Answer</summary>

**Correct: A**

Air has a much lower heat capacity than liquid; above roughly 30kW/rack, the airflow volume and fan power required become physically and economically impractical, which is why AI-factory density GPU racks move to direct-to-chip liquid cooling.

**Why the others are wrong:**
- CFM increases hit physical and acoustic/power limits long before 80kW/rack is reachable
- Setpoint changes affect efficiency, not the fundamental heat-removal capacity of air
- Floor tiles only redirect existing airflow; they don't increase total heat removal capacity

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** An NVIDIA GB200 NVL72 rack-scale system is being deployed in an AI factory. Its power draw is in the range of roughly 120kW per rack. Which cooling architecture does NVIDIA require for this system?

A) Raised-floor air cooling with hot aisle containment only
B) Standard CRAC units with increased fan speed
C) Direct-to-chip liquid cooling with cold plates on GPUs/CPUs
D) Passive heat sinks with ambient airflow

<details>
<summary>Answer</summary>

**Correct: C**

At ~120kW/rack, NVL72 systems require direct-to-chip liquid cooling with cold plates mounted on GPU/CPU dies to keep junction temperatures in range; this is the defining mechanical requirement of current NVIDIA AI-factory reference designs.

**Why the others are wrong:**
- Air-only containment cannot dissipate this density regardless of containment quality
- CRAC units address room-level air temperature, not die-level heat flux
- Passive heat sinks alone cannot handle GPU-class thermal design power at this density

</details>

---

**Q3.** A new AI factory build separates its cooling design into two distinct loops connected via a CDU. Why is the technology cooling loop (TCL) kept separate from the facility water loop (FWL)?

A) To allow the TCL to run at a higher pressure than the FWL for marketing purposes
B) To protect sensitive IT hardware from facility water quality, contaminants, and pressure variations while enabling precise coolant control at the rack
C) Because facility water is always warmer than technology coolant and cannot be used directly
D) Because regulations require two independent cooling vendors per data center

<details>
<summary>Answer</summary>

**Correct: B**

The FWL interfaces with chillers/cooling towers and is subject to building-level water treatment variability; the CDU's heat exchanger isolates the TCL so IT equipment only sees clean, pressure- and temperature-controlled coolant, protecting cold plates and electronics.

**Why the others are wrong:**
- Pressure differences exist for engineering/isolation reasons, not marketing
- Temperature difference alone doesn't require a physical loop separation; it's water quality/contamination and pressure isolation
- No such vendor regulation exists; this is a thermal/engineering design choice

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** Which component is mounted directly on a GPU or CPU die to conduct heat into a flowing coolant in a direct-to-chip liquid cooling design?

A) Cold plate
B) Rear door heat exchanger
C) Cooling tower
D) CRAC unit

<details>
<summary>Answer</summary>

**Correct: A**

A cold plate is a metal plate with internal microchannels attached directly to the die; coolant flows through it, absorbing heat by conduction/convection far more efficiently than air.

**Why the others are wrong:**
- A rear door heat exchanger cools exhaust air at the rack level, not the die directly
- A cooling tower rejects heat to the atmosphere at the facility level, far from the chip
- A CRAC unit conditions room air; it has no direct contact with the chip

</details>

---

**Q5.** Which loop interfaces directly with the building's chillers and/or cooling towers to ultimately reject heat to the outside environment?

A) Technology cooling loop (TCL)
B) Cold plate circuit
C) Rack manifold loop
D) Facility water loop (FWL)

<details>
<summary>Answer</summary>

**Correct: D**

The FWL is the building-level loop connecting to central plant equipment (chillers, cooling towers); it exchanges heat with the TCL through the CDU but never directly touches IT hardware.

**Why the others are wrong:**
- The TCL is the IT-side loop downstream of the CDU, isolated from facility equipment
- A cold plate circuit is a subset within the TCL, not the building-level loop
- 'Rack manifold loop' is not a standard distinct loop term in this two-loop architecture

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q6.** In a properly configured hot aisle/cold aisle containment setup, which airflow configuration is correct?

A) Server intakes face the hot aisle and exhausts face the cold aisle
B) All racks face the same direction with no distinction between aisles
C) Cold air is injected directly into the hot aisle to pre-cool exhaust
D) Server intakes face the cold aisle and exhausts face the hot aisle, with the two air streams physically separated

<details>
<summary>Answer</summary>

**Correct: D**

Correct containment places rack intakes facing the cold aisle (supply air) and exhausts facing the hot aisle (return air), with physical barriers preventing mixing — this raises cooling efficiency and reduces bypass airflow.

**Why the others are wrong:**
- This reverses correct airflow, causing recirculation of hot exhaust into intakes
- Without directional alignment, hot and cold air mix, destroying containment efficiency
- Injecting cold air into the hot aisle defeats the purpose of separation and wastes cooling capacity

</details>

---

**Q7.** Within a CDU (Coolant Distribution Unit), what is the primary function that enables separation between the FWL and TCL?

A) A heat exchanger plus pump/filtration assembly that transfers heat between loops without mixing fluids
B) A single shared pump that pushes facility water directly to the cold plates
C) A humidity sensor that regulates facility chiller output
D) A backup diesel generator that powers the cooling pumps

<details>
<summary>Answer</summary>

**Correct: A**

The CDU contains a heat exchanger (often plate-type) along with pumps and filtration, transferring heat from the TCL to the FWL thermally while keeping the fluids physically isolated, which protects IT-side water quality and pressure control.

**Why the others are wrong:**
- Shared pumping without isolation would expose cold plates to facility water contamination and pressure swings
- Humidity sensors belong to room-level air handling, not the CDU's loop-isolation function
- Generators are part of electrical backup infrastructure, unrelated to CDU function

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q8.** Which statement best describes the relationship between facility water loop (FWL) and technology cooling loop (TCL)?

A) They are the same physical loop, just named differently at different points
B) The TCL connects to cooling towers while the FWL stays inside the rack
C) The FWL carries building-level water to the CDU, and the TCL is the isolated, closely-controlled loop that directly services IT equipment such as cold plates
D) The FWL is only used in air-cooled data centers and has no role in liquid cooling

<details>
<summary>Answer</summary>

**Correct: C**

This is the standard two-loop architecture: FWL = building/central plant side, TCL = IT/rack side, bridged by the CDU's heat exchanger — keeping facility-grade water away from sensitive electronics.

**Why the others are wrong:**
- They are physically separate loops exchanging heat only through the CDU, not the same loop
- This reverses the actual roles — the FWL, not the TCL, connects to cooling towers
- The FWL is a core part of liquid-cooled facility designs, feeding the CDU

</details>

---

