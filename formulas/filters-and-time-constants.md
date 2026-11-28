# Formulas — filters and time constants

First-order timing and filter math, plus the two oscillator formulas that decide whether a product
starts in the cold. These are the calculations behind `GE-105`, `GE-109`, `SEN-101`, `SEN-109`.

---

### FORMULA FIL-001: RC low-pass corner frequency
- **Formula:** `f_c = 1 / (2π · R · C)`
- **Variables:** `R` = series resistance, `C` = shunt capacitance
- **Units:** `R` in Ω, `C` in F → `f_c` in Hz
- **Assumptions:** ideal first-order RC, source impedance negligible, load impedance ≫ `R`
- **Use when:** anti-alias filters, input filters, pull-up rise time, decoupling corner
- **Do not use when:** the load is comparable to `R` (then the divider loads the corner), or there is
  significant series inductance (then it is second order and may ring)
- **Example:** `R = 1 kΩ`, `C = 100 nF`
  → `f_c = 1/(2π × 1e3 × 1e−7) = 1/(6.283e−4) = **1592 Hz**`
  For an anti-alias filter at 10 kHz: `C = 1/(2π × 1e3 × 1e4) = **15.9 nF**` → use 15 nF.
- **Source:** `[H&H]` Ch. 1 (UNVERIFIED)

---

### FORMULA FIL-002: RC time constant and rise time
- **Formula:** `τ = R · C`; `t_10–90% ≈ 2.2 · τ`; `t_0–99% ≈ 5 · τ`
- **Variables:** `R`, `C` as FIL-001
- **Units:** `τ`, `t` in s
- **Assumptions:** a step into a single RC; no inductance
- **Use when:** pull-up rise time (`GE-105`), ADC settling (`SEN-101`), reset delay, soft-start
- **Do not use when:** the node is driven by a current source, or the RC is inside a feedback loop
- **Example:** `R = 4.7 kΩ`, `C = 200 pF` (an I²C bus)
  → `τ = 940 ns`; `t_10–90 = **2.07 µs**`. At 400 kHz fast mode the allowed rise time is 300 ns, so
  this pull-up is too weak — use 1.5 kΩ (`τ = 300 ns`, `t_r = 660 ns`, still marginal) or reduce bus
  capacitance.
- **Source:** `[H&H]` Ch. 1 (UNVERIFIED)

---

### FORMULA FIL-003: RL time constant
- **Formula:** `τ = L / R`
- **Variables:** `L` = inductance, `R` = total series resistance
- **Units:** `L` in H, `R` in Ω → `τ` in s
- **Assumptions:** a single inductor with a resistive load
- **Use when:** relay/contactor coil decay, inductor current ramp, solenoid timing
- **Do not use when:** the inductor saturates (then `L` collapses and the decay accelerates)
- **Example:** `L = 10 mH`, `R = 100 Ω` → `τ = **100 µs**`; the current reaches 63 % in 100 µs and
  ~99 % in 500 µs.
- **Source:** `[H&H]` Ch. 1 (UNVERIFIED)

---

### FORMULA FIL-004: Slew-rate requirement
- **Formula:** `SR ≥ 2π · f · V_peak`
- **Variables:** `f` = signal frequency, `V_peak` = peak amplitude
- **Units:** `SR` in V/s (or V/µs), `f` in Hz, `V` in V
- **Assumptions:** sinusoidal output; the op-amp's slew limit is a hard nonlinearity
- **Use when:** choosing an op-amp for a large-signal or high-frequency stage (`GE-103`)
- **Do not use when:** the signal is small compared with the op-amp's full-power bandwidth (then
  small-signal `GBW` governs)
- **Example:** `f = 1 MHz`, `V_peak = 1 V`
  → `SR ≥ 2π × 1e6 × 1 = **6.28 V/µs**`; choose an op-amp with ≥ 12 V/µs for margin.
  At 10 MHz and 1 V: `62.8 V/µs` — few general-purpose op-amps can do this.
- **Source:** `[H&H]` Ch. 4 (UNVERIFIED)

---

### FORMULA FIL-005: Crystal oscillator critical transconductance
- **Formula:** `g_mcrit = 4 · ESR · (2π·f)² · (C0 + CL)²`
- **Variables:** `ESR` = crystal series resistance, `f` = nominal frequency, `C0` = crystal shunt
  capacitance, `CL` = load capacitance
- **Units:** `ESR` in Ω, `f` in Hz, `C0`, `CL` in F → `g_mcrit` in S (A/V)
- **Assumptions:** Pierce oscillator; the inverter's transconductance must exceed `g_mcrit` with
  margin. The `×4` factor is the standard safety factor built into the criterion.
- **Use when:** validating a crystal against an MCU's oscillator (`GE-109`, `SEN-109`)
- **Do not use when:** the oscillator is a different topology (e.g. a Colpitts with a discrete
  transistor), or the MCU datasheet already specifies a maximum ESR
