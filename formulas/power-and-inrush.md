# Formulas — power architecture and inrush

The upstream power math: what a capacitor does at plug-in, how long a rail takes to ramp, what a
Schottky costs, and how long a rail holds up after the input drops.

---

### FORMULA PWR-001: Inrush current into a bulk capacitor
- **Formula:** `I_peak = V / R_total` at the instant of connection, or `I(t) = (V/R) · e^(−t/(RC))`;
  the charge delivered is `Q = C · V`
- **Variables:** `V` = source voltage, `R_total` = source impedance + ESR + trace resistance,
  `C` = bulk capacitance
- **Units:** A
- **Assumptions:** the capacitor is fully discharged at connection; the source is a stiff voltage
- **Use when:** a hot-plug or switch-on event connects a discharged bulk capacitor
- **Do not use when:** the source is current-limited (then the current is the limit, not `V/R`) or the
  capacitor is pre-charged
- **Example:** `V = 12 V`, `R_total = 0.1 Ω` (connector + trace + ESR), `C = 1000 µF`
  → `I_peak = **120 A**`; `Q = 12 mC`; the 1/e time is `RC = 100 µs`.
  A 120 A spike trips the source or destroys the connector. This is why soft-start exists.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); `calculators/inrush-and-softstart.md`

### FORMULA PWR-002: Energy stored in the bulk capacitor (FET SOA check)
- **Formula:** `E = ½ · C · V²`
- **Variables:** `C` = bulk capacitance, `V` = final voltage
- **Units:** J
- **Assumptions:** all the energy is dissipated in the pass element during a hot-plug if the source is
  stiff
- **Use when:** checking a hot-swap FET's safe operating area
- **Do not use when:** the FET is in current limit for the whole ramp (then use `V · I_limit · t`)
- **Example:** `C = 1000 µF`, `V = 12 V` → `E = ½ · 1e−3 · 144 = **72 mJ**`.
  A small SOT-23 FET may have an SOA of ~50 mJ at 12 V; this event exceeds it. Use a bigger FET or
  limit the current.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); FET datasheet SOA curves

### FORMULA PWR-003: Bulk capacitance for hold-up
- **Formula:** `C = 2 · P · t / (V1² − V2²)`
- **Variables:** `P` = load power, `t` = hold-up time, `V1` = initial voltage, `V2` = minimum
  acceptable voltage
- **Units:** `P` in W, `t` in s, `V` in V → `C` in F
- **Assumptions:** constant power load; the capacitor supplies the load alone during `t`
- **Use when:** sizing bulk for a line drop, a battery hot-swap, or a power-fail warning
- **Do not use when:** the load is constant current (then `C = I · t / ΔV`)
- **Example:** `P = 20 W`, `t = 10 ms`, `V1 = 12 V`, `V2 = 9 V`
  → `C = 2 · 20 · 0.01 / (144 − 81) = 0.4 / 63 = **6.3 mF**`.
  That is a large capacitor; if it does not fit, shorten `t` or raise `V2`.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED)

### FORMULA PWR-004: Soft-start ramp time
- **Formula:** `t_ramp = C · V / I_limit`, and `dV/dt = I_limit / C`
- **Variables:** `C` = load capacitance, `V` = final voltage, `I_limit` = the current the soft-start
  allows
- **Units:** s
- **Assumptions:** the current limit is constant during the ramp; the load draws no current yet
- **Use when:** sizing a soft-start or an eFuse's `dV/dt` pin
- **Do not use when:** the load draws current during the ramp (add it to `I_limit`) or the converter's
  own soft-start sets the ramp
- **Example:** `C = 1000 µF`, `V = 5 V`, `I_limit = 1 A`
  → `t_ramp = 1e−3 · 5 / 1 = **5 ms**`; `dV/dt = **1 V/ms**`.
  If the source's overcurrent trips at 2 A and the load needs 1.5 A, the limit must be above 1.5 A and
  the ramp lengthens accordingly.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); eFuse datasheets

