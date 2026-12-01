# Chapter 6 Cheat Sheet: Air vs Liquid Cooling

## When Air Cooling Stops Being Sufficient
| Density Range | Cooling Approach |
|---|---|
| ~5-20kW/rack | Standard air cooling (CRAC/CRAH) |
| ~20-30kW/rack | Air cooling + hot/cold aisle containment, possibly RDHx |
| 50kW+/rack | Direct-to-chip liquid cooling generally required |
| ~120kW/rack (e.g., GB200 NVL72) | Liquid cooling mandatory — air cannot dissipate this density |

**Exam rule of thumb:** Above roughly 30kW/rack, air's low heat capacity makes fan power, noise, and airflow volume impractical. AI-factory GPU racks regularly exceed this by 3-4x.

## Direct-to-Chip Liquid Cooling Basics
- Coolant flows through a **cold plate** mounted directly on GPU/CPU die.
- Heat transfers via conduction (die → plate) then convection (plate → coolant).
- Far higher heat removal per unit volume than air.
- Does NOT submerge the component (that's immersion cooling — different method).

## Two-Loop Architecture
| Loop | Connects To | Purpose |
|---|---|---|
| **FWL** (Facility Water Loop) | Chillers, cooling towers | Building-level heat rejection to outside environment |
| **TCL** (Technology Cooling Loop) | Cold plates, rack manifolds | Clean, pressure/temperature-controlled coolant directly servicing IT hardware |
| **CDU** (Coolant Distribution Unit) | Bridges FWL ↔ TCL | Heat exchanger + pumps + filtration; keeps fluids physically isolated |

**Why isolate TCL from FWL:** protects electronics from facility water contaminants, pressure swings, and inconsistent water treatment. The CDU is always the isolation boundary.

## Hot Aisle / Cold Aisle Containment
- Rack **intakes face the cold aisle** (supply air).
- Rack **exhausts face the hot aisle** (return air).
- Physical barriers (doors, roofs) stop hot/cold air mixing.
- Improves PUE; a baseline practice even before liquid cooling is added.
- Containment alone does NOT solve density problems above ~30kW/rack.

## Why AI-Factory Density Demands Liquid Cooling
- GPU-dense racks (e.g., NVL72-class) concentrate extreme TDP in small footprint.
- Air cannot move enough volume fast enough without excessive fan power/noise.
- Liquid cooling (cold plate + TCL + CDU + FWL) is the standard architecture for these densities.

## Common Exam Traps
1. Thinking more airflow/CFM can solve any density problem — it cannot past ~30kW/rack.
2. Confusing FWL and TCL direction — FWL touches the building plant, TCL touches IT gear.
3. Assuming CDU is optional — it's the mandatory isolation/heat-exchange point between loops.
4. Mixing up rear door heat exchangers (interim, rack-level) with full direct-to-chip cooling (die-level).
