# Source coverage and manifest

## Status of the sources — read this first

The skill was built **without the physical books**. The six mandatory titles and the IPC standards were
not supplied, and commercial copyrighted works cannot be downloaded. Per the user's decision, the
content was written from engineering knowledge with **chapter-level** attribution, and any citation
that could not be checked against a physical copy is marked `UNVERIFIED`.

What this means in practice:

- **Formulas and numbers are engineering facts** and are reliable: IPC-2141 impedance relations,
  IPC-2221 current tables, the standard via and plane formulas, the crystal `g_mcrit` criterion. These
  are reproduced from the public standards and the published literature, not from the books' prose.
- **Chapter numbers are reconstructions.** They are right to the best of my knowledge but were not
  verified against a table of contents. Treat every `Ch. N` as `UNVERIFIED` unless the file says
  otherwise.
- **No text was reproduced.** Every rule, explanation, and example is original wording. Where a book
  states a rule, the rule is restated in my own words with a citation to the chapter where it is
  discussed.
- **Where a source gives no formula, the skill says so** rather than inventing one. See `IMP-007`,
  `IMP-008`, and `CUR-008`.

If you obtain the books, the highest-value follow-up is to replace every `UNVERIFIED` chapter number
with a verified chapter/section/page, and to check the three `TODO`-class gaps below.

---

## Source legend

| Key | Work | Edition | Verified? |
|---|---|---|---|
| `[Bogatin]` | Bogatin, *Signal and Power Integrity — Simplified* | 3rd | no — chapter-level only |
| `[Ritchey-1]` | Ritchey, *Right the First Time*, Vol. 1 | — | no |
| `[Ritchey-2]` | Ritchey, *Right the First Time*, Vol. 2 | — | no |
| `[Johnson]` | Johnson & Graham, *High-Speed Digital Design* | — | no |
| `[Ott]` | Ott, *Electromagnetic Compatibility Engineering* | — | no |
| `[H&H]` | Horowitz & Hill, *The Art of Electronics* | 3rd | no |
| `IPC-2141` | *Design Guide for High-Speed Controlled Impedance Circuit Boards* | — | formulas only |
| `IPC-2221` | *Generic Standard on Printed Board Design* | — | §6 current/spacing only |
| `IPC-6012` | *Qualification and Performance Specification for Rigid PCBs* | — | annular ring only |
| `[pcb-skill]` | `daishuge/pcb-skill` (GitHub, cloned) | HEAD | yes — read |
| `[pcb-layout-skill]` | `studio-edul/pcb-layout-skill` (GitHub, cloned) | v1.2.0 | yes — read |
| vendor | TI, ADI, ST, Altera, NXP, EDN, Signal Integrity Journal, Cadence, UltraCAD, Altium | — | partial (see `materials/`) |

---

## Coverage matrix — source × target file

### Bogatin (SI/PI core)

| Chapter (UNVERIFIED) | Topic used | Target files |
|---|---|---|
| 4 | L, C per length; `Z0 = √(L/C)` | `formulas/impedance.md` (IMP-006), `formulas/parasitics.md` (PAR-002), `references/parasitics-and-impedance.md` |
| 5 | microstrip, stripline, `εeff` | `formulas/impedance.md` (IMP-001/002/005), `calculators/microstrip-z0.md`, `calculators/stripline-z0.md` |
| 6 | transmission-line threshold | `references/transmission-lines.md` (TL-101), `formulas/transmission-line-thresholds.md` (TL-001) |
| 7 | loss, `Df`, skin depth | `references/parasitics-and-impedance.md` (PAR-110), `formulas/parasitics.md` (PAR-008) |
| 8 | reflections, TDR | `references/transmission-lines.md` (TL-107) |
| 9 | vias, pads, discontinuities | `references/parasitics-and-impedance.md` (PAR-104/105/109), `calculators/via-inductance.md` |
| 10 | return paths, planes | `references/grounding-and-return-paths.md` (GND-101..106), `references/signal-integrity.md` (SI-105/112) |
| 11 | crosstalk | `references/signal-integrity.md` (SI-106/107) |
| 12 | differential pairs | `references/transmission-lines.md` (TL-104/105/108), `calculators/differential-impedance.md` |
| 13 | eye budget | `references/signal-integrity.md` (SI-114) |
| 14 | PDN, decoupling, target Z | `references/power-integrity.md`, `references/decoupling-and-pdn.md`, `formulas/pdn-target-impedance.md`, `examples/pdn-example.md` |
| 15 | PDN measurement | `references/power-integrity.md` (PI-110) |

