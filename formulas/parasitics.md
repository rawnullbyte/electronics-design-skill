# Formulas — parasitics

Capacitance and inductance of the structures that are not traces: planes, vias, pads, and loops.
These are order-of-magnitude tools. For anything above ~1 GHz or with a tight budget, extract with a
solver.

---

### FORMULA PAR-001: Parallel-plate capacitance (plane pair)
- **Formula:** `C = ε0 · εr · A / h`
- **Variables:** `A` = overlapping area of the two planes, `h` = dielectric thickness between them,
  `εr` = permittivity, `ε0` = 8.854e−12 F/m
- **Units:** `C` in F; `A` in m²; `h` in m
- **Assumptions:** parallel plates, fringing ignored, homogeneous dielectric
- **Use when:** estimating plane-pair capacitance for PDN high-frequency behaviour
- **Do not use when:** the planes are not solid (meshed, slotted) or the dielectric is very thin with
  a high `Dk` where fringing is a large fraction
- **Example:** `A = 1 in² = 6.4516e−4 m²`, `h = 4 mil = 1.016e−4 m`, `εr = 4.2`
  → `C = 8.854e−12 × 4.2 × 6.4516e−4 / 1.016e−4 = **236 pF/in²**`
- **Rule of thumb:** ~225 pF/in² per mil of thickness, times `εr`.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED); `[Ott]` Ch. 11 (UNVERIFIED)

---

### FORMULA PAR-002: Capacitance per unit length of a controlled-impedance line
- **Formula:** `C = tpd / Z0` and `L = Z0 · tpd`
- **Variables:** `tpd` = propagation delay per unit length, `Z0` = characteristic impedance
- **Units:** `tpd` in s/m (or ps/in), `Z0` in Ω → `C` in F/m (or pF/in), `L` in H/m (or nH/in)
- **Assumptions:** TEM/quasi-TEM, lossless
- **Use when:** you know the impedance and the delay and need the parasitics (the common case)
- **Do not use when:** the line is a stub or a lumped structure shorter than the edge
- **Example:** `Z0 = 50 Ω`, `tpd = 150 ps/in`
  → `C = 150e−12/50 = **3.0 pF/in**`; `L = 50 × 150e−12 = **7.5 nH/in**`
- **Source:** `[Bogatin]` Ch. 4 (UNVERIFIED)

---

### FORMULA PAR-003: Parallel-plate trace capacitance to a plane
- **Formula:** `C ≈ ε0 · εr · (w · L) / h`
- **Variables:** `w` = trace width, `L` = trace length, `h` = dielectric height, `εr` = permittivity
- **Units:** `C` in F; `w`, `L`, `h` in m; `ε0` = 8.854e−12 F/m
- **Assumptions:** ignores fringing; valid when `w ≫ h` and `L ≫ h`
- **Use when:** rough estimate of trace-to-plane capacitance
- **Do not use when:** precise SI/PI modelling is required, or `w` is comparable to `h` (fringing can
  double the result)
- **Example:** `w = 0.2 mm`, `L = 50 mm`, `h = 0.2 mm`, `εr = 4.2`
  → `w·L = 1.0e−5 m²`; `C = 8.854e−12 × 4.2 × 1.0e−5 / 2.0e−4 = **1.86 pF**`
  → a field solver or PAR-002 gives ~6 pF for the same trace, because fringing dominates at `w/h = 1`.
  Use PAR-002 when you know `Z0`.
- **Source:** `[Bogatin]` Ch. 5 (UNVERIFIED)

---

### FORMULA PAR-004: Via inductance
- **Formula:** `L ≈ 5.08 · h · [ ln(4·h/d) + 1 ]`
- **Variables:** `h` = via length (board thickness for a through via), `d` = drill diameter
- **Units:** `h`, `d` in **inches** → `L` in nH (for mm, use `L ≈ 0.2·h·[ln(4h/d)+1]`)
- **Assumptions:** isolated via, no nearby return via; a via with a close return via has roughly half
  the loop inductance
- **Use when:** estimating the discontinuity of a layer change
- **Do not use when:** the via is in a dense field with ground vias (use the loop inductance instead),
  or it is a microvia (much shorter, much less)
- **Example:** `h = 0.062 in`, `d = 0.010 in`
  → `4h/d = 24.8`; `ln = 3.211`; `+1 = 4.211`; `5.08 × 0.062 × 4.211 = **1.33 nH**`
- **Source:** `[Johnson]` Ch. 5 (UNVERIFIED)

---

