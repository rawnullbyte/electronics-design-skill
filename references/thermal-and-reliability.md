# Thermal and reliability

Two questions this file answers: **will it stay below its junction temperature**, and **will it still
work after a thousand thermal cycles**. Both are budget problems, and both are usually skipped until
the enclosure is closed.

Confidence classes: MANDATORY / STRONG / HEURISTIC / CHECK. See `SKILL.md`.

Source keys as in `references/signal-integrity.md`.

---

## Thermal

## RULE THM-101 — Budget `Tj` for every part above 0.5 W
- **Confidence:** STRONG
- **Applies to:** Class B and above
- **Check:** `Tj = Ta + P · Rθ_ja_eff`, where `Rθ_ja_eff` includes the board copper, the package, and
  the airflow. Require `Tj ≤ 0.8 · Tj_max` at the worst-case ambient.
- **Fix:** Add copper area, thermal vias, airflow, or a lower-loss part. If the margin is negative, the
  design is not buildable as drawn.
- **Why:** The datasheet's `Rθ_ja` is measured on a JEDEC test board, not on yours; using it blindly
  under-predicts the temperature on a dense board.
- **Source:** `formulas/thermal.md` (THM-001); JEDEC JESD51 (test board definition)

## RULE THM-102 — Follow the `Rθ` path from junction to ambient, not just `Rθ_ja`
- **Confidence:** STRONG
- **Applies to:** any part with a thermal pad
- **Check:** `Rθ_ja = Rθ_jc + Rθ_cs + Rθ_sa`. For a package with an exposed pad, `Rθ_jc` is small and
  the board and interface dominate. For a plastic package with no pad, `Rθ_jc` and the leads dominate.
- **Fix:** Minimise the largest term: thermal interface material for `Rθ_cs`, copper and vias for
  `Rθ_sa`.
- **Why:** The path tells you where to spend effort; adding copper to a part whose `Rθ_jc` dominates
  does nothing.
- **Source:** `formulas/thermal.md` (THM-002)

## RULE THM-103 — Thermal vias: array under the pad, connected to an internal plane
- **Confidence:** STRONG
- **Applies to:** QFN/DFN, power packages, BGA with thermal balls
- **Check:** Vias under the exposed pad, on a pitch that fits the pad (typically 1.0–1.2 mm), connected
  to a copper plane on an inner or bottom layer. Via drill small enough to fit but large enough to
  plate (0.2–0.3 mm typical).
- **Fix:** Use a via array, not a single via; solder-wick or fill the vias if the pad is also a solder
  pad (DFM-112).
- **Why:** A single via has ~100 K/W; an array of 9 vias has ~11 K/W. The array is the difference
  between a 40 °C rise and a 5 °C rise.
- **Source:** `formulas/thermal.md` (THM-003); `calculators/thermal-via-array.md`

## RULE THM-104 — Copper area is the cheapest heatsink; use it deliberately
- **Confidence:** STRONG
- **Applies to:** all power parts
- **Check:** The part's thermal pad connects to a copper area sized for the required `Rθ_sa`. A
  typical still-air value is ~50–100 cm² per 10 K/W, but the exact value depends on the board and the
  environment.
- **Fix:** Add copper on the same layer and on adjacent layers connected by vias; do not put a plane
  cut under the pad.
- **Why:** Copper spreading is free compared with a heatsink, and it is the first thing to try before
  adding airflow.
- **Source:** `formulas/thermal.md` (THM-004); `[H&H]` Ch. 9 (UNVERIFIED)

## RULE THM-105 — Place hot parts where the air is coolest and the path is shortest
- **Confidence:** HEURISTIC
- **Applies to:** Class B and above
- **Check:** Hot parts are downstream of the airflow, not upstream of the temperature-sensitive ones.
  Sensitive parts (crystals, references, sensors) are away from hot parts.
- **Fix:** Reorder the placement by thermal flow, not by signal convenience, where they conflict.
- **Why:** A 10 °C local rise from a neighbouring regulator can push a reference or a crystal out of
  spec; placement is cheaper than a heatsink.
- **Source:** `[Ritchey-1]`; `references/placement-and-routing.md`

## RULE THM-106 — Check transient thermal, not just steady state
- **Confidence:** CHECK
- **Applies to:** pulsed loads (motors, RF bursts, LED drivers)
- **Check:** The thermal impedance curve `Zθ(t)` gives the rise for a pulse of duration `t`. A part
  rated for 5 W continuous may allow 20 W for 10 ms.
- **Fix:** Use the transient curve for pulsed loads; size the copper for the average, not the peak.
- **Why:** Using the continuous rating for a pulsed load over-designs; using the peak for the average
  under-designs.
- **Source:** `formulas/thermal.md` (THM-005); datasheet transient thermal curves

## RULE THM-107 — Derate `Tj`, power, and current with the same policy everywhere
- **Confidence:** STRONG
- **Applies to:** all
- **Check:** The policy from ARC-113 is applied: `Tj ≤ 80 %` of `Tj_max` in °C, power ≤ 70 % of
  rating, current ≤ 80 % (≤ 50 % for connectors and magnetics).
- **Fix:** Apply the numbers consistently; a single part that ignores the policy is the one that fails.
- **Why:** Derating absorbs the difference between the datasheet's test conditions and the real
  environment.
- **Source:** `references/design-classes-and-budgets.md` (ARC-113); MIL-derating practice

## RULE THM-108 — Do not let two hot parts share a thermal path
- **Confidence:** HEURISTIC
- **Applies to:** Class B and above
- **Check:** Two parts on the same copper island or the same plane region couple their heat. Check the
  combined `Tj`.