### Ritchey Vol. 1

| Topic | Target files |
|---|---|
| stackup discipline, one plane per signal layer | `references/grounding-and-return-paths.md` (GND-104), `references/placement-and-routing.md` |
| routing order, power first | `references/placement-and-routing.md` (PR-106) |
| connector pinout | `references/signal-integrity.md` (SI-113) |
| plane necks, current paths | `references/power-integrity.md` (PI-108) |
| split planes | `references/signal-integrity.md` (SI-115), `references/grounding-and-return-paths.md` (GND-106) |

### Ritchey Vol. 2

| Topic | Target files |
|---|---|
| differential pairs, matching | `references/transmission-lines.md` (TL-109), `references/placement-and-routing.md` (PR-110) |
| clock distribution | `references/signal-integrity.md` (SI-109) |
| corners, etch traps | `references/placement-and-routing.md` (PR-107) |
| rework and under-component routing | `references/placement-and-routing.md` (PR-108) |

### Johnson, *High-Speed Digital Design*

| Topic | Target files |
|---|---|
| bandwidth from rise time | `formulas/transmission-line-thresholds.md` (TL-007), `references/signal-integrity.md` (SI-108) |
| round-trip criterion | `formulas/transmission-line-thresholds.md` (TL-003) |
| terminations (series, parallel) | `references/signal-integrity.md` (SI-102/103), `references/transmission-lines.md` (TL-103), `formulas/transmission-line-thresholds.md` (TL-006) |
| reflection coefficient | `formulas/transmission-line-thresholds.md` (TL-005) |
| vias, connectors, packages | `references/parasitics-and-impedance.md` (PAR-104/108), `calculators/via-inductance.md` |
| crosstalk | `references/signal-integrity.md` (SI-106/107) |
| stubs | `references/signal-integrity.md` (SI-104) |

### Ott, *EMC Engineering*

| Topic | Target files |
|---|---|
| grounding, return current | `references/grounding-and-return-paths.md` (GND-101..110) |
| loop area, radiation | `references/emc-emi.md` (EMC-101/103) |
| plane resonance, stitching | `formulas/parasitics.md` (PAR-007), `references/decoupling-and-pdn.md` (DEC-107) |
| common-mode, cables | `references/emc-emi.md` (EMC-102/105) |
| shielding, bonding | `references/emc-emi.md` (EMC-106) |
| ESD and protection | `references/emc-emi.md` (EMC-109), `references/general-electronics.md` (GE-112) |
| switching regulators | `references/power-integrity.md` (PI-103/109), `references/domain-blocks/motor-drivers.md` (MOT-102/109) |

### Horowitz & Hill, *The Art of Electronics*

| Topic | Target files |
|---|---|
| RC/RL, time constants | `formulas/filters-and-time-constants.md` (FIL-001..003, FIL-008) |
| transistor biasing | `references/general-electronics.md` (GE-101) |
| op-amps, stability, slew | `references/general-electronics.md` (GE-102/103), `formulas/filters-and-time-constants.md` (FIL-004/007) |
| logic levels, pull-ups | `references/general-electronics.md` (GE-104/105/108) |
| power, capacitors, ripple | `references/general-electronics.md` (GE-107), `references/power-integrity.md` |
| switching regulators | `references/general-electronics.md` (GE-110), `references/power-integrity.md` |
| MOSFETs, SOA | `references/general-electronics.md` (GE-111) |
| ADC, references, settling | `references/domain-blocks/sensors-and-analog.md` (SEN-101..104), `formulas/filters-and-time-constants.md` (FIL-009) |
| transimpedance, bridges | `references/domain-blocks/sensors-and-analog.md` (SEN-106/108) |

### IPC-2221 / IPC-6012

| Clause | Topic | Target files |
|---|---|---|
| 2221 §6.2 | trace current vs area and rise | `formulas/current-density-and-voltage-drop.md` (CUR-001/002) |
| 2221 §6 | clearance/creepage table | `references/dfm-and-fab-rules.md` (DFM-111) |
| 2221 | aspect ratio guidance | `references/dfm-and-fab-rules.md` (DFM-110) |
| 6012 | annular ring classes | `references/dfm-and-fab-rules.md` (DFM-103) |
| 2141 | microstrip/stripline/differential | `formulas/impedance.md` (IMP-001..005) |

### `daishuge/pcb-skill` (cloned, read)

