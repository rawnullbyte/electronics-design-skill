# Motor drivers

Block rules for brushed DC, BLDC, and stepper drive: current paths, thermal, decoupling, and the
failure modes that destroy FETs.

Source keys as in `../../references/signal-integrity.md`.

---

## RULE MOT-101 — Size the power stage for stall current, not nominal current
- **Confidence:** MANDATORY
- **Applies to:** schematic, power
- **Check:** `I_stall = V_supply / R_winding`. A motor that draws 1 A running can draw 5–10 A
  stalled, and that current flows through the FETs and the sense resistor.
- **Fix:** Choose FETs, traces, and connectors for stall current plus margin; add a current limit at
  or below the FET's rating.
- **Why:** Stall is the normal operating condition at startup and under load; a drive sized for
  running current fails on the first hard start.
- **Source:** motor and driver datasheets (authoritative); `[H&H]` Ch. 9 (UNVERIFIED)

## RULE MOT-102 — Bulk capacitance at the bridge, close to the high-side FETs
- **Confidence:** MANDATORY (layout)
- **Applies to:** placement, PDN, power
- **Check:** The commutation loop (bulk cap → high-side FET → low-side FET → cap) must be short and
  its area small. Typical bulk: 100–1000 µF electrolytic plus 1–10 µF ceramic at the bridge.
- **Fix:** Place bulk at the bridge, ceramic within a few mm of the FETs, with a direct return.
- **Why:** The loop carries PWM current at the switching frequency; its inductance produces voltage
  spikes that exceed the FET's `VDS` rating and its area radiates.
- **Source:** driver datasheets (authoritative); `[Ott]` Ch. 11 (UNVERIFIED)

## RULE MOT-103 — Add a bootstrap capacitor sized for the gate charge
- **Confidence:** STRONG
- **Applies to:** schematic
- **Check:** `C_boot ≥ 10 × Q_gate / ΔV_allowed` for the high-side driver; check the driver's minimum
  and maximum.
- **Fix:** Use the datasheet's recommended value; too small causes high-side dropout at high duty,
  too large causes slow startup and overcharge.
- **Why:** The bootstrap cap supplies the high-side gate charge every cycle; under-sizing shows as
  missing pulses at high duty cycle.
- **Source:** gate-driver datasheets (authoritative)

## RULE MOT-104 — Set dead time from the FET's switching times, not from a default
- **Confidence:** STRONG
- **Applies to:** schematic, firmware
- **Check:** `t_dead > t_off(max) − t_on(min)` of the FET plus driver delay mismatch. Typical
  100–500 ns for discrete FETs, tens of ns for integrated drivers.
- **Fix:** Start conservative and reduce with a scope on the phase node; verify no shoot-through
  current spike.
- **Why:** Too little dead time causes shoot-through (destructive); too much causes body-diode
  conduction, loss, and distortion.
- **Source:** driver datasheets (authoritative); `[H&H]` Ch. 9 (UNVERIFIED)

## RULE MOT-105 — Sense current on the low side, with a Kelvin connection
- **Confidence:** STRONG
- **Applies to:** schematic, routing
- **Check:** Sense resistor in the low-side source path to ground, with sense traces tapped at the
  pad inside edges (see `GND-109`).
- **Fix:** Use a dedicated amplifier with the recommended input filter; keep the sense loop small.
- **Why:** The sense signal is millivolts on top of a switching node; shared copper and long loops
  inject the switching transient into the measurement.
- **Source:** driver datasheets (authoritative)

## RULE MOT-106 — Do not run motor current through a signal ground
- **Confidence:** MANDATORY
- **Applies to:** grounding, routing
- **Check:** Motor return current path versus logic ground. They must meet at one point (usually at
  the bulk capacitor's ground), not flow through the same copper.
- **Fix:** Separate power ground and logic ground on the board, joined at the bulk cap; or use a
  single plane with the motor current confined to one region.
- **Why:** Motor current is pulsed and large; shared copper turns it into a voltage in series with
  every logic signal, causing resets and false encoder counts.
- **Source:** `[Ott]` Ch. 10 (UNVERIFIED); driver layout guides

## RULE MOT-107 — Provide a freewheel/recirculation path for every inductive load
- **Confidence:** MANDATORY
- **Applies to:** schematic, protection
- **Check:** Brushed motor: flyback diodes across the FETs (usually body diodes) plus a TVS or a
  clamp. Relay/solenoid: a diode across the coil.
- **Fix:** Add the clamp; size it for the coil's energy and the repetition rate.
- **Why:** An interrupted inductive current produces a voltage spike `V = L·di/dt` that exceeds the
  switch rating; the clamp gives the current a path.
- **Source:** `[H&H]` Ch. 1 (UNVERIFIED); driver datasheets

## RULE MOT-108 — Thermal design is part of the electrical design
- **Confidence:** MANDATORY
- **Applies to:** placement, power
- **Check:** `P_loss = I²·RDS(on)(Tj) · duty` plus switching loss; `Tj = Ta + P·(Rθjc + Rθca)`. Check
  `RDS(on)` at the actual `Tj`, not at 25 °C.
- **Fix:** Copper area, thermal vias, heatsink, or a lower-`RDS(on)` FET.
- **Why:** `RDS(on)` rises ~40 % from 25 °C to 125 °C; a design that is marginal cold fails hot.
- **Source:** MOSFET datasheets (authoritative); `../../formulas/current-density-and-voltage-drop.md`

## RULE MOT-109 — Keep the phase node small and away from the current-sense and logic
- **Confidence:** STRONG
- **Applies to:** routing, EMC
- **Check:** Phase-node copper area and its distance to the sense amplifier, encoder inputs, and
  MCU.
- **Fix:** Minimum area for the current; no pour; route the sense pair away from the phase node.
- **Why:** The phase node is the largest `dV/dt` node on the board; capacitive coupling into a
  high-impedance sense input is a common source of false current trips.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED)

## RULE MOT-110 — Encoder and Hall inputs need filtering and protection
- **Confidence:** STRONG
- **Applies to:** schematic, sensors
- **Check:** RC filter at the MCU pin (e.g. 1 kΩ + 1 nF), Schmitt trigger or the MCU's hysteresis,
  TVS for cable-borne transients.
- **Fix:** Add the filter close to the MCU; use a shielded or twisted cable for long runs.
- **Why:** Encoder cables run next to motor cables; the induced noise produces phantom counts that
  look like mechanical faults.
- **Source:** `[Ott]` Ch. 12 (UNVERIFIED); encoder datasheets

---

## Conflict notes

- **"Add a big electrolytic and you are done"** ignores the ceramic: the electrolytic's ESR and ESL
  make it useless above a few hundred kHz, which is exactly where the commutation loop needs help.
- **Integrated vs discrete drivers.** Integrated drivers define the layout for you; discrete ones
  make the loop area your responsibility. The rules above apply fully only to the discrete case.

## Related

`../../references/power-integrity.md` · `../../formulas/current-density-and-voltage-drop.md` ·
`../../checklists/power-integrity-review.md` · `[pcb-layout-skill]` `references/power_thermal.md`
