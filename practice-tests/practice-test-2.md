# Practice Test 2: NCA-APC: AI Power & Cooling Associate Exam Prep

- **Questions:** 45
- **Time limit:** 90 minutes
- **Passing score:** 70%%

> Answers are in `answer-key-2.md`. Track results in `score-tracker.md`.

---

**Q1.** A technician is commissioning a new liquid-cooled GPU rack. Before connecting the technology cooling loop to the GPU compute trays, what is the correct sequence for verifying the facility-side manifold and quick-disconnect fittings?

A) Connect all compute trays to the loop first, then pressurize the entire loop at once to save time
B) Pressurize and hold-test the facility-side manifold and quick disconnects with coolant, inspecting all joints for leaks, before mating to compute trays
C) Skip the pressure test since quick-disconnect fittings are leak-tested at the factory and need no field verification
D) Apply full IT load for 24 hours as the primary method of leak detection

---

**Q2.** During receiving and staging of MGX-based GPU systems, a shock/tilt indicator on one crate shows it exceeded the allowed threshold during transit. What is the correct next step per standard installation practice?

A) Proceed with installation since the external packaging shows no visible damage
B) Power on the system immediately to confirm whether internal damage occurred
C) Remove the indicator label and continue installation, noting the issue in the ticket afterward
D) Quarantine the unit, document the indicator status, and notify the vendor/logistics team for inspection before installing it

---

**Q3.** Before energizing a newly installed overhead busway power whip feeding a row of GPU racks, which check is mandatory per standard commissioning practice?

A) Confirm the whip's jacket color visually matches the rack nameplate color code
B) Verify phase rotation and voltage at the tap-off box with a meter, and confirm proper torque on all busway plug-in unit connections
C) Apply the full rated IT load immediately to confirm the busway can handle capacity
D) Bypass the busway's integral branch breaker temporarily to speed up initial energization

---

**Q4.** Which test should be performed on newly installed rack power cabling and PDU circuits before first power-on, to verify electrical safety?

A) A simple continuity check with a multimeter only
B) A thermal imaging scan while the circuit is de-energized
C) An insulation resistance (megger) test to verify there are no shorts or insulation breakdown before energizing
D) A visual inspection of connector color-coding only

---

**Q5.** What best differentiates 'commissioning' from 'acceptance testing' during the handoff of a new AI cluster installation to operations?

A) They are the same process performed twice for redundancy
B) Commissioning applies only to cooling systems while acceptance testing applies only to electrical systems
C) Acceptance testing is performed by the vendor before shipment, while commissioning happens only after a full year of operation
D) Commissioning verifies that installed systems function per design intent; acceptance testing is the formal validation and sign-off confirming the system meets contractual/performance requirements before handoff to operations

---

**Q6.** A technician is about to energize a newly installed busway feeding a row of GPU racks, but the rack frames have not yet been bonded to the facility grounding grid. What is the correct action?

A) Energize the busway first since grounding is only required once IT equipment is connected
B) Bond all rack frames to the facility grounding grid and verify grounding continuity before energizing the busway
C) Use the busway's neutral conductor as the equipment grounding path to save installation time
D) Only bond racks that will have liquid-cooling manifolds, since air-cooled racks do not require grounding

---

**Q7.** A team is installing a new row of liquid-cooled MGX-based GPU systems fed by a CDU secondary loop. Before connecting any GPU compute trays to the loop, which commissioning step should be performed first?

A) Connect all GPU trays to the loop and run the CDU at full flow immediately, since any leaks will surface quickly under live flow
B) Skip field leak testing because CDUs are factory pressure-tested and field verification is redundant
C) Install blanking plates or dummy loop connectors in place of the trays and pressure/leak-test the secondary loop before any server is connected
D) Fill the loop with coolant and perform only a brief 5-minute visual inspection of fittings before connecting trays

---

**Q8.** A technician is integrating new power whips from an overhead busway into a row of liquid-cooled racks inside a cold-aisle containment system. Which practice is MOST likely to surface as a problem during the post-installation airflow verification step of commissioning?

A) Routing the whips through dedicated overhead cable trays that run outside the containment envelope
B) Terminating the whips at an end-of-row PDU mounted outside the containment boundary
C) Labeling each whip with its source busway tap and destination rack PDU circuit before pulling cable
D) Cutting unsealed penetrations directly through the containment roof panels to drop whips into the cold aisle

---

**Q9.** A newly installed liquid-cooled GPU row is ready for handoff from the installation team to the operations team. Which step is a required part of commissioning before that handoff is considered complete?

