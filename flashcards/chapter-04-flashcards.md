## Chapter 4: The Power Chain: Utility Feed to UPS — Flashcards

| # | Front (Question) | Back (Answer) |
|---|-----------------|---------------|
| 1 | Power chain order from utility to IT load? | Utility feed → Step-down transformer → Switchgear → UPS → IT load. Exam tip: UPS is always downstream of the transformer, operating at low voltage. |
| 2 | N redundancy model — definition? | Only the exact capacity needed to run the load, no spare. Any single failure causes an outage. Baseline, not fault-tolerant. |
| 3 | N+1 redundancy model — definition? | N units needed for load, plus exactly one extra unit. Protects against single component failure, not full path loss. |
| 4 | 2N redundancy model — definition? | Two complete, independent power paths each sized for 100% of load. Survives loss of an entire path (transformer, switchgear, or UPS failure on one side). |
| 5 | Role of step-down transformer in power chain? | Reduces high-voltage utility feed to a lower voltage usable by switchgear and downstream distribution. Positioned right after utility feed. |
| 6 | Role of switchgear in power chain? | Routes, protects, and isolates power distribution paths (breakers, fuses, switching); sits between the transformer and the UPS. |
| 7 | Battery UPS vs Flywheel UPS — key difference? | Battery UPS: stores chemical energy, longer runtime (minutes). Flywheel UPS: stores kinetic energy, very short runtime (seconds), used to bridge to generator start. |
| 8 | Primary purpose of UPS battery runtime? | Bridge the gap between utility loss and generator start/stabilization — not meant as long-term backup power. |
| 9 | Common IEC threshold separating low voltage (LV) from high voltage (HV)? | 1000V AC. Above this, specialized HV safety training and restricted access apply; below it, standard LV procedures apply. |
| 10 | Why are strict role boundaries enforced around HV switchgear/transformers? | Arc-flash and electrocution risk is severe at high voltage — only qualified/licensed electrical personnel may operate or service this equipment. |
| 11 | VRLA battery — what does it stand for and what's it used for? | Valve-Regulated Lead-Acid battery. Common chemical-storage UPS battery type providing several minutes of runtime at full load. |
| 12 | 2N vs N+1 — what's the key architectural difference? | N+1 adds one spare component within a single path. 2N duplicates the ENTIRE path (transformer + switchgear + UPS), protecting against full-path failure, not just component failure. |
