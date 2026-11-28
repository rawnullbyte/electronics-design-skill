# Formulas — impedance

Closed-form characteristic impedance. All are approximations with stated validity ranges; outside
those ranges use a 2D field solver or the fab's calculator.

Units: lengths in the unit named in each formula; keep `w`, `h`, `t`, `b`, `s` in the **same** unit.

---

### FORMULA IMP-001: Microstrip characteristic impedance (IPC-2141)
- **Formula:** `Z0 = (87 / √(εr + 1.41)) · ln( 5.98·h / (0.8·w + t) )`
- **Variables:** `w` = trace width, `h` = dielectric height to the reference plane, `t` = copper
  thickness, `εr` = relative permittivity of the dielectric
- **Units:** `w`, `h`, `t` in the same unit (mil or mm); `Z0` in Ω
- **Assumptions:** 0.1 ≤ `w/h` ≤ 2.0; 1 < `εr` < 15; `t` ≪ `h`; a single solid reference plane;
  solder mask ignored
- **Use when:** first-pass width selection, sanity-checking a fab calculator, any 50 Ω digital net
- **Do not use when:** `w/h` outside 0.1–2.0, `εr` > 15, the trace is over a split or a mesh, or the
  target tolerance is tighter than ±10 % (use a field solver)
- **Example:** `εr = 4.2`, `h = 8 mil`, `w = 12 mil`, `t = 1.4 mil`
  → `87/√5.61 = 36.73`; `5.98·8/(0.8·12 + 1.4) = 47.84/11.0 = 4.349`; `ln = 1.470`
  → `Z0 = 36.73 × 1.470 = **54.0 Ω**`
- **Source:** IPC-2141; `[Bogatin]` Ch. 5 (UNVERIFIED)

---

### FORMULA IMP-002: Stripline characteristic impedance (IPC-2141)
- **Formula:** `Z0 = (60 / √εr) · ln( 4·b / (0.67·π·w·(0.8 + t/w)) )`
- **Variables:** `b` = total dielectric thickness between the two reference planes (the trace sits at
  the centre), `w` = trace width, `t` = copper thickness, `εr` = permittivity
- **Units:** `b`, `w`, `t` in the same unit; `Z0` in Ω
- **Assumptions:** symmetric stripline (trace centred); `w/b` between 0.1 and 2; homogeneous dielectric
- **Use when:** inner-layer routing with planes above and below; EMI-sensitive nets
- **Do not use when:** the trace is off-centre (use an offset-stripline formula or a solver), or the
  dielectric is a mix of core and prepreg with different `εr`
- **Example:** `εr = 4.2`, `b = 16 mil`, `w = 6 mil`, `t = 1.4 mil`
  → `60/√4.2 = 29.28`; `4·16/(0.67·π·6·(0.8 + 1.4/6)) = 64/13.05 = 4.904`; `ln = 1.590`
  → `Z0 = 29.28 × 1.590 = **46.6 Ω**`
- **Source:** IPC-2141; `[Bogatin]` Ch. 5 (UNVERIFIED)

---

### FORMULA IMP-003: Differential microstrip impedance (IPC-2141)
- **Formula:** `Zdiff = 2·Z0·( 1 − 0.48·e^(−0.96·s/h) )`
- **Variables:** `Z0` = single-ended microstrip impedance of one trace (FORMULA IMP-001),
  `s` = edge-to-edge gap between the two traces, `h` = dielectric height
- **Units:** `s`, `h` in the same unit; `Zdiff` in Ω
- **Assumptions:** 0.1 ≤ `w/h` ≤ 2.0; 0.1 ≤ `s/h` ≤ 2.0; both traces over the same solid reference;
  no adjacent aggressors
- **Use when:** USB, Ethernet, LVDS, any coupled pair on an outer layer
- **Do not use when:** `s/h` > 2 (the pair is effectively uncoupled, so `Zdiff ≈ 2·Z0`), or one leg
  is over a different reference
- **Example:** `Z0 = 54.0 Ω`, `s = 8 mil`, `h = 8 mil` → `s/h = 1`
  → `e^(−0.96) = 0.383`; `0.48 × 0.383 = 0.184`; `1 − 0.184 = 0.816`
  → `Zdiff = 2 × 54.0 × 0.816 = **88.2 Ω**`
- **Source:** IPC-2141; `[Bogatin]` Ch. 12 (UNVERIFIED)

---

### FORMULA IMP-004: Differential stripline impedance (IPC-2141)
- **Formula:** `Zdiff = 2·Z0·( 1 − 0.347·e^(−2.9·s/b) )`
- **Variables:** `Z0` = single-ended stripline impedance (FORMULA IMP-002), `s` = edge-to-edge gap,
  `b` = plane-to-plane dielectric thickness
- **Units:** `s`, `b` in the same unit; `Zdiff` in Ω
- **Assumptions:** symmetric stripline; 0.1 ≤ `s/b` ≤ 2; homogeneous dielectric
- **Use when:** inner-layer differential routing
- **Do not use when:** the pair is routed on two different layers, or the reference planes are not
  solid
- **Example:** `Z0 = 46.6 Ω`, `s = 8 mil`, `b = 16 mil` → `s/b = 0.5`
  → `e^(−1.45) = 0.2346`; `0.347 × 0.2346 = 0.0814`; `1 − 0.0814 = 0.9186`
  → `Zdiff = 2 × 46.6 × 0.9186 = **85.6 Ω**`
