## Chapter 7 Cheat Sheet: CDUs, Manifolds, RDHx, Containment

### Core Components
| Component | Function | Touches Chip Directly? |
|---|---|---|
| CDU | Isolates facility water loop (FWS) from technology cooling loop (TCS); pumps, filters, monitors | No |
| Manifold | Splits CDU supply/return to multiple racks (horizontal row + vertical in-rack), terminates in quick disconnects (QDs) | No |
| Direct-to-chip (D2C) | Cold plates mounted on GPU/CPU die, liquid absorbs heat at source | Yes |
| Rear-door heat exchanger (RDHx) | Air-to-liquid coil on rack rear, cools exhaust air before it re-enters room | No |
| Hot/cold aisle containment | Physically separates hot exhaust and cold supply air streams for air-cooled gear | No |

### CDU Placement Options
- **In-rack CDU**: integrated into the compute rack itself (common for GB200 NVL72-class racks)
- **Row/in-row CDU**: serves multiple adjacent racks via manifolds
- **Room-level CDU**: large central unit serving many rows

### Density Guidance (approximate, exam-style rules of thumb)
- Air cooling alone: viable up to roughly 15-20 kW/rack
- Passive RDHx: moderate density, generally well below 80-100 kW/rack
- Direct-to-chip: required for very high density; GB200 NVL72-class racks run roughly 120-140 kW/rack

### Loop Naming
- **FWS** (Facility Water System) = building/chiller side
- **TCS** (Technology Cooling System) = IT/rack side
- CDU sits between FWS and TCS, maintaining separate pressure/chemistry/flow

### Leak Detection — Placement Priorities
1. Under/near manifold and quick-disconnect (QD) connections
2. CDU drip trays / basin
3. Raised floor beneath rack plumbing
4. Rack base pans where applicable

### Redundancy
- CDU redundancy: **N+1** or **2N** — allows isolation/service of one unit without a cooling outage
- Mirrors power infrastructure redundancy philosophy (same N+1/2N logic)

### Power/Cooling Bring-Up Sequence
1. Validate FWS and TCS loops operational
2. Confirm CDU setpoints, flow, pressure nominal
3. Perform leak test on all rack connections
4. Ramp GPU power incrementally while monitoring thermal telemetry
5. Full load only after cooling stability confirmed

### Common Exam Traps
- Confusing RDHx (air-to-liquid at rack rear) with direct-to-chip (liquid-to-die)
- Assuming liquid-cooled rooms need no air containment — air-cooled peripheral gear (NICs, storage, PSUs) still benefits from hot/cold aisle containment
- Assuming a single CDU with no redundancy is acceptable for production-scale GPU clusters
- Forgetting cooling validation must precede full power ramp, not follow it
