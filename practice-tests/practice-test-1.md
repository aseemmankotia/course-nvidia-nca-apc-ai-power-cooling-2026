# Practice Test 1: NCA-APC: AI Power & Cooling Associate Exam Prep

- **Questions:** 45
- **Time limit:** 90 minutes
- **Passing score:** 70%%

> Answers are in `answer-key-1.md`. Track results in `score-tracker.md`.

---

**Q1.** A technician receiving a new GPU server shipment notices the shock indicator on the crate has been triggered, though the crate shows no external damage. What is the correct next step before proceeding with installation?

A) Proceed with installation as scheduled, since shock indicators are only advisory and rarely indicate real damage
B) Immediately return the entire shipment to the carrier without any inspection
C) Document and photograph the triggered indicator, then notify the manufacturer or logistics provider before unboxing further
D) Unbox and fully inspect the internal components first, then decide afterward whether to file a claim

---

**Q2.** Which sequence correctly represents the integration steps when installing a new liquid-cooled GPU rack into an existing data center row?

A) Connect the liquid cooling manifold first, then anchor the rack, then connect the power whips
B) Power on the rack immediately after placement, then connect cooling and power
C) Route and dress all cables first, then anchor the rack, then connect power and cooling
D) Anchor and level the rack, connect power distribution, connect and leak-test the liquid cooling connections, then route and dress cables before power-on

---

**Q3.** Before connecting a rack's liquid cooling manifold to a GPU tray's quick-disconnect fittings, which commissioning check should be performed to prevent coolant leaks from damaging hardware?

A) Skip leak testing, since quick-disconnect fittings are considered leak-proof by design
B) Run a full GPU workload immediately to see if any leaks appear under thermal stress
C) Perform a pressure/leak test on the rack manifold and CDU connection using facility coolant, verifying no pressure drop before connecting the GPU trays
D) Perform only a visual inspection of the fittings without pressurizing the loop

---

**Q4.** After power and cooling connections on a new GPU rack are complete and leak testing has passed, what is the appropriate first step in the bring-up/commissioning sequence?

A) Apply full IT load immediately to validate maximum performance
B) Skip power verification and proceed directly to OS installation on all GPU nodes
C) Begin acceptance testing documentation before any power is applied
D) Energize facility power to the PDU/busway and verify voltage and phase balance at the rack before powering on individual servers

---

**Q5.** What is the primary purpose of acceptance testing during the commissioning of a new AI factory rack?

A) To validate that the installed system meets specified performance, power, and thermal requirements before formal handoff to operations
B) To train operations staff on daily maintenance procedures
C) To determine the depreciation schedule for the hardware
D) To negotiate the final purchase price with the hardware vendor

---

**Q6.** A systems integrator has completed installation and commissioning of a new liquid-cooled GPU rack. Which action best completes the handoff to the data center operations team?

A) Provide operations with commissioning test results, as-built documentation, and a documented list of any open items or exceptions
B) Remove all documentation to maintain vendor confidentiality
C) Verbally confirm the installation is complete and let operations begin running production workloads
D) Have operations independently re-run all commissioning tests from scratch before accepting handoff

---

**Q7.** A data center team is commissioning a new row of GPU racks using direct liquid cooling. The CDU is installed and the facility piping is plumbed to the row manifold. Before connecting the technology cooling system (TCS) loop to the individual compute trays, which step MUST be completed first?

A) Power on the GPU trays to confirm firmware boot before connecting cooling
B) Perform a pressure/leak test of the facility-to-manifold piping (using inert fluid or nitrogen) before introducing coolant to the rack-level connections
C) Apply full IT load to the row to validate power distribution capacity
D) Remove rack covers so airflow can compensate for cooling during the leak check

---

**Q8.** A rack of GPU servers has just arrived at the loading dock for installation in an AI factory data hall. Per standard receiving and staging procedure, what should be done before the rack is moved to its final position in the row?

A) Connect the rack to facility power to confirm it powers on
B) Begin dressing and routing the power whips to the rack before unboxing it
C) Inspect the rack for shipping damage, verify the packing list/BOM against the purchase order, and stage it in a designated receiving area
D) Immediately bolt the rack to the raised floor in its assigned row position