- **Fix:** Separate the copper islands, or connect them to different planes, or add vias to spread.
- **Why:** Thermal coupling is invisible in a per-part calculation and shows up as a part that runs
  15 °C hotter than predicted.
- **Source:** engineering practice; `formulas/thermal.md` (THM-004)

---

## Reliability

## RULE REL-101 — Voltage derating: ≤ 80 % of rating, ≤ 70 % for ceramics and electrolytics
- **Confidence:** STRONG
- **Applies to:** all
- **Check:** Every capacitor, FET, diode, and connector sees ≤ 80 % of its rated voltage at the
  worst-case rail (including transients). Ceramic capacitors lose capacitance with DC bias and age;
  derate further.
- **Fix:** Choose the next voltage rating up; check the DC-bias curve for MLCCs.
- **Why:** Voltage stress drives wear-out (electrolytic, ceramic) and avalanche (semiconductors).
- **Source:** `references/design-classes-and-budgets.md` (ARC-113); component datasheets

## RULE REL-102 — Current derating: ≤ 80 %, and check the temperature rise
- **Confidence:** STRONG
- **Applies to:** connectors, inductors, traces, FETs
- **Check:** Current ≤ 80 % of rating (≤ 50 % for connectors and magnetics). The rating is usually at a
  reference temperature; derate for the actual ambient.
- **Fix:** Use a larger part or parallel parts; check the inductor's saturation current, not just its
  RMS rating.
- **Why:** Connector and inductor ratings are thermal; a part at 100 % of its rating in a hot enclosure
  is over its limit.
- **Source:** component datasheets; `formulas/current-density-and-voltage-drop.md`

## RULE REL-103 — Temperature derating and the Arrhenius rule for electrolytics
- **Confidence:** STRONG
- **Applies to:** electrolytic and polymer capacitors
- **Check:** Life doubles for every 10 °C below the rated temperature (Arrhenius, `Ea ≈ 0.7–0.8 eV`).
  Compute the expected life at the actual core temperature, not the ambient.
- **Fix:** Use a higher-temperature part, reduce ripple current, or move the capacitor away from heat.
- **Why:** An electrolytic at 105 °C rated and 95 °C actual has half the life of one at 85 °C; this is
  the most common wear-out mechanism in power supplies.
- **Source:** `formulas/thermal.md` (THM-006); capacitor datasheets

## RULE REL-104 — Thermal cycling: match CTE and avoid rigid joints on large parts
- **Confidence:** STRONG
- **Applies to:** Class C, automotive, industrial
- **Check:** Large ceramic capacitors and BGAs experience CTE mismatch with the board. Check the
  solder-joint fatigue for the expected cycle count and temperature delta.
- **Fix:** Use flexible terminations for large MLCCs, keep them away from board edges and stiffeners,
  and follow the package's recommended land pattern.
- **Why:** Thermal cycling cracks solder joints and MLCC bodies; the failure is intermittent and
  temperature-dependent.
- **Source:** IPC-9701 (thermal cycling); component datasheets

## RULE REL-105 — Conformal coating is a design decision, not a post-process
- **Confidence:** HEURISTIC
- **Applies to:** humid, condensing, or contaminated environments
- **Check:** Coating changes creepage, thermal, and rework. Connectors, test points, and press-fit
  parts need masking. The coating must be compatible with the flux and the cleaning process.
- **Fix:** Specify the coating and the keep-out areas in the fab/assembly notes; test the coated board.
- **Why:** Coating applied after the fact can trap flux, bridge fine-pitch parts, and make rework
  impossible.
- **Source:** IPC-CC-830 (conformal coating); assembly guidelines

## RULE REL-106 — ESD and surge protection is part of the reliability budget
- **Confidence:** STRONG
- **Applies to:** any external connector
- **Check:** Every external signal and power pin has a defined ESD path to chassis or ground, with a
  clamp voltage below the protected part's absolute maximum. The path is short and has low inductance.
- **Fix:** TVS at the connector, series resistance or ferrite where it does not degrade the signal,
  and a chassis ground bond.
- **Why:** ESD finds the path of least inductance, not the one drawn on the schematic; a long trace to
  the TVS defeats it.
- **Source:** `references/emc-emi.md` (EMC-109); IEC 61000-4-2

## RULE REL-107 — Define the qualification test plan before the first build
- **Confidence:** MANDATORY (process, Class D)
- **Applies to:** Class D
- **Check:** The plan lists the applicable tests (thermal cycling, damp heat, vibration, EMC, safety),
  the standards, the sample size, and the pass criteria.
- **Fix:** Write it with the regulatory scope from ARC-101; budget the samples and the schedule.
- **Why:** Qualification failures found after tooling are the most expensive kind; the plan is how you
  find them on prototypes.
- **Source:** IEC 60068 (environmental testing); product-specific standards

---

## Conflict notes

- **Datasheet `Rθ_ja` vs reality.** The JEDEC test board is 2s2p with large copper; a real board is
  smaller and denser. Use the datasheet value as a lower bound and add margin, or measure.
- **"It runs cool"** on the bench is not evidence: the bench is open air at 25 °C. The enclosure is the
  real environment.
- **Coating vs thermal.** Coating adds a small thermal resistance and can trap heat; do not coat a hot
  part without re-checking `Tj`.

## Related

`references/design-classes-and-budgets.md` · `references/power-architecture.md` ·
`references/isolation-and-safety.md` · `formulas/thermal.md` ·
`calculators/thermal-via-array.md` · `checklists/architecture-review.md`
