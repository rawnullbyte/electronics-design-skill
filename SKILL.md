---
name: electronics-design-skill
description: >-
  Rule-based electronics and PCB design engineering, from a 2-layer sensor board to a multi-Gb/s,
  multi-rail Class C product. Use for design classification and budgets, signal integrity, power
  integrity, PDN and decoupling, transmission lines, parasitics, grounding and return paths, EMC/EMI,
  DFM and fabrication limits, placement and routing review, stackup and materials, high-speed serial
  links (PCIe, USB 3.x/4, SATA, HDMI, DisplayPort, multi-gigabit Ethernet), DDR3/4/5 and LPDDR,
  power architecture and sequencing, thermal and reliability, isolation and safety, part selection
  with datasheet verification, and LCSC/JLCPCB part lookup and stock checks via the jlcsearch API,
  and block-level design of USB, Ethernet, RF, motor drivers, Li-ion chargers and analog sensors.
  Provides numbered rules with Check/Fix/Why, formulas with assumptions and worked examples,
  calculators, budgets, review checklists, and a Class C worked walkthrough. Triggers on: impedance,
  crosstalk, reflection, ringing, decoupling, target impedance, ground loop, return path, creepage,
  annular ring, trace width, via current, via stub, backdrill, stackup, Dk, Df, insertion loss,
  jitter, eye diagram, DDR, PCIe, SerDes, sequencing, inrush, thermal via, derating, isolation,
  datasheet, MPN, LCSC, JLCPCB, jlcsearch, part selection, BOM, stock, EMC, DFM, schematic review,
  layout review, pre-fab review, bring-up.
license: MIT
metadata:
  version: "1.2.0"
  scope: electronics, PCB, SI/PI, EMC, DFM, high-speed, power, thermal, safety, sourcing
---

# Electronics design skill

A calculable engineering rule base. Every rule has an ID, a confidence class, a Check / Fix / Why
triple, and a source. Every formula has variable definitions, units, assumptions, exclusions, and a
worked example. Nothing here is a summary.

## When to use this skill

Load it when the task involves any of:

- Deciding how much of this skill applies — classifying the design and listing its required artifacts.
- Deciding whether a net is a transmission line, and terminating it.
- Sizing traces, vias, planes, or copper pours for current, drop, or heat.
- Choosing or placing decoupling, and estimating PDN impedance.
- Designing or reviewing a stackup, its materials, and its impedance tolerance.
- Budgeting a high-speed serial link: loss, jitter, via stubs, backdrill, equalisation.
- Designing a DDR3/4/5 or LPDDR interface: topology, matching, ODT, VTT, training.
- Architecting power: sequencing, inrush, ORing, supervisors, fault isolation.
- Checking thermal margin, derating, and reliability.
- Checking an isolation barrier and its clearance/creepage.
- Reviewing a schematic, a placement, a route, a bring-up plan, or a fab package.
- Selecting parts: reading a datasheet properly, and looking up LCSC/JLCPCB parts and stock.
- Any block: USB, USB-C, Ethernet, RF, motor drive, battery charging, analog sensing, DDR.
- Anything where the answer must be a number rather than "it depends".

Do **not** load it for: pure firmware, mechanical enclosure design, procurement, or
simulation-tool operation. Those belong to other skills (see Integration).

## Classify the design first

Before choosing a path, decide **how much of this skill applies**. The class sets which artifacts are
mandatory; without it, the same rules get applied to a 2-layer sensor board and a 12-layer compute
module. Full definitions and budgets: `references/design-classes-and-budgets.md`.

| Class | Typical design | Must exist before layout |
|---|---|---|
| **A** | 2 layer, < 50 MHz, no controlled impedance, < 5 A, SELV | schematic, pre-fab checklist |
| **B** | 4–6 layer, one impedance class, USB 2.0 / 100BASE-T, MCU | + stackup, interface table, power tree, thermal budget, risk register |
| **C** | 8+ layer, multi-Gb/s or DDR, BGA/HDI, multi-rail sequencing, > 10 A | + loss/timing/jitter budgets, impedance tolerance, simulation evidence, bring-up plan |
| **D** | safety-critical, mains, medical, automotive | + isolation review, qualification plan |

