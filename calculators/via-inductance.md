# Calculator — via inductance

**Purpose:** inductance and capacitance of a via, and the loop inductance when a return via is nearby.
This is the number that decides whether a layer change is a discontinuity.

**Formulas:**
- `L ≈ 5.08·h·[ln(4h/d)+1]` nH (h, d in inches) — FORMULA PAR-004
- `L ≈ 0.2·h·[ln(4h/d)+1]` nH (h, d in mm) — same formula, converted
- `C ≈ 1.41·εr·T·D1/(D2−D1)` pF (inches) — FORMULA PAR-005

**Inputs**

| name | meaning | unit | typical |
|---|---|---|---|
| `h` | via length (board thickness for a through via) | mm | 1.6 |
| `d` | drill diameter | mm | 0.3 |
| `er` | permittivity | — | 4.2 |
| `D1` | pad diameter | mm | 0.6 |
| `D2` | antipad diameter | mm | 0.9 |

**Outputs:** `L` (nH), `C` (pF), and the approximate series impedance at a given frequency

**Assumptions:** isolated via; a return via at distance `s` reduces the loop inductance to roughly
`L·(1 − k)` with `k` growing as `s` shrinks. The formula above is the *partial self* inductance.

**Python**

```python
import math

def via_L_nH(h_mm, d_mm):
    return 0.2 * h_mm * (math.log(4*h_mm/d_mm) + 1)

def via_C_pF(er, T_mm, D1_mm, D2_mm):
    if D2_mm <= D1_mm:
        raise ValueError("antipad must be larger than the pad")
    return 1.41 * er * (T_mm/25.4) * (D1_mm/25.4) / ((D2_mm - D1_mm)/25.4)

def via_Z(er, T_mm, D1_mm, D2_mm, h_mm, d_mm, f_hz):
    L = via_L_nH(h_mm, d_mm) * 1e-9
    C = via_C_pF(er, T_mm, D1_mm, D2_mm) * 1e-12
    return abs(1j*2*math.pi*f_hz*L + 1/(1j*2*math.pi*f_hz*C))

if __name__ == "__main__":
    print(f"L = {via_L_nH(1.6, 0.3):.2f} nH")
    print(f"C = {via_C_pF(4.2, 1.6, 0.6, 0.9):.3f} pF")
    for f in (1e8, 1e9, 5e9):
        print(f"|Z| at {f/1e9:.1f} GHz = {via_Z(4.2,1.6,0.6,0.9,1.6,0.3,f):.2f} ohm")
```

**Worked example:** 1.6 mm board, 0.3 mm drill, `εr = 4.2`, pad 0.6 mm, antipad 0.9 mm
→ `4h/d = 21.3`; `ln = 3.06`; `+1 = 4.06`; `L = 0.2 × 1.6 × 4.06 = **1.30 nH**`
→ `C = 1.41 × 4.2 × 0.063 × 0.0236 / 0.0118 = **0.75 pF**`
→ `|Z|` = 0.82 Ω at 100 MHz, 8.2 Ω at 1 GHz, 41 Ω at 5 GHz

**Sanity check:** a through via in a 1.6 mm board is 1.0–1.5 nH; a 0.3 mm microvia is < 0.2 nH. If you
compute > 3 nH, check that `h` is the via *length* and not the board diagonal, and that `d` is the
drill, not the pad.

**Why it matters:** at a 100 ps edge, 1.3 nH presents ~8 Ω — a 16 % discontinuity on a 50 Ω line, which
is visible in the eye. A return via at 0.5 mm reduces the loop inductance by roughly half.

**Related:** `formulas/parasitics.md` · `references/parasitics-and-impedance.md` ·
`references/signal-integrity.md` (SI-112)
