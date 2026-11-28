# Power architecture

Power integrity covers the PDN at the load. This file covers everything upstream: the tree, sequencing,
inrush, ORing, supervision, and fault isolation. Multi-rail boards fail here, not in decoupling.

Confidence classes: MANDATORY / STRONG / HEURISTIC / CHECK. See `SKILL.md`.

Source keys as in `references/signal-integrity.md`.

---

## RULE PWR-101 — The power tree is a released document, not a mental model
- **Confidence:** MANDATORY (process)
- **Applies to:** any design with more than one rail
- **Check:** Every rail has: source, converter part, `V` nominal and tolerance, `I` max and typical,
  load list, sequencing order, enable source, and decoupling class. Sum loads per rail and verify the
  converter at the worst-case input and temperature.
- **Fix:** Size converters at ≥ 1.3× the summed worst-case load; check inductor saturation and
  capacitor voltage/ripple ratings; confirm the input source can supply the sum.
- **Why:** The tree is the only place where current, sequencing, and thermal constraints are visible
  together. Without it, each converter is designed in isolation and the input rail is overloaded.
- **Source:** `references/design-classes-and-budgets.md` (ARC-106); `[H&H]` Ch. 9 (UNVERIFIED)

## RULE PWR-102 — Sequence rails when any load requires it; ramp monotonically
- **Confidence:** MANDATORY (datasheet)
- **Applies to:** FPGAs, SoCs, DDR, analog front ends, anything with a power-up order
- **Check:** The load's datasheet specifies a power-up order and sometimes a maximum rail-to-rail
  differential during ramp. The design enforces it with enable chaining, a sequencer, or a PMIC.
- **Fix:** Use a sequencer or the PMIC's built-in sequencing; add `PGOOD`-based enable chaining for
  simple two-rail cases. Ensure each rail ramps monotonically — no step or dip during startup.
- **Why:** Wrong order forward-biases internal ESD diodes or latch-up structures; a non-monotonic ramp
  can trip the load's own POR at the wrong point.
- **Source:** load datasheets (authoritative); `formulas/power-and-inrush.md` (PWR-004)

## RULE PWR-103 — Calculate inrush and limit it before it trips the source
- **Confidence:** STRONG
- **Applies to:** any rail with bulk capacitance and a hot-plug or switch-on event
- **Check:** `I_inrush ≈ C · dV/dt` for a hot-plug, or the capacitor's `I = C · dV/dt` during ramp.
  Compare with the source's current limit, the connector rating, and the FET's SOA.
- **Fix:** Add soft-start (controlled `dV/dt`), an eFuse with current limit, or an inrush-limiting
  resistor bypassed by a FET after startup.
- **Why:** An uncharged bulk capacitor looks like a short; the source either current-limits (slow
  startup, failed enumeration) or the FET exceeds its SOA (failure at the first plug-in).
- **Source:** `formulas/power-and-inrush.md` (PWR-001, PWR-002); `[H&H]` Ch. 9 (UNVERIFIED)

## RULE PWR-104 — Use an ideal diode or a controlled ORing path, not a Schottky, for high current
- **Confidence:** STRONG
- **Applies to:** battery/USB dual input, redundant supplies, back-power protection
- **Check:** A Schottky ORing diode drops 0.3–0.5 V; at 3 A that is 1–1.5 W and a hot part. An ideal
  diode controller or a back-to-back FET drops millivolts.
- **Fix:** Use an ideal-diode controller or a power mux with reverse-current blocking. Size the FET for
  the reverse voltage and the inrush.
- **Why:** The diode drop is a thermal and efficiency problem at high current, and it reduces the
  available headroom for the downstream regulator.
- **Source:** `formulas/power-and-inrush.md` (PWR-005); vendor ideal-diode app notes

## RULE PWR-105 — Every rail that can be wrong needs a supervisor and a defined reset
- **Confidence:** STRONG
- **Applies to:** all multi-rail designs
- **Check:** A supervisor monitors each critical rail with the correct threshold and delay, and holds
  reset until all rails are good. Reset is debounced and has a defined state during power-down.
- **Fix:** Use a multi-channel supervisor or the PMIC's monitor; set thresholds from the load's minimum
  operating voltage, not from the nominal.
- **Why:** A rail that is 10 % low can still let the MCU boot and then corrupt flash; the supervisor is
  what prevents "works on the bench, corrupts in the field".
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); supervisor datasheets

## RULE PWR-106 — Load switches need discharge and reverse-current protection
- **Confidence:** STRONG
- **Applies to:** peripheral rails, SD card, USB port power, sensor rails
- **Check:** When the switch turns off, the load's capacitance holds charge; a quick re-enable can
  cause a current spike. Reverse current can flow if the load is back-driven.
- **Fix:** Use a load switch with output discharge and reverse-current blocking; add a bleed resistor
  if the switch lacks discharge.
- **Why:** Undischarged capacitance causes a re-enable inrush spike and can keep a peripheral alive
  after it was "powered off".
- **Source:** load-switch datasheets; `formulas/power-and-inrush.md` (PWR-006)

## RULE PWR-107 — Provide current monitoring on rails you will need to debug
- **Confidence:** HEURISTIC
- **Applies to:** Class B and above
- **Check:** Rails feeding an FPGA, a radio, or a motor have a sense resistor or an integrated
  current-sense output that can be read by the MCU or a test point.
