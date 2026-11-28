# Calculator — stripline Z0

**Purpose:** characteristic impedance of a symmetric stripline (trace centred between two reference
planes), and the delay that follows.

**Formula:** `Z0 = 60/√εr · ln(4b/(0.67πw(0.8 + t/w)))` — FORMULA IMP-002
`tpd = 84.7·√εr` ps/in (in stripline `εeff = εr`)

**Inputs**

| name | meaning | unit | typical |
|---|---|---|---|
| `w` | trace width | mil or mm | 4–12 mil |
| `b` | plane-to-plane dielectric thickness | same unit | 8–40 mil |
| `t` | copper thickness | same unit | 1.4 mil |
| `er` | permittivity | — | 4.2 |

**Outputs:** `Z0` (Ω), `tpd` (ps/in, ps/mm)

**Assumptions:** symmetric stripline; homogeneous dielectric; 0.1 ≤ `w/b` ≤ 2; solid planes.

**Python**

```python
import math

def stripline_z0(w, b, t, er):
    """w, b, t in the same unit. Returns (Z0_ohm, tpd_ps_per_in, tpd_ps_per_mm)."""
    if not (0.1 <= w/b <= 2.0):
        raise ValueError(f"w/b = {w/b:.2f} outside 0.1-2.0; use a field solver")
    z0 = 60.0 / math.sqrt(er) * math.log(4*b / (0.67*math.pi*w*(0.8 + t/w)))
    tpd_in = 84.7 * math.sqrt(er)
    tpd_mm = 3.33 * math.sqrt(er)
    return z0, tpd_in, tpd_mm

if __name__ == "__main__":
    z0, ti, tm = stripline_z0(w=6, b=16, t=1.4, er=4.2)
    print(f"Z0 = {z0:.1f} ohm, tpd = {ti:.1f} ps/in ({tm:.2f} ps/mm)")
```

**Worked example:** `w = 6 mil`, `b = 16 mil`, `t = 1.4 mil`, `εr = 4.2`
→ `Z0 = **46.6 Ω**`, `tpd = **173.6 ps/in** (6.83 ps/mm)`.

**Sanity check:** stripline is always slower than microstrip on the same laminate (`εeff = εr` vs
`εeff < εr`). If your stripline delay is *lower* than the microstrip delay, you swapped the formulas.

**Note on `b`:** `b` is the **total** dielectric between the two planes, not the distance from the
trace to one plane. In a symmetric stackup with 8 mil above and 8 mil below, `b = 16 mil`.

**Related:** `formulas/impedance.md` · `calculators/differential-impedance.md`