A) Loading the full AI training workload onto the row immediately to validate performance under real conditions
B) Verbally confirming completion to the operations lead without producing written test records
C) Deferring leak testing of the secondary loop until the first scheduled maintenance window after handoff
D) Executing a documented N+1 cooling redundancy failover test confirming the secondary pump/CDU takes over without interruption

---

**Q10.** An AI factory operator requires that the complete failure of one entire power path — including its UPS, PDU, and distribution — must not impact rack uptime, with fully independent redundant paths available at every stage of delivery. Which redundancy topology satisfies this requirement?

A) N+1 redundancy
B) 2N redundancy
C) N redundancy
D) Distributed redundant (catcher) topology

---

**Q11.** Within the power chain feeding an AI factory, which component converts utility-supplied high voltage down to a lower voltage suitable for facility distribution, upstream of the switchgear that routes and protects downstream circuits?

A) Transformer
B) Busway
C) UPS
D) PDU

---

**Q12.** A new rack housing AI GPU servers is specified to draw a sustained 120kW, compared to a traditional enterprise server rack load of 5–10kW. Which rack-level power distribution configuration is appropriate for this density?

A) A single 208V, 30A PDU whip circuit (approximately 7.2kW capacity)
B) Standard 120V, 20A branch circuits run directly to each server
C) A high-density, three-phase busway system feeding multiple redundant rack PDUs
D) A single N-rated UPS output breaker feeding the rack directly

---

**Q13.** Why do racks of AI GPU servers typically draw dramatically higher power density than traditional enterprise CPU server racks?

A) GPU servers require more rack units of physical space per server than CPU servers
B) GPU servers use exclusively higher-voltage power feeds than CPU servers
C) GPUs have significantly higher per-chip TDP, and multiple GPUs are packed densely per server, multiplying total power draw compared to CPU-only compute
D) AI workloads run continuously on UPS battery discharge instead of utility power

---

**Q14.** A facility's critical IT load is 1500kW. Facility engineers plan to use UPS modules rated at 500kW each. Which configuration correctly implements N+1 redundancy for this load?

A) 4 UPS modules (3 required to carry the load, plus 1 redundant spare)
B) 2 UPS modules (2 x 500kW = 1000kW total capacity)
C) 3 UPS modules, all required to carry the load with no spare capacity
D) 6 UPS modules configured as two fully independent 3-module paths

---

**Q15.** Which component in the AI factory power chain provides medium/high-voltage circuit protection and fault isolation, routing power between the utility transformer and downstream UPS/distribution equipment?

A) Switchgear
B) Rack PDU
C) Busway
D) Power distribution unit (PDU)

---

**Q16.** A new AI factory is being designed for a GPU cluster that must remain fully operational during scheduled maintenance on any UPS module, with zero reduction in fault tolerance at any point during that maintenance window. Which power redundancy topology BEST satisfies this requirement?

A) N+1 redundancy, where one extra UPS module covers the load of any single failed unit
B) Parallel redundant (catcher system) UPS configuration sharing a common output bus
C) 2N redundancy, where two fully independent and separately sized power paths each support the entire critical load
D) N redundancy, sized exactly to the measured critical load with no spare capacity

---

**Q17.** A facility is retrofitting a hall to house NVIDIA GB200 NVL72 racks drawing up to 120kW per rack. The existing rack-level power distribution consists of traditional branch-circuit PDUs rated for roughly 10kW per rack. Which infrastructure change is required at the rack power distribution layer to properly support the new density?

A) Replace the low-amperage branch-circuit PDUs with an overhead busway system feeding high-amperage rack PDUs sized for the new density
B) Increase UPS battery runtime to cover longer outages at the higher load
C) Add several additional 10kW-rated branch-circuit PDUs into the same rack to sum to 120kW
D) Deploy additional CRAC units in the hall to handle the higher thermal output

---

**Q18.** A data center's facility water system (FWS) supplies water at 20°C sourced from a cooling tower with variable water quality and pressure fluctuations. The IT racks use direct-to-chip cold plates that require strict coolant purity and stable pressure. Which component should sit between the FWS and the rack-level technology cooling system (TCS) to protect the GPUs?

A) Rear-door heat exchanger
B) Coolant distribution unit (CDU)
C) Hot aisle containment panel
D) In-row CRAH unit

---

