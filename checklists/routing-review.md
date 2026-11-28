# Checklist — routing review

Post-route audit beyond DRC. DRC checks clearance and connectivity; it does not check impedance,
return paths, or loop area. This list does.

---

## Pass 0 — Preconditions

- [ ] **BLOCKING** Stackup is final and its `εr`, `h`, and copper weights are recorded.
- [ ] **BLOCKING** Every controlled-impedance net has a target `Z0` or `Zdiff` and a tolerance.
- [ ] **BLOCKING** DRC reports 0 errors and 0 unconnected items.

## Pass 1 — Reference and return path

- [ ] **BLOCKING** Every signal layer has an adjacent plane. (RULE GND-104)
- [ ] **BLOCKING** No high-speed net crosses a plane split, void, or connector pin-field gap. (RULE
      SI-115, GND-106)
- [ ] **BLOCKING** Every layer change has a return via within ~2.5 mm. (RULE GND-105, SI-112)
- [ ] **BLOCKING** No plane cut passes under an IC footprint. (RULE DEC-108)
- [ ] **ADVISORY** Plane edges and long slots are stitched or bridged. (RULE EMC-104)

## Pass 2 — Impedance and discontinuity

- [ ] **BLOCKING** Every controlled net's width matches the stackup's target on **that layer** (widths
      differ by layer). (RULE PAR-101)
- [ ] **BLOCKING** No stubs longer than the electrical stub limit on fast nets. (RULE SI-104)
- [ ] **BLOCKING** Via count on critical nets is minimised; via stubs are short or back-drilled. (RULE
      PAR-105)
- [ ] **ADVISORY** Pads and antipads on critical nets are the smallest the assembly allows. (RULE
      PAR-109)

## Pass 3 — Crosstalk

- [ ] **BLOCKING** Aggressor/victim spacing ≥ 3W, ≥ 4W for clocks, resets, analog, and references.
      (RULE SI-106)
- [ ] **BLOCKING** No long parallel runs between a switching node and a high-impedance node. (RULE
      MOT-109, PI-109)
- [ ] **ADVISORY** Long parallel runs are broken by jogs or ground traces. (RULE SI-107)
- [ ] **ADVISORY** Guard traces are stitched every λ/20. (RULE GND-108)

## Pass 4 — Differential pairs

- [ ] **BLOCKING** Intra-pair gap is constant through the route; no splits around obstacles. (RULE
      SI-111, PR-110)
- [ ] **BLOCKING** Length matched within the protocol's skew budget, computed not guessed. (RULE
      SI-110, FORMULA TL-008)
- [ ] **BLOCKING** Both legs change layers at the same point, with a ground via between them. (RULE
      PR-111)
- [ ] **BLOCKING** Both legs over the same reference plane for the entire route. (RULE TL-105)
- [ ] **ADVISORY** Meanders respect 3W spacing and avoid 90° corners. (RULE TL-109)

## Pass 5 — Power

- [ ] **BLOCKING** Every power path's width comes from FORMULA CUR-002 at the actual current, layer,
      and allowed rise. (RULE PI-108)
- [ ] **BLOCKING** Voltage drop along each rail is within budget, including vias and connectors.
      (FORMULA CUR-005)
- [ ] **BLOCKING** No high-current path goes through a plane neck. (RULE PI-108)
- [ ] **BLOCKING** Power vias are counted for current, not chosen for convenience. (FORMULA CUR-006)
- [ ] **ADVISORY** High-current pads use direct connection, not thermal reliefs. (RULE PR-109)

## Pass 6 — Switching and EMC

- [ ] **BLOCKING** The commutation loop's area is minimal and its return is adjacent. (RULE PI-103,
      EMC-108)
- [ ] **BLOCKING** Filters and protection are at the connector, not at the IC. (RULE EMC-105)
- [ ] **BLOCKING** Cable-facing nets have a defined common-mode path. (RULE EMC-102)
- [ ] **ADVISORY** No ungrounded structure longer than λ/20 at the highest edge frequency. (RULE
      EMC-103)

## Pass 7 — Manufacturing sanity

- [ ] **BLOCKING** Minimum trace, space, drill, and annular ring meet the fab's current capability.
      (RULE DFM-101, DFM-102, DFM-103)
- [ ] **BLOCKING** Copper to board edge ≥ 0.3 mm. (RULE DFM-104)
- [ ] **BLOCKING** No via-in-pad without fill and cap. (RULE DFM-112)
- [ ] **BLOCKING** Aspect ratio ≤ 8:1. (RULE DFM-110)
- [ ] **ADVISORY** Copper balance is reasonable (no large isolated areas, no big unconnected pours).

## Pass 8 — Visual pass

Look at the board at 1:1 and at 4× on each layer. Humans catch what DRC does not:

- [ ] **BLOCKING** Any trace that ends in nothing (dead end) — remove or connect.
- [ ] **BLOCKING** Any via not connected to anything — remove.
- [ ] **BLOCKING** Any net that takes an obviously long path when a short one exists.
- [ ] **ADVISORY** Any place where a plane is almost cut through by a via field.

---

## Exit criteria

Routing is done when every **BLOCKING** item passes, the deterministic checks in `[pcb-layout-skill]`
(`pcbcalc.py`, `gerber_check.py`) agree with the manual review, and the visual pass is clean.

## Related

`references/signal-integrity.md` · `references/grounding-and-return-paths.md` ·
`checklists/signal-integrity-review.md` · `checklists/pre-fab-review.md`
