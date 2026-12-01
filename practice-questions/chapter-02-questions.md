## Chapter 2: Receiving, Staging and Physical Rack Installation — Practice Questions

**Q1.** A shipment arrives with visible exterior carton damage on one of three MGX node chassis. What should the receiving team do first?

A) Unbox all three cartons immediately to inspect internal components
B) Refuse the entire shipment outright
C) Document and photograph the damage, then inspect only the damaged carton before signing the carrier's delivery receipt
D) Power up the node to test for functional damage

<details>
<summary>Answer</summary>

**Correct: C**

Standard receiving procedure requires documenting and photographing damage, then inspecting the specific damaged carton before signing — signing without noting damage can waive the right to file a carrier claim.

**Why the others are wrong:**
- Unboxing all cartons unnecessarily risks ESD/physical damage to the two undamaged units
- Refusing the entire shipment is an overreaction when only one carton shows damage
- Powering up before staging/inspection violates the receive → stage → place → secure sequence

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q2.** After unboxing MGX equipment that arrived in a cold shipping truck, what should happen before mounting it into the rack?

A) Mount it immediately to save installation time
B) Apply power immediately to verify functionality
C) Allow the equipment to acclimate to room temperature/humidity in the staging area before handling
D) Store the components directly on the raised floor tiles

<details>
<summary>Answer</summary>

**Correct: C**

Equipment shipped in cold or humid conditions must acclimate before unpacking/power-up to prevent condensation forming on internal components.

**Why the others are wrong:**
- Immediate mounting skips the mandatory staging step in the receive → stage → place → secure sequence
- Power-up should occur only after installation and facilities coordination, not during staging
- Placing components directly on floor tiles creates ESD exposure and a tripping/damage hazard; staging carts or ESD-safe surfaces should be used

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q3.** A data center uses a raised access floor with perforated tiles for cooling distribution. Which factor is MOST critical to verify before positioning a fully loaded MGX rack on it?

A) The floor tile's concentrated/rolling load rating versus the rack's combined static and dynamic weight
B) The color of the floor tile
C) The distance to the nearest fire extinguisher
D) The tile manufacturer's brand name

<details>
<summary>Answer</summary>

**Correct: A**

Raised floor tiles have specific concentrated and rolling load ratings; exceeding them can cause tile deflection or failure under a heavy populated rack.

**Why the others are wrong:**
- Tile color has no engineering relevance
- Fire extinguisher proximity is a safety code item, not a rack-placement structural factor
- Manufacturer brand alone doesn't indicate the rating for the specific installation

</details>

---

**Q4.** During physical rack installation, the leveling feet are adjusted before securing the rack. What is the PRIMARY purpose of this step?

A) To make cable management easier
B) To improve airflow direction through the rack
C) To ensure even weight distribution across the floor and proper rail/door alignment
D) To reduce acoustic noise from fans

<details>
<summary>Answer</summary>

**Correct: C**

Leveling ensures the rack sits evenly, preventing uneven load concentration on the floor and ensuring rails, doors, and components align correctly.

**Why the others are wrong:**
- Cable management is unaffected by leveling
- Airflow is governed by hot/cold aisle containment, not rack leveling
- Fan noise is unrelated to mechanical leveling

</details>

---

**Q5.** A fully populated 42U rack with multiple MGX nodes must be moved on casters into its final position. What practice best prevents floor damage and tip-over risk?

A) Move the rack quickly to minimize time spent under load
B) Distribute weight evenly, move slowly along a designated load path, and use floor protection over tile seams
C) Remove the top half of the equipment before moving and reinstall it afterward
D) Have one person push from the front while another pulls from the rear

<details>
<summary>Answer</summary>

**Correct: B**

Moving slowly along a rated, protected path with even weight distribution prevents exceeding tile load ratings and reduces tip-over risk.

**Why the others are wrong:**
- Moving quickly increases the chance of tipping or impact damage
- Repeated partial unloading/reloading adds labor and handling risk rather than following proper moving procedure with rated equipment
- Pushing and pulling simultaneously does not address load path or floor protection concerns

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

**Q6.** What is the correct high-level sequence for physical server installation per standard procedure?

A) Place, Receive, Secure, Stage
B) Stage, Receive, Place, Secure
C) Secure, Receive, Stage, Place
D) Receive, Stage, Place, Secure

<details>
<summary>Answer</summary>

**Correct: D**

The documented and tested sequence is Receive → Stage → Place → Secure.

**Why the others are wrong:**
- Placing before receiving is physically impossible in a normal workflow
- Staging before receiving reverses the required order
- Securing before the equipment is even received skips all prior required steps

</details>

---

**Q7.** Before applying power to a newly racked MGX cluster, which coordination step is required with the facilities team?

A) Confirm the rack color matches the building standard
B) Obtain software licensing keys
C) Schedule a fire drill
D) Verify available circuit capacity, PDU connections, and cooling capacity match the equipment's power/thermal requirements

<details>
<summary>Answer</summary>

**Correct: D**

Facilities coordination before power-up must confirm electrical circuit capacity, PDU connections, and cooling capability match the equipment's draw to avoid overloads or thermal issues.

**Why the others are wrong:**
- Rack color is cosmetic and irrelevant to power-up readiness
- Software licensing is unrelated to physical facilities coordination
- Fire drills are a general safety exercise, not a pre-power-up facilities check

</details>

---

**Q8.** A rack has empty U space at the top and heavy populated nodes near the bottom. Which best practice applies to weight distribution in standard rack installation guidance?

A) Install the heaviest components at the top for easier access
B) Distribute the heaviest components randomly throughout the rack
C) Weight distribution doesn't matter once the rack is bolted to the floor
D) Install the heaviest components at the bottom of the rack to lower the center of gravity

<details>
<summary>Answer</summary>

**Correct: D**

Mounting heaviest components low in the rack lowers the center of gravity, improving stability and reducing tip-over risk during handling and operation.

**Why the others are wrong:**
- Placing heavy components at the top raises the center of gravity and increases tip risk
- Random placement can create uneven loading on the rack frame and floor
- Bolting the rack down does not eliminate the structural importance of proper load distribution on the floor and frame

> ⚠️ Frequently missed on the exam — read the options carefully.

</details>

---

