# General electronics

Circuit-level rules that sit underneath the PCB rules: bias, gain, stability, logic interfacing,
protection, and timing. These are the calculations you must get right before the layout matters.

Source keys as in `references/signal-integrity.md`.

---

## RULE GE-101 — Bias a bipolar stage from the emitter, not from `VBE` guesswork
- **Confidence:** STRONG
- **Applies to:** schematic, analog
- **Check:** For a common-emitter stage, set the emitter voltage to ~10 % of the supply and the
  base divider current to ~10× the base current. Then `IC ≈ VE/RE`, almost independent of `β`.
- **Fix:** If the design relies on a precise `VBE`, replace it with emitter degeneration or an
  op-amp.
- **Why:** `VBE` varies ~−2 mV/°C and spreads ±50 mV between parts; emitter degeneration converts a
  poorly controlled `VBE` into a well-controlled current.
- **Source:** `[H&H]` Ch. 2 (UNVERIFIED)

## RULE GE-102 — Check op-amp stability with the noise gain, not the signal gain
- **Confidence:** STRONG
- **Applies to:** schematic, analog
- **Check:** `NG = 1 + RF/RG` for a non-inverting configuration; for an inverting amp it is
  `1 + RF/RG` as well, not `−RF/RG`. Compare the closed-loop bandwidth with the unity-gain
  crossover `fT`: `f−3dB = fT/NG`.
- **Fix:** If the phase margin is low (< 45°), add a feedback capacitor `CF` across `RF` so that
  `1/(2π·RF·CF) ≈ f−3dB`. Target 60°.
- **Why:** Capacitive loads and input capacitance add poles; the loop sees noise gain, so an
  inverting amp is not automatically stable at high gain.
- **Source:** `[H&H]` Ch. 4 (UNVERIFIED)

## RULE GE-103 — Slew rate limits large-signal bandwidth
- **Confidence:** STRONG
- **Applies to:** schematic, analog
- **Check:** `SR ≥ 2π·f·Vpk` (FORMULA FIL-004). A 1 V peak sine at 1 MHz needs 6.3 V/µs.
- **Fix:** Choose an op-amp with `SR` at least 2× the requirement; check the datasheet at the actual
  supply and load.
- **Why:** Slew limiting produces distortion that looks like a timing error, and it is invisible in
  a small-signal Bode plot.
- **Source:** `[H&H]` Ch. 4 (UNVERIFIED)

## RULE GE-104 — Size a logic-level interface from the datasheet, not from the family name
- **Confidence:** MANDATORY
- **Applies to:** schematic, digital
- **Check:** `VOH(min)` of the driver > `VIH(min)` of the receiver; `VOL(max)` < `VIL(max)`. Compute
  both noise margins: `NMH = VOH − VIH`, `NML = VIL − VOL`.
- **Fix:** If a margin is negative, add a level shifter, a pull-up, or change the part. Do not rely
  on "3.3 V is 3.3 V".
- **Why:** Families differ in thresholds: CMOS is ratio-based, TTL is absolute; a 3.3 V CMOS output
  may not drive a 5 V TTL input reliably, and vice versa.
- **Source:** `[H&H]` Ch. 10 (UNVERIFIED); datasheets

## RULE GE-105 — A pull-up is a time constant, not a value
- **Confidence:** STRONG
- **Applies to:** schematic, digital
- **Check:** `tr ≈ 2.2·R·C` for a 10–90 % edge. An I²C bus with 4.7 kΩ and 200 pF gives ~2 µs,
  which may exceed the mode's limit.
- **Fix:** Reduce `R` for speed, but check the sink current against `IOL(max)` and the rise time
  against the bus spec.
- **Why:** The pull-up and the bus capacitance form an RC; the "standard" 4.7 kΩ is only correct for
  a particular bus capacitance.
- **Source:** `[H&H]` Ch. 10 (UNVERIFIED); I²C specification

## RULE GE-106 — Protect every external input with a defined clamp and a series element
- **Confidence:** STRONG
- **Applies to:** schematic, protection
- **Check:** Input can be driven beyond the rail or below ground. Check the clamp current path and
  the series resistor's power rating.
- **Fix:** Series resistor + clamp diode to the rail, or a TVS; size the resistor so the clamp
  current stays within the diode's rating at the worst-case overvoltage.
- **Why:** ESD and fault currents find the lowest-impedance path, which is usually the IC's internal
  diode; the resistor converts the fault into a bounded current.
