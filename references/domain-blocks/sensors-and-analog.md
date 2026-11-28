# Sensors and analog

Block rules for precision analog front ends: references, ADC drive, high-impedance nodes, and the
crystal oscillator that everything depends on.

Source keys as in `../../references/signal-integrity.md`.

---

## RULE SEN-101 — The ADC input is a switched capacitor; drive it with an RC that settles
- **Confidence:** STRONG
- **Applies to:** schematic, analog
- **Check:** `R·C_in` must settle to the ADC's resolution within the sampling window. For a 16-bit
  ADC, that is `≈ 11·τ`; compute `τ = R_source·(C_sample + C_ext)`.
- **Fix:** Use the datasheet's recommended `R`/`C`; buffer with an op-amp if `R_source` is large.
- **Why:** An incomplete settle leaves charge from the previous sample on the sampling capacitor,
  which appears as gain error and crosstalk between channels.
- **Source:** ADC datasheets (authoritative); `[H&H]` Ch. 13 (UNVERIFIED)

## RULE SEN-102 — Put the anti-alias filter before the ADC, and compute its corner
- **Confidence:** STRONG
- **Applies to:** schematic, analog
- **Check:** `f_c = 1/(2πRC)`, and the attenuation at `f_sample − f_signal` must exceed the ADC's
  dynamic range.
- **Fix:** Single RC for slow signals; a second-order active filter for wideband or high-resolution.
- **Why:** Out-of-band noise aliases into the band and cannot be removed after conversion; a 1-pole
  RC gives only 6 dB/octave.
- **Source:** `[H&H]` Ch. 13 (UNVERIFIED); ADC datasheets

## RULE SEN-103 — Reference decoupling and layout determine the noise floor
- **Confidence:** MANDATORY (for precision)
- **Applies to:** analog, PDN, placement
- **Check:** The reference's output capacitor (datasheet value, often 1–10 µF) close to the pin, with
  a short return; the reference's noise density versus the ADC's resolution.
- **Fix:** Use a low-noise reference, filter it, and keep digital return current out of its ground.
- **Why:** The reference is the ADC's scale; its noise appears directly in the code, and its drift
  appears as gain error over temperature.
- **Source:** reference/ADC datasheets (authoritative)

## RULE SEN-104 — Guard high-impedance nodes and keep them short
- **Confidence:** STRONG
- **Applies to:** analog, routing, layout
- **Check:** Nodes with impedance above ~1 MΩ (photodiode input, pH electrode, piezo) and their
  trace length. Leakage and humidity matter.
- **Fix:** Guard ring driven at the same potential, conformal coat, keep the node short and away from
  switching signals; use a low-bias-current op-amp.
- **Why:** At 1 GΩ, 1 pA of leakage is 1 mV; surface contamination and flux residue are the usual
  source.
- **Source:** `[H&H]` Ch. 4 (UNVERIFIED); op-amp datasheets

## RULE SEN-105 — Kelvin (4-wire) sense every low-value resistor that sets a measurement
- **Confidence:** STRONG
- **Applies to:** analog, routing
- **Check:** Shunt, RTD, or strain-gauge connections: force and sense separate, tapped at the pad
  inside edges.
- **Fix:** Route a pair from the pad centres; keep the pair together; do not share the force copper.
- **Why:** Trace and solder resistance add to the measured element; at 10 mΩ, 1 mΩ of copper is 10 %
  error.
- **Source:** `[H&H]` Ch. 4 (UNVERIFIED); `GND-109`

## RULE SEN-106 — Match the bridge/sensor source impedance to the amplifier's bias current
- **Confidence:** STRONG
- **Applies to:** schematic, analog
- **Check:** `V_error = I_bias · R_source`. A 10 MΩ source with 1 nA bias is 10 mV — larger than many
  signals.
- **Fix:** Choose a FET-input or chopper op-amp; match the input resistances to cancel bias current;
  or use a instrumentation amplifier with a defined input bias path.
- **Why:** Bias current flowing through the source impedance is an offset that drifts with
  temperature and is invisible in a noise analysis.
- **Source:** `[H&H]` Ch. 4 (UNVERIFIED)

## RULE SEN-107 — Thermocouples need cold-junction compensation and an isothermal junction
- **Confidence:** MANDATORY (for temperature accuracy)
- **Applies to:** schematic, layout, analog
- **Check:** The cold junction is where the thermocouple wire meets copper; its temperature must be
  measured and compensated.
- **Fix:** Keep both terminals at the same temperature (isothermal block), measure with an IC or RTD,
  and add the compensation in firmware.
- **Why:** The thermocouple measures the difference between hot and cold junctions; without knowing
  the cold junction, the reading is meaningless.
- **Source:** `[H&H]` Ch. 15 (UNVERIFIED); thermocouple standards

## RULE SEN-108 — Photodiode transimpedance: check stability with the diode capacitance
- **Confidence:** STRONG
- **Applies to:** schematic, analog
- **Check:** `C_in` (diode + op-amp) with `R_f` creates a pole; compensate with `C_f` so that
  `1/(2π·R_f·C_f) ≥ √(GBW/(2π·R_f·C_in))` (the standard TIA compensation condition).
- **Fix:** Add `C_f`; verify the phase margin with a step response (overshoot indicates low margin).
- **Why:** An uncompensated TIA oscillates; the oscillation looks like noise and is often
  misdiagnosed as interference.
- **Source:** `[H&H]` Ch. 4 (UNVERIFIED); op-amp application notes

## RULE SEN-109 — Crystal oscillator: verify the gain margin, not only the load capacitance
- **Confidence:** STRONG
- **Applies to:** schematic, timing
- **Check:** `g_mcrit = 4·ESR·(2πf)²·(C0+CL)²` (FORMULA FIL-005); require `g_m/g_mcrit ≥ 5`.
- **Fix:** Choose a crystal with lower ESR or reduce `CL`; verify startup at the lowest temperature.
- **Why:** A marginal oscillator starts at room temperature and fails cold, which is the most
  expensive kind of field failure.
- **Source:** ST AN2867 (authoritative for STM32; method general)

## RULE SEN-110 — Separate analog and digital return current at the converter, not everywhere
- **Confidence:** STRONG
- **Applies to:** grounding, analog
- **Check:** The ADC/DAC's AGND and DGND pins: both must return to the same plane, with the digital
  return kept away from the analog input region.
- **Fix:** One continuous ground plane; place the converter so its digital side faces the digital
  area and its analog side faces the analog area.
- **Why:** Splitting the plane under the converter forces the return current to detour and increases
  the loop area of every signal crossing it (see `GND-103`).
- **Source:** converter datasheets (authoritative); `[Ott]` Ch. 10 (UNVERIFIED)

---

## Conflict notes

- **"Split AGND and DGND"** is printed in many older datasheets; modern guidance is one plane with
  placement-based partitioning. Follow the specific datasheet, and if it says split, join at the
  part. See `GND-103`.
- **"Add a capacitor to filter the input"** helps only if it settles; a large cap with a large source
  resistance is a settling error. See `SEN-101`.

## Related

`../../references/general-electronics.md` · `../../references/grounding-and-return-paths.md` ·
`../../formulas/filters-and-time-constants.md` · `../../checklists/schematic-review.md`
