# Calculator — microstrip Z0

**Purpose:** characteristic impedance of a surface microstrip, plus the effective permittivity and
propagation delay that follow from it.

**Formula:** `Z0 = 87/√(εr+1.41) · ln(5.98h/(0.8w+t))` — FORMULA IMP-001
`εeff = (εr+1)/2 + (εr−1)/2 · (1+12h/w)^−0.5` — FORMULA IMP-005

**Inputs**

| name | meaning | unit | typical |
|---|---|---|---|
| `w` | trace width | mil or mm | 5–20 mil |
| `h` | dielectric height to reference plane | same unit as `w` | 3–10 mil |
| `t` | copper thickness | same unit | 1.4 mil (1 oz) |
| `er` | relative permittivity | — | 4.2 (FR4) |

**Outputs:** `Z0` (Ω), `εeff` (−), `tpd` (ps/in and ps/mm)

**Assumptions:** 0.1 ≤ `w/h` ≤ 2.0; 1 < `εr` < 15; `t` ≪ `h`; solid reference; mask ignored.

**Python**

```python
import math

def microstrip_z0(w, h, t, er):
    """w, h, t in the same unit (mil or mm). Returns (Z0_ohm, eps_eff, tpd_ps_per_in, tpd_ps_per_mm)."""
    if not (0.1 <= w/h <= 2.0):
        raise ValueError(f"w/h = {w/h:.2f} outside 0.1-2.0; use a field solver")
    if not (1.0 < er < 15.0):
        raise ValueError(f"er = {er} outside 1-15")
    z0 = 87.0 / math.sqrt(er + 1.41) * math.log(5.98*h / (0.8*w + t))
    eps_eff = (er + 1)/2 + (er - 1)/2 * (1 + 12*h/w)**-0.5
    tpd_in = 84.7 * math.sqrt(eps_eff)      # ps/inch
    tpd_mm = 3.33 * math.sqrt(eps_eff)      # ps/mm
    return z0, eps_eff, tpd_in, tpd_mm

if __name__ == "__main__":
    z0, e, ti, tm = microstrip_z0(w=12, h=8, t=1.4, er=4.2)
    print(f"Z0 = {z0:.1f} ohm, eps_eff = {e:.3f}, tpd = {ti:.1f} ps/in ({tm:.2f} ps/mm)")
```

**Worked example:** `w = 12 mil`, `h = 8 mil`, `t = 1.4 mil`, `εr = 4.2`
→ `Z0 = **54.0 Ω**`, `εeff = **3.13**`, `tpd = **149.9 ps/in** (5.90 ps/mm)`.

**Sanity check:** for FR4, `Z0` between 40 and 80 Ω for `w/h` between 0.5 and 2. If you get `Z0 > 120`
or `< 25`, check that `h` and `w` are in the same unit.

**Iterating for a target:** `Z0` falls roughly as `1/w` for `w/h` in the 0.5–2 range. To go from 54 Ω
to 50 Ω, widen by ~8 %. Bisect on `w`:

```python
def width_for(z_target, h, t, er, w_lo=1, w_hi=200):
    for _ in range(60):
        w = (w_lo + w_hi) / 2
        z, *_ = microstrip_z0(w, h, t, er)
        if z > z_target: w_lo = w
        else: w_hi = w
    return (w_lo + w_hi) / 2
```

**Related:** `formulas/impedance.md` · `calculators/differential-impedance.md` ·
`examples/impedance-calculations.md`
