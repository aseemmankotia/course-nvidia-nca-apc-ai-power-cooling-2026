# Chapter 4 Cheat Sheet: Utility Feed to UPS

## Power Chain Sequence (memorize order)
| Stage | Role |
|---|---|
| Utility Feed | High-voltage AC power from the grid |
| Step-down Transformer | Reduces HV utility voltage to usable LV level |
| Switchgear | Routes, protects, isolates distribution paths |
| UPS | Conditions power, bridges outage until generator stabilizes |
| IT Load | Final destination — servers, storage, network |

**Exam trap:** UPS always sits AFTER the transformer, not before. The UPS operates at low voltage.

## Redundancy Models
| Model | Meaning | Protects Against |
|---|---|---|
| N | Exact capacity needed, no spare | Nothing — single point of failure |
| N+1 | N units + 1 spare unit | Single component failure within a path |
| 2N | Two full, independent paths (100% each) | Loss of an entire path |

**Exam trap:** N+1 ≠ 2N. N+1 is component-level redundancy; 2N is full-path redundancy.

## UPS Energy Storage Types
| Type | Energy Form | Typical Runtime | Use Case |
|---|---|---|---|
| VRLA Battery | Chemical | Minutes | Standard backup bridge to generator |
| Li-ion Battery | Chemical | Minutes (smaller footprint) | Modern backup, less space/weight |
| Flywheel | Kinetic (rotational) | Seconds | Very short ride-through to generator start |

**Exam trap:** Short UPS runtime is BY DESIGN — its job is to bridge to generator start, not provide long-term backup.

## High-Voltage vs Low-Voltage Boundary
| Category | Typical Threshold (IEC) | Access Rule |
|---|---|---|
| Low Voltage (LV) | ≤ 1000V AC | Standard electrical safety procedures |
| High Voltage (HV) | > 1000V AC | Restricted to licensed/qualified electrical personnel only |

**Exam trap:** Role boundaries around HV equipment exist for LIFE SAFETY (arc flash, electrocution risk) — not just compliance paperwork.

## Quick Recall
- Transformer = voltage step-down (HV → LV)
- Switchgear = routing + protection
- UPS = conditioning + short-term backup
- N = no redundancy | N+1 = component spare | 2N = full path duplicate
- Flywheel = seconds | Battery = minutes
