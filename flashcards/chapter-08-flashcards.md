## Chapter 8: Monitoring, Maintenance and Leak Response — Flashcards

| # | Front (Question) | Back (Answer) |
|---|-----------------|---------------|
| 1 | Uptime Institute Tier IV: annual downtime and availability %? | ~0.4 hours/year, 99.995% availability. 2N fault-tolerant infrastructure. Exam tip: highest tier, lowest downtime. |
| 2 | Uptime Institute Tier III: annual downtime and availability %? | ~1.6 hours/year, 99.982% availability. Concurrently maintainable, N+1 redundancy. Common AI data center target tier. |
| 3 | Uptime Institute Tier II: annual downtime and availability %? | ~22 hours/year, 99.741% availability. Redundant capacity components, but single distribution path. |
| 4 | Uptime Institute Tier I: annual downtime and availability %? | ~28.8 hours/year, 99.671% availability. Basic capacity, no redundancy — most vulnerable tier. |
| 5 | Operator role vs. Certified Technician role — who repairs leaking CDU hardware? | Certified liquid-cooling technician performs physical repair. Operator's role: detect, isolate if authorized, escalate — NOT repair. |
| 6 | Which telemetry signal gives earliest leak warning before visible fluid: power draw or flow/pressure differential? | Flow rate / pressure differential. Power draw is a workload metric, not a cooling-loop-integrity indicator. |
| 7 | Standard sequence for a confirmed liquid cooling leak alarm? | 1) Acknowledge alert 2) Isolate loop only if authorized/trained 3) Escalate to qualified technician 4) Do NOT attempt repair. Exam tests this exact order. |
| 8 | Leak detection sensor placement pattern in a liquid-cooled rack? | Drip trays / rope (cable) sensors at CDU base, manifold connections, and rack floor — lowest points where fluid pools first. |
| 9 | CLI command to check GPU temperature and power telemetry locally? | nvidia-smi -q -d TEMPERATURE,POWER — shows GPU core temp, power draw, and limits for monitoring dashboards. |
| 10 | CLI/tool used for BMC-level thermal and power sensor readings (server chassis)? | ipmitool sensor list — queries BMC for fan speed, inlet/outlet temp, voltage, and power sensors outside the OS. |
| 11 | Operations handbook mindset: what is the operator's PRIMARY job during a fault? | Detect and escalate, not diagnose and fix. Exam repeatedly tests this boundary — choosing 'escalate' over 'repair/investigate personally' is almost always correct. |
| 12 | What does a rising coolant inlet temperature WITHOUT a corresponding power draw increase usually indicate? | Reduced coolant flow or CDU inefficiency, not increased workload. Common exam trap: assuming only power changes cause temperature changes. |