- **Source:** `[H&H]` Ch. 10 (UNVERIFIED); `[Ott]` Ch. 15 (UNVERIFIED)

## RULE GE-107 — Do not exceed the capacitor's ripple current, and derate at temperature
- **Confidence:** MANDATORY (reliability)
- **Applies to:** schematic, power
- **Check:** `Irms` from the datasheet at the operating frequency and temperature; compare with the
  actual ripple. Electrolytics lose life ~2× per 10 °C above rating.
- **Fix:** Parallel capacitors, or move to polymer/ceramic, or reduce ripple.
- **Why:** Ripple current heats the ESR; heat sets life. A capacitor that "works" on the bench is
  the first field failure.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); capacitor datasheets

## RULE GE-108 — Ground the unused inputs, and terminate unused outputs deliberately
- **Confidence:** STRONG
- **Applies to:** schematic, digital
- **Check:** Floating CMOS inputs oscillate and draw current; floating outputs are fine but their
  nets should not be left as antennas.
- **Fix:** Tie unused inputs to a rail through a resistor; leave unused outputs unconnected and
  remove the net from the layout.
- **Why:** A floating gate sits at an undefined level, oscillates, and injects noise into the
  supply — a classic cause of unexplained current draw.
- **Source:** `[H&H]` Ch. 10 (UNVERIFIED)

## RULE GE-109 — A crystal's load capacitance is the series combination, plus stray
- **Confidence:** STRONG
- **Applies to:** schematic, timing
- **Check:** `CL = (C1·C2)/(C1+C2) + Cstray`, with `Cstray` typically 3–5 pF. For `CL = 10 pF`,
  `C1 = C2 = 2·(CL − Cstray) = 12–14 pF`.
- **Fix:** Use the value that gives the specified `CL`, and verify the oscillator's gain margin
  (FORMULA FIL-005).
- **Why:** Wrong load capacitance pulls the frequency; too little can prevent startup, too much can
  stop it at temperature.
- **Source:** ST AN2867 (see `references/domain-blocks/sensors-and-analog.md`)

## RULE GE-110 — Estimate a switching regulator's inductor from ripple, not from a table
- **Confidence:** STRONG
- **Applies to:** schematic, power
- **Check:** `L = (Vin − Vout)·Vout/(Vin·fsw·ΔIL)`, with `ΔIL` = 20–40 % of `Iout`.
- **Fix:** Check the inductor's saturation current > `Iout + ΔIL/2` and its DCR drop at `Iout`.
- **Why:** Ripple current sets the core loss, the output ripple, and the transient response; picking
  an inductor by "it looks right" is how regulators end up in discontinuous mode unexpectedly.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); regulator datasheets

## RULE GE-111 — Do not exceed a MOSFET's SOA outside the datasheet's pulse conditions
- **Confidence:** MANDATORY (safety)
- **Applies to:** power, protection
- **Check:** Inrush, hot-plug, and short-circuit events put the FET in linear mode, where SOA — not
  `RDS(on)` — is the limit.
- **Fix:** Add a current limit, a soft-start, or a dedicated hot-swap controller.
- **Why:** `RDS(on)` ratings assume fully enhanced; during a fault the FET is a resistor with the
  full supply across it, and it fails in milliseconds.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); MOSFET datasheets

## RULE GE-112 — Every external connector needs a defined ESD path
- **Confidence:** MANDATORY
- **Applies to:** schematic, protection, EMC
- **Check:** Connector → TVS → IC, with the TVS return to chassis/plane and a series element before
  the IC.
- **Fix:** Add TVS arrays; verify the clamp voltage is below the IC's absolute maximum with margin.
- **Why:** A user can touch any exposed pin; without a defined path the discharge goes through the
  IC's ESD structure, which is designed for handling, not for repeated system-level strikes.
- **Source:** `[Ott]` Ch. 15 (UNVERIFIED); IEC 61000-4-2

---

## Conflict notes

- **"Use 4.7 kΩ pull-ups"** is a convention, not a calculation. It is correct for a specific bus
  capacitance and speed; check GE-105.
- **Datasheet typicals vs worst case.** Every threshold rule here must use min/max columns, never
  typicals. A design that works only at typical is a design that fails in volume.

## Related

`references/domain-blocks/sensors-and-analog.md` · `formulas/filters-and-time-constants.md` ·
`checklists/schematic-review.md`