| Reference file | Contributed to |
|---|---|
| `references/01-workflow.md` | `SKILL.md` integration section; phase-gate framing |
| `references/02-review.md` | `checklists/*` — "green board is not a correct board", independent re-derivation |
| `references/03-jlc-manufacturing.md` | `references/dfm-and-fab-rules.md` (DFM-101, 106, 107, 108) |
| `references/04-sourcing.md` | `checklists/pre-fab-review.md` (stock, MPN) |
| `references/06-mechanical.md` | `references/dfm-and-fab-rules.md` (DFM-108) |
| `references/07-bringup.md` | `checklists/pre-fab-review.md` (test points, DFM-109) |

### `studio-edul/pcb-layout-skill` (cloned, read)

| Reference file | Contributed to |
|---|---|
| `SKILL.md` (block near/apart rules) | `references/placement-and-routing.md`, `checklists/placement-review.md` |
| `references/routing_review.md` | `checklists/routing-review.md` (power-path rating, visual pass) |
| `references/power_thermal.md` | `formulas/current-density-and-voltage-drop.md` (CUR-007), `references/domain-blocks/motor-drivers.md` (MOT-108) |
| `references/emc_protection.md` | `references/dfm-and-fab-rules.md` (DFM-111 clearance), `references/emc-emi.md` |
| `references/review_release.md` | `checklists/pre-fab-review.md` |
| `scripts/pcbcalc.py` | referenced as the implementation for impedance/current; `formulas/*` give the derivation |
| `scripts/placement_check.py`, `gerber_check.py` | named as mandatory deterministic checks in the checklists |

### Vendor / free sources already in `materials/`

| File | Used for |
|---|---|
| TI SLYT512 (grounding, mixed signal) | `references/grounding-and-return-paths.md` |
| TI SLVA057 (buck power stage) | `references/power-integrity.md`, `references/general-electronics.md` (GE-110) |
| TI SLOA088 (active filters) | `references/general-electronics.md`, `formulas/filters-and-time-constants.md` |
| TI SLYT015 (analog applications) | `references/domain-blocks/sensors-and-analog.md` |
| ADI MT-101 (decoupling) | `references/decoupling-and-pdn.md` (DEC-101..106) |
| ADI MT-100 (breadboarding) | `references/general-electronics.md` (prototyping caveats) |
| ADI AN-202 (IC amplifier) | `references/general-electronics.md` (GE-102) |
| ADI *Staying Well Grounded*, *High-Speed PCB Layout*, *Ask the Engineer 12* | `references/grounding-and-return-paths.md`, `references/placement-and-routing.md` |
| Altera AN224 | `references/signal-integrity.md` (FPGA pin/return practice) |
| AMD XAPP1079 | **not used** — resolved to a bare-metal AMP note, not an SI document (see gaps) |
| NXP AN10911 | **not used** — resolved to SD/MMC interface conditioning, out of scope |
| ST AN2867 (oscillator) | `references/domain-blocks/sensors-and-analog.md` (SEN-109), `formulas/filters-and-time-constants.md` (FIL-005/006), `references/placement-and-routing.md` (PR-103) |
| EDN *Basic Principles of SI*, *SI Analysis Series Pt 2* | `references/signal-integrity.md` (SI-101), `references/transmission-lines.md` |
| Signal Integrity Journal (6 families, fundamentals) | `references/signal-integrity.md` (taxonomy), `SKILL.md` symptom index |
| Cadence *SI Basics* | `references/signal-integrity.md`, `references/power-integrity.md` |
| UltraCAD impedance tool | `calculators/microstrip-z0.md` (cross-check) |
| Altium *Transmission Lines in PCB Track Design*, *PCB Impedance Control*, *PCB Power Integrity* | `references/transmission-lines.md`, `references/decoupling-and-pdn.md` |
| 4PCB trace width calculator | `formulas/current-density-and-voltage-drop.md` (cross-check) |
| Mouser 2-4 (capacitor handling) | **not used** — it is a manual-handling guide, not SI/PI (see gaps) |

---

## Unresolved gaps

These are genuine gaps, not omissions. Each is marked so it is not silently extrapolated.

