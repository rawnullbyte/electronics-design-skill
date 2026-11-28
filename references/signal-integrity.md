# Signal integrity

Rules for edge quality, reflections, crosstalk, and timing. Formulas referenced here live in
`formulas/` and `calculators/`.

Confidence classes: MANDATORY / STRONG / HEURISTIC / CHECK. See `SKILL.md`.

Source keys: `[Bogatin]` Signal and Power Integrity – Simplified 3rd ed. · `[Johnson]`
High-Speed Digital Design · `[Ritchey-1]` Right the First Time Vol. 1 · `[Ritchey-2]` Vol. 2 ·
`[Ott]` EMC Engineering · `[H&H]` Art of Electronics 3rd ed.

Citation note: chapter numbers below are chapter-level and correct to the best of my knowledge;
those marked `UNVERIFIED` should be checked against the physical book before being quoted
externally.

---

## RULE SI-101 — Decide whether a net is a transmission line at all
- **Confidence:** MANDATORY (the decision itself must be made, not assumed)
- **Applies to:** routing, high-speed, schematic
- **Check:** Compare the interconnect length `L` with the edge's spatial extent. Three thresholds
  exist in the literature; use the strictest your risk tolerance allows:
  - `L > tr · v / 6` — Bogatin's 1/6 rule, most conservative
  - `L > tr · v / 3` — the common "1/3 rise time" rule
  - `2·L·tpd > tr` — Johnson's round-trip criterion, i.e. `L > tr/(2·tpd)`
  where `v = c/√εeff` and `tpd = 1/v`.
- **Fix:** If any threshold is crossed, treat the net as a distributed line: control impedance,
  terminate, and keep the return path continuous.
- **Why:** A line shorter than the edge means the driver sees the load before the reflection can
  return; the line behaves as a lumped capacitor. Longer than that, the reflection arrives during
  the edge and distorts it.
- **Source:** `[Bogatin]` Ch. 6 (transmission lines); `[Johnson]` Ch. 4 (UNVERIFIED chapter no.)

## RULE SI-102 — Terminate at the source when there is one driver and one load
- **Confidence:** STRONG
- **Applies to:** routing, high-speed
- **Check:** Net has a single driver, a single receiver, and a point-to-point route. Compute
  `Z0` from the stackup. Compare the driver's output impedance to `Z0`.
- **Fix:** Add a series resistor `Rs ≈ Z0 − Rout` within ~0.5 inch of the driver pin. Typical
  values 22–47 Ω for CMOS drivers. For a 50 Ω line with a 10 Ω driver, `Rs = 40 Ω` → use 39 Ω.
- **Why:** Source termination makes the driver-plus-resistor equal the line impedance, so the
  first reflection is absorbed at the source on the return trip instead of ringing at the receiver.
- **Source:** `[Johnson]` Ch. 6 (terminations); `[Bogatin]` Ch. 8 (UNVERIFIED)

## RULE SI-103 — Use parallel termination at the receiver for buses and multi-drop
- **Confidence:** STRONG
- **Applies to:** routing, high-speed
- **Check:** More than one receiver on the net, or a backplane, or a driver that cannot tolerate
  series termination (e.g. a clock fan-out).
- **Fix:** `Rt = Z0` to the rail the receiver references (Thevenin pair if DC current matters).
  Place `Rt` within 0.5 inch of the receiver pin, with its ground via adjacent.
- **Why:** Terminating at the far end absorbs the incident wave before it reflects; it costs DC
  current, which is why it is not the default for point-to-point CMOS.
- **Source:** `[Johnson]` Ch. 6

## RULE SI-104 — Do not leave an unmatched stub longer than the electrical stub limit
- **Confidence:** STRONG
- **Applies to:** routing, high-speed
- **Check:** Any T-junction, unused connector pin, or test point creates a stub. Compare stub
  length with `tr·v/6` (the same threshold as SI-101). For a 200 ps edge in FR4 (`v ≈ 6 in/ns`),
  the limit is ~0.2 in.
- **Fix:** Remove the stub (route through, not T), or terminate it, or move the tap to the end.
- **Why:** An open stub reflects; if the reflection returns within the edge, it adds a notch or a
  ringing tail that can cross the threshold at the receiver.
- **Source:** `[Johnson]` Ch. 4; `[Bogatin]` Ch. 6