If you cannot answer "which class is this?", you cannot yet say which rules are `MANDATORY` and which
are advisory. Answer the six questions in ARC-101 first.

## How to choose the review path

Ask these in order. The first true answer selects the entry point; load only what you need.

```
0. Is the question "what must exist before I design this?"
       -> references/design-classes-and-budgets.md . Classify, then list artifacts.
1. Is the question "will this number pass?" (width, current, impedance, drop, clearance)
       -> formulas/ + calculators/ . Do not answer from memory.
2. Is the question "is this design correct?" (schematic, placement, route, fab, bring-up)
       -> checklists/ . Walk the checklist, cite rule IDs, stop at first blocking failure.
3. Is the question "why does this misbehave?" (ringing, EMI, resets, noise)
       -> references/ by symptom (table below).
4. Is the question "how do I design block X?"
       -> references/domain-blocks/<block>.md first, then the referenced rules.
5. Is the question "which part, and is it in stock?" (MPN, datasheet, LCSC number)
       -> references/part-selection-and-datasheets.md + calculators/lcsc-part-lookup.md .
          Never select a part without its datasheet (DAT-101).
```

## Decision tree — which reference files to load

| If the design has… | Load |
|---|---|
| any question of scope, class, budget, or "what is missing" | `references/design-classes-and-budgets.md` |
| any edge faster than ~1 V/ns, or clocks > 50 MHz, or any net longer than 1/6 of the edge's spatial extent | `references/signal-integrity.md`, `references/transmission-lines.md` |
| more than one supply rail, or a rail with a transient load | `references/power-integrity.md`, `references/decoupling-and-pdn.md` |
| mixed analog/digital, or an ADC/DAC, or a separate AGND | `references/grounding-and-return-paths.md` |
| anything that must pass CE/FCC/CISPR, or has cables, or switches power | `references/emc-emi.md` |
| a release to fabrication | `references/dfm-and-fab-rules.md`, `checklists/pre-fab-review.md` |
| connectors, crystals, switching regulators, or ESD paths | `references/placement-and-routing.md` |
| transistors, op-amps, logic interfacing, protection, sequencing | `references/general-electronics.md` |
| any controlled impedance, or more than 4 layers | `references/stackup-and-materials.md` |
| a serial link ≥ 5 Gb/s (PCIe, USB 3.x/4, SATA, HDMI, DP, multi-gig Ethernet) | `references/high-speed-serial.md`, `formulas/insertion-loss-and-jitter.md` |
| DDR3/4/5 or LPDDR | `references/domain-blocks/ddr.md` |
| more than one rail, sequencing, hot-plug, or ORing | `references/power-architecture.md`, `formulas/power-and-inrush.md` |
| any part > 0.5 W, an enclosure, or a reliability requirement | `references/thermal-and-reliability.md`, `formulas/thermal.md` |
| mains, a battery barrier, or a galvanic isolation requirement | `references/isolation-and-safety.md` |
| part selection, datasheets, MPN verification, or LCSC/JLCPCB stock | `references/part-selection-and-datasheets.md`, `calculators/lcsc-part-lookup.md` |
| USB / USB-C | `references/domain-blocks/usb.md` |
| Ethernet / magnetics / PHY | `references/domain-blocks/ethernet.md` |
| RF, antenna, matching network | `references/domain-blocks/rf.md` |
| brushed/BLDC/stepper drive | `references/domain-blocks/motor-drivers.md` |
| Li-ion/LiPo charging or protection | `references/domain-blocks/lithium-chargers.md` |
| bridge sensors, thermocouples, photodiodes, high-Z analog | `references/domain-blocks/sensors-and-analog.md` |

If two rows apply, load both. Rules are tagged `Applies to:` so you can filter after loading.

## Symptom → rule index

