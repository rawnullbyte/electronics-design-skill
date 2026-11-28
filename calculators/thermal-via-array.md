# Calculator — thermal via array

**Purpose:** from the via geometry and count, estimate the array's thermal resistance and the junction
temperature it supports.

**Formulas:** THM-003 (via resistance), THM-001 (`Tj`)

**Inputs**

| name | meaning | unit |
|---|---|---|
| `n` | number of vias | — |
| `d` | drill diameter | mm |
| `t_plating` | plating thickness | µm |
| `L` | board thickness | mm |
| `P` | dissipated power | W |
| `Ta` | ambient | °C |
| `Rθ_other` | package + interface + spreading resistance | °C/W |

**Outputs:** `R_via`, `R_array`, `Rθ_ja`, `Tj`.

**Assumptions:** vias are copper tubes in parallel; the pad spreads heat into them uniformly; no
convection inside the barrel.

**Python**

```python
import math

K_CU = 385.0  # W/(m·K)

def thermal_vias(n, d_mm, t_plating_um, L_mm, P, Ta, R_other=10.0):
    d = d_mm * 1e-3
    t = t_plating_um * 1e-6
    L = L_mm * 1e-3
    A = math.pi * d * t              # thin-wall barrel
    R_via = L / (K_CU * A)
    R_array = R_via / n
    R_ja = R_array + R_other
    Tj = Ta + P * R_ja
    return dict(R_via=R_via, R_array=R_array, R_ja=R_ja, Tj=Tj)

if __name__ == "__main__":
    r = thermal_vias(n=9, d_mm=0.3, t_plating_um=25, L_mm=1.6,
                     P=2.0, Ta=55, R_other=10)
    for k, v in r.items():
        print(f"{k:9s} {v:.2f}")
```

**Worked example:** 9 vias, `d = 0.3 mm`, 25 µm plating, 1.6 mm board, `P = 2 W`, `Ta = 55 °C`,
`R_other = 10 °C/W`
→ `R_via = **176 K/W**` each → `R_array = **19.6 K/W**` → `Rθ_ja = **29.6 K/W**` → `Tj = **114 °C**`.
With 4 vias the array is 44 K/W and `Tj = 163 °C` — over a 150 °C limit.

**Sanity check:** a single 0.3 mm via is ~150–200 K/W. Nine vias should be ~20 K/W. If you compute
< 5 K/W for a small array, the plating thickness or the count is wrong.

**Related:** `formulas/thermal.md` · `references/thermal-and-reliability.md` (THM-103) ·
`checklists/architecture-review.md`
