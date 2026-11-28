# Calculator — stackup impedance tolerance

**Purpose:** from nominal geometry and process tolerances, produce the worst-case `Z0` range and decide
whether the stack can meet the spec.

**Formulas:** STK-001 (thickness), STK-002 (width), STK-003 (`Dk`), STK-004 (copper), STK-005
(combination)

**Inputs**

| name | meaning | unit |
|---|---|---|
| `Z0` | nominal impedance | Ω |
| `h_tol` | dielectric thickness tolerance (fraction) | — |
| `w_tol` | trace width tolerance (fraction) | — |
| `dk_tol` | `Dk` tolerance (fraction) | — |
| `t_tol` | copper thickness tolerance (fraction) | — |
| `S_h`, `S_w`, `S_t` | sensitivity coefficients | — |

**Outputs:** per-term `ΔZ0/Z0` (%), linear worst case, RSS, and pass/fail against the spec tolerance.

**Assumptions:** small perturbations; coefficients from the actual geometry (IMP-001/002).

**Python**

```python
import math

def z0_tolerance(Z0, h_tol, w_tol, dk_tol, t_tol,
                 S_h=0.9, S_w=0.8, S_t=0.6, spec=0.10):
    dz_h = S_h * h_tol
    dz_w = S_w * w_tol
    dz_dk = 0.5 * dk_tol / (4.2 + 1.41) * 4.2   # normalized for Dk=4.2
    dz_t = S_t * t_tol
    linear = dz_h + dz_w + dz_dk + dz_t
    rss = math.sqrt(dz_h**2 + dz_w**2 + dz_dk**2 + dz_t**2)
    return dict(Z0=Z0, per_term_pct=[100*dz_h, 100*dz_w, 100*dz_dk, 100*dz_t],
                linear_pct=100*linear, rss_pct=100*rss,
                pass_linear=linear <= spec, pass_rss=rss <= spec,
                Z0_min=Z0*(1-linear), Z0_max=Z0*(1+linear))

if __name__ == "__main__":
    r = z0_tolerance(50, h_tol=0.10, w_tol=0.10, dk_tol=0.05, t_tol=0.10)
    for k, v in r.items():
        print(f"{k:14s} {v}")
```

**Worked example:** `Z0 = 50 Ω`, `h ±10 %`, `w ±10 %`, `Dk ±5 %`, `t ±10 %`
→ per-term: `h 9.0 %`, `w 8.0 %`, `Dk 1.9 %`, `t 6.0 %`
→ linear worst case `**24.9 %**` → `37.6–62.4 Ω`
→ RSS `**13.6 %**` → `43.2–56.8 Ω`
→ a ±10 % spec fails both; a ±15 % spec passes only on RSS. The fix is tighter thickness and etch, or
accept ±15 % and re-check the link.

**Sanity check:** a controlled-impedance stack should compute ≤ ±15 % worst case. If it computes
> ±25 %, either the tolerances are unrealistic or the stack is not controlled.

**Related:** `formulas/stackup-tolerance.md` · `references/stackup-and-materials.md` ·
`checklists/pre-fab-review.md`
