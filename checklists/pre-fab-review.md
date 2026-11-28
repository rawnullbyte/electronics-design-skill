# Checklist — pre-fab review

The last gate before money is spent. Everything here is cheap to fix now and expensive after.

---

## Pass 0 — Package contents

- [ ] **BLOCKING** Gerbers for every copper layer, mask, silk, and outline.
- [ ] **BLOCKING** Drill file (Excellon) with plated and non-plated separated.
- [ ] **BLOCKING** Pick-and-place (CPL) with reference, X/Y, rotation, side.
- [ ] **BLOCKING** BOM with MPN, quantity, and reference designators.
- [ ] **BLOCKING** Stackup drawing with layer order, dielectric thickness, copper weight, and
      impedance targets.
- [ ] **BLOCKING** Fabrication notes: surface finish, mask colour, silkscreen, impedance control,
      via fill, board thickness, tolerance.

## Pass 1 — Copper integrity

- [ ] **BLOCKING** Gerber copper matches the netlist (run `gerber_check.py netcheck` from
      `[pcb-layout-skill]`).
- [ ] **BLOCKING** No shorts, no opens, no isolated islands.
- [ ] **BLOCKING** Minimum trace and space meet the ordered tier. (RULE DFM-102)
- [ ] **BLOCKING** Annular ring meets the fab's minimum. (RULE DFM-103)
- [ ] **BLOCKING** Copper-to-edge clearance ≥ 0.3 mm. (RULE DFM-104)
- [ ] **BLOCKING** Plane clearances are uniform and not accidentally zero somewhere.

## Pass 2 — Drill and vias

- [ ] **BLOCKING** Drill sizes are in the fab's tool list; no odd sizes that force a custom tool.
- [ ] **BLOCKING** Aspect ratio ≤ 8:1. (RULE DFM-110)
- [ ] **BLOCKING** Via-in-pad is filled and capped, or absent. (RULE DFM-112)
- [ ] **BLOCKING** Plated vs non-plated holes are correctly separated (mounting holes!).
- [ ] **ADVISORY** Via count is not inflated unnecessarily (drill cost and reliability).

## Pass 3 — Mask and silk

- [ ] **BLOCKING** No solder mask on any pad.
- [ ] **BLOCKING** Mask clearance per side within the fab's range. (RULE DFM-105)
- [ ] **BLOCKING** No silkscreen on pads; silk clipped to mask. (RULE DFM-106)
- [ ] **BLOCKING** All reference designators present and legible (≥ 0.8 mm text). (RULE DFM-106)
- [ ] **ADVISORY** Pin-1 markers and polarity marks visible after assembly.

## Pass 4 — Assembly

- [ ] **BLOCKING** Fiducials: three, non-collinear, correct size and clearance. (RULE DFM-107)
- [ ] **BLOCKING** Every part's courtyard does not overlap another.
- [ ] **BLOCKING** Every part is in stock at the chosen distributor, with the exact MPN.
- [ ] **BLOCKING** Stock was re-checked at order time, not taken from the schematic-time lookup.
      (RULE SRC-103)
- [ ] **BLOCKING** Every LCSC number in the BOM resolves to the MPN in the BOM, verified via the API.
      (RULE SRC-101, SRC-104)
- [ ] **BLOCKING** The datasheet on file for each part is the one for that MPN and revision.
      (RULE DAT-101, DAT-105)
- [ ] **BLOCKING** Rotation in the CPL matches the fab's zero orientation for every package.
- [ ] **BLOCKING** No part is on the bottom side that the assembly service cannot place.
- [ ] **ADVISORY** Extended-part count minimised; each one is justified. (RULE SRC-102)
- [ ] **ADVISORY** Single-source parts have a recorded alternate. (RULE SRC-106)
- [ ] **ADVISORY** Panelisation reviewed: rails, break lines, tooling holes. (RULE DFM-108)

## Pass 5 — Electrical re-check

- [ ] **BLOCKING** Impedance targets on the stackup match the routed widths (per layer).
- [ ] **BLOCKING** Controlled-impedance nets are flagged in the fab notes.
- [ ] **BLOCKING** Creepage/clearance for the highest voltage meets the standard for the product.
      (RULE DFM-111)
- [ ] **BLOCKING** Isolation barrier has no copper crossing. (RULE ETH-104)
- [ ] **ADVISORY** Test points present on every rail and on reset/boot. (RULE DFM-109)

## Pass 6 — Independent verification

- [ ] **BLOCKING** The Gerber was rendered and visually inspected at 1:1, layer by layer.
- [ ] **BLOCKING** The board outline in the Gerber matches the mechanical drawing.
- [ ] **BLOCKING** A second person (or a fresh agent pass) re-derived the critical numbers rather than
      reading them.
- [ ] **BLOCKING** The order page's options match the fabrication notes (layers, thickness, finish,
      impedance).

---

## Exit criteria

Order only when every **BLOCKING** item passes and the rendered Gerber has been looked at by a human
or an independent pass. "The DRC is green" is not an exit criterion.

## The failures this catches

| Failure | Rule | Cost if missed |
|---|---|---|
| Mask on a pad | DFM-105 | Open joint, rework |
| Silk on a pad | DFM-106 | Illegible marking, no electrical effect |
| Missing fiducial | DFM-107 | Assembly cannot place |
| Via-in-pad unfilled | DFM-112 | Solder wicking, open joint |
| Wrong CPL rotation | — | Every part rotated, whole run scrapped |
| Copper to edge | DFM-104 | Short to chassis, creepage failure |
| Part out of stock at order time | SRC-103 | Weeks of delay, redesign |
| LCSC number no longer matches the MPN | SRC-104 | Wrong part loaded |
| Datasheet for the wrong variant | DAT-101 | Design invalid, respin |

## Related

`references/part-selection-and-datasheets.md` · `references/dfm-and-fab-rules.md` ·
`calculators/lcsc-part-lookup.md` · `[pcb-layout-skill]` `audit_release.py`, `gerber_check.py` ·
`[pcb-skill]` `references/03-jlc-manufacturing.md`