---

**Q9.** During installation of busway-fed power whips to a row of GPU racks, which practice best supports proper cable management and future serviceability?

A) Cut power whips to the exact length needed with no slack to eliminate the need for cable management hardware
B) Route whips with service loops, secure them to minimize strain, and keep bend radius above the cable manufacturer's minimum specification
C) Route power and network cabling together in the same bundle to reduce the number of cable trays required
D) Tightly coil excess cable length directly behind the rack with minimal clearance to maximize usable space

---

**Q10.** An AI factory housing 5,000 GPUs across multiple pods must allow any single power train to be taken fully offline for scheduled maintenance without reducing capacity or risking downtime to the GPU workload. Which redundancy configuration should the power infrastructure use?

A) 2N, consisting of two complete and independently sized power paths
B) N+1, where one extra UPS module covers the loss of any single unit
C) N, sized exactly to the calculated critical load
D) N+2, adding two spare breakers to the main switchgear

---

**Q11.** A new AI factory row needs power distributed from the switchgear room to dozens of racks, with the ability to add tap-off points at variable locations along the row as rack layouts change over time. Which component is best suited for this role?

A) An overhead busway system with tap-off boxes
B) A rack-mounted PDU
C) A standalone UPS module
D) A step-down transformer

---

**Q12.** A traditional enterprise server rack typically draws 5-10kW of power. An NVIDIA GB200 NVL72 rack-scale system is designed to draw approximately how much power per rack?

A) Approximately 10kW
B) Approximately 40kW
C) Approximately 120kW
D) Approximately 500kW

---

**Q13.** Why do AI factory GPU racks draw far more power per rack than traditional enterprise server racks?

A) AI racks require redundant power supplies while traditional servers do not
B) AI racks use less efficient power supply units than traditional servers
C) AI racks require more cooling fans, which consume the majority of the extra power
D) AI racks pack many high-power GPU accelerators densely into a single rack-scale system, driving much higher compute density per rack

---

**Q14.** During a brief utility power interruption, the backup generator takes approximately 10-15 seconds to start and reach rated output. Which component in the power chain is responsible for keeping the AI factory's IT load powered without interruption during this gap?

A) The main switchgear
B) The step-down transformer
C) The rack PDU
D) The uninterruptible power supply (UPS)

---

**Q15.** A new technician is assigned to work on rack-level PDUs and UPS output distribution in an AI factory. Which part of the power chain falls outside this technician's normal work boundary because it operates at utility-level high voltage and requires specialized high-voltage certified personnel?

A) The rack PDU
B) The UPS output panel
C) The utility substation and medium/high-voltage switchgear
D) The low-voltage busway tap-off box

---

**Q16.** An AI factory operator requires that scheduled maintenance on an entire power path — including its own dedicated UPS and PDUs — can be performed without any reduction in capacity or risk to GPU rack uptime, because a second, fully independent and identically rated power path is always available. Which redundancy configuration does this describe?

A) N+1
B) N+2
C) 2N
D) Distributed Redundant (N+1 per path)

---

**Q17.** A row of high-density GPU racks needs an overhead or under-floor electrical distribution backbone that feeds multiple rack-level PDUs along the row, minimizing the amount of individual conduit and cabling run from the electrical room. Which component performs this role?

A) Busway
B) Rack PDU
C) Switchgear
D) Uninterruptible Power Supply (UPS)

---

**Q18.** A data center is deploying GPU racks at a density of 80kW per rack for an AI training cluster. Which cooling approach BEST meets these requirements?

A) Increase floor tile airflow and add more CRAC units to boost cooling capacity
B) Direct-to-chip liquid cooling with a CDU to manage the technology cooling loop
C) Rear-door heat exchangers only, with no CDU or facility water connection
D) Traditional CRAC-based hot/cold aisle containment without liquid cooling

---

**Q19.** What is the primary function of a Coolant Distribution Unit (CDU) in a liquid-cooled GPU data center?

A) To isolate the facility water loop from the technology cooling loop and regulate coolant flow/temperature to rack cold plates
B) To generate chilled water for the entire data center campus
C) To convert AC utility power to DC power for GPU racks
D) To exhaust hot air from the server room into the plenum