## RULE SI-105 — Keep the return path directly under the signal
- **Confidence:** MANDATORY (for any controlled-impedance net)
- **Applies to:** routing, stackup, EMC
- **Check:** For each high-speed net, confirm a solid reference plane on an adjacent layer for the
  entire route. Look for plane splits, voids, via antipads, and connector pin-field gaps under the
  trace.
- **Fix:** Re-route, move the split, add stitching vias, or change layer assignment. Never cross a
  split with a fast edge.
- **Why:** Return current flows in the plane directly beneath the trace. A gap forces it to detour,
  which raises loop inductance, creates a radiating loop, and destroys the impedance.
- **Source:** `[Bogatin]` Ch. 10 (return paths); `[Ott]` Ch. 10 (UNVERIFIED); `[Ritchey-1]`

## RULE SI-106 — Space aggressor and victim by at least 3W, 4W for critical nets
- **Confidence:** HEURISTIC (3W) / STRONG (4W for sensitive nets)
- **Applies to:** routing, high-speed, analog
- **Check:** Measure centre-to-centre spacing `s` between parallel runs, in units of trace width
  `w`. Measure the parallel length.
- **Fix:** 3W gives roughly 70 % crosstalk reduction versus 1W; 4W gives roughly 98 %. For analog,
  references, resets, and clocks, use 4W or a ground guard trace stitched every λ/20.
- **Why:** Both capacitive and inductive coupling fall roughly as `1/(1+(s/h)²)`; spacing is the
  cheapest crosstalk control because it costs only area, not components.
- **Source:** `[Johnson]` Ch. 10 (crosstalk); `[Bogatin]` Ch. 11 (UNVERIFIED)

## RULE SI-107 — Reduce the parallel run length, not just the spacing
- **Confidence:** STRONG
- **Applies to:** routing
- **Check:** Crosstalk is proportional to coupled length up to the point where the coupling
  saturates (roughly when the run exceeds the edge's spatial extent). Beyond that, extra length
  adds no crosstalk but extra loss.
- **Fix:** Break long parallel runs by jogging one trace, or interleave a ground trace, or change
  layers.
- **Why:** Coupling is a per-unit-length effect; the induced voltage accumulates until the wave
  has passed, after which further length is irrelevant.
- **Source:** `[Johnson]` Ch. 10

## RULE SI-108 — Keep the edge rate slow enough for the interconnect, not faster
- **Confidence:** HEURISTIC
- **Applies to:** schematic, high-speed, EMC
- **Check:** Find the driver's rise time from the datasheet at the actual load. Compare with the
  fastest edge the route can support without termination.
- **Fix:** Use the slowest slew-rate setting the timing budget allows; add series resistance.
  A 2 ns edge instead of 0.5 ns can turn a failing radiator into a passing one.
- **Why:** Radiated emission and crosstalk both scale with `dV/dt` and `dI/dt`. Slower edges cost
  timing margin but buy EMC margin, which is usually the scarcer resource.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED); `[Johnson]` Ch. 1

## RULE SI-109 — Never let a clock or strobe share a reference plane with a switching return
- **Confidence:** STRONG
- **Applies to:** routing, stackup, analog
- **Check:** Identify the return current path of every clock and strobe. Check whether a switching
  regulator, motor, or relay return shares that plane or crosses under it.
- **Fix:** Give clocks their own reference, or a slot in the plane, or route them on a layer whose
  reference is quiet.
- **Why:** Shared return impedance converts the aggressor's `di/dt` into a voltage in series with
  the victim's signal, producing jitter that no amount of termination fixes.
- **Source:** `[Ott]` Ch. 10; `[Ritchey-2]` (UNVERIFIED)

## RULE SI-110 — Match differential pair length within the skew budget, not "as tight as possible"
- **Confidence:** STRONG
- **Applies to:** routing, high-speed
- **Check:** Compute the allowed intra-pair skew from the protocol: `ΔL = t_skew · v`. For
  USB 2.0 HS the budget is generous (~50 ps → ~0.3 in); for PCIe Gen3 it is a few ps.
- **Fix:** Add serpentine length on the short leg, with the meander amplitude ≤ 3× the trace
  spacing so the meander does not itself become a discontinuity.
- **Why:** Skew converts differential mode into common mode, which radiates and which the receiver
  rejects poorly. Over-matching wastes area and adds loss.
