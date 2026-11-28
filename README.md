# electronics-design-skill

A calculable engineering rule base for electronics and PCB design — from a 2-layer sensor board to a
multi-Gb/s, multi-rail Class C product.

Every rule has an ID, a confidence class, and a Check / Fix / Why triple with a source. Every formula
has variable definitions, units, assumptions, exclusions, and a worked example. Every calculator is a
runnable Python snippet with a sanity range.

## Contents

| Path | What it holds |
|---|---|
| `SKILL.md` | Entry point: design classification, review paths, decision tree, symptom index |
| `references/` | 17 topic references, 7 domain blocks — 260 numbered rules |
| `formulas/` | 10 formula files — 78 formulas with limits and worked examples |
| `calculators/` | 13 runnable Python snippets with sanity ranges |
| `checklists/` | 10 ordered review passes with blocking criteria |
| `examples/` | 5 end-to-end worked calculations |

### Rule families

`SI` signal integrity · `PI` power integrity · `PAR` parasitics · `TL` transmission lines ·
`DEC` decoupling/PDN · `GND` grounding · `EMC` EMC/EMI · `DFM` manufacturability ·
`PR` placement/routing · `GE` general electronics · `USB` · `ETH` Ethernet · `RF` ·
`MOT` motor drivers · `LI` Li-ion chargers · `SEN` sensors/analog · `ARC` design classes and
budgets · `STK` stackup/materials · `SER` high-speed serial · `DDR` memory interfaces ·
`PWR` power architecture · `THM` thermal · `REL` reliability · `ISO` isolation/safety

## Design classes

The skill opens by classifying the design, because a 2-layer sensor board and a 12-layer compute
module are not the same problem.

| Class | Typical design | Must exist before layout |
|---|---|---|
| **A** | 2 layer, < 50 MHz, no controlled impedance | schematic, pre-fab checklist |
| **B** | 4–6 layer, one impedance class, USB 2.0 / 100BASE-T | + stackup, interface table, power tree, thermal budget, risk register |
| **C** | 8+ layer, multi-Gb/s or DDR, BGA/HDI, multi-rail sequencing | + loss/timing/jitter budgets, impedance tolerance, simulation evidence, bring-up plan |
| **D** | safety-critical, mains, medical, automotive | + isolation review, qualification plan |

Start with `references/design-classes-and-budgets.md`.

## Usage

Load `SKILL.md` when the task involves impedance, crosstalk, decoupling, stackup, high-speed serial
links, DDR, power architecture, thermal margin, isolation, EMC, DFM, or any design review where the
answer must be a number rather than "it depends".

```
1. Classify the design (ARC-101) and list its required artifacts.
2. Pick the review path: formula, checklist, symptom, or block.
3. Load only the files the decision tree names.
4. Cite rules by ID: "Fails RULE DFM-103 (annular ring 0.05 mm, fab minimum 0.15 mm)."
```

## Scope and honesty

This is a knowledge layer, not a replacement for simulation, datasheets, or a fab's current capability
document. Precedence: **fab capability > datasheet > this skill > generic advice.**

The content was written from engineering knowledge, public standards, and vendor application notes.
Protocol and standard numbers are typical values marked `CHECK`; verify them against the current
revision. Known gaps are listed in `references/source-coverage.md` under **Unresolved gaps** — including
no field solver, no thermal CFD, no HDI reliability data, and no protocol/IEC standard text.

Not covered: high-volume DFM statistics, advanced packaging, flex/rigid-flex, HDI microvia
reliability, thermal simulation, mechanical stress, RF above ~6 GHz, EMC pre-compliance test methods.

## License

MIT — see [LICENSE](LICENSE).