- **Source:** IPC-2141; `[Bogatin]` Ch. 12 (UNVERIFIED)

---

### FORMULA IMP-005: Microstrip effective permittivity
- **Formula:** `εeff = (εr + 1)/2 + ((εr − 1)/2) · (1 + 12·h/w)^(−0.5)`
- **Variables:** `εr` = substrate permittivity, `h` = dielectric height, `w` = trace width
- **Units:** `h`, `w` in the same unit; `εeff` dimensionless
- **Assumptions:** microstrip with air above; ignores copper thickness and solder mask; `w/h` ≥ 0.1
- **Use when:** computing propagation delay, wavelength, or the `tpd` term in critical length
- **Do not use when:** the trace is covered by a thick solder mask or a conformal coat (both raise
  `εeff`), or the structure is stripline (there `εeff = εr`)
- **Example:** `εr = 4.2`, `h = 8 mil`, `w = 12 mil` → `12·8/12 = 8`
  → `(9)^(−0.5) = 0.333`; `1.6 × 0.333 = 0.533`; `2.6 + 0.533 = **3.13**`
  → `tpd = 84.7 × √3.13 = 149.9 ps/in`
- **Source:** Hammerstad; `[Bogatin]` Ch. 5 (UNVERIFIED)

---

### FORMULA IMP-006: Impedance and delay from L and C per unit length
- **Formula:** `Z0 = √(L/C)` and `tpd = √(L·C)`
- **Variables:** `L` = inductance per unit length, `C` = capacitance per unit length
- **Units:** `L` in H/m (or nH/in), `C` in F/m (or pF/in), `Z0` in Ω, `tpd` in s/m (or ps/in)
- **Assumptions:** TEM or quasi-TEM propagation; lossless line
- **Use when:** cross-checking a stackup, deriving one quantity from the other, sanity-checking a
  field solver
- **Do not use when:** the line is lossy enough that `Z0` varies with frequency, or the mode is not
  TEM (e.g. a waveguide above its cutoff)
- **Example:** `L = 8.1 nH/in`, `C = 2.78 pF/in`
  → `Z0 = √(8.1e−9/2.78e−12) = √2914 = **54.0 Ω**`
  → `tpd = √(8.1e−9 × 2.78e−12) = 1.50e−10 s/in = **150 ps/in**`
- **Source:** `[Bogatin]` Ch. 4 (UNVERIFIED); `[Johnson]` Ch. 4

---

### FORMULA IMP-007: Differential pair common-mode (even) impedance
- **Formula:** `Zeven = 2·Z0_odd_uncoupled · (1 + k·e^(−m·s/h))` is **not** reliable in closed form;
  use the relation `Zcommon = Zeven/2` and obtain `Zeven` from a solver or the fab calculator.
- **Variables:** `Zeven` = impedance of one line to ground with both lines driven in phase,
  `Zcommon` = impedance seen by the common-mode signal
- **Units:** Ω
- **Assumptions:** symmetric pair, solid reference
- **Use when:** estimating common-mode termination, or reasoning about mode conversion
- **Do not use when:** you need a number accurate to better than 20 % — no simple closed form is
  trustworthy here
- **Example:** for a 100 Ω differential pair, `Z0` is typically 55–60 Ω and `Zeven` is typically
  100–110 Ω per line, so `Zcommon ≈ 50–55 Ω`. Use a solver for the real value.
- **Source:** `[Bogatin]` Ch. 12 (UNVERIFIED) — **no closed-form formula given in the source; do not
  invent one**

---

### FORMULA IMP-008: Coplanar waveguide with ground (CPWG) — approximate
- **Formula:** no single closed form is accurate enough to publish here. Use the fab calculator or a
  2D solver.
- **Variables:** `w` = trace width, `s` = gap to coplanar ground, `h` = substrate height, `t` = copper
  thickness, `εr`
- **Units:** same unit for lengths
- **Assumptions:** dense stitching between top ground and bottom reference; otherwise the structure
  is not CPWG
- **Use when:** RF, where the top ground is stitched
- **Do not use when:** stitching is sparse — then treat it as microstrip with a floating top ground,
  which is worse than either
- **Example:** a 50 Ω CPWG on 0.2 mm FR4 typically needs `w ≈ 0.35 mm`, `s ≈ 0.25 mm`; verify with the
  fab's calculator before committing.
- **Source:** `[Bogatin]` Ch. 5 (UNVERIFIED) — **deliberately not given as a formula; use a solver**

---

## Validity summary

| Formula | Valid `w/h` | Valid `εr` | Typical error |
|---|---|---|---|
| IMP-001 microstrip | 0.1–2.0 | 1–15 | ±10 % |
| IMP-002 stripline | 0.1–2.0 | 1–15 | ±10 % |
| IMP-003 diff microstrip | 0.1–2.0, `s/h` 0.1–2 | 1–15 | ±10–15 % |
| IMP-004 diff stripline | 0.1–2.0, `s/b` 0.1–2 | 1–15 | ±10–15 % |
| IMP-005 εeff | ≥ 0.1 | 1–15 | ±5 % |

## Related

`calculators/microstrip-z0.md` · `calculators/stripline-z0.md` ·
`calculators/differential-impedance.md` · `examples/impedance-calculations.md` ·
`references/parasitics-and-impedance.md`
