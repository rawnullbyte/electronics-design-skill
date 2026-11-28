# Calculator — insertion loss budget

**Purpose:** sum every loss term at the link's Nyquist and compare with the protocol's channel limit,
with temperature margin.

**Formulas:** LOSS-001..004, LOSS-003

**Inputs**

| name | meaning | unit |
|---|---|---|
| `L_in` | trace length | in |
| `a_c` | conductor loss | dB/in |
| `a_d` | dielectric loss | dB/in |
| `n_via` | via count | — |
| `a_via` | loss per via | dB |
| `a_conn` | connector loss (total both ends) | dB |
| `a_cap` | AC coupling caps (total) | dB |
| `a_cable` | cable/backplane | dB |
| `limit` | spec channel limit at Nyquist | dB |
| `T_factor` | loss multiplier at max temperature (e.g. 1.15) | — |

**Outputs:** total at 25 °C, total at temperature, margin, and pass/fail.

**Assumptions:** additive in dB; terms from measurement, vendor model, or LOSS-001/002.

**Python**

```python
def loss_budget(L_in, a_c, a_d, n_via, a_via, a_conn, a_cap, a_cable,
                limit, T_factor=1.15):
    pcb = L_in * (a_c + a_d)
    total = pcb + n_via * a_via + a_conn + a_cap + a_cable
    total_hot = total * T_factor
    margin = limit - total_hot
    return dict(pcb=pcb, total=total, total_hot=total_hot,
                margin=margin, pass_=margin >= 0.2 * limit,
                margin_pct=100 * margin / limit)

if __name__ == "__main__":
    r = loss_budget(L_in=24, a_c=0.35, a_d=0.44, n_via=4, a_via=0.3,
                    a_conn=1.0, a_cap=0.3, a_cable=0.0, limit=22)
    for k, v in r.items():
        print(f"{k:11s} {v:.2f}" if isinstance(v, float) else f"{k:11s} {v}")
```

**Worked example:** 24 in, `0.35 + 0.44 dB/in` (standard FR4 at 8 GHz), 4 vias at 0.3 dB, 1 dB
connectors, 0.3 dB caps, limit 22 dB (PCIe Gen3), `T_factor = 1.15`
→ PCB `19.0 dB` → total `**21.5 dB**` → hot `**24.7 dB**` → margin `**−2.7 dB**` → fails.
Switching the high-speed layers to low-loss (`a_d = 0.18`) gives PCB `12.7 dB`, total `15.2 dB`, hot
`17.5 dB` → margin `+4.5 dB (20 %)` → passes. The material is the lever, not the length.

**Sanity check:** if the computed PCB loss is below 0.1 dB/in at 5 GHz, the material is unrealistically
good. If above 2 dB/in, the trace is too narrow.

**Related:** `formulas/insertion-loss-and-jitter.md` · `references/high-speed-serial.md` (SER-103) ·
`checklists/serdes-review.md`
