# Formulas — PDN target impedance

The PDN math. Everything here is about holding a voltage, not about adding capacitors.

---

### FORMULA PDN-001: Target impedance
- **Formula:** `Ztarget = (Vrail · ripple%) / ΔIstep`
- **Variables:** `Vrail` = nominal rail voltage, `ripple%` = allowed fractional deviation,
  `ΔIstep` = worst-case load step
- **Units:** `V` in V, `ΔI` in A → `Ztarget` in Ω
- **Assumptions:** the load step is the dominant disturbance; the deviation is measured at the load,
  not at the regulator
- **Use when:** setting the PDN spec before choosing any capacitor. This is the first number in any
  PI design.
- **Do not use when:** the disturbance is periodic ripple rather than a step (then use the ripple
  current and the capacitor's impedance at that frequency), or the rail feeds an analog reference
  (use the reference's noise spec instead)
- **Example:** `V = 1.0 V`, `ripple = 5 %` → `50 mV`, `ΔI = 10 A`
  → `Ztarget = 0.050/10 = **5 mΩ**`
  For `V = 3.3 V`, `5 %`, `ΔI = 1 A` → `165 mV/1 A = **165 mΩ**`
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

---

### FORMULA PDN-002: Capacitor impedance versus frequency
- **Formula:** `|Z(f)| = √( ESR² + (2πfL − 1/(2πfC))² )`
- **Variables:** `C` = capacitance, `ESR` = equivalent series resistance, `L` = ESL (package plus
  mounting), `f` = frequency
- **Units:** `C` in F, `L` in H, `ESR` in Ω, `f` in Hz → `Z` in Ω
- **Assumptions:** the capacitor is a series RLC to first order
- **Use when:** checking whether a chosen capacitor is below target at a given frequency
- **Do not use when:** the capacitor is a polymer/electrolytic with strong frequency-dependent ESR, or
  the mounting inductance is unknown (it usually dominates)
- **Example:** `C = 100 nF`, `ESR = 5 mΩ`, `L = 1 nH`, at `f = 100 MHz`
  → `2πfL = 0.628 Ω`; `1/(2πfC) = 0.0159 Ω`; difference `0.612 Ω`
  → `|Z| ≈ **0.61 Ω**` — the capacitor is an inductor at this frequency, and is useless.
  At `f = 1 MHz`: `2πfL = 6.3 mΩ`; `1/(2πfC) = 1.59 Ω` → `|Z| ≈ 1.59 Ω` (capacitive).
  The minimum is at SRF (PDN-004).
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

---

### FORMULA PDN-003: Bulk capacitance from a load step
- **Formula:** `C ≥ ΔI · Δt / ΔV`
- **Variables:** `ΔI` = load step, `Δt` = regulator response time (time until the loop restores
  current), `ΔV` = allowed droop
- **Units:** `C` in F, `ΔI` in A, `Δt` in s, `ΔV` in V
- **Assumptions:** the bulk cap supplies the entire step during `Δt`; ESR drop is separate and must
  be added (`ΔV_esr = ΔI · ESR`)
- **Use when:** sizing bulk (electrolytic/polymer) capacitance
- **Do not use when:** the regulator's response is faster than the load step (then ceramics dominate),
  or the step is repetitive at a frequency inside the loop bandwidth
- **Example:** `ΔI = 5 A`, `Δt = 20 µs`, `ΔV = 50 mV`
  → `C ≥ 5 × 20e−6 / 0.05 = **2 mF (2000 µF)**`
  With `ESR = 10 mΩ`, the ESR droop alone is `5 × 0.010 = 50 mV` — the capacitor's ESR, not its
  capacitance, is the limit. This is why polymer caps (low ESR) are used for bulk.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED); `[H&H]` Ch. 9 (UNVERIFIED)

---

### FORMULA PDN-004: Self-resonant frequency
- **Formula:** `f_SRF = 1 / (2π · √(L · C))`
- **Variables:** `L` = ESL (package + mounting), `C` = capacitance
- **Units:** `L` in H, `C` in F → `f` in Hz
- **Assumptions:** series RLC; ESR shifts and damps but does not move the resonance much
- **Use when:** deciding which frequency band a capacitor actually covers
- **Do not use when:** the capacitor is embedded in a plane (then the plane's cavity modes matter more)
- **Example:** `C = 100 nF`, `L = 1 nH`
  → `√(1e−9 × 100e−9) = √1e−16 = 1e−8`; `f = 1/(2π × 1e−8) = **15.9 MHz**`
  Above 16 MHz this capacitor is inductive. To cover 100 MHz you need a smaller `C` or a smaller
  `L`; `C = 1 nF` with the same `L` gives `50 MHz`; `C = 100 pF` gives `159 MHz`.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

---

### FORMULA PDN-005: Parallel capacitors (below SRF)
- **Formula:** `C_total = Σ C_i`, `ESR_total = 1 / Σ(1/ESR_i)`, `ESL_total = 1 / Σ(1/ESL_i)`
- **Variables:** per-capacitor values
- **Units:** F, Ω, H
- **Assumptions:** all capacitors are in parallel with negligible interconnect between them; valid
  below the lowest SRF
- **Use when:** estimating the combined low-frequency behaviour
- **Do not use when:** the capacitors are separated by significant trace inductance (then each has its
  own resonance with the interconnect) — the common case on a real board
- **Example:** four `10 µF` caps with `ESR = 5 mΩ` each
  → `C = 40 µF`; `ESR = 1.25 mΩ`. Above their SRF the same four caps in parallel give `ESL/4`, which
  is why paralleling helps at high frequency too — but only if the mounting loops are short.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

---

### FORMULA PDN-006: Anti-resonance between two capacitors
- **Formula:** `f_anti ≈ 1 / (2π · √(L_total · C_total))` where `L_total` is dominated by the larger
  capacitor's ESL and `C_total` by the smaller capacitor's `C`
- **Variables:** `L` of the big cap, `C` of the small cap
- **Units:** H, F → Hz
- **Assumptions:** two caps, negligible interconnect, no damping
- **Use when:** predicting the impedance peak between two bands, and deciding whether to damp
- **Do not use when:** more than two caps or a plane is involved (then extract or measure)
- **Example:** `C_big = 10 µF` (`L = 2 nH`), `C_small = 100 nF` (`L = 1 nH`)
  → use `L ≈ 2 nH`, `C ≈ 100 nF`: `√(2e−9 × 100e−9) = √2e−16 = 1.414e−8`
  → `f_anti ≈ **11.3 MHz**`, where the impedance rises instead of falling. Add ~0.1–1 Ω in series
  with the big cap to damp it.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

---

### FORMULA PDN-007: Highest frequency the PDN must cover
- **Formula:** `f_max ≈ 0.35 / tr` (the load's edge rate), or `f_max = 1/(π·t_rise)` for a full-band
  estimate
- **Variables:** `tr` = the fastest current edge drawn by the load
- **Units:** Hz
- **Assumptions:** the load's current edge follows its voltage edge
- **Use when:** setting the upper end of the target-impedance band
- **Do not use when:** the load draws a clock-synchronous current (then the clock harmonics set the
  band)
- **Example:** `tr = 100 ps` → `f_max = **3.5 GHz**`. Above this, only on-die capacitance matters; the
  PCB cannot help.
- **Source:** `[Johnson]` Ch. 1 (UNVERIFIED)

---

### FORMULA PDN-008: Number of capacitors for a band
- **Formula:** `n = C_required / C_each`, then check `Z_band = |Z_each| / n` at the band's centre
- **Variables:** `C_required` from PDN-003 or the band's impedance target, `C_each` the chosen part
- **Units:** dimensionless `n`
- **Assumptions:** equal parts, equal mounting, negligible interconnect
- **Use when:** converting a capacitance requirement into a BOM count
- **Do not use when:** the parts are spread across the board (then each serves its own local load)
- **Example:** `C_required = 2 mF`, `C_each = 100 µF` → `n = **20**`. If `|Z_each|` at the band centre
  is `0.5 Ω`, then `Z_band = 25 mΩ`; compare with target before accepting.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

---

## Sanity ranges

| Rail | Typical `Ztarget` | Typical bulk | Typical ceramics |
|---|---|---|---|
| 3.3 V, 1 A | 100–300 mΩ | 10–47 µF | 100 nF per pin |
| 1.8 V, 3 A | 30–60 mΩ | 47–100 µF | 1 µF + 100 nF per pin |
| 1.0 V core, 10 A | 3–10 mΩ | 470–2000 µF polymer | 10 µF + 100 nF arrays |
| 0.9 V FPGA core, 30 A | 1–3 mΩ | several mF | many 10 µF + plane |

If your `Ztarget` is below ~1 mΩ, the package and die dominate and the PCB design alone cannot meet
it — that is a package/socket decision.

## Related

`references/decoupling-and-pdn.md` · `calculators/pdn-target-z.md` · `examples/pdn-example.md`