---

**Q20.** In a direct-to-chip liquid cooling system, the technology cooling loop supplying cold plates is often designed as a warm-water loop rather than a traditional chilled-water loop. Which supply temperature range is most commonly targeted to enable energy-efficient, free-cooling-capable warm-water operation?

A) 2-7°C, matching traditional chilled-water CRAC systems
B) 60-80°C, to maximize heat rejection efficiency
C) 90-100°C, near the boiling point of water
D) 25-40°C, a warm-water range that enables energy-efficient free cooling

---

**Q21.** Which statement correctly differentiates a rear-door heat exchanger (RDHx) from direct-to-chip (DTC) cold plate cooling?

A) RDHx removes heat directly from the GPU die via a cold plate, while DTC cools air exiting the rack
B) RDHx uses a liquid-cooled heat exchanger door to capture heat from air exiting the rear of the rack, while DTC cold plates remove heat directly from the chip surface via conductive contact
C) Both RDHx and DTC operate without any facility water connection
D) RDHx and DTC are functionally identical and differ only by vendor branding

---

**Q22.** A company needs to connect liquid cooling manifolds to a new row of GPU racks using quick-disconnect (QD) fittings between CDU supply/return lines and rack manifolds. Which practice BEST prevents coolant loss and air ingress during connection?

A) Use standard garden hose fittings to speed up installation
B) Leave fittings slightly loose to accommodate thermal expansion
C) Bleed the entire loop to atmospheric pressure before connecting any single fitting
D) Use dripless quick-disconnect fittings rated for the system and verify blind-mate alignment before engaging

---

**Q23.** A facility combines air-cooled and liquid-cooled racks in the same row, with GPUs on direct-to-chip cooling but CPUs, power supplies, and NICs still air-cooled. Which design element remains essential to manage the residual heat load not captured by cold plates?

A) Eliminate all airflow management since liquid cooling handles 100% of the heat load
B) Raise the facility water loop temperature to 90°C to compensate
C) Maintain hot/cold aisle containment with properly managed air cooling for residual heat from CPUs, power supplies, and other non-cold-plate components
D) Remove CRAC units entirely once any liquid cooling is introduced

---

**Q24.** A data center operations team is designing the liquid cooling architecture for a new GPU cluster. They need a component that physically separates the facility water loop (building chilled water) from the technology cooling loop (fluid that reaches the server cold plates), while also controlling flow rate, pressure, and temperature of the secondary loop. Which component performs this function?

A) Coolant Distribution Unit (CDU)
B) Rear-door heat exchanger
C) Hot aisle containment panel
D) Computer Room Air Handler (CRAH)

---

**Q25.** An AI factory is deploying racks with GPU power density exceeding 80 kW per rack. The design team is comparing rear-door heat exchangers (RDHx) against direct-to-chip cold plate liquid cooling. Which statement correctly describes why direct-to-chip cooling is preferred at these densities?

A) RDHx removes heat directly at the die surface, making it more efficient than cold plates at extreme densities
B) Direct-to-chip cooling eliminates the need for any facility water loop or CDU infrastructure
C) RDHx and direct-to-chip cooling have identical heat removal capacity, so the choice is based only on cost
D) Direct-to-chip cold plates remove heat at the component source before it is released into the room air, enabling far higher heat removal capacity per rack than air-based RDHx can achieve

---

**Q26.** A liquid-cooled GPU rack's leak-detection sensor triggers an alarm, and a technician confirms coolant pooling near a quick-disconnect fitting at the rear door heat exchanger. What is the correct immediate action?

A) Increase coolant flow to flush out the leak
B) Continue normal operation and document the leak for the next scheduled maintenance cycle
C) Isolate the affected cooling loop, stop coolant flow to that segment, and notify facility operations per the leak response procedure
D) Immediately power down all racks in the data hall regardless of leak location

---

**Q27.** Facility operations wants a single metric that quantifies how much of the total facility power draw is consumed by IT equipment versus overhead loads like cooling and lighting. Which metric should they track?

