# Calculator — trace capacitance

**Purpose:** capacitance of a trace to its reference plane, two ways: a parallel-plate estimate (fast,
underestimates because it ignores fringing) and the exact TEM relation from impedance and delay
(accurate when `Z0` is known).

**Formulas:**
- parallel plate: `C = ε0·εr·w·L/h` — FORMULA PAR-003
- from the line: `C = tpd/Z0` — FORMULA PAR-002

**Inputs**

| name | meaning | unit |
|---|---|---|
| `w` | trace width | m (or mm, converted) |
| `L` | trace length | m |
| `h` | dielectric height | m |
| `er` | permittivity | — |
| `z0` (optional) | characteristic impedance | Ω |
| `tpd` (optional) | propagation delay | s/m |

**Outputs:** `C` in F, pF, and pF/in

**Assumptions:** parallel plate ignores fringing (valid for `w ≫ h`); the `tpd/Z0` form assumes a
TEM line.

**Python**

```python
EPS0 = 8.854e-12

def c_parallel_plate(w, L, h, er):
    """w, L, h in metres -> F."""
    return EPS0 * er * (w * L) / h

def c_from_line(z0, tpd):
    """z0 in ohm, tpd in s/m -> F/m."""
    return tpd / z0

if __name__ == "__main__":
    # 0.2 mm wide, 50 mm long, 0.2 mm dielectric, FR4
    c = c_parallel_plate(0.2e-3, 50e-3, 0.2e-3, 4.2)
    print(f"parallel plate: {c*1e12:.2f} pF")
    # same trace as a 50 ohm line: tpd = 150 ps/in = 5.9 ps/mm
    cpl = c_from_line(50, 5.9e-12/1e-3)   # F/m
    print(f"from line: {cpl*50e-3*1e12:.2f} pF over 50 mm")
```

**Worked example:** `w = 0.2 mm`, `L = 50 mm`, `h = 0.2 mm`, `εr = 4.2`
→ parallel plate: `C = **1.86 pF**`
→ as a 50 Ω line: `C = 5.9e−12/50 × 0.05 = **5.9 pF**`

The 3× difference is fringing, which dominates at `w/h = 1`. Use the line form whenever you know `Z0`;
use the parallel-plate form only for a lower bound.

**Sanity check:** a 50 Ω microstrip in FR4 is ~2.5–4 pF/in; a stripline is ~3–4 pF/in. If you get
< 1 pF/in or > 10 pF/in, check units (m vs mm) and whether you used `εr` instead of `εeff`.

**Related:** `formulas/parasitics.md` · `references/parasitics-and-impedance.md` ·
`examples/parasitic-estimates.md`
