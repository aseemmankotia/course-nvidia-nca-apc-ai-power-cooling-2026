## Chapter 3: Integration, Commissioning and Handoff to Operations — Flashcards

| # | Front (Question) | Back (Answer) |
|---|-----------------|---------------|
| 1 | Before filling a liquid-cooling loop with coolant, what test must be performed first? | A dry pressure/leak-decay test using inert gas (e.g., nitrogen or dry air). Exam tip: never introduce coolant or power before the loop passes a leak test. |
| 2 | What must happen to a busway tap-off box before connecting a power whip? | It must be de-energized (LOTO) before connection; re-energize and verify voltage only after the whip is fully connected. Exam tip: never make live connections to busway taps. |
| 3 | FAT vs SAT vs IST — what's the difference? | FAT = Factory Acceptance Test (at vendor site, pre-shipment). SAT = Site Acceptance Test (individual systems at customer site). IST = Integrated Systems Test (all subsystems together under load, final gate before handoff). |
| 4 | Correct bring-up power-on sequence for a new AI cluster row? | Facility power → cooling infrastructure → network fabric → compute nodes. Exam tip: cooling must be stable before applying compute load. |
| 5 | What is a 'punch list' in commissioning? | A documented list of outstanding deficiencies found during acceptance testing that must be resolved (or formally waived) and verified before final sign-off/handoff. |
| 6 | What does a dripless quick-disconnect (QD) fitting do? | Seals both halves automatically on disconnect, minimizing coolant spillage and risk to electronics during service/swap of liquid-cooled trays. |
| 7 | Why is cable bend radius a commissioning concern? | Exceeding minimum bend radius (especially on fiber) causes signal loss or physical damage; verified during installation inspection as part of cable management standards. |
| 8 | What does a 'formal handoff to operations' require as documentation? | As-built drawings, completed test records, resolved/waived punch-list items, and operational runbooks — all delivered with a formal sign-off transferring accountability. |
| 9 | What is a power whip? | A flexible conduit assembly connecting an overhead busway plug-in (tap-off) unit to a rack's PDU, allowing flexible rack placement along the busway run. |
| 10 | Common exam trap: skipping the leak test to save install time — why is this wrong? | A leak discovered after coolant fill or power-on can damage electronics and violates the commissioning acceptance gate that requires a passed pressure/leak-decay test before fill. |
| 11 | Common exam trap: connecting network/compute before facility power and cooling are validated — why is this wrong? | Downstream subsystems (network, compute) cannot be reliably tested or safely powered until upstream facility power and cooling are confirmed stable; bring-up is sequenced from facility-level outward. |
| 12 | What's the difference between a punch-list item resolution and a full commissioning restart? | Minor non-critical deficiencies (cosmetic, labeling) are logged, resolved or waived, and verified — they do not require restarting the full IST/acceptance process. |
