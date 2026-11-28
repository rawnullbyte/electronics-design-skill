# DDR memory interfaces

DDR3/DDR4/DDR5 and LPDDR4/5. This is the canonical "complex board" block: a parallel bus at
hundreds of MHz to several GHz, with training, termination, and a topology that must be chosen before
placement.

Confidence classes: MANDATORY / STRONG / HEURISTIC / CHECK. See `SKILL.md`.

Source keys as in `../../references/signal-integrity.md`. JEDEC numbers change by revision; **verify against
the current JEDEC standard and the controller datasheet**.

---

## RULE DDR-101 — Choose the topology before placing a single part
- **Confidence:** MANDATORY (process)
- **Applies to:** schematic, placement
- **Check:** Topology is a function of the standard and the number of ranks:

| Standard | Typical topology | Termination |
|---|---|---|
| DDR2 and older | T-branch (balanced tree) | VTT at each branch end |
| DDR3 / DDR3L | fly-by (daisy chain) | VTT at the far end, ODT on the DRAM |
| DDR4 | fly-by | VTT / ODT, POD12 drivers |
| DDR5 | fly-by, 1 rank per channel typically | on-DIMM termination, DFE in the receiver |
| LPDDR4/5 | point-to-point, no VTT | ODT / internal |

- **Fix:** Fly-by requires write leveling (DDR-106); a T-branch does not. If the controller does not
  support write leveling, you cannot use fly-by.
- **Why:** Topology determines length matching, termination, and whether training is required. Changing
  it after placement is a respin.
- **Source:** JEDEC JESD79/JESD79-4/JESD79-5; controller datasheets

