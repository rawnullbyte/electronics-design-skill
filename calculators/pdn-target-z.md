# Calculator — PDN target impedance

**Purpose:** from a rail and a load step, produce the target impedance, the bulk capacitance, the
frequency band, and a first-pass capacitor count. This is the entry point to any PDN design.

**Formulas:** FORMULA PDN-001 (target Z), PDN-003 (bulk C), PDN-004 (SRF), PDN-007 (`f_max`),
PDN-008 (count)

**Inputs**

| name | meaning | unit |
|---|---|---|
| `V` | rail voltage | V |
| `ripple_pct` | allowed deviation, fractional (0.05 = 5 %) | — |
| `dI` | worst-case load step | A |
| `dt` | regulator response time | s |
| `tr` | load's current edge rise time | s |
| `C_each` | candidate capacitor value | F |
| `ESL_each` | candidate capacitor mounting inductance | H |

**Outputs:** `Ztarget` (Ω), `C_bulk` (F), `f_max` (Hz), `f_SRF` per cap (Hz), `n` (count)

**Assumptions:** the load step is the dominant disturbance; bulk carries the step during `dt`; each
capacitor is a series RLC.

**Python**

```python
import math

def pdn_design(V, ripple_pct, dI, dt, tr, C_each, ESL_each):
    z_target = V * ripple_pct / dI
    c_bulk   = dI * dt / (V * ripple_pct)
    f_max    = 0.35 / tr
    f_srf    = 1.0 / (2*math.pi*math.sqrt(ESL_each * C_each))
    n        = math.ceil(c_bulk / C_each)
    return dict(Ztarget=z_target, C_bulk=c_bulk, f_max=f_max,
                f_SRF=f_srf, n=n)

if __name__ == "__main__":
    r = pdn_design(V=1.0, ripple_pct=0.05, dI=10, dt=20e-6,
                   tr=100e-12, C_each=100e-6, ESL_each=2e-9)
    for k, v in r.items():
        print(f"{k:10s} {v:g}")
```

**Worked example:** `V = 1.0 V`, 5 %, `ΔI = 10 A`, `Δt = 20 µs`, `tr = 100 ps`, `C = 100 µF`,
`ESL = 2 nH`
→ `Ztarget = **5 mΩ**`
→ `C_bulk = 10 × 20e−6 / 0.05 = **4 mF (4000 µF)**` — note this is the *bulk* requirement; the
capacitor's ESR will usually bind first (see FORMULA PDN-003)
→ `f_max = **3.5 GHz**`
→ `f_SRF = 1/(2π√(2e−9 × 100e−6)) = **356 kHz**` for the bulk part; the ceramics must cover from
there up
→ `n = 40` bulk parts of 100 µF (or 4 × 1000 µF polymer)

**Sanity check:** a 1.0 V core at 10 A with 5 % ripple gives 5 mΩ. If you compute < 0.5 mΩ, the PCB
alone cannot meet it — the package/die must. If `f_max` is above ~1 GHz, the PCB's contribution is
limited and the package dominates.

**ESR warning:** `ΔV_esr = ΔI × ESR`. At 10 A and 10 mΩ that is 100 mV, already twice the 50 mV
budget. Check ESR before capacitance.

**Related:** `formulas/pdn-target-impedance.md` · `references/decoupling-and-pdn.md` ·
`examples/pdn-example.md` · `checklists/power-integrity-review.md`