- **Example:** `f = 8 MHz`, `ESR = 50 Ω`, `C0 = 5 pF`, `CL = 10 pF`
  → `2πf = 5.027e7`; squared `2.527e15`; `C0+CL = 15 pF`; squared `2.25e−22`
  → `g_mcrit = 4 × 50 × 2.527e15 × 2.25e−22 = **1.14e−4 S (114 µA/V)**`
  Require `g_m ≥ 5 × g_mcrit = **570 µA/V**`. An STM32 with `g_m ≈ 5–25 mA/V` passes easily; a
  low-power MCU with `g_m ≈ 1 mA/V` has only ~2× margin and should be checked at the cold limit.
- **Source:** ST AN2867 (authoritative for STM32; method general)

---

### FORMULA FIL-006: Crystal load capacitance from the two load caps
- **Formula:** `CL = (C1 · C2)/(C1 + C2) + C_stray`
- **Variables:** `C1`, `C2` = the two load capacitors, `C_stray` = board and pin stray (typically
  3–5 pF)
- **Units:** pF
- **Assumptions:** `C1 = C2` in most designs; stray is roughly constant
- **Use when:** selecting load capacitors for a crystal with a specified `CL`
- **Do not use when:** the datasheet gives explicit capacitor values for the reference layout — then
  use those, because the stray is already accounted for
- **Example:** crystal `CL = 10 pF`, `C_stray = 3 pF`
  → `(C1·C2)/(C1+C2) = 7 pF` → with `C1 = C2`: `C1/2 = 7` → `C1 = C2 = **14 pF**`
  Use 15 pF standard values and verify the frequency; the error from 1 pF is a few ppm.
- **Source:** ST AN2867 (authoritative); crystal datasheets

---

### FORMULA FIL-007: Op-amp closed-loop bandwidth from noise gain
- **Formula:** `NG = 1 + RF/RG`; `f_−3dB ≈ f_T / NG`
- **Variables:** `RF`, `RG` = feedback and gain resistors, `f_T` = unity-gain crossover (gain-bandwidth
  product)
- **Units:** dimensionless `NG`; Hz for `f`
- **Assumptions:** a single-pole op-amp; the feedback network's pole is far above `f_−3dB`
- **Use when:** estimating bandwidth, and checking stability (`GE-102`)
- **Do not use when:** the op-amp has more than one pole below `f_T` (most modern ones do), or a
  capacitive load dominates
- **Example:** `f_T = 10 MHz`, `RF = 10 kΩ`, `RG = 1 kΩ`
  → `NG = 1 + 10 = 11`; `f_−3dB = 10e6/11 = **909 kHz**`
  Note the inverting configuration has the same `NG = 11`, so its bandwidth is also 909 kHz, not
  `f_T/10` for the signal gain of 10 — this is the classic inverting-amp bandwidth error.
- **Source:** `[H&H]` Ch. 4 (UNVERIFIED)

---

### FORMULA FIL-008: RL high-pass / load corner
- **Formula:** `f_c = R / (2π · L)`
- **Variables:** `R` = load resistance, `L` = series inductance
- **Units:** Ω, H → Hz
- **Assumptions:** first-order RL
- **Use when:** ferrite bead plus load, cable inductance into a load, inductor-fed stage
- **Do not use when:** the inductor has significant parasitic capacitance (then it self-resonates)
- **Example:** `R = 100 Ω`, `L = 10 mH` → `f_c = 100/(2π × 0.01) = **1592 Hz**` — the same corner as
  a 1 kΩ/100 nF RC, because the time constants match.
- **Source:** `[H&H]` Ch. 1 (UNVERIFIED)

---

### FORMULA FIL-009: ADC settling to a given resolution
- **Formula:** `n_τ = ln(2^N) = N · ln 2`; for `N` bits, `t_settle ≈ 0.693 · N · τ`
- **Variables:** `N` = resolution in bits, `τ` = `R_source · C_total`
- **Units:** dimensionless `n_τ`; s for `t`
- **Assumptions:** the error must be below 1 LSB; a single-pole settle
- **Use when:** sizing an ADC input RC (`SEN-101`)
- **Do not use when:** the ADC's sampling network is not a simple RC (many are switched-cap with a
  specified acquisition time — use the datasheet)
- **Example:** 16-bit ADC, `R = 1 kΩ`, `C = 10 pF` → `τ = 10 ns`; `n_τ = 16 × 0.693 = 11.1`
  → `t_settle = **111 ns**`. If the ADC's acquisition window is 200 ns, this passes with margin.
  At 24 bits: `n_τ = 16.6` → `166 ns`, which is marginal.
- **Source:** `[H&H]` Ch. 13 (UNVERIFIED); ADC datasheets

---

## Sanity ranges

| Quantity | Typical | If you compute… |
|---|---|---|
| I²C pull-up with 200 pF | 1.5–4.7 kΩ | < 500 Ω → check sink current |
| Anti-alias `f_c` | 0.1–0.5 × `f_sample` | above `f_sample/2` → no aliasing protection |
| Crystal `g_mcrit` (8 MHz) | 50–500 µA/V | > 1 mA/V → check the MCU's `g_m` |
| Crystal load caps | 8–22 pF | > 33 pF → check the crystal's `CL` |
| Op-amp `f_−3dB` | 0.1–1 × `f_T/NG` | above `f_T` → check the model |

## Related

`references/general-electronics.md` · `references/domain-blocks/sensors-and-analog.md` ·
`checklists/schematic-review.md`
