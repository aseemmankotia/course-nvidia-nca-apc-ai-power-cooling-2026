# Chapter 5 Cheat Sheet: Rack Power Distribution & GPU Rack Density

## PDU Feature Hierarchy
| Type | Monitoring | Remote Control |
|---|---|---|
| Basic | None | No |
| Metered | Total load only (local display) | No |
| Monitored | Per-outlet metering | No |
| Switched | Per-outlet metering | Yes (on/off) |

## Rack vs Floor PDU
| Component | Role |
|---|---|
| Floor PDU | Large standalone unit; steps down/distributes power to multiple racks |
| Rack PDU | Mounted in/on one rack; distributes power to individual devices |
| Busway | Overhead busbar with pluggable tap boxes; flexible row-level distribution |
| Power Whip | Flexible cable from tap box/floor PDU to rack PDU |

## Power Density Benchmarks (kW per rack)
| Rack Type | Typical Power |
|---|---|
| Traditional air-cooled enterprise rack | 5–10 kW (up to ~15 kW high density) |
| Air-cooled GPU rack (e.g., multiple HGX H100 servers) | ~30–40 kW |
| Liquid-cooled NVIDIA GB200 NVL72 rack | ~120 kW |

**Why GPU racks draw more power:** High per-GPU TDP (hundreds of watts) × high GPU count per server × high server density per rack. Not a voltage difference — a TDP/density difference.

## Circuit Breaker & Continuous Load Rule
- NEC 80% Rule: continuous loads (3+ hrs) must not exceed 80% of breaker rating.
- Example: 30A breaker → max continuous provisioning = 24A.
- Example: 100A, 415V 3-phase tap ≈ 71.9 kVA → × 0.8 ≈ 57.5 kW usable.
- Always calculate derated capacity BEFORE comparing to a target rack's kW requirement.

## Role Boundary: Technician vs Electrical Engineer
| Task | Responsible Party |
|---|---|
| Plugging in/connecting whips | Technician |
| Monitoring load levels | Technician |
| Verifying available circuit/busway capacity for new load | Electrical Engineer |
| Designing new circuits, breaker sizing | Electrical Engineer |
| Approving rack power increases | Electrical Engineer |

**Golden Rule:** If a power decision changes capacity, wiring, or breaker sizing — escalate. Technicians connect and monitor; engineers design and approve.

## Common Exam Traps
1. Relying on a breaker trip as a 'capacity check' instead of proactive verification.
2. Confusing Monitored PDU (metering only) with Switched PDU (metering + control).
3. Forgetting the 80% continuous load derating when sizing circuits.
4. Underestimating the power gap between traditional (5–10kW) and GPU liquid-cooled racks (~120kW).