| ID | Gap | Why it exists | What would close it |
|---|---|---|---|
| GAP-01 | No page-level citations for any book | Books not supplied; copyright prevents downloading | Supply the physical books; replace `UNVERIFIED` chapter refs with chapter/section/page |
| GAP-02 | No IPC-2221 Table 6-1 exact values | Standard is paywalled; only the method and approximate ranges are given | Supply IPC-2221; transcribe the table for each pollution degree and coating |
| GAP-03 | No IPC-2222 (rigid organic) land-pattern rules | Not supplied | Supply IPC-2222 / IPC-7351; add a `DFM-2xx` series for land patterns |
| GAP-04 | No fusing-current formula | No reliable closed form in the sources | Treat as `CUR-008`; use a fuse or eFuse, never a trace |
| GAP-05 | No closed-form CPWG or even-mode impedance | The sources do not give one that is trustworthy | Use a 2D field solver; do not add a formula here |
| GAP-06 | No thermal simulation, only first-order `Rθ` math | Out of scope for a rules skill | Couple to a thermal tool; add a `THERM-1xx` series if needed |
| GAP-07 | No RF above ~6 GHz | The rules stop being predictive | Add a microwave-specific source (e.g. a signal-integrity text with mm-wave coverage) |
| GAP-08 | Altera AN224 not used as intended | It is an FPGA SI note but the downloaded copy is a general app note | Re-download the correct AN224 and extract its FPGA pin/termination rules |
| GAP-09 | XAPP1079 and NXP AN10911 unusable | The URLs resolve to unrelated documents | Obtain the correct documents or drop them from the source list |
| GAP-10 | No EMC pre-compliance test method | Design guidance only | Add a test-method reference (CISPR 16 / IEC 61000-4-x procedures) |
| GAP-11 | No JEDEC DDR standard text | JEDEC documents are paywalled; DDR rules are from engineering practice and controller guides | Obtain JESD79-4/5; verify ODT, matching, and training numbers |
| GAP-12 | No protocol specification copies (PCIe, USB, SATA, HDMI, DP) | Numbers in `SER-104` are typical and flagged CHECK | Obtain the current specs; replace the table with quoted sections |
| GAP-13 | No field solver or channel simulator | The skill defines the simulation handoff (ARC-109) but cannot execute it | Pair with a solver; record model revisions in the risk register |
| GAP-14 | No IEC 62368-1 / 60664-1 table transcription | Standards are paywalled; `ISO-103` gives typical values only | Obtain the standards; transcribe the tables for the product's conditions |
| GAP-15 | No thermal simulation or CFD | Out of scope for a rules skill; only first-order `Rθ` math is given | Couple to a thermal tool for enclosure-level work |
| GAP-16 | No HDI/microvia reliability data | Not covered by the supplied sources | Add an HDI reliability reference if the product needs it |
| GAP-17 | jlcsearch is unofficial and has no SLA | Community-run index of JLCPCB stock, refreshed nightly | Treat as best-effort; revalidate stock at order time (SRC-103) and keep a distributor alternate |
| GAP-18 | No automated BOM ↔ datasheet cross-check | The skill defines the rule (DAT-101, SRC-104) but has no tooling | Run `calculators/lcsc-part-lookup.md` per line, or script it against the API |

### Coverage note for the v1.2 additions

`references/part-selection-and-datasheets.md` and `calculators/lcsc-part-lookup.md` are written from
datasheet-reading practice and from the **live** jlcsearch API. The API behavior documented there
(endpoints, parameters, field names, the `offset` limitation, the SI-unit filters, the datasheet URL
pattern) was verified by calling the service. It is an unofficial community project with no SLA, so
treat the endpoint details as current-as-verified rather than contractual.

### Coverage note for the v1.1 additions

The six new references (`design-classes-and-budgets`, `stackup-and-materials`, `high-speed-serial`,
`power-architecture`, `thermal-and-reliability`, `isolation-and-safety`) and the `ddr` block are
written from **engineering practice, public standards, and vendor application notes**, not from the six
books. The physics (loss, `Rθ`, Arrhenius, inrush) is reliable and reproducible; the protocol and
standard numbers are typical and marked `CHECK` where they depend on a paywalled document. Treat every
"~" value in those files as a starting point to verify, not as a quoted limit.

---

## Manifest — files created

