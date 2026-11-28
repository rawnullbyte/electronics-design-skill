# Example — impedance calculations

A complete stackup calculation for a 4-layer board, showing every step and every number. Use this as
the pattern for any impedance question.

**Scenario:** 4-layer FR4 board, 1.6 mm, wanting 50 Ω single-ended and 100 Ω differential on the top
layer, and 50 Ω on an inner layer.

---

## 1. The stackup

| layer | function | copper | dielectric to next |
|---|---|---|---|
| L1 | signal | 1 oz (1.4 mil, 35 µm) | 0.20 mm prepreg, `εr = 4.2` |
| L2 | ground plane | 1 oz | 1.065 mm core, `εr = 4.5` |
| L3 | power plane | 1 oz | 0.20 mm prepreg, `εr = 4.2` |
| L4 | signal | 1 oz | — |

Note: L1 has a reference at 0.20 mm; L4's reference is L3 at 0.20 mm. L2 and L3 are planes, so L1 and
L4 are **microstrip** and there is no stripline layer in this stackup. If you need stripline, you need
at least 6 layers or a different arrangement.

---

## 2. 50 Ω microstrip on L1

Inputs: `h = 0.20 mm`, `t = 0.035 mm`, `εr = 4.2`.

Solve FORMULA IMP-001 for `w`. Start with `w = 0.36 mm`:

```
w/h = 1.80  (inside 0.1–2.0, valid)
87/√(4.2+1.41) = 87/2.369 = 36.73
5.98 × 0.20 / (0.8 × 0.36 + 0.035) = 1.196 / 0.323 = 3.703
ln(3.703) = 1.309
Z0 = 36.73 × 1.309 = 48.1 Ω
```

Too low — widen or thin. Try `w = 0.30 mm`:

```
w/h = 1.50
5.98 × 0.20 / (0.8 × 0.30 + 0.035) = 1.196/0.275 = 4.349
ln = 1.470
Z0 = 36.73 × 1.470 = 54.0 Ω
```

Too high. Try `w = 0.33 mm`:

```
w/h = 1.65
1.196/(0.264+0.035) = 1.196/0.299 = 4.000
ln = 1.386
Z0 = 36.73 × 1.386 = 50.9 Ω
```

`w = 0.34 mm` → `1.196/0.307 = 3.896`, `ln = 1.360`, `Z0 = 49.9 Ω`. **Use 0.34 mm (13.4 mil).**

Effective permittivity and delay:

```
εeff = 2.6 + 1.6 × (1 + 12×0.20/0.34)^−0.5
     = 2.6 + 1.6 × (8.06)^−0.5
     = 2.6 + 1.6 × 0.352
     = 3.16
tpd = 84.7 × √3.16 = 150.6 ps/in (5.93 ps/mm)
```

Sanity: a 50 Ω microstrip in FR4 should be 2.5–4 pF/in and 6–9 nH/in.

```
C = tpd/Z0 = 150.6e−12/50 = 3.01 pF/in
L = Z0 × tpd = 50 × 150.6e−12 = 7.53 nH/in
```

Both in range. **Accepted.**

---

## 3. 100 Ω differential on L1

Start from the single-ended geometry and widen the gap. Use FORMULA IMP-003.

Try `w = 0.20 mm`, `s = 0.20 mm` (`s/h = 1.0`):

```
Z0 (single) with w/h = 1.0:
5.98×0.20/(0.8×0.20+0.035) = 1.196/0.195 = 6.133; ln = 1.814
Z0 = 36.73 × 1.814 = 66.6 Ω

Zdiff = 2 × 66.6 × (1 − 0.48·e^(−0.96×1.0))
      = 133.2 × (1 − 0.48×0.383)
      = 133.2 × 0.816
      = 108.7 Ω
```

Too high. Widen the traces: `w = 0.25 mm`, `s = 0.20 mm` (`w/h = 1.25`, `s/h = 1.0`):

```
1.196/(0.8×0.25+0.035) = 1.196/0.235 = 5.089; ln = 1.627
Z0 = 36.73 × 1.627 = 59.8 Ω
Zdiff = 119.6 × 0.816 = 97.6 Ω
```

Close. `w = 0.245 mm`:

```
1.196/(0.196+0.035) = 1.196/0.231 = 5.177; ln = 1.644
Z0 = 60.4 Ω
Zdiff = 120.8 × 0.816 = 98.6 Ω
```

Slightly low. Reduce the gap to `s = 0.18 mm` (`s/h = 0.9`):

```
e^(−0.864) = 0.4215; 1 − 0.48×0.4215 = 0.7977
Zdiff = 120.8 × 0.7977 = 96.4 Ω
```

Wrong direction — a smaller gap **lowers** `Zdiff`. To raise it, increase the gap or narrow the
traces. `w = 0.23 mm`, `s = 0.20 mm`:

```
1.196/(0.184+0.035) = 1.196/0.219 = 5.461; ln = 1.697
Z0 = 62.3 Ω
Zdiff = 124.6 × 0.816 = 101.7 Ω
```

**Use `w = 0.23 mm`, `s = 0.20 mm` → 101.7 Ω** (within ±10 % of 100 Ω).

Key insight: for 100 Ω differential, the single-ended impedance is **62 Ω**, not 50 Ω. Designing each
leg as 50 Ω would give ~82 Ω differential — a 18 % error.

---

## 4. Inner-layer 50 Ω (L4)

L4 is also microstrip (reference is L3 at 0.20 mm), so the same `w = 0.34 mm` applies. If the board
were 6-layer with L3/L4 as stripline between L2 and L5 at `b = 0.40 mm`:

```
Stripline, εr = 4.2, b = 0.40 mm, t = 0.035 mm, want 50 Ω
60/√4.2 = 29.28
50 = 29.28 × ln(4×0.40/(0.67π·w·(0.8+0.035/w)))
ln(...) = 1.708  →  ... = 5.52
4×0.40/5.52 = 0.2898 = 0.67π·w·(0.8+0.035/w)
0.2898 = 2.105·w·(0.8 + 0.035/w) = 1.684w + 0.0737
w = (0.2898 − 0.0737)/1.684 = 0.128 mm
```

`w = 0.13 mm` (5.1 mil). Note the stripline trace is **less than half** the microstrip width for the
same impedance — the planes are closer together relative to the trace.

---

## 5. What to tell the fab

```
Impedance control required:
  L1 microstrip, 0.20 mm to L2:      50 Ω ±10 %, w = 0.34 mm
  L1 differential, 0.20 mm gap:     100 Ω ±10 %, w = 0.23 mm, s = 0.20 mm
  L4 microstrip, 0.20 mm to L3:      50 Ω ±10 %, w = 0.34 mm
Test coupon required on the panel.
```

The fab will re-solve with its actual materials and may return different widths. **Its numbers win** —
it knows the real prepreg.

---

## 6. Checks performed

| Check | Result |
|---|---|
| `w/h` in 0.1–2.0 for every formula use | yes (1.0–1.8) |
| `εr` in 1–15 | yes (4.2) |
| `Z0` in 40–80 Ω sanity band | yes |
| `C` and `L` per inch in range | yes (3.0 pF/in, 7.5 nH/in) |
| Differential ≠ 2 × single-ended | yes (101.7 vs 124.6) |
| Single-ended leg is not 50 Ω for a 100 Ω pair | yes (62 Ω) |

## Related

`formulas/impedance.md` · `calculators/microstrip-z0.md` ·
`calculators/differential-impedance.md` · `examples/parasitic-estimates.md`
