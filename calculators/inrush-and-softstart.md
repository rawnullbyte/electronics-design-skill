# Calculator — inrush and soft-start

**Purpose:** from the bulk capacitance and source impedance, compute the peak inrush, the energy, and
the soft-start ramp needed to stay inside the source and the FET's SOA.

**Formulas:** PWR-001 (inrush), PWR-002 (energy), PWR-004 (ramp)

**Inputs**

| name | meaning | unit |
|---|---|---|
| `V` | source voltage | V |
| `C` | bulk capacitance | µF |
| `R_total` | source + connector + trace + ESR | Ω |
| `I_source_limit` | source current limit (0 = none) | A |
| `I_load` | load current during ramp | A |
| `SOA_energy` | FET safe-operating energy at `V` (0 = skip) | mJ |

**Outputs:** `I_peak`, `E`, `t_ramp` for a chosen limit, and a pass/fail.

**Assumptions:** capacitor fully discharged; stiff source; constant-current soft-start.

**Python**

```python
def inrush(V, C_uF, R_total, I_source_limit=0.0, I_load=0.0, SOA_energy_mJ=0.0):
    C = C_uF * 1e-6
    I_peak = V / R_total
    E = 0.5 * C * V * V
    out = dict(I_peak=I_peak, E_mJ=E * 1e3)
    if I_source_limit:
        I_limit = I_source_limit - I_load
        out["t_ramp_ms"] = (C * V / I_limit) * 1e3 if I_limit > 0 else float("inf")
        out["source_ok"] = I_peak <= I_source_limit
    if SOA_energy_mJ:
        out["soa_ok"] = E * 1e3 <= SOA_energy_mJ
    return out

if __name__ == "__main__":
    print(inrush(V=12, C_uF=1000, R_total=0.1,
                 I_source_limit=2.0, I_load=1.0, SOA_energy_mJ=50))
```

**Worked example:** `V = 12 V`, `C = 1000 µF`, `R_total = 0.1 Ω`, source limit 2 A, load 1 A,
FET SOA 50 mJ
→ `I_peak = **120 A**` → source fails
→ `E = **72 mJ**` → FET SOA fails
→ with soft-start at `I_limit = 2 − 1 = 1 A`, `t_ramp = **12 ms**` — acceptable, but the FET must
survive the linear region for 12 ms; check its SOA at 12 V and 1 A.

**Sanity check:** without soft-start, inrush is 10–100× the steady current. If it is below 2×, the bulk
capacitor is too small for the load step.

**Related:** `formulas/power-and-inrush.md` · `references/power-architecture.md` (PWR-103) ·
`checklists/bringup-review.md`
