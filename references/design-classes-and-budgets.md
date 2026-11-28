# Design classes and budgets

The rest of this skill is a rule base. This file decides **how much of it applies** and **what must
exist before layout starts**. A 2-layer sensor board and a 12-layer compute module are not the same
problem, and applying the same rule set to both is how a skill becomes noise.

Confidence classes: MANDATORY / STRONG / HEURISTIC / CHECK. See `SKILL.md`.

Source keys as in `references/signal-integrity.md`.

---

## Why a class gate exists

Every expensive failure on a complex board is a **missing artifact**, not a missed rule:

| Failure | Missing artifact |
|---|---|
| Link works at room temp, fails at 70 °C | loss budget with temperature margin |
| DDR trains at 800 MT/s, fails at 1600 | timing/skew budget with derating |
| Board resets on hot-plug | power tree with inrush and sequencing |
| Regulator cooks in the enclosure | thermal budget with `Rθ` path |
| Fails EMC at 300 MHz | stackup with plane pair and return path plan |
| Two spins to fix a via stub | via-stub calculation before routing |

The class gate makes those artifacts mandatory at the point where they are cheap.

---

## RULE ARC-101 — Classify the design before you review anything
- **Confidence:** MANDATORY (process)
- **Applies to:** all
- **Check:** Answer these six questions and record the answers. The highest class any answer implies
  is the design's class.
  1. Layer count and smallest feature (≥ 0.15 mm / 0.1 mm / < 0.1 mm or laser via).
  2. Fastest edge and fastest interface (see the class table).
  3. Number of supply rails and whether they must sequence.
  4. Total power and worst-case power density (W and W/cm²).
  5. Highest voltage and whether there is a galvanic barrier.
  6. Regulatory scope (CE/FCC, medical, automotive, none).
- **Fix:** Record the class at the top of the schematic and in the review record. If the class is C or
  D, load the class-specific artifacts before reviewing rules.
- **Why:** Class determines which numbers are `CHECK` and which are `MANDATORY`. A rule that is
  advisory on Class A is blocking on Class C.
- **Source:** engineering practice; `[pcb-skill]` phase-gate framing

## RULE ARC-102 — The artifact set is a function of class, not of effort
- **Confidence:** MANDATORY (process)
- **Applies to:** all
- **Check:** Confirm every artifact in the class's column exists and is current.

| Artifact | A | B | C | D |
|---|---|---|---|---|
| Schematic + ERC clean | ● | ● | ● | ● |
| Stackup drawing with impedance targets | — | ● | ● | ● |
| Impedance coupon / test vehicle | — | ○ | ● | ● |
| Interface allocation table | — | ● | ● | ● |
| Power tree with rails, currents, sequencing | — | ● | ● | ● |
| Loss budget per high-speed link | — | ○ | ● | ● |
| Timing/skew budget per bus | — | ○ | ● | ● |
| Thermal budget per hot part | — | ○ | ● | ● |
| Jitter budget per SerDes lane | — | — | ● | ● |
| Simulation evidence (SI/PI/thermal) | — | ○ | ● | ● |
| Risk and assumption register | — | ● | ● | ● |
| Bring-up plan and test-point map | ● | ● | ● | ● |
| Isolation and safety review | — | — | ○ | ● |
| Qualification test plan | — | — | — | ● |

● required · ○ required when the trigger applies · — not required

- **Fix:** Missing artifact = the design is not ready for layout. Add it or explicitly accept the risk
  in the register (ARC-110).
- **Why:** Artifacts are the only defence against the failure table above. Rules catch errors; artifacts
  prevent whole categories of error.
- **Source:** engineering practice

## RULE ARC-103 — Write the budgets before layout, never after
- **Confidence:** MANDATORY (process)
- **Applies to:** Class B and above
- **Check:** For each budget below, the sum of allocations must be ≤ the spec limit with margin, and
  each allocation must name an owner and a verification method.
- **Fix:** Allocate top-down from the spec. If the sum exceeds the limit, change the architecture
  (fewer layers of interconnect, a different protocol, a shorter path) — not the budget.
- **Why:** A budget written after routing is a description of what was built, not a constraint on it.
  Complex boards fail because nobody owned the total.
- **Source:** engineering practice; `[Bogatin]` Ch. 13 (eye budget, UNVERIFIED)

## RULE ARC-104 — Loss budget: allocate dB, not "it should be fine"
- **Confidence:** STRONG
- **Applies to:** Class B and above
- **Check:** For every link, fill the loss budget (template below). Compare the total with the
  protocol's channel limit at Nyquist (SER-104). Keep ≥ 20 % of the limit as margin.
- **Fix:** Attack the largest term. PCB trace loss is usually fixed by material and width; connector
  and via terms are fixed by layout.
- **Why:** Loss is additive in dB and roughly linear in length; a link that is 1 dB over at 25 °C is
  typically 15–25 % higher at 85 °C because `Df` rises with temperature.
- **Source:** `formulas/insertion-loss-and-jitter.md` (LOSS-003); `[Bogatin]` Ch. 7 (UNVERIFIED)