### FORMULA PAR-005: Via capacitance
- **Formula:** `C ≈ 1.41 · εr · T · D1 / (D2 − D1)`
- **Variables:** `T` = board thickness, `D1` = pad diameter, `D2` = antipad diameter, `εr` = permittivity
- **Units:** `T`, `D1`, `D2` in **inches** → `C` in pF
- **Assumptions:** cylindrical via, coaxial antipad, homogeneous dielectric
- **Use when:** estimating the capacitive part of a via discontinuity
- **Do not use when:** the antipad is non-circular or the via is in a plane with a large void
- **Example:** `εr = 4.2`, `T = 0.062 in`, `D1 = 0.020 in`, `D2 = 0.030 in`
  → `1.41 × 4.2 × 0.062 × 0.020 / 0.010 = **0.73 pF**`
- **Source:** `[Johnson]` Ch. 5 (UNVERIFIED)

---

### FORMULA PAR-006: Loop inductance of a signal and its return
- **Formula:** `L_loop ≈ Z0 · tpd` (for a TEM line), or `L_loop ≈ μ0 · h · ℓ / w` for a wide return
  path of width `w` at height `h` over length `ℓ`
- **Variables:** `Z0` = line impedance, `tpd` = delay per length, or `h`, `ℓ`, `w` for the geometry
- **Units:** SI; `μ0 = 4π×10⁻⁷ H/m`
- **Assumptions:** the return is directly under the signal; the loop is long compared with `h`
- **Use when:** estimating the inductance that produces ground bounce or the `L·di/dt` of a switching
  loop
- **Do not use when:** the return path is not defined (then the number is meaningless)
- **Example:** `Z0 = 50 Ω`, `tpd = 150 ps/in`, length 1 in
  → `L = 50 × 150e−12 = 7.5 nH` for 1 inch. At `di/dt = 100 mA/ns`, `V = 7.5e−9 × 1e8 = **0.75 V**`
- **Source:** `[Bogatin]` Ch. 10 (UNVERIFIED)

---

### FORMULA PAR-007: Plane-cavity resonant frequency
- **Formula:** `f_mn = (c / (2·√εr)) · √( (m/a)² + (n/b)² )`
- **Variables:** `a`, `b` = plane dimensions, `m`, `n` = mode integers (1,1 is the lowest), `εr` =
  dielectric permittivity, `c` = 3e8 m/s
- **Units:** `a`, `b` in m → `f` in Hz
- **Assumptions:** rectangular cavity bounded by two solid planes, open or short edges per the real
  board (edge termination shifts the frequency)
- **Use when:** predicting where a plane pair will resonate and radiate, and where stitching or
  damping is needed
- **Do not use when:** the planes are heavily perforated or the board is not rectangular
- **Example:** `a = b = 100 mm`, `εr = 4.2`, `m = n = 1`
  → `c/(2√4.2) = 7.32e7`; `√(100 + 100) = 14.14` → `f = **1.03 GHz**`
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED)

---

### FORMULA PAR-008: Skin depth
- **Formula:** `δ = √( ρ / (π · f · μ) )`
- **Variables:** `ρ` = resistivity (copper 1.72e−8 Ω·m at 20 °C), `f` = frequency, `μ = μ0·μr`
  (copper `μr ≈ 1`)
- **Units:** `δ` in m; `f` in Hz
- **Assumptions:** good conductor, `δ` ≪ conductor thickness
- **Use when:** deciding whether copper thickness matters at a frequency, and estimating AC resistance
- **Do not use when:** `f` is so low that `δ` exceeds the copper thickness (then DC resistance applies)
- **Example:** copper at 10 MHz
  → `π·f·μ = π × 1e7 × 1.2566e−6 = 39.48`; `ρ/that = 4.36e−10`; `δ = **20.9 µm**`
  → at 1 MHz, 66 µm; at 100 MHz, 6.6 µm. 1 oz copper is 35 µm, so skin effect matters above ~3 MHz.
- **Source:** `[Bogatin]` Ch. 7 (UNVERIFIED); `[Johnson]` Ch. 2

---

## Sanity ranges

| Quantity | Typical value | If you compute… |
|---|---|---|
| Plane-pair C | 100–1000 pF/in² | > 10 nF/in² → check units |
| Trace C (50 Ω) | 2.5–4 pF/in | < 0.5 or > 10 pF/in → check units |
| Trace L (50 Ω) | 6–9 nH/in | outside → check units |
| Via L (through, 1.6 mm) | 1–1.5 nH | > 3 nH → check `h` units |
| Via C | 0.3–0.8 pF | > 2 pF → check antipad |
| Plane resonance (100 mm) | 0.7–1.2 GHz | outside → check `εr` |

## Related

`references/parasitics-and-impedance.md` · `calculators/via-inductance.md` ·
`calculators/trace-capacitance.md` · `examples/parasitic-estimates.md`
