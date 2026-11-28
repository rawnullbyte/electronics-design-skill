# Calculator — length matching and skew

**Purpose:** convert a protocol's skew limit into a layout tolerance, and convert a routed length
difference back into skew.

**Formulas:** LOSS-008

**Inputs**

| name | meaning | unit |
|---|---|---|
| `t_skew` | allowed skew | ps |
| `er_eff` | effective dielectric constant | — |
| `L1`, `L2` | two routed lengths (optional) | mm |

**Outputs:** `v` (mm/ps), `ΔL_max` (mm and mil), and the skew for `L1`/`L2` if given.

**Assumptions:** same layer and `er_eff`; `tpd = 1/v`.

**Python**

```python
C0 = 0.299792458  # mm/ps (speed of light in vacuum)

def length_match(t_skew_ps, er_eff=4.0, L1=None, L2=None):
    v = C0 / (er_eff ** 0.5)          # mm/ps
    dL = t_skew_ps * v                # mm
    out = dict(v_mm_per_ps=v, dL_max_mm=dL, dL_max_mil=dL / 0.0254)
    if L1 is not None and L2 is not None:
        out["skew_ps"] = abs(L1 - L2) / v
    return out

if __name__ == "__main__":
    print(length_match(5, 4.0, L1=52.0, L2=50.0))
    print(length_match(50, 4.0))
```

**Worked example:** `t_skew = 5 ps`, `er = 4`, `L1 = 52 mm`, `L2 = 50 mm`
→ `v = **0.150 mm/ps**`
→ `ΔL_max = **0.75 mm (30 mil)**`
→ routed skew `2 / 0.150 = **13.3 ps**` — fails a 5 ps budget; add 1.25 mm to the short leg.
For a 50 ps budget, `ΔL_max = 7.5 mm (0.30 in)`.

**Sanity check:** FR4 gives ~0.15 mm/ps (6.7 ps/in) for microstrip and ~0.17 mm/ps for stripline.
If your `v` is outside 0.13–0.18 mm/ps, `er_eff` is wrong.

**Related:** `formulas/insertion-loss-and-jitter.md` (LOSS-008) ·
`references/high-speed-serial.md` (SER-109) · `references/domain-blocks/ddr.md` (DDR-103)
