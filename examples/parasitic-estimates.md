# Example — parasitic estimates

A full parasitic budget for one board region, showing which parasitics matter and which do not. The
point is to know the dominant term before you simulate.

**Scenario:** a 1.6 mm 4-layer board, a 1 ns edge MCU driving a 4 inch trace to a connector, with two
layer changes, through a 10 mil via, over a 4 mil dielectric.

---

## 1. The trace

Assume 50 Ω microstrip, `εeff = 3.5` → `tpd = 84.7 × 1.871 = 158.5 ps/in`.

For 4 inches:

```
C = 3.17 pF/in × 4 = 12.7 pF
L = 7.93 nH/in × 4 = 31.7 nH
```

Check: `√(L/C) = √(31.7e−9/12.7e−12) = √2496 = 50.0 Ω` ✓ and `√(LC) = 634 ps` ✓ (4 × 158.5).

**Is it a transmission line?** `tr = 1 ns`, 1/6 rule → `Lcrit = 0.98 in`. 4 in ≫ 0.98 in → **yes**,
terminate it.

---

## 2. The vias

Two layer changes, 1.6 mm through-via, 0.3 mm drill:

```
L_via = 0.2 × 1.6 × [ln(4×1.6/0.3) + 1]
      = 0.32 × [ln(21.3) + 1]
      = 0.32 × [3.06 + 1]
      = 1.30 nH each
```

Two vias: **2.6 nH**.

At a 1 ns edge (`f_knee = 350 MHz`): `Z = 2πfL = 2π × 3.5e8 × 2.6e−9 = 5.7 Ω` — an 11 %
discontinuity. Visible but tolerable.

At a 100 ps edge (`f_knee = 3.5 GHz`): `Z = 2π × 3.5e9 × 2.6e−9 = 57 Ω` — larger than the line
impedance. **The via is now the dominant discontinuity, not the trace.**

This is the single most important number in the budget: the same geometry is fine at 1 ns and fatal at
100 ps.

Via capacitance: `C = 1.41 × 4.2 × 0.063 × 0.024/(0.012) = 0.75 pF` — negligible against the 12.7 pF
trace.

---

## 3. The connector

A 2.54 mm header with 5 nH per pin (typical, from the datasheet):

```
Z at 350 MHz = 2π × 3.5e8 × 5e−9 = 11 Ω
Z at 3.5 GHz = 110 Ω
```

The connector is **twice as bad as the two vias combined**. No amount of trace tuning fixes this; the
connector choice is the fix.

---

## 4. The pads

A 1.5 mm pad on a 0.34 mm trace adds roughly:

```
C_pad ≈ ε0·εr·A/h with A = 1.5×1.5 mm² = 2.25e−6 m², h = 0.1 mm
      = 8.854e−12 × 4.2 × 2.25e−6 / 1e−4
      = 0.84 pF
```

Small, but the pad also removes plane copper (antipad) which adds inductance. Net effect at 1 ns:
negligible. At 100 ps: measurable.

---

## 5. The plane pair

Board area 100 mm × 80 mm = 8e−3 m², `h = 1.065 mm` core, `εr = 4.5`:

```
C_plane = 8.854e−12 × 4.5 × 8e−3 / 1.065e−3 = 299 pF
```

**299 pF for the whole board.** This is the number that surprises people: the plane pair is not a
reservoir, it is a small high-frequency capacitor.

Its resonance (FORMULA PAR-007, `a = 0.1 m`, `b = 0.08 m`, mode 1,1):

```
f = (3e8/(2√4.5)) × √((1/0.1)² + (1/0.08)²)
  = 7.07e7 × √(100 + 156.25)
  = 7.07e7 × 16.01
  = 1.13 GHz
```

The plane resonates at 1.13 GHz. If the design has energy there, it will radiate from the board edge.

---

## 6. The loop

Signal plus return, 4 inches, 0.2 mm dielectric:

```
L_loop = Z0 × tpd × length = 50 × 158.5e−12 × 4 = 31.7 nH
```

That is the same 31.7 nH as the trace, because the return is directly under it — which is the point.
If the return detoured 20 mm to a stitching via instead:

```
Extra loop area ≈ 4 in × 20 mm = 0.1 m × 0.02 m = 2e−3 m²
```

The loop inductance rises by roughly `μ0 × h_eff` per unit length; the practical effect is that the
loop can be **5–10× larger**, which is why return-path discontinuities dominate radiated emissions.

---

## 7. The budget

| Element | L | Z at 350 MHz | Z at 3.5 GHz | Verdict |
|---|---|---|---|---|
| 4 in trace | 31.7 nH | 70 Ω (line) | 70 Ω (line) | the line itself |
| 2 vias | 2.6 nH | 5.7 Ω | 57 Ω | fine at 1 ns, fatal at 100 ps |
| Connector | 5 nH | 11 Ω | 110 Ω | dominant at both |
| Pads | ~0.3 nH | < 1 Ω | 7 Ω | negligible at 1 ns |
| Plane pair | — | — | resonance 1.13 GHz | EMC concern |
| Loop detour | 5–10× | — | — | the real EMC driver |

**Conclusion:** at 1 ns, terminate the trace and accept the vias; choose a better connector if you can.
At 100 ps, the connector and the via stubs must both be fixed, and the trace width becomes secondary.

---

## 8. Method summary (reuse this)

1. Compute `tpd` and decide if it is a transmission line (SI-101).
2. Compute trace `L` and `C` per inch; multiply by length.
3. Compute via `L` and `C`; multiply by count.
4. Get connector `L` from its datasheet — do not guess.
5. Compute the plane-pair `C` and its resonance.
6. Compare each element's impedance at `f_knee = 0.35/tr`.
7. The largest term is the one to fix; ignore the rest.

## Related

`formulas/parasitics.md` · `calculators/via-inductance.md` ·
`references/parasitics-and-impedance.md` · `examples/high-speed-route-example.md`