| Symptom | Start here |
|---|---|
| Ringing / overshoot on a digital edge | `TL-1xx` (termination), `PAR-1xx` (parasitic L) |
| Random resets, brownout | `PI-1xx`, `DEC-1xx`, `GND-1xx` |
| Fails radiated emissions at a harmonic of a clock | `EMC-1xx`, `GND-1xx` |
| Crosstalk between adjacent traces | `SI-1xx` (spacing), `PAR-1xx` (mutual C/L) |
| ADC reading noisy or offset | `GND-1xx`, `SEN-1xx`, `PI-1xx` |
| Board works on the bench, fails in the chamber | `EMC-1xx`, `LOSS-1xx`, `THM-1xx` |
| Fab returns the board or quotes extra | `DFM-1xx` |
| Regulator overheats | `CUR-1xx`, `MOT-1xx`, `PI-1xx`, `THM-1xx` |
| High-speed link fails to train or enumerates at a lower rate | `SER-1xx`, `LOSS-1xx` |
| Eye closed / high BER, worse at temperature | `SER-103`, `LOSS-003`, `STK-104` |
| DDR fails to train, or marginal at the top speed | `DDR-1xx` |
| Board resets or fails to boot on hot-plug | `PWR-1xx`, `USB-103` |
| A part runs hotter than predicted | `THM-1xx`, `REL-1xx` |
| Fails hipot or safety spacing | `ISO-1xx` |
| Board bows, or impedance is off nominal | `STK-1xx` |
| Connector is the bottleneck in the channel | `SI-113`, `SER-107` |
| Part is out of stock, or the MPN no longer matches | `SRC-1xx` |
| A part behaves differently from its datasheet | `DAT-1xx` |

## How to cite rules

Always cite by ID in the form `RULE SI-115` or `FORMULA IMP-003`, never by page.

- A finding must name the rule it violates: *"Fails RULE DFM-103 (annular ring 0.05 mm, fab minimum 0.15 mm)."*
- A calculation must name the formula: *"FORMULA IMP-001 gives 54 Ω."*
- When a rule is `CHECK`, you may not assert pass/fail without running the number or the simulation.

## How to use formulas and calculators

1. `formulas/` holds the equations with their validity limits. Read the **Do not use when** line
   before you apply one. Most SI formulas are invalid outside 0.1 < w/h < 2.
2. `calculators/` holds a runnable Python snippet per calculation, with a sanity range. Prefer
   running the snippet over doing arithmetic by hand; both must agree.
3. Every formula states its units. Convert to SI internally, then present in PCB units
   (mil, oz, mm, ns, Ω, pF, nH) because that is what the fab and the stackup speak.
4. If a formula's assumption is violated (e.g. w/h = 3.5 for a 0.1–2.0 formula), say so and use a
   field solver or a fab calculator instead. Do not silently extrapolate.

## Confidence classes

| Class | Meaning | May you fail a design on it? |
|---|---|---|
| **MANDATORY** | hard fab limit, safety limit, or standard requirement | Yes — blocking |
| **STRONG** | reliable engineering rule, small chance of a legitimate exception | Yes, with a stated reason |
| **HEURISTIC** | rule of thumb, context dependent | No — raise as a question |
| **CHECK** | needs a calculation or simulation to decide | No — until the number exists |

## Parts, datasheets, and sourcing

Two hard rules that apply to every design, before any physics:

- **No part enters the BOM without a datasheet for its exact MPN** — including package, temperature
  grade, and speed-grade suffixes, at a recorded revision. Read Min/Max columns, never Typical.
  (`references/part-selection-and-datasheets.md`, `DAT-101..110`)
- **Look up LCSC/JLCPCB parts through the API, never from memory.** Use
  `https://jlcsearch.tscircuit.com` for search, typed category filters, and symbol/footprint data,
  then fetch the datasheet from the LCSC product page and confirm the MPN on page one.
  (`SRC-101..106`, `calculators/lcsc-part-lookup.md`)

```bash
# search by MPN or LCSC number
curl 'https://jlcsearch.tscircuit.com/api/search?q=NE555&limit=5'
curl 'https://jlcsearch.tscircuit.com/api/search?q=C7593'

# parameterised selection: SI numeric values, not "10k" / "100nF"
curl 'https://jlcsearch.tscircuit.com/resistors/list.json?resistance=10000&package=0402'
curl 'https://jlcsearch.tscircuit.com/capacitors/list.json?capacitance=100e-9&package=0402'
curl 'https://jlcsearch.tscircuit.com/microcontrollers/list.json?has_usb=true&flash_size_bytes=262144'

# symbol / footprint data
curl 'https://jlcsearch.tscircuit.com/api/easyeda_components/C7593'
curl 'https://jlcsearch.tscircuit.com/api/footprinter_strings/C7593'
```