## RULE ARC-105 — Timing budget: sum the skew terms explicitly
- **Confidence:** STRONG
- **Applies to:** parallel buses (DDR, RGMII, memory), source-synchronous links
- **Check:** `t_margin = t_period − (t_driver + t_flight_max − t_flight_min + t_setup + t_hold +
  t_jitter + t_clock_skew)`. Every term must come from a datasheet or a calculation, not a guess.
- **Fix:** Reduce the largest term: length-match (flight time), lower the clock, add a training step,
  or move to a source-synchronous or embedded-clock interface.
- **Why:** Timing margin is consumed by many small terms; one unlisted term (e.g. package skew) is
  enough to fail at temperature.
- **Source:** `[Johnson]` Ch. 7 (UNVERIFIED); JEDEC timing definitions

## RULE ARC-106 — Power tree: one document, every rail, every load
- **Confidence:** MANDATORY (process)
- **Applies to:** any design with more than one rail
- **Check:** The tree lists: source, converter, rail name, voltage, tolerance, max/typical current,
  loads, sequencing order, enable source, and decoupling class. Sum the loads per rail and confirm
  the converter's rating at the worst-case input voltage and temperature.
- **Fix:** Size each converter at ≥ 1.3× the summed worst-case load; check the inductor and cap ratings
  at the actual ripple; add sequencing if any load has a power-up order requirement.
- **Why:** Multi-rail boards fail at bring-up on sequencing and current, not on decoupling. The tree is
  the artifact that catches both.
- **Source:** `references/power-architecture.md`; `[H&H]` Ch. 9 (UNVERIFIED)

## RULE ARC-107 — Thermal budget per hot part, not per board
- **Confidence:** STRONG
- **Applies to:** Class B and above, or any part > 0.5 W
- **Check:** For each part above 0.5 W: `Tj = Ta + P × Rθ_ja_effective`. Use the effective `Rθ` with
  the actual copper area and airflow, not the datasheet's 1 in² still-air number blindly. Require
  `Tj ≤ 0.8 × Tj_max` at the worst-case ambient.
- **Fix:** Add copper, thermal vias, airflow, or a lower-loss part. If the margin is negative, the
  design is not buildable as drawn.
- **Why:** Thermal failures appear only in the enclosure, after the prototype "works". The budget is
  the only place to catch them.
- **Source:** `references/thermal-and-reliability.md`; `formulas/thermal.md` (THM-001)

## RULE ARC-108 — Jitter budget per lane for any SerDes
- **Confidence:** CHECK
- **Applies to:** Class C, any lane > 1 Gb/s
- **Check:** Sum deterministic jitter (DDJ, DCD, ISI, crosstalk, power-supply-induced) and random
  jitter (RSS). Compare with the protocol's total-jitter limit at the target BER.
- **Fix:** Attack DDJ first (loss, reflections, impedance discontinuities); RJ is dominated by the
  reference clock and the power supply.
- **Why:** Jitter and loss are the two independent ways a high-speed link closes its eye; budgeting
  only loss leaves half the problem unowned.
- **Source:** `formulas/insertion-loss-and-jitter.md` (LOSS-007); protocol specs

## RULE ARC-109 — Stop and simulate when a trigger fires
- **Confidence:** MANDATORY (process)
- **Applies to:** Class C and D
- **Check:** Any of these triggers requires a simulation or extraction before layout is released:

| Trigger | Required tool / evidence |
|---|---|
| Any lane ≥ 5 Gb/s, or channel loss > 10 dB at Nyquist | channel simulator with the actual stackup and connector models |
| DDR ≥ 1600 MT/s, or fly-by with > 2 ranks | SI simulation of the full net, or the vendor's validated layout |
| Controlled impedance with tolerance < ±10 % | 2D field solver + fab coupon |
| `Ztarget` < 10 mΩ, or a load step > 20 % of rail current | PDN simulation or measurement plan |
| Any part > 2 W or power density > 0.1 W/cm² | thermal calculation, and CFD if the enclosure is closed |
| Any galvanic barrier | isolation review by a qualified person (ISO-1xx) |

- **Fix:** Run the simulation, record the model version and the result, and attach it to the review
  record. If no tool is available, state the assumption and add margin — do not silently proceed.
- **Why:** Rules bound the problem; they cannot prove a 10 Gb/s link works. This rule is the explicit
  handoff from rules to physics.
- **Source:** `SKILL.md` "Not a substitute for"; engineering practice

## RULE ARC-110 — Keep a risk and assumption register
- **Confidence:** MANDATORY (process)
- **Applies to:** Class B and above
- **Check:** Every assumption that could invalidate the design is written down with: the assumption,
  the evidence, the owner, the closure method, and the impact if wrong.

| # | Assumption | Evidence | Closure | Impact if wrong |
|---|---|---|---|---|
| 1 | Connector model is valid to 8 GHz | vendor S-params, rev C | re-extract if rev changes | link fails, respin |
| 2 | Ambient inside enclosure ≤ 55 °C | measured on prior product | measure on first article | thermal derating |
| 3 | DDR controller supports 1 rank only | datasheet §4.2 | confirm with vendor | topology change |

