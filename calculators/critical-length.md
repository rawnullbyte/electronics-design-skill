# Calculator — critical length

**Purpose:** decide whether a net is a transmission line, and produce the number to cite. Implements
all three criteria so the disagreement is visible rather than hidden.

**Formulas:** FORMULA TL-001 (1/6), TL-002 (1/3), TL-003 (round trip), TL-004 (`tpd`)

**Inputs**

| name | meaning | unit |
|---|---|---|
| `tr` | 10–90 % rise time of the driver at the load | ps |
| `er_eff` | effective permittivity | — |
| `tpd` | delay per length (optional; overrides `er_eff`) | ps/in or ps/mm |

**Outputs:** `v` (in/ns), `tpd` (ps/in), `Lcrit` for each criterion (in and mm), and the verdict.

**Assumptions:** point-to-point; a linear edge; the load is high impedance.

**Python**

```python
import math

def tpd_ps_per_in(er_eff):
    return 84.7 * math.sqrt(er_eff)

def critical_lengths(tr_ps, er_eff=None, tpd=None, unit="in"):
    if tpd is None:
        tpd = tpd_ps_per_in(er_eff)          # ps/in
    v_in_per_ns = 1000.0 / tpd               # in/ns
    l_16 = tr_ps * v_in_per_ns / 6.0
    l_13 = tr_ps * v_in_per_ns / 3.0
    l_rt = tr_ps / (2.0 * tpd)
    return dict(v_in_per_ns=v_in_per_ns, tpd=tpd,
                Lcrit_1_6=l_16, Lcrit_1_3=l_13, Lcrit_roundtrip=l_rt)

if __name__ == "__main__":
    r = critical_lengths(tr_ps=1000, er_eff=4.0)
    for k, v in r.items():
        print(f"{k:16s} {v:.3f}")
```

**Worked example:** `tr = 1 ns`, FR4 `εeff = 4`
→ `tpd = 169.4 ps/in`; `v = 5.90 in/ns`
→ 1/6 rule: `**0.98 in**`; 1/3 rule: `**1.97 in**`; round trip: `**2.95 in**`

For `tr = 200 ps`: `0.20 in`, `0.39 in`, `0.59 in`.

**Verdict logic**

```python
def is_transmission_line(length_in, tr_ps, er_eff, policy="1/6"):
    l = critical_lengths(tr_ps, er_eff)
    key = {"1/6": "Lcrit_1_6", "1/3": "Lcrit_1_3", "rt": "Lcrit_roundtrip"}[policy]
    return length_in > l[key]
```

**Sanity check:** in FR4, a 1 ns edge gives ~1 in for the strict rule. If you compute 10 in for 1 ns,
you used `v` in m/s with length in inches. If you compute 0.1 in, you used the round-trip formula
backwards.

**Which criterion to cite:** state the policy. `1/6` is the safe default when you cannot simulate;
`1/3` is common industry practice; round-trip explains the physics and sizes stubs. See the conflict
table in `formulas/transmission-line-thresholds.md`.

**Related:** `formulas/transmission-line-thresholds.md` · `references/transmission-lines.md` ·
`examples/high-speed-route-example.md`