**Q19.** An operator wants to add liquid cooling capability to an existing row of air-cooled servers without replacing server chassis or installing cold plates on each component, as a stopgap before a full direct-to-chip retrofit. Which solution best fits this requirement?

A) Direct-to-chip cold plates
B) Immersion cooling tank
C) CDU with manifold distribution
D) Rear-door heat exchanger (RDHx)

---

**Q20.** A CDU maintains a secondary (technology loop) supply temperature with a constant approach temperature of 7°C relative to the facility water supply. GPU cold plates are rated for a maximum inlet temperature of 45°C. During a cooling tower fault, facility water temperature rises from 25°C to 40°C. Assuming the approach temperature stays constant, what is the most likely consequence?

A) Technology loop supply reaches ~47°C, exceeding cold plate max inlet rating
B) No impact, CDU heat exchanger fully compensates regardless of facility temp
C) Technology loop supply will drop since CDU inversely regulates
D) GPUs will automatically switch to air cooling fallback

---

**Q21.** Air cooling via raised floor and CRAH units is typically effective only up to roughly 15-20 kW per rack. Modern AI factory rack-scale systems (e.g., NVIDIA GB200 NVL72-class systems) can exceed how many kW per rack, making liquid cooling effectively mandatory?

A) 25 kW
B) 100+ kW
C) 10 kW
D) 40 kW

---

**Q22.** During installation of a direct-to-chip liquid cooling system, technicians connect cold plate hoses to the rack manifold using quick disconnect (QD) fittings near energized GPU hardware. Which property of these QDs is most critical for preventing coolant spillage during connection and disconnection?

A) High flow rate rating
B) Dripless (dry-break) sealing design
C) Compatibility with PG25 coolant only
D) Color-coded supply/return labeling

---

**Q23.** A data center implements direct-to-chip liquid cooling that removes approximately 80% of total IT heat load via liquid. The remaining 20%, from power supplies, VRMs, memory, and NICs, is still rejected to air. Which practice remains necessary despite the dominant liquid cooling loop?

A) Disabling server fans entirely
B) Complete elimination of CRAH units
C) Hot/cold aisle containment to manage residual air-cooled heat load
D) Removal of all raised floor tiles

---

**Q24.** A hyperscale AI factory deploys direct-to-chip liquid cooling to GPU racks running at extreme density. The facility water system (FWS) serving the building has inconsistent water quality, pressure fluctuations, and is shared across multiple building systems. Which component should be used to isolate the technology cooling system (TCS) loop that directly services the GPU cold plates from the FWS, while still allowing heat to transfer out of the TCS loop into the facility loop?

A) Rear-door heat exchanger mounted on each rack
B) Hot aisle containment panels sealing the rack row
C) Coolant distribution unit (CDU) with an integrated heat exchanger separating primary and secondary loops
D) Manifold with isolation valves only, routed directly to the FWS supply

---

**Q25.** A facilities engineer is sizing cooling for a new GPU rack using direct-to-chip cold plates. Leadership asks whether the rack's air-cooling infrastructure (CRAC/CRAH units, hot/cold aisle containment) can be fully removed since liquid cooling is being installed. What is the technically correct response?

A) No, direct-to-chip cold plates typically capture only about 70-80% of heat load; remaining heat from components like VRMs, DIMMs, and NICs still requires air cooling
B) Yes, direct-to-chip cold plates typically capture 95-100% of total heat load, so air cooling can be eliminated entirely
C) No, cold plates only capture about 30-40% of heat load, making liquid cooling impractical without immersion backup
D) Yes, but only if rear-door heat exchangers are also removed, since cold plates always capture 100% of heat regardless of rack design

---

**Q26.** A CDU's secondary-loop particulate filter shows differential pressure trending from 3 psi to 11 psi over six weeks while flow rate has dropped 15%. Rack inlet temperatures are still within spec. What is the correct operational response?

A) Ignore the trend since inlet temperatures remain within spec
B) Schedule the filter for replacement before flow degrades further and triggers a low-flow fault
C) Increase pump speed to compensate for the pressure drop and leave the filter in place
D) Shut down the entire row immediately and declare an emergency outage

---

**Q27.** A facility wants to detect a liquid-cooling leak as early as possible, ideally inside the rack before any fluid reaches the raised floor or ceiling. Which sensor placement BEST achieves this?

A) An optical/rope-style leak sensor routed along the base of the rack enclosure near manifold connections
B) A smoke detector mounted in the ceiling plenum above the row
C) A humidity sensor placed in the CRAH unit's return air stream
D) A water sensor installed under the raised floor tiles of the row