## RULE DDR-102 — Set single-ended and differential impedance per the standard
- **Confidence:** STRONG
- **Applies to:** routing, stackup
- **Check:** Typical targets (verify with the controller's layout guide):

| Net class | Single-ended `Z0` | Differential `Zdiff` |
|---|---|---|
| DDR3/DDR3L DQ, DQS, CA | 40–50 Ω | 80–100 Ω (DQS) |
| DDR4 DQ, DQS, CA | 40–50 Ω | 80–100 Ω |
| DDR5 DQ, DQS | 40–50 Ω | 80–100 Ω |
| LPDDR4/5 | 40–50 Ω | 80–90 Ω |
| Clock (differential) | — | 80–100 Ω |

- **Fix:** Compute widths from the stackup with `../../calculators/differential-impedance.md`; keep the
  impedance continuous through the fly-by branches.
- **Why:** The DRAM's ODT and driver strengths are specified against these impedances; a mismatch
  shows as ringing and reduced timing margin.
- **Source:** JEDEC; controller layout guides; `[Bogatin]` Ch. 12 (UNVERIFIED)

## RULE DDR-103 — Match within groups, not across the whole bus
- **Confidence:** MANDATORY
- **Applies to:** routing
- **Check:** Match these groups separately:

| Group | Match to | Typical tolerance |
|---|---|---|
| DQ, DQS, DM within a byte lane | each other | ± 5 mil (± 0.13 mm) |
| DQS to its DQ lane | the lane's clock | ± 5 mil |
| CA bus (address, command, control) | the clock | ± 10–20 mil |
| Clock pair | itself (intra-pair) | ± 5 mil |
| Byte lanes to each other | not required (separately trained) | — |

- **Fix:** Match on the same layer where possible; layer changes add `tpd` variation. Do not match DQ
  across lanes — each lane is trained independently.
- **Why:** Matching everything to everything adds length, vias, and loss for no benefit; the receiver
  trains per lane.
- **Source:** JEDEC; controller layout guides

## RULE DDR-104 — Set ODT and drive strength from the topology, then verify by simulation
- **Confidence:** CHECK
- **Applies to:** schematic, bring-up
- **Check:** ODT value (34/40/48/60/80/120/240 Ω) and driver strength are chosen for the topology and
  the number of ranks. More ranks = lower ODT. Verify with an SI simulation of the actual net.
- **Fix:** Start from the controller vendor's recommended settings for the rank count; adjust after
  measurement. Do not leave ODT at the reset default.
- **Why:** ODT is the termination that makes fly-by work; a wrong value produces overshoot or
  insufficient slew, and the failure appears only at the top of the speed range.
- **Source:** JEDEC; controller datasheets; `[Johnson]` Ch. 6 (UNVERIFIED)

## RULE DDR-105 — Reference voltages and VTT are part of the power tree
- **Confidence:** STRONG
- **Applies to:** schematic, power
- **Check:** DDR3 needs `VREF = VDDQ/2` (or internal) and `VTT = VDDQ/2` with a sink/source regulator
  able to absorb the termination current. DDR4 uses internal VREF and `VPP` (2.5 V) for the DRAM
  array. DDR5 uses an on-DIMM PMIC.
- **Fix:** Size the VTT regulator for the worst-case simultaneous-switching current; add bulk and
  local decoupling per the controller guide.
- **Why:** VTT is a power rail, not a divider; a resistor divider cannot sink the transient current
  and the bus fails at high activity.
- **Source:** JEDEC; `../../references/power-architecture.md`

## RULE DDR-106 — Fly-by requires write leveling; confirm the controller supports it
- **Confidence:** MANDATORY (architecture)
- **Applies to:** DDR3/4/5 fly-by
- **Check:** The controller datasheet lists write leveling and read training. The DRAM supports it. The
  board provides the required `VREF`/`VTT` and the fly-by delay is within the controller's training
  range.
- **Fix:** If training is not supported, use a T-branch (DDR2-style) or reduce the rank count.
- **Why:** Fly-by deliberately skews the clock relative to each DRAM; only write leveling can
  compensate. Without it, the bus cannot close timing.
- **Source:** JEDEC; controller datasheets

## RULE DDR-107 — Keep the clock and CA bus away from the DQ switching current
- **Confidence:** STRONG
- **Applies to:** routing, placement
- **Check:** The clock/CA group has a continuous reference plane and does not share a plane slot with
  the DQ return current. Spacing from DQ ≥ 4W where parallel.
- **Fix:** Route CA on its own layer or with a ground guard; keep the clock short and terminated.
- **Why:** DQ switching couples into CA and clock, producing jitter that training cannot remove.
- **Source:** `[Ritchey-2]`; `../../references/signal-integrity.md` (SI-106/109)

## RULE DDR-108 — Decouple per the controller guide, not per "100 nF per pin"
- **Confidence:** STRONG
- **Applies to:** schematic, PDN
- **Check:** Follow the controller's decoupling table: bulk on `VDDQ`/`VDD`, ceramics close to each
  power ball, and `VPP` decoupling for DDR4. Compute the target impedance (PDN-001) for the DRAM rail.
- **Fix:** Place capacitors on the back side under the balls where possible; keep the loop to the
  plane short.
- **Why:** DDR current is bursty at the command rate; the PDN must supply it without droop, or the
  DRAM sees a shifted reference.
- **Source:** controller datasheets; `../../references/decoupling-and-pdn.md`

## RULE DDR-109 — Control crosstalk between DQ and DQS; they are the timing reference
- **Confidence:** STRONG
- **Applies to:** routing
- **Check:** DQS is the strobe for its lane; crosstalk onto it directly shifts the sampling point.
  Space DQS from aggressors ≥ 4W, or guard it.
- **Fix:** Route DQS on a layer with a solid reference, keep it centered in the lane, and avoid long
  parallel runs with the clock.
- **Why:** A strobe with crosstalk-induced jitter closes the eye even when the data is clean.
- **Source:** `[Johnson]` Ch. 10 (UNVERIFIED); controller layout guides

## RULE DDR-110 — Plan reset, initialization, and debug access
- **Confidence:** STRONG
- **Applies to:** schematic, bring-up
- **Check:** Reset is controlled and debounced; boot straps are set; there is a way to read the
  controller's training status and error counters (JTAG, UART, or a debug header).
- **Fix:** Add test points on the rails, reset, and a spare I2C/UART. A DRAM failure without training
  visibility is nearly undebuggable.
- **Why:** DDR bring-up is iterative training; without visibility you cannot tell a layout problem from
  a configuration problem.
- **Source:** `../../checklists/bringup-review.md`; controller datasheets

## RULE DDR-111 — Check thermal and refresh at the worst case
- **Confidence:** CHECK
- **Applies to:** Class C
- **Check:** DRAM `Tj` at the worst-case ambient and activity; refresh rate may need doubling above a
  temperature threshold (tREFI derating). Check the controller supports it.
- **Fix:** Add airflow or copper; place DRAM away from the hottest part; enable temperature-controlled
  refresh.
- **Why:** Retention failures appear as rare, temperature-dependent bit errors that look like layout
  noise.
- **Source:** JEDEC (refresh derating); `../../references/thermal-and-reliability.md`

## RULE DDR-112 — LPDDR is point-to-point; do not apply DDR fly-by rules
- **Confidence:** STRONG
- **Applies to:** LPDDR4/5
- **Check:** LPDDR is typically point-to-point (one DRAM per channel, or a short fly-by with on-package
  routing). It has no VTT, uses internal termination, and has tighter power but looser length matching
  in some cases.
- **Fix:** Follow the SoC's LPDDR layout guide; do not copy a DDR4 fly-by design.
- **Why:** The electrical environment is different (lower voltage, terminated on-die, shorter channel);
  the DDR4 rules over-constrain and can mislead.
- **Source:** JEDEC LPDDR standards; SoC layout guides

---

## Conflict notes

- **Fly-by vs T-branch.** Fly-by is the modern default because it has fewer stubs and better signal
  quality at high speed, but it *requires* training. T-branch is simpler but does not scale past
  DDR3 speeds.
- **"Match everything to the clock"** is a DDR2 habit. On DDR3/4/5, DQ is matched within its lane and
  the lane is trained; matching DQ to the clock across lanes adds length for nothing.
- **VTT vs ODT.** They are not alternatives: VTT terminates the bus at the far end, ODT terminates at
  each DRAM. Both are usually present on DDR3/4.

## Related

`../../references/design-classes-and-budgets.md` · `../../references/stackup-and-materials.md` ·
`../../references/power-architecture.md` · `../../calculators/differential-impedance.md` ·
`../../calculators/length-match.md` · `../../checklists/ddr-review.md`
