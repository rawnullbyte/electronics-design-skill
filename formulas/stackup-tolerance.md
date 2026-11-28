# Formulas — stackup and impedance tolerance

A nominal impedance is not a manufactured impedance. These formulas turn the process spread of etch,
dielectric thickness, `Dk`, and plating into a worst-case `Z0` range you can compare with the spec.

---

### FORMULA STK-001: Sensitivity of `Z0` to dielectric thickness
- **Formula:** `ΔZ0/Z0 ≈ +S_h · (Δh/h)`, with `S_h ≈ 0.8–0.9` for microstrip and `≈ 0.5–0.6` for
  stripline
- **Variables:** `h` = dielectric thickness to the reference plane, `S_h` = sensitivity coefficient
  (derive from IMP-001/002 for your geometry)
- **Units:** fractional (multiply by 100 for %)
- **Assumptions:** small changes; the trace width and `Dk` are held constant
- **Use when:** the fab's prepreg thickness has a tolerance (typically ±10 %)
- **Do not use when:** the change is large (> 20 %) or the geometry is near the formula's validity edge
- **Example:** microstrip, `h` tolerance ±10 %, `S_h = 0.9`
  → `ΔZ0/Z0 = ±9 %`. A 50 Ω design becomes 45.5–54.5 Ω from thickness alone.
- **Source:** derived from `formulas/impedance.md` (IMP-001); `[Bogatin]` Ch. 5 (UNVERIFIED)

### FORMULA STK-002: Sensitivity of `Z0` to trace width (etch)
- **Formula:** `ΔZ0/Z0 ≈ −S_w · (Δw/w)`, with `S_w ≈ 0.7–0.9` for microstrip and `≈ 0.5–0.7` for
  stripline
- **Variables:** `w` = trace width, `S_w` = sensitivity coefficient
- **Units:** fractional
- **Assumptions:** the etch removes copper from both sides; `Δw` is the total width change
- **Use when:** the fab's etch tolerance is known (typically ±0.025–0.05 mm, or ±10 % on a narrow trace)
- **Do not use when:** the trace is at the minimum feature size and the etch is a large fraction of `w`
- **Example:** `w = 0.2 mm`, etch `±0.02 mm` (±10 %), `S_w = 0.8`
  → `ΔZ0/Z0 = ∓8 %`. A 50 Ω design becomes 46–54 Ω.
- **Source:** derived from `formulas/impedance.md` (IMP-001); fab capability documents

### FORMULA STK-003: Sensitivity of `Z0` to dielectric constant
- **Formula:** `ΔZ0/Z0 ≈ −0.5 · ΔDk / (Dk + 1.41)` for microstrip (from `Z0 ∝ 1/√(Dk + 1.41)`)
- **Variables:** `Dk` = dielectric constant
- **Units:** fractional
- **Assumptions:** the formula's `Dk` dependence; the field is fully in the dielectric
- **Use when:** the laminate's `Dk` has a tolerance or varies with frequency and temperature
- **Do not use when:** the trace is CPW with significant air above (then the effective `Dk` changes less)
- **Example:** `Dk = 4.2 ± 0.2` (±4.8 %)
  → `ΔZ0/Z0 = −0.5 · 0.2 / 5.61 = **−1.8 %**`. `Dk` tolerance is usually the smallest term.
- **Source:** derived from `formulas/impedance.md` (IMP-001)

### FORMULA STK-004: Sensitivity to copper thickness and plating
- **Formula:** `ΔZ0/Z0 ≈ −S_t · (Δt/(0.8w + t))`, with `S_t ≈ 0.5–0.7`
- **Variables:** `t` = copper thickness (foil + plating)
- **Units:** fractional
- **Assumptions:** the trace is a rectangular bar; plating adds uniformly
- **Use when:** the copper weight or plating tolerance is significant relative to `w`
- **Do not use when:** `w ≫ t` (then the effect is negligible)
- **Example:** `w = 0.15 mm`, `t = 0.035 mm`, plating ±0.01 mm, `S_t = 0.6`
  → `Δt/(0.8w + t) = 0.01/0.155 = 6.5 %` → `ΔZ0/Z0 ≈ **−3.9 %**`.
- **Source:** derived from `formulas/impedance.md` (IMP-001)

### FORMULA STK-005: Worst-case impedance combination
- **Formula:** `ΔZ0/Z0|_wc = Σ |ΔZ0/Z0|_i` (linear worst case), or
  `√(Σ (ΔZ0/Z0)_i²)` (RSS, statistical)
- **Variables:** the terms from STK-001..004
- **Units:** fractional
- **Assumptions:** linear worst case assumes all terms hit their extremes in the same direction; RSS
  assumes independence
- **Use when:** comparing with the spec's ±10 % (or ±5 %) tolerance
- **Do not use when:** the terms are correlated (e.g. thickness and `Dk` from the same laminate lot)
- **Example:** `h ±9 %`, `w ∓8 %`, `Dk ∓1.8 %`, `t ∓3.9 %`
  → linear worst case `9 + 8 + 1.8 + 3.9 = **22.7 %**`
  → RSS `√(81 + 64 + 3.2 + 15.2) = **12.8 %**`
  A ±10 % spec is achievable only if the fab controls thickness and etch tightly; otherwise accept
  ±15 % and re-check the link budget.
- **Source:** engineering practice; fab capability documents

### FORMULA STK-006: Etch compensation
- **Formula:** `w_design = w_target + 2 · e`, with `e` = etch per side (typically 0.0125–0.025 mm)
- **Variables:** `w_target` = width from the impedance formula, `e` = etch allowance
- **Units:** mm
- **Assumptions:** the fab etches isotropically by `e` per side
- **Use when:** specifying the width in the fab notes or the EDA
- **Do not use when:** the fab applies its own compensation — ask, and use their convention
- **Example:** `w_target = 0.18 mm`, `e = 0.02 mm`
  → `w_design = **0.22 mm**`. Without compensation the finished trace is 0.14 mm and `Z0` is ~10 % high.
- **Source:** fab capability documents

---

## Sanity ranges

| Parameter | Typical process tolerance |
|---|---|
| Dielectric thickness | ±10 % |
| Trace width (etch) | ±0.025 mm, or ±10 % on < 0.15 mm |
| `Dk` | ±0.2 (±5 %) |
| Copper thickness | ±10 % |
| Finished `Z0` (controlled) | ±10 % standard, ±5 % premium |

If your computed worst case is > ±20 %, the stack is not a controlled-impedance stack; the fab will
either reject the spec or charge for tighter process.

## Related

`references/stackup-and-materials.md` (STK-106) · `formulas/impedance.md` ·
`calculators/stackup-tolerance.md` · `checklists/pre-fab-review.md`