A) Mean Time Between Failures (MTBF)
B) Coefficient of Performance (COP)
C) Computational Fluid Dynamics (CFD) rating
D) Power Usage Effectiveness (PUE)

---

**Q28.** Which practice reflects correct routine maintenance for air-side cooling filters (e.g., CRAH unit intake filters) in an AI data center?

A) Replace filters only once every five years regardless of airflow readings
B) Never replace filters unless the CRAH unit completely fails
C) Inspect and replace air filters according to the manufacturer's schedule or when differential pressure readings exceed specified thresholds
D) Clean filters with water and immediately reinstall them wet to save time

---

**Q29.** A building management system (BMS) alert shows a rack manifold temperature sensor exceeding its warning threshold. What is the correct first step per standard fault-awareness and escalation procedure?

A) Immediately shut down the entire row without verifying the alarm
B) Verify the alarm against the BMS/CDU dashboard, check for corroborating readings, and escalate to site operations per the documented procedure
C) Ignore the alert since a single sensor reading is rarely significant
D) Manually override the cooling setpoint to the maximum without investigation

---

**Q30.** A cooling design specifies N+1 redundancy for its coolant distribution unit (CDU) pumps. What does this mean?

A) Two fully independent and simultaneously active systems with no shared components
B) One additional unit of capacity beyond the minimum required (N) to allow a single unit to fail or be serviced without loss of function
C) A system with no redundant components, relying solely on preventive maintenance
D) Redundancy applied only to the electrical switchgear, not cooling equipment

---

**Q31.** Which Uptime Institute tier classification describes a data center design where any single component can be taken offline for planned maintenance without disrupting IT operations, but the facility is not protected against multiple simultaneous failures?

A) Tier III
B) Tier I
C) Tier II
D) Tier IV

---

**Q32.** A data center technician monitoring the building management system receives an alert that a leak sensor has triggered inside a rack housing a direct-to-chip liquid cooling manifold. The GPU servers in that rack are still running and showing normal thermal readings. What is the BEST immediate action per standard operations and maintenance practice?

A) Immediately isolate the affected cooling loop using the local shutoff valves, notify the facilities/escalation team, and prepare to safely power down affected nodes if coolant loss continues
B) Wait until the next scheduled maintenance window to inspect the rack, since thermal readings are still normal
C) Increase the fan speed on the CRAH units serving that row to compensate for any potential coolant loss
D) Remotely reboot the affected GPU servers to clear the alert before investigating further

---

**Q33.** A data center technician arrives at a PDU panel to perform scheduled maintenance and notices the breaker has no lockout device or tag applied, though the work order states the circuit should already be de-energized and locked out by the electrical team. What is the correct course of action?

A) Apply their own personal lock and tag, then proceed with the work since the circuit should be de-energized per the work order
B) Use a non-contact voltage tester themselves to confirm de-energization, then proceed without a lock
C) Proceed with the work but wear arc-flash rated PPE as a precaution instead of verifying lockout status
D) Treat the circuit as energized, stop work, and escalate to the authorized electrical team to verify and apply lockout/tagout before any work begins

---

**Q34.** While walking the hot aisle, a technician notices a small pool of coolant forming beneath a quick-disconnect fitting on a direct-to-chip liquid cooling manifold. The technician is not trained or authorized on the CDU/liquid cooling system. What should they do first?

A) Attempt to re-seat the quick-disconnect fitting to stop the leak since it appears minor
B) Immediately notify the facilities/mechanical team responsible for the liquid cooling system and follow the site leak-response procedure
C) Shut down the entire row's power distribution unit to protect equipment before anyone arrives
D) Wipe up the coolant and continue their rounds, noting it in the log for the next shift

---

**Q35.** In arc-flash safety terminology, what does the 'arc flash boundary' represent?

A) The distance from an energized source at which incident energy could cause a second-degree burn to unprotected skin
B) The physical distance within which only licensed electricians are permitted to enter the room
C) The minimum clearance required between IT racks and electrical switchgear for airflow purposes
D) The boundary marking where liquid cooling piping must be kept separate from electrical conduit

---

