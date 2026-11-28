# Placement and routing

Physical decisions that set the impedance, the thermal path, and the EMC behavior before a single
trace is drawn. Placement fixes more problems than routing can solve.

Source keys as in `references/signal-integrity.md`.

---

## RULE PR-101 — Placement is a topology decision, not a tidiness exercise
- **Confidence:** MANDATORY (process)
- **Applies to:** placement
- **Check:** Before moving anything, sketch the current paths: power in, power out, high-speed in,
  high-speed out, analog in, connector exits. Every block sits on its path.
- **Fix:** Place in signal-flow order: connector → protection → conditioning → converter/controller
  → output. Power blocks at the edge nearest their source.
- **Why:** Placement sets loop areas, return paths, and thermal coupling; routing can only work
  around them.
- **Source:** `[Ritchey-1]`; `[pcb-layout-skill]` placement rules

## RULE PR-102 — Decoupling capacitor first, then the part, then everything else
- **Confidence:** STRONG
- **Applies to:** placement, PDN
- **Check:** For each IC, the nearest capacitor is within a few mm and shares the ground via.
- **Fix:** Place caps before the IC is locked; if the IC is fixed, place caps on the pin side.
- **Why:** Moving a capacitor after routing means rerouting; moving the IC before routing costs
  nothing.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

## RULE PR-103 — Crystals go at the pins, with a solid ground under them
- **Confidence:** MANDATORY (layout)
- **Applies to:** placement, analog, timing
- **Check:** Crystal within ~10 mm of the MCU, load caps between crystal and ground, no traces
  under the crystal, ground pour under the whole oscillator loop.
- **Fix:** Keep other signals out from under the crystal and its traces; guard with ground; do not
  route the clock across the board.
- **Why:** The oscillator loop is high-impedance and low-level; stray capacitance and coupled noise
  shift the frequency or stop startup.
- **Source:** `[H&H]` Ch. 10 (UNVERIFIED); ST AN2867 (see `references/domain-blocks/sensors-and-analog.md`)

## RULE PR-104 — Connectors at the board edge, protection immediately behind
- **Confidence:** STRONG
- **Applies to:** placement, EMC
- **Check:** ESD/TVS/filter within a few mm of the connector; no long stub between connector and
  protection.
- **Fix:** Connector → TVS → series element → IC, in that order along the trace.
- **Why:** Any copper before the protection is an antenna and an injection path.
- **Source:** `[Ott]` Ch. 15 (UNVERIFIED)

## RULE PR-105 — Keep switching regulators away from analog and RF
- **Confidence:** STRONG
- **Applies to:** placement, EMC, analog
- **Check:** Distance from the inductor and switch node to any high-impedance or RF node. Magnetic
  coupling falls with distance but slowly.
- **Fix:** Separate by ≥ 10 mm where possible, orient the inductor so its field does not point at
  the sensitive area, and use a shielded inductor.
- **Why:** The inductor is a loop antenna at the switching frequency and its harmonics; proximity
  coupling does not need a shared conductor.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED)

## RULE PR-106 — Route power first, then high-speed, then the rest
- **Confidence:** HEURISTIC
- **Applies to:** routing
- **Check:** Power paths are wide and direct; high-speed nets have their reference and their
  termination space reserved.
- **Fix:** Route in order of constraint tightness. Leave the unconstrained signals for last; they
  can tolerate vias and detours.
- **Why:** The constrained nets have the fewest legal paths; the unconstrained ones have the most.
  Doing it backwards forces compromises on the nets that cannot afford them.
- **Source:** `[Ritchey-1]`

## RULE PR-107 — Use 45° or arcs, and keep the return continuous through corners
- **Confidence:** HEURISTIC
- **Applies to:** routing
- **Check:** 90° corners are a small impedance bump at high frequency and an etchant trap at
  fabrication. Acute angles are worse.
- **Fix:** 45° chamfers or arcs; avoid acute angles entirely.
- **Why:** Acid traps cause over-etching and thin copper; the electrical effect of a 90° corner is
  minor below ~5 GHz but the fab effect is not.
- **Source:** `[Ritchey-2]`; fab guidelines

## RULE PR-108 — Do not route under components that will be reworked or that radiate
- **Confidence:** HEURISTIC
- **Applies to:** placement, routing
- **Check:** Traces under inductors, crystals, connectors, and shields. Also under parts that a
  technician will heat.
- **Fix:** Keep critical nets out from under these; allow only ground pour.
- **Why:** Rework damages traces; radiating parts couple into whatever is beneath them.
- **Source:** `[Ritchey-1]`

## RULE PR-109 — Thermal reliefs are for soldering, not for current
- **Confidence:** STRONG
- **Applies to:** routing, DFM, power
- **Check:** A thermal relief on a high-current pad is a resistor. Count the spokes and their width.
- **Fix:** Use direct connection (no relief) for power pads that carry more than ~1 A; keep reliefs
  for hand-soldered ground pads only.
- **Why:** Four narrow spokes can be a few mΩ, which at 10 A is tens of mV and a hot spot.
- **Source:** `[pcb-layout-skill]` power paths; `[pcb-skill]` manufacturing

## RULE PR-110 — Keep differential pairs coupled through the whole route
- **Confidence:** STRONG
- **Applies to:** routing, high-speed
- **Check:** Gap constant, no splits, both legs over the same reference, vias in pairs.
- **Fix:** Re-route around obstacles rather than separating the pair; if you must separate, keep it
  shorter than the edge.
- **Why:** Separation changes the differential impedance and creates a mode conversion.
- **Source:** `[Bogatin]` Ch. 12 (UNVERIFIED)

## RULE PR-111 — Vias in a pair must be placed symmetrically
- **Confidence:** STRONG
- **Applies to:** routing, high-speed
- **Check:** Both legs change layers at the same point, with equal via lengths and a ground via
  between them.
- **Fix:** Move the pair's layer change to one location; do not let one leg change layers early.
- **Why:** Asymmetric vias add unequal inductance and skew, which is common-mode conversion.
- **Source:** `[Johnson]` Ch. 5 (UNVERIFIED)

## RULE PR-112 — Leave the copper pour connected to the right net, with enough stitching
- **Confidence:** STRONG
- **Applies to:** routing, stackup
- **Check:** Pours on a signal layer must be ground, stitched to the ground plane, and must not
  create isolated islands.
- **Fix:** Set pour clearance and minimum width so islands are removed; add stitching vias at
  intervals.
- **Why:** A floating pour is a resonator and a coupling path; an unstitched pour is only slightly
  better.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED)

---

## Conflict notes

- **"Route power on inner layers"** vs **"keep power on the same layer as its return"**: the first
  is about area, the second about loop inductance. A plane pair on adjacent inner layers satisfies
  both; a power trace on an inner layer with its return two layers away satisfies neither.
- **Autorouters.** They optimise connectivity, not impedance. Use them for fan-out and
  non-critical nets only.

## Related

`references/dfm-and-fab-rules.md` · `checklists/placement-review.md` ·
`checklists/routing-review.md` · `[pcb-layout-skill]` `references/routing_review.md`
