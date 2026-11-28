# EMC and EMI

Emissions and immunity at the board level: what radiates, why, and the layout levers that reduce
it. Compliance testing is a separate discipline; this file is design guidance.

Source keys as in `references/signal-integrity.md`.

---

## RULE EMC-101 — Radiated emission is a loop-area problem first
- **Confidence:** STRONG
- **Applies to:** EMC, routing, power
- **Check:** For every high-`di/dt` loop (switching regulator, motor drive, clock return, connector
  feed), measure the enclosed area. The far-field field strength scales with area and with `f²`.
- **Fix:** Minimise loop area: return directly under the signal, input capacitor at the switch,
  twisted or adjacent pairs for power.
- **Why:** A current loop is a magnetic dipole; its radiation grows with area and frequency. Most
  board-level radiated failures are loop-area failures.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED)

## RULE EMC-102 — Common-mode current on cables is usually the real antenna
- **Confidence:** STRONG
- **Applies to:** EMC, connectors, grounding
- **Check:** A cable leaving the board is a far better antenna than any trace. Look for
  common-mode voltage between the board and the chassis at the connector.
- **Fix:** Bond the connector shield to chassis at the entry point, add a common-mode choke or
  ferrite, and keep the differential pair balanced.
- **Why:** Differential current cancels in the far field; common-mode current does not. A few µA of
  common-mode current on a 1 m cable can exceed a radiated limit.
- **Source:** `[Ott]` Ch. 12 (UNVERIFIED)

## RULE EMC-103 — A structure radiates efficiently at λ/20 and above
- **Confidence:** HEURISTIC
- **Applies to:** EMC, routing, stackup
- **Check:** Compute λ at the highest significant frequency (`λ = c/(f·√εr)`). Compare with the
  longest ungrounded structure: cable, plane edge, unstitched slot, connector pigtail.
- **Fix:** Keep ungrounded lengths below λ/20; stitch plane edges and slots.
- **Why:** Below λ/20 the structure is electrically small and a poor radiator; above it, efficiency
  rises steeply.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED)

## RULE EMC-104 — Do not cut slots in a ground plane unless the slot is short
- **Confidence:** STRONG
- **Applies to:** stackup, routing, EMC
- **Check:** Any plane cutout longer than λ/20 at the highest frequency becomes a slot antenna and
  also a return-path obstacle.
- **Fix:** Break long cutouts with bridges; keep connector cutouts small; avoid long thin isolation
  slots.
- **Why:** A slot interrupts return current and radiates from its edges; the two effects compound.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED)

## RULE EMC-105 — Filter at the connector, not at the IC
- **Confidence:** STRONG
- **Applies to:** EMC, placement
- **Check:** Where is the filter relative to the cable entry? A filter after the trace has already
  run across the board does not stop the trace from radiating.
- **Fix:** Place the filter (ferrite, common-mode choke, TVS, feedthrough) within a few mm of the
  connector, with a short ground return to the chassis.
- **Why:** The unfiltered segment between connector and filter is an antenna; its length sets the
  emission.
- **Source:** `[Ott]` Ch. 12 (UNVERIFIED)

## RULE EMC-106 — Shield effectiveness depends on the bonding, not the can
- **Confidence:** STRONG
- **Applies to:** EMC, mechanical
- **Check:** A shield with a single screw or a long pigtail is an inductor at RF. Check bond
  spacing against λ/20.
- **Fix:** Bond the shield at multiple points around its perimeter, or use a gasket with a defined
  contact spacing.
- **Why:** Current must flow in the shield to cancel the field; a long bond path prevents that and
  the shield becomes a resonator.
- **Source:** `[Ott]` Ch. 13 (UNVERIFIED)

## RULE EMC-107 — Slow the edge before you add a filter
- **Confidence:** HEURISTIC
- **Applies to:** EMC, schematic
- **Check:** Emission at a harmonic scales with the harmonic amplitude, which scales with `1/tr`.
  Doubling `tr` can drop a high harmonic by 6 dB or more.
- **Fix:** Use the slowest slew the timing allows; add series resistance at the source; avoid
  unnecessary buffers.
- **Why:** A filter costs components and board area; an edge-rate setting is free and often more
  effective at the source.
- **Source:** `[Johnson]` Ch. 1; `[Ott]` Ch. 11 (UNVERIFIED)

## RULE EMC-108 — Keep the switching node and its return on the same layer, adjacent
- **Confidence:** STRONG
- **Applies to:** power, routing, EMC
- **Check:** In a buck, the switch node and its return (PGND) should be adjacent copper on the same
  layer, with minimal area between them.
- **Fix:** Route the return directly under or beside the switch node; do not let the return take a
  different layer.
- **Why:** The `di/dt` loop radiates; making the return adjacent cancels most of the field.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED); regulator layout guides (authoritative)

## RULE EMC-109 — ESD protection must be at the entry point, with a short return
- **Confidence:** MANDATORY (for exposed connectors)
- **Applies to:** schematic, placement, EMC
- **Check:** TVS diode within a few mm of the connector, ground return to chassis or plane with a
  via at the pad. Check the clamp voltage against the IC's absolute maximum.
- **Fix:** Place the TVS before any series element; use a via-in-pad ground; add a series resistor
  or ferrite after the TVS for the IC.
- **Why:** ESD current takes the lowest-impedance path; if the TVS return is long, the current goes
  through the IC instead.
- **Source:** `[Ott]` Ch. 15 (UNVERIFIED); IEC 61000-4-2

## RULE EMC-110 — Do not rely on a ferrite bead for a differential pair's balance
- **Confidence:** HEURISTIC
- **Applies to:** EMC, high-speed
- **Check:** A bead on one leg of a differential pair unbalances it and converts differential to
  common mode.
- **Fix:** Use a common-mode choke (both legs in one core) or beads on both legs matched, and keep
  the pair symmetric.
- **Why:** Asymmetric impedance is a mode converter; it turns a clean differential signal into a
  radiating common-mode one.
- **Source:** `[Ott]` Ch. 12 (UNVERIFIED)

---

## Conflict notes

- **"Add a ferrite on every cable"** is common advice and often counterproductive: an unmatched bead
  can create a resonance with cable capacitance, moving the problem to another frequency. Measure or
  simulate before adding.
- **Shielding vs layout.** A shield can hide a layout error, but at the cost of a part, a bond, and
  a re-spin if the bond is wrong. Fix the loop area first.

## Related

`references/grounding-and-return-paths.md` · `references/dfm-and-fab-rules.md` ·
`checklists/pre-fab-review.md` · `references/domain-blocks/ethernet.md`
