## AI Factory Fundamentals — Cheat Sheet

### Exam Domain Weight
| Domain | Weight |
|---|---|
| AI Factory Fundamentals | ~14% |

### Traditional Data Center vs AI Factory
| Attribute | Traditional DC | AI Factory |
|---|---|---|
| Rack power | ~5-10 kW | ~80-130+ kW |
| Cooling | Air (CRAC/CRAH) | Liquid (direct-to-chip/immersion) mandatory above ~20-30 kW |
| Design goal | Host diverse IT workloads | Maximize AI output (training throughput/inference tokens) |
| Subsystem design | Often independently scaled | Compute, power, cooling, networking co-designed |

### Power Density Thresholds
| Density | Cooling Requirement |
|---|---|
| 5-10 kW/rack | Standard air cooling |
| 20-30 kW/rack | Air cooling ceiling — practical limit |
| 40-130+ kW/rack | Liquid cooling mandatory (direct-to-chip, immersion) |
| ~120 kW/rack | Example: GB200 NVL72-class rack-scale system |

### Four Building Blocks of an AI Factory
1. **Compute** — GPUs, servers, rack-scale systems
2. **Power** — delivery, PDUs, transformers, UPS sizing
3. **Cooling** — air vs liquid, CDUs, piping
4. **Networking** — GPU interconnects (NVLink, InfiniBand), topology, cable/fiber runs

### Interdependency Chain (memorize this order)
GPU density ↑ → Power draw ↑ → Heat output ↑ → Cooling method (liquid) → Rack layout/spacing → Networking cable lengths/topology

### Common Exam Traps
- Choosing 'add more CRAC units' or 'more rack spacing' instead of liquid cooling at high density
- Assuming subsystems (power/cooling/networking/compute) can be scaled independently
- Confusing domain weight (14%) with a higher-weighted domain
- Thinking any GPU server = AI factory (requires co-designed infrastructure, not just presence of GPUs)

### Design Priority Order for New AI Factory Build
1. Power delivery sized to target rack density
2. Cooling capacity (liquid, if >20-30 kW/rack)
3. Compute layout/rack placement
4. Networking topology and cabling