---

**Q28.** A row is served by N+1 redundant CDUs. A technician is assigned to take one CDU offline for scheduled descaling. What must be verified BEFORE isolating that unit?

A) That the facility chilled water supply is running at its maximum design temperature
B) That all GPU workloads in the row have been migrated to a different data center
C) That the CDU being removed has the lowest serial number in the group
D) That the remaining CDUs can handle 100% of the row's current flow and heat load without exceeding their rated capacity

---

**Q29.** A cooling subsystem has a Mean Time Between Failures (MTBF) of 8,000 hours and a Mean Time To Repair (MTTR) of 4 hours. Which availability figure does this correspond to, and what does it illustrate about uptime math?

A) Approximately 99.5% — showing that MTTR has a larger impact on availability than MTBF in this case
B) Exactly 100% — redundant systems are assumed to never go down regardless of MTTR
C) Approximately 50% — because any failure counts as half the operating period
D) Approximately 99.95% — showing that even with occasional failures, fast repair times keep availability very high

---

**Q30.** Monthly coolant sampling shows conductivity has risen steadily from 5 µS/cm to 40 µS/cm over three sampling cycles, while pH and particulate counts remain nominal. What does this trend most likely indicate, and what is the correct action?

A) Likely onset of metal corrosion or ionic contamination in the loop — escalate for fluid analysis and corrosion inspection
B) Normal seasonal variation — no action needed since pH is still nominal
C) A sign the coolant needs to be diluted with more glycol to restore conductivity
D) A sign the CDU heat exchanger plates need to be replaced immediately with no further testing

---

**Q31.** GPU junction temperature alarms are gradually rising across every node in one specific row, while the CDU's main supply temperature to the row remains at its setpoint. All other rows in the facility are normal. What should operations investigate FIRST?

A) Check for a partially closed valve or restriction in that row's secondary-loop manifold reducing flow to the row
B) Replace thermal paste on each GPU in the affected row
C) Lower the data center's overall room temperature setpoint
D) Assume it is a software monitoring bug and restart the telemetry agent on each node

---

**Q32.** A rack-level coolant leak-detection sensor at the base of a CDU triggers an audible alarm. The technician inspects the area and finds no visible coolant pooling on the floor, but notes the room's relative humidity has been running high that day. Per operations and maintenance best practice, what should the technician do?

A) Power down the entire row's PDUs immediately to eliminate any electrical risk from the suspected leak
B) Silence the alarm and log it as a false positive since no coolant pooling is visible on the floor
C) Reset the leak sensor and increase its polling interval to reduce future nuisance alerts
D) Isolate the affected cooling loop per the leak-response procedure, then check the room's dew point and humidity to determine whether condensation—not a true leak—triggered the conductivity sensor

---

**Q33.** While walking through a live data center hall, a technician notices a small coolant drip near a rack's liquid-cooling manifold during normal operation. The technician is IT-trained only, not certified on mechanical/CDU systems. What is the correct action?

A) Attempt to tighten the fitting themselves since they are already standing in the aisle
B) Immediately de-energize the rack's power feed to stop the coolant flow
C) Declare the area a hazard, stop work nearby, and notify the mechanical/facilities team as the authorized responder for liquid-cooling issues
D) Continue the scheduled firmware update task and report the leak at the end of the shift

---

**Q34.** An arc-flash hazard label on an electrical panel specifies that Category 2 PPE is required for any work on the energized equipment. An IT technician who has not completed arc-flash PPE training needs to inspect a GPU rack fed from that panel. What should the technician do?

A) Wear any available safety glasses and proceed since the inspection is brief
B) Decline to open or work inside the labeled hazard boundary and request a qualified, authorized person perform or supervise the task
C) Borrow Category 2 PPE from an electrician and perform the inspection independently
D) Use Category 1 PPE instead, since the inspection is lower-risk than full panel work

---

**Q35.** During scheduled rack maintenance, a failed power shelf must be replaced, requiring the rack's PDU circuit breaker to be locked out first. Who is authorized to perform the lockout/tagout on this electrical circuit?

A) A qualified electrical worker authorized under the facility's LOTO program
B) The IT technician performing the hardware swap, using their own padlock and tag
C) Any team member physically present, as long as a tag is applied to the breaker
D) The shift supervisor, by verbally confirming the breaker is in the off position

---

**Q36.** During a maintenance window on a liquid-cooled GPU cluster, a CDU alarm indicates a secondary loop pressure fault. The on-site IT operations technician is not certified on CDU/mechanical systems. What is the correct first action?