Returned fields per part: `lcsc`, `mfr`, `package`, `stock`, `price`, `is_basic`, `is_preferred`,
`description`, plus category-specific attributes. Prefer `is_basic`, then `is_preferred`, then
extended. `stock` is a nightly snapshot — revalidate before ordering. There is no `offset`; paginate
by narrowing the query. The service is unofficial and best-effort, so verify anything critical.

## Integration with existing skill bases

This skill is a **knowledge layer**, not a replacement. Do not duplicate their function.

| Base | What it owns | How to combine |
|---|---|---|
| `daishuge/pcb-skill` | end-to-end workflow, EasyEDA Pro over MCP, JLC/LCSC sourcing, hand-assembly constraints, bring-up | Use its phase gates; inject this skill's rules into its review gate. Its "green board is not a correct board" review is the same adversarial pass as `checklists/`. |
| `studio-edul/pcb-layout-skill` | deterministic scripts (`placement_check.py`, `pcbcalc.py`, `gerber_check.py`), block near/apart limits, release audit | Run its scripts for numbers; use this skill to explain **why** a limit exists and to catch what the script does not model. Its `emc_protection.md` clearance table and `power_thermal.md` overlap `DFM-1xx`/`CUR-1xx` — treat the script as authoritative for the fab's current capability, this skill as authoritative for the physics. |

Rule of precedence when they disagree: **fab capability > datasheet > this skill > generic advice.**

## Not a substitute for

- **Simulation.** Rules bound the problem; they do not prove a 10 Gb/s link works. Use a field
  solver for impedance, a 3D extractor for connectors, SPICE for loop stability, and a channel
  simulator for SerDes.
- **Datasheets and reference designs.** Pin numbers, ratings, absolute maximums, and layout
  recommendations come from the vendor, always.
- **The fab's current design rules.** Minimum trace, space, drill, annular ring, and stackup
  change per process and per order tier. Ask for the current capability document; do not trust a
  number in this skill or any blog.
- **Safety review.** Mains, battery, isolation, and medical requirements need a qualified review.
  `DFM-1xx` clearance numbers are a starting point, not a certification.

## Do not claim completeness

This skill covers the common cases and the physics behind them. It does **not** cover: high-volume
DFM statistics, advanced packaging, flex/rigid-flex, HDI microvia reliability, thermal simulation,
mechanical stress, RF above ~6 GHz, or EMC pre-compliance test methods. Gaps are listed in
`references/source-coverage.md` under **Unresolved gaps**. If a task lands in a gap, say so and
name what is missing rather than extrapolating.

For a Class C or D design, the rules here are **necessary but not sufficient**. The budgets and
simulation evidence required by `references/design-classes-and-budgets.md` are what make a complex
design defensible; the rules alone are not.

## Reading order for a new task

1. `SKILL.md` (this file) — classify the design, then pick the path.
2. `references/design-classes-and-budgets.md` — confirm the class and its artifact list.
3. `references/part-selection-and-datasheets.md` — before naming any part in the design.
4. The one or two `references/` files the decision tree names.
5. The matching `checklists/` file if the task is a review.
6. `formulas/` + `calculators/` for every number you are about to assert.
7. `examples/` if you need a worked pattern to imitate — start with
   `examples/class-c-walkthrough.md` for a full complex-design pass.

## File map

```
SKILL.md                          this file
references/                       rules, by topic and by block
  design-classes-and-budgets.md   class gate, artifact list, budget worksheets
  stackup-and-materials.md        stack design, Dk/Df, impedance tolerance
  high-speed-serial.md            PCIe/USB3/SATA/HDMI/DP/10G+ links
  power-architecture.md           sequencing, inrush, ORing, supervisors
  thermal-and-reliability.md      Tj, thermal vias, derating, wear-out
  isolation-and-safety.md         barrier, clearance/creepage, hipot
  part-selection-and-datasheets.md datasheet discipline, LCSC/jlcsearch API
formulas/                         equations with limits and worked examples
calculators/                      runnable snippets with sanity ranges
checklists/                       ordered review passes with blocking criteria
examples/                         end-to-end worked calculations
references/source-coverage.md     source → chapter → target file matrix; gaps
```