**Q36.** Who is authorized to apply and remove lockout/tagout (LOTO) devices on a data center electrical breaker feeding a GPU rack?

A) Any data center technician on shift, as long as they notify their supervisor afterward
B) Only personnel formally qualified and authorized under the facility's LOTO program for that specific equipment
C) The IT operations team, since they are responsible for the GPU hardware being serviced
D) Whoever physically arrives first at the breaker panel during the maintenance window

---

**Q37.** A technician must enter an area near open, energized high-voltage switchgear to take a thermal reading. Based on the facility's arc-flash risk assessment for that equipment, what determines the correct PPE category to wear?

A) The technician's personal preference for comfort during the task
B) The PPE category used most recently by a coworker performing unrelated work nearby
C) The incident energy level and arc-flash risk category documented for that specific equipment in the facility's arc-flash study
D) A generic standard PPE level applied uniformly across all electrical equipment in the data center

---

**Q38.** An IT technician needs to power down a GPU rack's PDU branch circuit to perform a GPU module swap. The branch circuit also feeds the liquid cooling CDU pump controller for that row. What is the correct way to coordinate this work?

A) Power down the PDU branch immediately since the IT technician is authorized for GPU hardware changes
B) Submit a formal work permit and coordinate directly with both the electrical and mechanical/cooling teams before any power-down occurs
C) Inform the mechanical team after the power-down is complete, since the IT task takes priority
D) Proceed with the PDU power-down but leave the CDU pump controller running on a separate temporary feed without notifying mechanical staff

---

**Q39.** A data center technician is performing routine visual inspection of IT racks and notices a small coolant leak dripping from a quick-disconnect fitting on a direct-to-chip liquid cooling manifold. The technician is trained on general facility walkthroughs but is not certified on the liquid cooling CDU or coolant distribution system. What should the technician do?

A) Place a drip pan under the leak, note the rack ID, and immediately escalate to the certified mechanical/cooling team while restricting access to the area
B) Attempt to tighten the fitting slightly to stop the drip, then continue the walkthrough and mention it at the end of shift
C) Shut down the CDU themselves to stop coolant flow, since any delay could damage GPUs
D) Ignore it since it is a small drip and coolant leaks are expected to self-seal over time

---

**Q40.** What primarily distinguishes an AI factory from a traditional enterprise data center?

A) It uses exclusively liquid cooling systems with no air cooling at all
B) It only runs AI inference workloads and never training workloads
C) It eliminates the need for redundant power supplies entirely
D) It is architected around extreme power density and heat rejection requirements driven by GPU compute at scale

---

**Q41.** An NVIDIA GB200 NVL72 rack-scale system has an approximate total power draw per rack of:

A) 10-15 kW
B) 40-50 kW
C) Approximately 120 kW
D) 500 kW

---

**Q42.** A data center team is planning to deploy racks with power density exceeding 80 kW each for a new GPU training cluster. Which cooling approach BEST meets this requirement?

A) Direct-to-chip liquid cooling supported by Coolant Distribution Units (CDUs)
B) Standard raised-floor air cooling using CRAC units
C) Free air cooling using outside ambient air only
D) Increasing rack spacing to improve passive airflow

---

**Q43.** Which component in an AI factory's liquid cooling infrastructure manages coolant flow, pressure, and heat exchange between facility water and rack-level coolant loops?

A) Power Distribution Unit (PDU)
B) Coolant Distribution Unit (CDU)
C) Uninterruptible Power Supply (UPS)
D) Rack-level busway

---

**Q44.** An organization is scaling a GPU training cluster from a single rack to a multi-rack pod for large language model training. Which factor becomes MOST critical to maintain compute efficiency across racks?

A) Increasing ambient room temperature to save energy
B) High-bandwidth, low-latency interconnect (e.g., InfiniBand/NVLink) between racks
C) Reducing the number of power circuits per rack
D) Switching to lower-density, air-cooled racks for simplicity

---

**Q45.** Which metric is commonly used to measure the overall energy efficiency of an AI factory's power and cooling infrastructure?

A) FLOPS per rack
B) NVLink bandwidth
C) GPU utilization percentage
D) PUE (Power Usage Effectiveness)

---

