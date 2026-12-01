# Chapter 8 Cheat Sheet: Monitoring, Maintenance & Leak Response

## Operator Scope: Awareness vs. Repair
| Task | Operator (NCA-APC level) | Certified Technician |
|---|---|---|
| Read dashboards / identify anomalies | ✅ | ✅ |
| Acknowledge alerts, log incident | ✅ | ✅ |
| Isolate loop via pre-trained emergency procedure | ✅ (if authorized) | ✅ |
| Replace filters, coolant, O-rings | ❌ | ✅ |
| Diagnose root cause / repair hardware | ❌ | ✅ |
| Escalate to facilities/engineering | ✅ (required) | — |

**Golden rule:** When in doubt — escalate, don't repair.

## Uptime Institute Tier Reference
| Tier | Availability | Downtime/Year | Redundancy |
|---|---|---|---|
| I | 99.671% | ~28.8 hrs | None |
| II | 99.741% | ~22.0 hrs | Redundant components |
| III | 99.982% | ~1.6 hrs | N+1, concurrently maintainable |
| IV | 99.995% | ~0.4 hrs | 2N, fault tolerant |

## Key Telemetry Monitoring Points
- **Power:** rack-level kW draw, PDU load %, GPU power (nvidia-smi)
- **Thermal:** GPU core temp, coolant inlet/outlet temp, delta-T across CDU
- **Flow:** coolant flow rate (L/min), pressure differential across loop
- **Leak:** rope/drip sensors at CDU base, manifold, rack floor; moisture/conductivity sensors

**Exam rule:** Flow/pressure deviation = *earliest* leak indicator, before visible drip sensors trigger.

## Leak Response Procedure (Standard Order)
1. Acknowledge alarm in DCIM/monitoring system
2. Isolate affected loop **only if trained/authorized** (e.g., emergency shutoff valve)
3. Escalate immediately to certified cooling technician / facilities on-call
4. Do **not** attempt diagnosis, disassembly, or repair
5. Document incident per operations handbook

## Common Commands for Telemetry
```bash
nvidia-smi -q -d TEMPERATURE,POWER   # GPU temp & power
ipmitool sensor list                 # BMC thermal/power/fan sensors
```

## Maintenance & Consumables Awareness
- Filters, coolant quality, and pump wear follow **vendor-defined schedules** — operator verifies completion via logs, does not perform the swap.
- Routine maintenance visibility = dashboard/log review + discrepancy reporting.

## Exam Traps
- Choosing 'fix it yourself' answers when escalation is correct
- Assuming power draw always correlates with temperature anomalies (it doesn't — flow issues can raise temp with flat power)
- Confusing Tier III (N+1, 1.6 hrs/yr) with Tier IV (2N, 0.4 hrs/yr)
