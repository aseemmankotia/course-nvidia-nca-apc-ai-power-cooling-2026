## Chapter 5: Rack Power Distribution and GPU Rack Density — Practice Questions

**Q1.** A new NVIDIA GB200 NVL72 rack requires approximately 120kW of continuous power. The only available busway tap box is rated 100A at 415V three-phase. What should the technician do before connecting the rack?

A) Connect the whip and rely on the breaker to trip if the load is too high
B) Reduce the GPU count in the rack until it fits the existing circuit without approval
C) Escalate to the electrical engineer/facilities team to verify available capacity and design an adequate feed
D) Use a current-boosting adapter on the whip to increase the circuit's rated capacity

<details>
<summary>Answer</summary>

**Correct: C**

100A at 415V 3-phase ≈ 71.9kVA, derated to 80% continuous load ≈ 57.5kW — far short of 120kW. Capacity verification and circuit design is an electrical engineering responsibility that must be escalated.

**Why the others are wrong:**
- Relying on breaker trip as a safety check is unsafe and violates continuous load design practice
- Changing rack hardware configuration to fit power constraints is an engineering/capacity planning decision, not a technician's call
- There is no adapter that legitimately increases a conductor's rated ampacity — this is a fire hazard

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** A hyperscale AI data center needs to power 200 racks in a hot-aisle containment row and wants to support frequent rack relocations without rerouting underfloor cabling. Which power distribution method BEST meets this requirement?

A) Floor-mounted PDUs with permanently hardwired whips to each rack
B) Overhead busway with plug-in tap boxes feeding flexible power whips
C) Rack PDUs only, with no upstream distribution infrastructure
D) A single UPS output panel wired directly to each server

<details>
<summary>Answer</summary>

**Correct: B**

Overhead busway with pluggable tap boxes allows racks to be added, moved, or removed by relocating the tap connection rather than rewiring fixed circuits.

**Why the others are wrong:**
- Hardwired floor PDU whips require rewiring for any rack relocation, which is slow and labor-intensive
- Rack PDUs alone have no upstream distribution path and cannot scale across 200 racks
- A UPS output panel wired directly to servers bypasses proper rack-level distribution and is not a scalable architecture

</details>

---

**Q3.** A facilities team needs individual servers in a rack to be remotely power-cycled (on/off) over the network, in addition to seeing per-outlet power draw. Which PDU type should be selected?

A) Basic PDU
B) Metered PDU
C) Monitored PDU
D) Switched PDU

<details>
<summary>Answer</summary>

**Correct: D**

Switched PDUs provide both per-outlet monitoring and remote on/off control of individual outlets.

**Why the others are wrong:**
- Basic PDUs offer no monitoring or control at all
- Metered PDUs only display total aggregate current/power, not per-outlet data or control
- Monitored PDUs provide per-outlet metering but do not allow remote outlet control

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q4.** A rack circuit is protected by a 30A, 208V breaker. Per the NEC 80% continuous load rule, what is the maximum continuous load the rack PDU should be provisioned for?

A) 30A
B) 28.8A
C) 20A
D) 24A

<details>
<summary>Answer</summary>

**Correct: D**

30A × 0.80 = 24A. Continuous loads (running 3+ hours) must be derated to 80% of the breaker's rating.

**Why the others are wrong:**
- 30A is the full breaker rating, not the safe continuous load
- 28.8A does not reflect the standard 80% derating factor
- 20A under-derates the breaker and wastes available capacity

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q5.** Why do GPU-dense AI racks draw significantly more power than traditional enterprise server racks?

A) GPUs require step-up transformers to operate at higher voltages
B) AI racks include extra network switches that consume the majority of total rack power
C) AI servers run at lower utilization, requiring redundant power supplies to compensate
D) GPUs have much higher per-chip thermal design power (TDP) and are packed at higher density per rack

<details>
<summary>Answer</summary>

**Correct: D**

Each GPU can draw hundreds of watts, and multiple GPUs per server combined with multiple servers per rack results in dramatically higher aggregate rack power than CPU-only servers.

**Why the others are wrong:**
- GPUs do not require step-up transformers; voltage levels are the same as standard IT equipment
- Networking equipment is a small fraction of total rack power compared to GPU compute
- Utilization and redundant PSUs are not the primary driver of the power density difference

</details>

---

**Q6.** A technician is about to connect a new GPU rack's power whip to a busway tap box that is already near its rated capacity from adjacent racks. What is the correct action?

A) Install the whip anyway since the busway breaker will trip if overloaded
B) Connect to a different, unused busway tap further down the row without approval
C) Reduce the new rack's power draw by unplugging servers until it fits
D) Contact the electrical engineer or facilities team to verify available capacity before connecting

<details>
<summary>Answer</summary>

**Correct: D**

Capacity verification before connection is the correct safety and process step; it falls within the engineering/capacity-planning boundary that technicians must escalate to.

**Why the others are wrong:**
- Using breaker trips as a capacity check is reactive and unsafe, risking unplanned outages
- Connecting to an unapproved tap without verifying the overall row/panel capacity can overload upstream infrastructure
- Reconfiguring server power draw without engineering sign-off is outside a technician's role boundary

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q7.** What physically connects a busway tap box to a rack-mounted PDU?

A) A power whip
B) A branch circuit breaker panel
C) A floor-mounted PDU
D) A UPS bypass switch

<details>
<summary>Answer</summary>

**Correct: A**

The power whip is the flexible cable/conduit assembly terminated in a receptacle that runs from the tap box (or floor PDU) to the rack PDU.

**Why the others are wrong:**
- A branch circuit breaker panel is further upstream and protects the circuit, it doesn't connect tap to rack directly
- A floor-mounted PDU is an alternative distribution source, not the connecting cable itself
- A UPS bypass switch is part of backup power routing, unrelated to the tap-to-rack connection

</details>

---

**Q8.** Which comparison best represents typical power density for a traditional air-cooled enterprise server rack versus a liquid-cooled NVIDIA GB200 NVL72 AI rack?

A) 50kW vs 60kW
B) 5–10kW vs approximately 120kW
C) 2kW vs 20kW
D) 10kW vs 15kW

<details>
<summary>Answer</summary>

**Correct: B**

Traditional enterprise racks typically run 5–10kW, while a liquid-cooled GB200 NVL72 rack draws roughly 120kW due to GPU density and liquid cooling enabling much higher thermal/power loads.

**Why the others are wrong:**
- 50kW vs 60kW understates the GPU rack density and overstates traditional rack density
- 2kW vs 20kW is too low on both ends relative to real-world benchmarks
- 10kW vs 15kW drastically understates the gap between traditional and GPU-dense liquid-cooled racks

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

