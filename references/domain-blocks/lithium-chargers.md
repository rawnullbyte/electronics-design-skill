# Lithium chargers

Block rules for single-cell Li-ion/LiPo charging and protection. Battery rules are safety rules;
the numbers here are typical and must be confirmed against the cell datasheet and the applicable
standard.

Source keys as in `../../references/signal-integrity.md`.

---

## RULE LI-101 — Charge is CC/CV: constant current to 4.2 V, then constant voltage
- **Confidence:** MANDATORY
- **Applies to:** schematic, power
- **Check:** The charger has a current-regulation phase and a voltage-regulation phase; termination
  when current falls to ~C/10.
- **Fix:** Set `I_charge` and `V_charge` from the cell datasheet; verify the termination behaviour.
- **Why:** Charging a Li-ion at constant voltage from empty causes high current and lithium plating;
  charging at constant current past 4.2 V causes overvoltage and thermal runaway.
- **Source:** cell datasheets (authoritative); charger IC datasheets

## RULE LI-102 — 4.2 V ±1 % at the cell, measured at the cell, not at the charger
- **Confidence:** MANDATORY (safety)
- **Applies to:** schematic, routing
- **Check:** Accuracy budget: reference tolerance, divider tolerance, and the IR drop in the charge
  path at `I_charge`. A 100 mΩ path at 1 A is 100 mV — 2.4 % of 4.2 V.
- **Fix:** Use a Kelvin sense at the cell, or compensate the drop; choose 0.5 % resistors; verify with
  a calibrated meter.
- **Why:** Overcharging by 50 mV measurably shortens life; by 150 mV it is a fire risk.
- **Source:** cell datasheets; charger IC datasheets (authoritative)

## RULE LI-103 — Size charge current to the cell, and check the connector and cable
- **Confidence:** MANDATORY
- **Applies to:** schematic, power
- **Check:** Typical 0.5C–1C for consumer cells; check the cell's max charge rate and temperature
  derating. Then check the USB connector's rating (500 mA / 1.5 A / 3 A) and the cable's drop.
- **Fix:** Set the charger's current limit below both; add input current limiting if the source is
  USB.
- **Why:** Drawing more than the source advertises collapses VBUS; drawing more than the cell allows
  degrades it.
- **Source:** cell datasheets; USB specification

## RULE LI-104 — NTC on the cell, and JEITA derating where the cell requires it
- **Confidence:** MANDATORY (for most consumer cells)
- **Applies to:** schematic, protection
- **Check:** 10 kΩ NTC (typical) bonded to the cell, wired to the charger's TS pin; the charger must
  suspend or reduce charge outside 0–45 °C (typical), with JEITA steps if specified.
- **Fix:** Add the NTC and the divider the charger expects; do not defeat it with a fixed resistor.
- **Why:** Charging a cold cell causes plating; charging a hot cell accelerates degradation and can
  trigger thermal runaway.
- **Source:** cell datasheets; charger IC datasheets (authoritative)

## RULE LI-105 — Protection is a separate function from charging
- **Confidence:** MANDATORY (safety)
- **Applies to:** schematic, protection
- **Check:** Overvoltage, overcurrent, overdischarge, and short-circuit protection. Either a protected
  cell (PCM inside the pack) or a protection IC on the board.
- **Fix:** Use a protected cell, or add a protector (e.g. DW01-class) with back-to-back FETs.
- **Why:** A charger regulates charging; it does not protect against a shorted load or a cell that is
  already damaged. The two functions fail independently.
- **Source:** protection IC datasheets (authoritative); IEC 62133 (product standard)

## RULE LI-106 — Never charge from a source that can be reverse-biased
- **Confidence:** MANDATORY
- **Applies to:** schematic
- **Check:** If VBUS can be removed while the battery is present, the charger's input must not be
  back-fed; if the battery can be removed while VBUS is present, the output must not glitch.
- **Fix:** Ideal-diode or load-switch the input; add a power-path controller for a system load.
- **Why:** Reverse current through the charger's body diode discharges the battery into the source
  and can damage both.
- **Source:** charger IC datasheets (authoritative)

## RULE LI-107 — Thermal design for the charger, not just the cell
- **Confidence:** STRONG
- **Applies to:** placement, power
- **Check:** `P_diss = (Vin − Vbat)·I_charge` in linear chargers; switching chargers lose less but
  still need copper. Check the package's `Rθja` and the board's copper area.
- **Fix:** Copper pour under the charger, thermal vias, or a switching charger for high current.
- **Why:** A linear charger at 5 V in / 3.7 V out / 1 A dissipates 1.3 W in a SOT-23; it will
  thermal-limit or fail.
- **Source:** charger IC datasheets (authoritative)

## RULE LI-108 — Fuel gauge or at least a defined low-battery threshold
- **Confidence:** HEURISTIC
- **Applies to:** schematic, firmware
- **Check:** Voltage alone is a poor state-of-charge indicator (flat curve, load-dependent). A gauge
  IC or coulomb counter is the reliable option.
- **Fix:** If using voltage, add hysteresis and load compensation, and set the cutoff well above the
  protection threshold.
- **Why:** A 3.6 V reading under load can be 3.8 V at rest; voltage-only gauges report sudden drops.
- **Source:** gauge IC datasheets; cell discharge curves

## RULE LI-109 — Cell and board ground are the same net; the protection FETs sit in the return
- **Confidence:** STRONG
- **Applies to:** schematic, grounding
- **Check:** In a protected pack, the protection FETs are in the negative path; the board's ground is
  the pack's `P−`, not the cell's `B−`.
- **Fix:** Design the ground reference from `P−`; do not assume the cell negative is board ground.
- **Why:** Referencing the wrong node puts the protection FETs' drop in series with every measurement
  and can defeat the protection.
- **Source:** protection IC datasheets (authoritative)

## RULE LI-110 — Do not parallel cells without matching and per-cell protection
- **Confidence:** MANDATORY (safety)
- **Applies to:** schematic, mechanical
- **Check:** Parallel cells must be matched in capacity and voltage before connection; each cell or
  the pack needs protection.
- **Fix:** Use a matched pack, or add per-cell protection; never connect cells at different states of
  charge.
- **Why:** An unmatched parallel connection causes a large circulating current at the moment of
  connection, which can exceed the cell's rating.
- **Source:** cell datasheets; pack design standards (authoritative)

---

## Conflict notes

- **"4.2 V is 4.2 V"** ignores tolerance and drop; the cell sees what arrives at its terminals, and
  the charger's setpoint is not that number. Always budget the path.
- **Fast charge vs life.** Higher current and higher termination voltage both shorten cycle life;
  the cell datasheet gives the trade, not the marketing page.

## Related

`../../references/power-integrity.md` · `../../checklists/schematic-review.md` ·
`../../references/domain-blocks/usb.md`