### FORMULA PWR-005: ORing element loss
- **Formula:** Schottky `P = I · Vf`; ideal diode / FET `P = I² · RdsOn`
- **Variables:** `I` = load current, `Vf` = forward drop, `RdsOn` = FET on-resistance
- **Units:** W
- **Assumptions:** DC current; switching losses are separate
- **Use when:** choosing between a Schottky and an ideal-diode controller
- **Do not use when:** the current is pulsed with a duty cycle (use the average) or the FET is in linear
  mode during startup
- **Example:** `I = 3 A`; Schottky `Vf = 0.4 V` → `P = **1.2 W**`; FET `RdsOn = 10 mΩ` → `P = **90 mW**`.
  The 1.1 W difference is a heatsink and an efficiency point.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); datasheets

### FORMULA PWR-006: Load-switch loss and output discharge
- **Formula:** `P = I² · RdsOn`; discharge time `t_disch ≈ R_disch · C · ln(V/V_th)`
- **Variables:** `RdsOn` = switch resistance, `R_disch` = discharge resistance, `C` = output capacitance,
  `V_th` = threshold considered "off"
- **Units:** W, s
- **Assumptions:** the switch is fully enhanced; discharge is through a resistor
- **Use when:** sizing a load switch for a peripheral rail
- **Do not use when:** the switch has active current limiting during turn-on (then the inrush formula
  applies)
- **Example:** `I = 1 A`, `RdsOn = 50 mΩ` → `P = **50 mW**`.
  `C = 10 µF`, `R_disch = 1 kΩ`, `V = 3.3 V`, `V_th = 0.3 V` → `t ≈ 1e3 · 10e−6 · ln(11) = **24 ms**`.
- **Source:** load-switch datasheets

### FORMULA PWR-007: Current-sense resistor
- **Formula:** `V_sense = I · R_sense`, `P_sense = I² · R_sense`
- **Variables:** `I` = maximum current, `R_sense` = sense resistance
- **Units:** V, W
- **Assumptions:** the amplifier's input range covers `V_sense`; the resistor's tempco is acceptable
- **Use when:** adding current monitoring (PWR-107)
- **Do not use when:** the drop is a significant fraction of the rail (then use a Hall sensor or a
  converter's integrated sense)
- **Example:** `I = 3 A`, `R_sense = 0.01 Ω` → `V_sense = **30 mV**`, `P = **90 mW**`.
  A 30 mV drop on a 1.0 V rail is 3 % — check the load's tolerance before accepting.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED)

### FORMULA PWR-008: Sequencing delay
- **Formula:** `t_delay = R · C · ln(V_source / (V_source − V_th))` for an RC enable, or the
  sequencer's programmed delay
- **Variables:** `R`, `C` = enable network, `V_th` = enable threshold
- **Units:** s
- **Assumptions:** the enable pin is high impedance; the RC is driven from a stiff source
- **Use when:** setting a rail-to-rail delay for monotonic startup
- **Do not use when:** the sequencer is digital (use its register value)
- **Example:** `R = 100 kΩ`, `C = 100 nF`, `V_source = 3.3 V`, `V_th = 1.2 V`
  → `t = 1e4 · 1e−7 · ln(3.3/2.1) = 1e−3 · 0.45 = **0.45 ms**`.
  Add margin; the threshold has a tolerance.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); sequencer datasheets

---

## Sanity ranges

| Quantity | Typical value |
|---|---|
| Inrush without soft-start | 10–100× steady current |
| Soft-start ramp | 1–20 ms |
| Hold-up for a 10 ms line drop at 12 V | 1–10 mF |
| Schottky drop at 1–3 A | 0.3–0.5 V |
| Ideal-diode drop at 3 A | 20–60 mV |
| Sense resistor drop | 20–100 mV |

If the inrush is below 2× the steady current, the bulk capacitor is too small for the load step; if it
is above 100×, the source will trip.

## Related

`references/power-architecture.md` · `calculators/inrush-and-softstart.md` ·
`references/decoupling-and-pdn.md`
