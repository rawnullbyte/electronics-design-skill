# Calculator — via stub resonance

**Purpose:** from the unused via length, find the first quarter-wave resonance and decide whether
backdrilling is required for the link.

**Formulas:** LOSS-005

**Inputs**

| name | meaning | unit |
|---|---|---|
| `L_stub` | unused via length (board thickness minus the used span) | mm |
| `er` | effective dielectric constant around the via | — |
| `f_nyquist` | the link's Nyquist frequency | GHz |

**Outputs:** `f_res` (GHz), the ratio `f_res / f_nyquist`, and a recommendation.

**Assumptions:** the stub is an open-circuited transmission line; `v = c/√er`; FR4 `er ≈ 4`.

**Python**

```python
C0 = 299_792_458.0  # m/s

def via_stub(L_stub_mm, er=4.0, f_nyquist_ghz=None):
    v = C0 / (er ** 0.5)
    L = L_stub_mm * 1e-3
    f_res = v / (4 * L)
    out = dict(f_res_GHz=f_res / 1e9, stub_mm=L_stub_mm)
    if f_nyquist_ghz:
        ratio = (f_res / 1e9) / f_nyquist_ghz
        out["ratio"] = ratio
        if ratio < 2:
            out["verdict"] = "backdrill or blind via required"
        elif ratio < 4:
            out["verdict"] = "marginal; simulate or shorten"
        else:
            out["verdict"] = "stub acceptable"
    return out

if __name__ == "__main__":
    for L in (0.5, 1.0, 1.5, 2.5, 3.0):
        print(via_stub(L, er=4.0, f_nyquist_ghz=8.0))
```

**Worked example:** `L_stub = 1.5 mm`, `er = 4`, `f_nyquist = 8 GHz` (PCIe Gen4)
→ `v = 1.5e8 m/s` → `f_res = 1.5e8 / (4 · 1.5e−3) = **25 GHz**`
→ ratio `3.1` → marginal; a 3 mm stub gives `12.5 GHz` (ratio 1.6) → backdrill required.

**Rule of thumb:** keep `f_res ≥ 4 × f_nyquist` for a comfortable margin. At 10 Gb/s (5 GHz Nyquist),
a stub ≤ 1.9 mm is acceptable; at 25 Gb/s (12.9 GHz), a stub ≤ 0.7 mm.

**Related:** `formulas/insertion-loss-and-jitter.md` (LOSS-005) ·
`references/high-speed-serial.md` (SER-106) · `checklists/serdes-review.md`