A) Reset the alarm from the CDU HMI and continue the planned IT maintenance
B) Manually isolate the affected manifold valves to stop pressure buildup
C) Pause work in the affected area and escalate to the mechanical/facilities team responsible for the CDU
D) Shut down all GPU nodes on the loop immediately without notifying any other team

---

**Q37.** Before any team member begins electrical work inside a high-voltage switchgear room, which permit-to-work condition must be verified first?

A) That the technician's badge grants general data center floor access
B) That the work is logged in the change management ticket, regardless of isolation status
C) That the permit was issued by an authorized issuer and specifies the confirmed isolation points for that specific task
D) That a second technician is present as a witness, even without an issued permit

---

**Q38.** An electrical team completes de-energization of a power distribution path, and the mechanical team must now perform CDU work on the same rack row. What is the correct handoff practice between the two teams?

A) Verbal confirmation between the two team leads is sufficient to proceed
B) The mechanical team re-verifies isolation independently without consulting the electrical team's documented status, to save time
C) A formal, documented handover (e.g., signed LOTO transfer/log) confirming isolation status is exchanged between outgoing and incoming teams
D) No handoff is needed if both teams are working the same shift

---

**Q39.** A mechanical technician is dispatched to investigate a coolant alarm on a rear-door heat exchanger. The alarm panel is mounted inside a posted arc-flash boundary where an electrician is actively performing energized voltage testing under a valid work permit. The technician is not electrically qualified and holds no LOTO authorization for this circuit. What is the correct action?

A) Wait outside the arc-flash boundary, contact the permit-holding electrician or site supervisor to request authorized access or have the panel silenced, and do not enter until cleared
B) Put on arc-rated PPE rated for the posted incident energy level and enter the boundary briefly to silence the alarm, since the work is unrelated to the electrical task
C) Apply a personal lockout tag to the coolant distribution unit breaker to isolate it, then proceed to service the alarm
D) Ask the electrician to pause their test momentarily so the technician can quickly step in and reset the alarm without PPE

---

**Q40.** A data center operator is migrating from traditional air-cooled servers (roughly 8-10kW per rack) to NVIDIA GB200 NVL72 racks (approximately 120kW per rack). Which infrastructure change is mandatory to safely operate at this new density?

A) Add more CRAC (computer room air conditioner) units to the existing hot aisle
B) Implement direct-to-chip liquid cooling to remove heat at the source
C) Space the new racks farther apart to allow more airflow between them
D) Deploy rear-door heat exchangers as the sole cooling mechanism

---

**Q41.** NVIDIA uses a specific term to describe a GPU data center that converts electricity and raw data into tokens or intelligence as its output, in the same way a traditional factory converts raw materials into finished goods. What is this term?

A) Edge computing site
B) Hyperscale data center
C) Colocation facility
D) AI Factory

---

**Q42.** A traditional enterprise rack draws approximately 10kW. An NVIDIA GB200 NVL72 rack draws approximately 120kW. Roughly how many times greater is the power density of the AI factory rack compared to the traditional rack?

A) About 2x
B) About 5x
C) About 50x
D) About 12x

---

**Q43.** A customer is confused about why building a new AI factory requires negotiating dedicated medium/high-voltage utility feeds and substation-level upgrades, rather than simply ordering additional standard utility service like a typical office building expansion. What is the best explanation?

A) Rows of high-density GPU racks aggregate into tens of megawatts of demand per cluster, exceeding what standard transformer and feeder sizing was designed to support
B) AI factories require three-phase power, which standard utility service cannot provide
C) GPUs operate exclusively on DC power, requiring a separate utility arrangement
D) Cooling towers require special electrical permits that standard contracts do not cover

---

**Q44.** Industry and NVIDIA infrastructure guidance commonly cites an approximate rack power density threshold above which air cooling alone becomes impractical without supplemental or full liquid cooling. Which value is closest to this commonly cited crossover point?

A) ~5kW per rack
B) ~30kW per rack
C) ~15kW per rack
D) ~100kW per rack

---

**Q45.** Beyond GPU compute itself, which set of physical infrastructure building blocks must all scale together in an AI factory to avoid becoming a performance bottleneck?

A) Storage capacity, HR systems, and physical security
B) Virtualization layer, container orchestration, and software scheduling
C) Rack enclosures, cabling pathways, and raised flooring only
D) Power delivery, cooling infrastructure, and high-speed networking fabric

---