- **Source:** `[Bogatin]` Ch. 12 (UNVERIFIED); `[Ritchey-2]`

## RULE SI-111 — Keep the differential pair's intra-pair gap constant through transitions
- **Confidence:** STRONG
- **Applies to:** routing, high-speed
- **Check:** Look for the gap widening at pin escapes, at via fields, and where the pair splits
  around an obstacle.
- **Fix:** Re-route so the pair stays coupled; if it must split, compensate with a tighter gap
  afterwards, and keep the split shorter than the edge's spatial extent.
- **Why:** A gap change is an impedance change; the resulting reflection is differential and
  appears as eye closure, not as a simple overshoot.
- **Source:** `[Bogatin]` Ch. 12 (UNVERIFIED)

## RULE SI-112 — Place the reference-plane transition via next to the signal via
- **Confidence:** STRONG
- **Applies to:** routing, stackup, EMC
- **Check:** Every layer change of a high-speed net needs a return via within ~0.1 in (closer is
  better). Count signal vias and return vias on a bus; they should be roughly equal.
- **Fix:** Add a ground via adjacent to each signal via, or use a via field with ground vias
  distributed through it.
- **Why:** The return current must change layers too. Without a nearby via it detours to the
  nearest plane stitch, creating a large loop that radiates and adds inductance.
- **Source:** `[Bogatin]` Ch. 10; `[Johnson]` Ch. 5 (UNVERIFIED)

## RULE SI-113 — Treat connector pinout as a signal-integrity decision
- **Confidence:** STRONG
- **Applies to:** schematic, placement, routing
- **Check:** On any multi-pin connector, check that each signal has a ground return adjacent in the
  pin field, and that no signal is more than two pins from a ground.
- **Fix:** Choose the pinout so grounds interleave: G-S-G-S or G-S-S-G. Assign the highest-speed
  signals to pins nearest ground.
- **Why:** The connector is usually the largest impedance discontinuity in the channel; return
  inductance there dominates, and it is fixed at schematic time, not layout time.
- **Source:** `[Johnson]` Ch. 5; `[Ritchey-1]`

## RULE SI-114 — Budget the eye, do not assume it
- **Confidence:** CHECK
- **Applies to:** high-speed
- **Check:** Sum the contributions: driver jitter, package, connector, trace loss, via stubs,
  crosstalk, receiver setup/hold. Compare with the protocol's eye mask.
- **Fix:** Attack the largest term. Loss-dominated links need lower-loss dielectric or wider
  traces; jitter-dominated links need cleaner clocks and reference planes.
- **Why:** At multi-Gb/s the eye is consumed by many small terms; a single "it should be fine"
  assumption is how links fail at temperature.
- **Source:** `[Bogatin]` Ch. 13 (UNVERIFIED); protocol specs

## RULE SI-115 — Do not route high-speed signals across a plane split
- **Confidence:** STRONG
- **Applies to:** routing, return path, EMI
- **Check:** Any trace with edge rate > 1 V/ns or frequency > 50 MHz crossing a plane split or gap.
- **Fix:** Re-route, move the split, or add stitching capacitors across the gap directly under the
  crossing (only as a last resort — a capacitor is a poor return path above ~100 MHz).
- **Why:** Return current must detour around the gap → larger loop area → more inductance, more
  radiated emission, and a local impedance discontinuity that reflects.
- **Source:** `[Ritchey-1]`; `[Bogatin]` Ch. 10

---

## Conflict notes

- **1/6 vs 1/3 vs round-trip.** Bogatin's 1/6 rule is the most conservative and is the safe default
  for a design you cannot simulate. The 1/3 rule is common in vendor guidance and is adequate for
  slow CMOS. Johnson's round-trip criterion is the physical one. When they disagree, use the
  strictest and say which you used.
- **Series vs parallel termination.** Both are correct in their regime. Series is cheaper and has
  no DC current but only works point-to-point. Parallel works for multi-drop but burns power.
  Neither is "better" without the topology.
- **3W rule vs coupled routing.** The 3W rule assumes you do *not* want coupling. Differential
  pairs deliberately violate it; that is correct, because their coupling is intended and their
  impedance is defined with it.

## Related

`references/transmission-lines.md` (thresholds and termination math) ·
`references/parasitics-and-impedance.md` (why the impedance is what it is) ·
`checklists/signal-integrity-review.md` · `examples/high-speed-route-example.md`