- **Fix:** Review the register at every gate. An unclosed item with high impact blocks release.
- **Why:** Complex designs fail on the assumptions nobody wrote down. The register is the artifact that
  makes them visible.
- **Source:** engineering practice

## RULE ARC-111 — Allocate interfaces and pins before drawing the schematic
- **Confidence:** STRONG
- **Applies to:** Class B and above
- **Check:** An interface allocation table maps every external interface to: connector pins, controller
  pins, voltage domain, and the block it belongs to. Check for pin conflicts (a pin that is a bootstrap
  input on one part and a GPIO on another), alternate-function collisions, and boot-strap strapping.
- **Fix:** Resolve conflicts in the table, not in layout. Strapping pins and boot pins are the most
  common late discovery.
- **Why:** Pin allocation is a schematic-time decision with layout consequences; changing it after
  routing costs a respin.
- **Source:** `[pcb-skill]` workflow; engineering practice

## RULE ARC-112 — Floorplan by current and signal flow, then place
- **Confidence:** STRONG
- **Applies to:** Class B and above
- **Check:** Draw the floorplan as blocks with arrows for power flow and signal flow. Power enters at
  one edge, converters near the entry, loads downstream, connectors at the edge their cable needs.
  High-speed blocks sit adjacent to their connectors; noisy blocks sit away from sensitive ones.
- **Fix:** Move blocks, not individual parts. Placement is the cheapest place to fix a return-path or
  thermal problem.
- **Why:** A floorplan that follows current flow makes the power and return paths short by
  construction; a floorplan by convenience makes them long and forces fixes in routing.
- **Source:** `[Ritchey-1]`; `references/placement-and-routing.md`

## RULE ARC-113 — State the derating policy once and apply it everywhere
- **Confidence:** STRONG
- **Applies to:** all
- **Check:** Record the policy: voltage ≤ 80 % of rating, current ≤ 80 % of rating (≤ 50 % for
  connectors and magnetics), `Tj` ≤ 80 % of `Tj_max` in °C, power ≤ 70 % of rating. Class D tightens
  these per the applicable standard.
- **Fix:** Apply the same numbers to every part; a policy applied inconsistently is worse than a
  conservative single number.
- **Why:** Derating is how a design survives temperature, tolerance, and aging. It is also the first
  thing a reliability review asks for.
- **Source:** `references/thermal-and-reliability.md` (REL-101..103); MIL-derating practice

## RULE ARC-114 — Freeze the stackup before routing and change it only by review
- **Confidence:** MANDATORY (process)
- **Applies to:** Class B and above
- **Check:** The stackup is a released drawing with layer order, material, thickness, copper weight,
  and impedance targets per layer. Routing widths derive from it.
- **Fix:** Any stackup change re-runs the impedance calculation and the loss budget, and re-checks
  every controlled-impedance net.
- **Why:** Stackup is the single input that determines impedance, loss, and via geometry. Changing it
  after routing silently invalidates all three.
- **Source:** `references/stackup-and-materials.md`; `[pcb-layout-skill]` stackup discipline

---

## Budget worksheets

Copy these into the design record. A budget without numbers is not a budget.

### Loss budget (per link)

| Term | Allocation (dB) | Source / method | Margin |
|---|---|---|---|
| PCB trace (length × dB/in at Nyquist) | | LOSS-003 | |
| Vias (count × per-via loss) | | LOSS-005 | |
| Connectors (2×) | | vendor S-params | |
| AC coupling caps | | 0.1–0.3 dB typical | |
| Cable / backplane | | vendor model | |
| **Total** | | | |
| **Spec limit at Nyquist** | | SER-104 table | |
| **Remaining margin** | | ≥ 20 % of limit | |

### Timing budget (per bus)

| Term | Value | Source |
|---|---|---|
| Clock period | | spec |
| Driver output valid window | | datasheet min |
| Package skew | | datasheet |
| Flight time max − min | | `tpd × ΔL` |
| Receiver setup + hold | | datasheet |
| Clock jitter | | clock datasheet |
| **Margin** | | ≥ 15 % of period |

### Power tree (per rail)

| Rail | V nom | Tol | I max | I typ | Loads | Converter | Seq order | Enable |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

### Thermal (per part > 0.5 W)

| Ref | Part | P (W) | Rθ_ja eff | Ta max | Tj calc | Tj max | Margin | Fix |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

---

## Conflict notes

- **"We always do 4 layers"** is a class decision made by habit. If the interface set implies Class C,
  4 layers will not carry the return paths; the class, not the habit, sets the layer count.
- **Budget vs rule.** When a rule and a budget disagree, the budget wins if it is derived from the
  protocol spec; the rule is a default for when no budget exists.
- **Simulation vs rules.** A simulation result supersedes a rule only if the model is validated
  (ARC-109). An unvalidated simulation is a guess with more digits.

## Related

`SKILL.md` (class gate) · `references/stackup-and-materials.md` · `references/high-speed-serial.md` ·
`references/power-architecture.md` · `references/thermal-and-reliability.md` ·
`references/isolation-and-safety.md` · `checklists/architecture-review.md`
