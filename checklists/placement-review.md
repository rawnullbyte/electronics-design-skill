# Checklist — placement review

Placement fixes problems that routing cannot. Review the floorplan before any trace is drawn; the cost
of moving a part now is zero, and after routing it is a re-spin.

---

## Pass 0 — Inputs

- [ ] **BLOCKING** Board outline, mounting holes, and connector positions are fixed by mechanical.
- [ ] **BLOCKING** The keep-outs are drawn: antenna, high-voltage, isolation, thermal.
- [ ] **BLOCKING** The power tree and signal-flow sketch exist (from schematic review).

## Pass 1 — Floorplan

- [ ] **BLOCKING** Blocks are placed in signal-flow order: connector → protection → conditioning →
      converter → output. (RULE PR-101)
- [ ] **BLOCKING** Power blocks are at the edge nearest their source; the highest-current loop is the
      shortest. (RULE PI-103)
- [ ] **BLOCKING** Analog and digital regions are separated by distance, not by a plane cut. (RULE
      GND-103, PR-105)
- [ ] **BLOCKING** Every connector is at a board edge with its cable exit unobstructed.
- [ ] **ADVISORY** The board has a clear "quiet corner" for references, crystals, and sensors.

## Pass 2 — Decoupling and power

- [ ] **BLOCKING** Every IC has its nearest capacitor within a few mm, placed **before** the IC is
      locked. (RULE PR-102, DEC-106)
- [ ] **BLOCKING** Regulator input capacitor is within 2–3 mm of VIN/PGND, same layer, direct copper.
      (RULE PI-103)
- [ ] **BLOCKING** The switch node's copper is minimal and not poured. (RULE PI-109)
- [ ] **BLOCKING** Bulk capacitance is at the load, not only at the regulator. (RULE DEC-104)
- [ ] **ADVISORY** Inductor orientation does not point its field at sensitive circuitry. (RULE PR-105)

## Pass 3 — Timing and sensitive nodes

- [ ] **BLOCKING** Crystal within ~10 mm of the MCU, load caps between crystal and ground, no traces
      under it, ground pour beneath. (RULE PR-103)
- [ ] **BLOCKING** No switching regulator within the RF/analog keep-out. (RULE PR-105, RF-106)
- [ ] **BLOCKING** ESD/TVS within a few mm of the connector, before any series element. (RULE PR-104)
- [ ] **ADVISORY** Reference and ADC placed so the analog side faces the analog region. (RULE SEN-110)

## Pass 4 — Thermal

- [ ] **BLOCKING** Every part dissipating > 0.5 W has a copper area sized for its `Rθja` and ambient.
      (RULE MOT-108, FORMULA CUR-007)
- [ ] **BLOCKING** Exposed pads have a via array to the ground plane. (RULE GND-110)
- [ ] **BLOCKING** Heat sources (regulators, FETs, shunts) are not adjacent to temperature-sensitive
      parts (crystals, references, sensors).
- [ ] **ADVISORY** Thermal reliefs are absent on high-current pads. (RULE PR-109)

## Pass 5 — Mechanical and assembly

- [ ] **BLOCKING** Every component's courtyard fits; no overlaps.
- [ ] **BLOCKING** Tall parts do not obstruct the assembly of adjacent parts, and do not sit under a
      shield or a connector.
- [ ] **BLOCKING** Parts are ≥ 3 mm from a V-score or mouse-bite line. (RULE DFM-108)
- [ ] **BLOCKING** Every part is reachable by the soldering method intended (hand iron, hot air,
      reflow).
- [ ] **ADVISORY** Reference designators will be legible after assembly. (RULE DFM-106)

## Pass 6 — Testability

- [ ] **BLOCKING** Every rail has a test point. (RULE DFM-109)
- [ ] **BLOCKING** Ground is probe-able near every test point.
- [ ] **ADVISORY** Critical signals (reset, boot, clock) have test points.
- [ ] **ADVISORY** Test points are on a 2.54 mm grid where possible.

## Pass 7 — Deterministic check

- [ ] **BLOCKING** Run `placement_check.py` (from `pcb-layout-skill`) on the placement JSON; zero
      ERRORs. (Integration: `[pcb-layout-skill]`)
- [ ] **BLOCKING** Re-run `baseline_diff.py` against the previous placement to see what moved.

---

## Exit criteria

Placement is done when it is **routable**, not merely legal: every high-speed net has a plausible path
with a continuous reference, every power path is short and wide, and no part needs to move to make a
route possible.

## Common failures this catches

| Failure | Rule | What it looks like |
|---|---|---|
| Cap 10 mm from the pin | PR-102 | Board works at DC, fails at load step |
| Buck input cap across the board | PI-103 | Switch-node ringing, radiated emissions |
| Crystal under a switching trace | PR-103 | Frequency offset, cold-start failure |
| Analog and digital sharing a pour | GND-103 | ADC noise that moves with digital activity |
| FET with no thermal copper | MOT-108 | Works on the bench, fails in the enclosure |

## Related

`references/placement-and-routing.md` · `checklists/routing-review.md` ·
`[pcb-layout-skill]` `references/routing_review.md`
