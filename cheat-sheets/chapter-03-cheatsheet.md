# Chapter 3 Cheat Sheet: Integration, Commissioning & Handoff

**Exam Domain:** Installation, Integration and Commissioning Awareness (21%)

## Power Whip & Busway Sequence
| Step | Action |
|---|---|
| 1 | LOTO (lock out/tag out) the busway tap-off box |
| 2 | Make all power whip connections to rack PDU |
| 3 | Verify torque specs on terminations |
| 4 | Remove LOTO, re-energize |
| 5 | Verify voltage/phase at PDU before loading |

**Gotcha:** Never make live (hot) connections at the busway tap-off unless explicitly rated and procedure-approved — default exam answer is de-energize first.

## Liquid-Cooling Hookup & Leak Check
| Step | Action |
|---|---|
| 1 | Connect manifold via dripless quick-disconnect (QD) fittings |
| 2 | Pressurize loop with inert gas (dry N2/air) — dry leak-decay test |
| 3 | Inspect all joints/fittings, confirm pressure holds |
| 4 | Evacuate gas, fill with coolant |
| 5 | Wet leak check under flow before IT load applied |
| 6 | Only then proceed to compute power-on |

**Gotcha:** Coolant is never introduced before a passed dry pressure test. QD fittings minimize spill risk but do NOT eliminate the need for leak testing.

## Bring-Up Power-On Sequence
Facility Power → Cooling Infrastructure → Network Fabric → Compute Nodes

**Rule:** Each stage is validated before the next is energized. Compute never powers before cooling is confirmed running.

## Acceptance Testing Gates
| Test | Where | What it Validates |
|---|---|---|
| FAT | Vendor factory | Individual equipment, pre-shipment |
| SAT | Customer site | Individual systems post-install |
| IST | Customer site | All subsystems integrated, under load |
| Burn-in | Customer site | Extended soak/stability run |

**Gotcha:** IST is the final integration gate before operations handoff — exam distractors often confuse FAT/SAT with IST.

## Punch List & Handoff
- Punch list = documented open deficiencies from acceptance testing (minor to major).
- Items must be **resolved or formally waived** and **verified** — not skipped.
- Formal handoff requires: completed test records, as-builts, resolved punch list, runbooks, signed acceptance.
- Operations should never begin managing a site informally without this documentation package.

## Cable Management Standards
- Respect minimum bend radius (fiber especially) — violation causes signal loss/damage.
- Separate power and data runs to reduce EMI.
- Maintain airflow/containment integrity through proper routing and labeling.
- Verified as part of installation inspection / punch-list review.

## Key Exam Callouts
- Always de-energize before connecting power whips to busway.
- Always dry leak-test before introducing coolant.
- Bring-up order: Power → Cooling → Network → Compute.
- IST = final integration gate; punch list resolution + documentation = formal handoff.