```
electronics-design-skill/
├── SKILL.md                                        1
├── references/
│   ├── signal-integrity.md                        15 rules (SI-101..115)
│   ├── power-integrity.md                         10 rules (PI-101..110)
│   ├── parasitics-and-impedance.md                10 rules (PAR-101..110)
│   ├── transmission-lines.md                      10 rules (TL-101..110)
│   ├── decoupling-and-pdn.md                      10 rules (DEC-101..110)
│   ├── grounding-and-return-paths.md              10 rules (GND-101..110)
│   ├── emc-emi.md                                 10 rules (EMC-101..110)
│   ├── dfm-and-fab-rules.md                       12 rules (DFM-101..112)
│   ├── placement-and-routing.md                   12 rules (PR-101..112)
│   ├── general-electronics.md                     12 rules (GE-101..112)
│   ├── design-classes-and-budgets.md              14 rules (ARC-101..114)
│   ├── stackup-and-materials.md                   12 rules (STK-101..112)
│   ├── high-speed-serial.md                       14 rules (SER-101..114)
│   ├── power-architecture.md                      12 rules (PWR-101..112)
│   ├── thermal-and-reliability.md                 15 rules (THM-101..108, REL-101..107)
│   ├── isolation-and-safety.md                    12 rules (ISO-101..112)
│   ├── part-selection-and-datasheets.md           16 rules (DAT-101..110, SRC-101..106)
│   ├── source-coverage.md                         this file
│   └── domain-blocks/
│       ├── usb.md                                 10 rules (USB-101..110)
│       ├── ethernet.md                             8 rules (ETH-101..108)
│       ├── rf.md                                  10 rules (RF-101..110)
│       ├── motor-drivers.md                       10 rules (MOT-101..110)
│       ├── lithium-chargers.md                    10 rules (LI-101..110)
│       ├── sensors-and-analog.md                  10 rules (SEN-101..110)
│       └── ddr.md                                 12 rules (DDR-101..112)
├── formulas/
│   ├── impedance.md                                8 formulas (IMP-001..008)
│   ├── parasitics.md                               8 formulas (PAR-001..008)
│   ├── transmission-line-thresholds.md             8 formulas (TL-001..008)
│   ├── pdn-target-impedance.md                     8 formulas (PDN-001..008)
│   ├── current-density-and-voltage-drop.md         8 formulas (CUR-001..008)
│   ├── filters-and-time-constants.md               9 formulas (FIL-001..009)
│   ├── insertion-loss-and-jitter.md                8 formulas (LOSS-001..008)
│   ├── stackup-tolerance.md                        6 formulas (STK-001..006)
│   ├── thermal.md                                  7 formulas (THM-001..007)
│   └── power-and-inrush.md                         8 formulas (PWR-001..008)
├── calculators/
│   ├── microstrip-z0.md
│   ├── stripline-z0.md
│   ├── differential-impedance.md
│   ├── trace-capacitance.md
│   ├── via-inductance.md
│   ├── critical-length.md
│   ├── pdn-target-z.md
│   ├── stackup-tolerance.md
│   ├── via-stub-resonance.md
│   ├── thermal-via-array.md
│   ├── inrush-and-softstart.md
│   ├── length-match.md
│   ├── insertion-loss-budget.md
│   └── lcsc-part-lookup.md
├── checklists/
│   ├── schematic-review.md
│   ├── placement-review.md
│   ├── routing-review.md
│   ├── power-integrity-review.md
│   ├── signal-integrity-review.md
│   ├── pre-fab-review.md
│   ├── architecture-review.md
│   ├── serdes-review.md
│   ├── ddr-review.md
│   └── bringup-review.md
└── examples/
    ├── impedance-calculations.md
    ├── parasitic-estimates.md
    ├── pdn-example.md
    ├── high-speed-route-example.md
    └── class-c-walkthrough.md
```

**Counts:** 1 SKILL.md · 18 topic references (17 topics + this coverage file) · 7 domain blocks ·
10 formula files (78 formulas) · 14 calculators · 10 checklists · 5 examples = **66 files**.

**Rule count:** 276 numbered rules across 26 prefixes (SI, PI, PAR, TL, DEC, GND, EMC, DFM, PR, GE,
USB, ETH, RF, MOT, LI, SEN, ARC, STK, SER, DDR, PWR, THM, REL, ISO, DAT, SRC).

**Note on structure:** `references/source-coverage.md` is an addition to the requested tree. It is the
deliverable for the "coverage matrix" and "unresolved gaps" requirements; without it those
requirements have no home.

---

## Precedence when sources conflict

1. **Fab capability document** (current, for the tier ordered).
2. **Component datasheet** (min/max columns, not typicals).
3. **This skill's rules**, by confidence class.
4. **Generic advice and blog posts.**

Where two books disagree — and they do, on critical length, on ground splitting, on 100 nF per pin —
the conflict is recorded in the relevant file's **Conflict notes** section rather than silently
resolved.

## Related

`SKILL.md` · `references/signal-integrity.md` (conflict notes) ·
`formulas/transmission-line-thresholds.md` (conflict table)