- **Fix:** Add a 0.01–0.1 Ω sense resistor with a differential amplifier, or use a converter with
  telemetry. Keep the sense resistor's drop in the budget.
- **Why:** Current is the fastest way to diagnose a bring-up failure (short, missing rail, load
  drawing too much) and the only way to measure real power.
- **Source:** engineering practice; `checklists/bringup-review.md`

## RULE PWR-108 — Allocate efficiency loss per converter and check the thermal budget
- **Confidence:** STRONG
- **Applies to:** Class B and above
- **Check:** `P_loss = P_out · (1/η − 1)`. Sum the losses and compare with the enclosure's thermal
  budget (ARC-107). Check the converter's efficiency at the actual `Vin`, `Vout`, and load, not the
  datasheet's peak.
- **Fix:** Move to a higher-efficiency topology (sync buck, multiphase), reduce the conversion ratio,
  or add copper and airflow.
- **Why:** A 90 % efficient 30 W converter dissipates 3.3 W in a small area; that is often the hottest
  part on the board.
- **Source:** `references/thermal-and-reliability.md`; converter datasheets

## RULE PWR-109 — Isolate faults with an eFuse or a current-limited switch, not a fuse alone
- **Confidence:** STRONG
- **Applies to:** Class B and above, any branch that can short
- **Check:** Each branch that can fail (USB port, sensor cable, motor) has a current-limited path with
  a defined response: latch-off, auto-retry, or current limit. A fuse is a last resort, not a design.
- **Fix:** Use an eFuse with adjustable current limit and fault reporting; add a fuse only as a
  backup for a catastrophic failure.
- **Why:** A fuse protects the board from fire but not the rail from collapse; one shorted branch takes
  down every load on the rail.
- **Source:** eFuse datasheets; `[H&H]` Ch. 9 (UNVERIFIED)

## RULE PWR-110 — Define the charger/battery boundary explicitly
- **Confidence:** STRONG
- **Applies to:** battery-powered designs
- **Check:** The boundary between charger, protection, gauge, and system load is documented: who
  controls the charge current, who disconnects on fault, and what happens when USB and battery are
  both present.
- **Fix:** Use a charger with power-path management; do not parallel a charger output directly onto a
  battery with the system load unless the charger supports it.
- **Why:** Without a defined boundary, the system load confuses charge termination and the battery
  never fully charges (or overcharges).
- **Source:** `references/domain-blocks/lithium-chargers.md`; charger datasheets

## RULE PWR-111 — Define the bring-up order and the test points before layout
- **Confidence:** MANDATORY (process)
- **Applies to:** Class B and above
- **Check:** A bring-up plan lists the order rails are enabled and measured, the expected voltage and
  current at each step, and the test point for each. Input rail first, then converters one at a time.
- **Fix:** Add test points on every rail, on `PGOOD`, on reset, and on the enable pins. Provide a way
  to disable each converter independently (a jumper or a test point).
- **Why:** Bring-up is where a power architecture is validated; without independent enables and test
  points, a failure cannot be localized.
- **Source:** `checklists/bringup-review.md`; `[pcb-skill]` bring-up reference

## RULE PWR-112 — Plan I2C/PMBus addressing and bus loading
- **Confidence:** STRONG
- **Applies to:** any design with PMIC, gauge, or multiple I2C devices
- **Check:** Every device has a unique address; the address is set by strapping, not by luck. Bus
  capacitance is within the spec (typically 400 pF for 400 kHz); pull-ups are sized for the bus
  capacitance and the voltage.
- **Fix:** Assign addresses in the schematic; add address-select resistors; compute pull-up from
  `t_r = 0.8473 · R · C`.
- **Why:** Address conflicts and excessive bus capacitance are the two most common bring-up failures
  on power-management buses.
- **Source:** I2C specification (NXP UM10204); `formulas/filters-and-time-constants.md` (FIL-002)

---

## Worked example — 4-rail sequencing

```
Vin 12 V ──► Buck A (5 V, 3 A) ──► Buck B (3.3 V, 2 A) ──► LDO C (1.8 V, 0.5 A)
                                      └──► Buck D (1.0 V, 8 A, core)
```

Order: A → B → D → C. `PGOOD_A` enables B; `PGOOD_B` enables D and C. Core (D) comes up before the
I/O rail (C) per the SoC datasheet. Each enable has a 2 ms delay to guarantee monotonic ramp. Bulk on
each rail sized by PWR-003 for the load step; inrush limited by the buck's soft-start.

---

## Conflict notes

- **"Just use an LDO everywhere"** is fine for low current and low headroom, but an LDO from 5 V to
  1.0 V at 1 A dissipates 4 W. The topology choice is a thermal decision, not a simplicity decision.
- **Fuse vs eFuse.** A fuse is one-time and slow; an eFuse is resettable and reports the fault. Use the
  eFuse for branches you need to debug, the fuse only as a catastrophic backup.
- **Sequencing vs monotonic ramp.** Sequencing orders the rails; monotonic ramp controls each rail's
  shape. A design can satisfy one and violate the other.

## Related

`references/design-classes-and-budgets.md` · `references/power-integrity.md` ·
`references/decoupling-and-pdn.md` · `references/thermal-and-reliability.md` ·
`formulas/power-and-inrush.md` · `calculators/inrush-and-softstart.md` ·
`checklists/bringup-review.md`
