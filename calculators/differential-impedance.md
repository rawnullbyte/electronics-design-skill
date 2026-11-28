# Calculator — differential impedance

**Purpose:** differential impedance of an edge-coupled pair, on a surface (microstrip) or between
planes (stripline), from the single-ended impedance and the geometry.

**Formulas:**
- microstrip: `Zdiff = 2·Z0·(1 − 0.48·e^(−0.96·s/h))` — FORMULA IMP-003
- stripline: `Zdiff = 2·Z0·(1 − 0.347·e^(−2.9·s/b))` — FORMULA IMP-004

where `Z0` is the single-ended impedance of one trace, computed with
`calculators/microstrip-z0.md` or `calculators/stripline-z0.md`.

**Inputs**

| name | meaning | unit |
|---|---|---|
| `w` | single trace width | mil or mm |
| `s` | edge-to-edge gap between traces | same unit |
| `h` | dielectric height (microstrip) or `b` (stripline) | same unit |
| `t` | copper thickness | same unit |
| `er` | permittivity | — |

**Outputs:** `Z0` (single-ended, Ω), `Zdiff` (Ω), `Zodd = Zdiff/2` (Ω)

**Assumptions:** both traces over the same solid reference; 0.1 ≤ `w/h` ≤ 2; 0.1 ≤ `s/h` ≤ 2; no
adjacent aggressors.

**Python**

```python
import math
from math import log, sqrt

def _microstrip(w, h, t, er):
    return 87.0/sqrt(er + 1.41)*log(5.98*h/(0.8*w + t))

def _stripline(w, b, t, er):
    return 60.0/sqrt(er)*log(4*b/(0.67*math.pi*w*(0.8 + t/w)))

def diff_microstrip(w, s, h, t, er):
    if not (0.1 <= s/h <= 2.0):
        raise ValueError(f"s/h = {s/h:.2f} outside 0.1-2.0")
    z0 = _microstrip(w, h, t, er)
    zdiff = 2*z0*(1 - 0.48*math.exp(-0.96*s/h))
    return z0, zdiff, zdiff/2

def diff_stripline(w, s, b, t, er):
    if not (0.1 <= s/b <= 2.0):
        raise ValueError(f"s/b = {s/b:.2f} outside 0.1-2.0")
    z0 = _stripline(w, b, t, er)
    zdiff = 2*z0*(1 - 0.347*math.exp(-2.9*s/b))
    return z0, zdiff, zdiff/2

if __name__ == "__main__":
    print("microstrip:", tuple(round(x,1) for x in diff_microstrip(8, 6, 8, 1.4, 4.2)))
    print("stripline :", tuple(round(x,1) for x in diff_stripline(5, 8, 16, 1.4, 4.2)))
```

**Worked example (microstrip):** `w = 8 mil`, `s = 6 mil`, `h = 8 mil`, `t = 1.4 mil`, `εr = 4.2`
→ `Z0 = 66.6 Ω`; `s/h = 0.75`; `e^(−0.72) = 0.487`; `1 − 0.234 = 0.766`
→ `Zdiff = 2 × 66.6 × 0.766 = **102.1 Ω**` → `Zodd = 51.0 Ω`

**Worked example (stripline):** `w = 5 mil`, `s = 8 mil`, `b = 16 mil`, `t = 1.4 mil`, `εr = 4.2`
→ `Z0 = 50.6 Ω`; `s/b = 0.5`; `e^(−1.45) = 0.2346`; `1 − 0.0814 = 0.9186`
→ `Zdiff = **93.0 Ω**` → `Zodd = 46.5 Ω`

**Sanity check:** `Zdiff` must lie between `Z0` and `2·Z0`. If `Zdiff > 2·Z0` or `< Z0`, the sign of
the exponent or the `s/h` ratio is wrong. For 100 Ω differential on FR4, expect `w ≈ 5–7 mil` and
`s ≈ 5–8 mil` on a 6–8 mil dielectric.

**Important:** for 100 Ω differential, the single-ended lines are **not** 50 Ω; they are typically
55–60 Ω. Designing each leg as 50 Ω and hoping for 100 Ω differential is the most common pair error.

**Related:** `formulas/impedance.md` · `references/transmission-lines.md` ·
`references/domain-blocks/usb.md` · `references/domain-blocks/ethernet.md`
