# Example — PDN design

A complete PDN design for one rail, from the load step to the BOM. Every number is derived; nothing is
a habit.

**Scenario:** an FPGA core rail, 1.0 V, 12 A max, load step 8 A in 200 µs, allowed droop 5 % (50 mV).
Fastest load edge 80 ps. Regulator loop crossover 60 kHz. Board area available for bulk 30 × 20 mm.

---

## 1. Target impedance

```
Ztarget = V × ripple% / ΔI = 1.0 × 0.05 / 8 = 6.25 mΩ
```

Call it **6 mΩ**. Band: DC to `f_max = 0.35/80 ps = 4.4 GHz`. Above ~1 GHz the package dominates, so
the PCB's real job is DC to ~1 GHz.

---

## 2. Bulk capacitance

Regulator response time: the loop crossover is 60 kHz, so it takes roughly 1/(2π × 60 kHz) ≈ 2.7 µs to
respond, plus the ramp; use `Δt = 10 µs` (conservative, 4× the loop time constant).

```
C_bulk ≥ ΔI × Δt / ΔV = 8 × 10e−6 / 0.05 = 1.6 mF
```

Now the ESR check, which usually binds:

```
ΔV_esr = ΔI × ESR
For ESR = 6 mΩ: 8 × 0.006 = 48 mV — already 96 % of the 50 mV budget.
```

**Conclusion:** the bulk must have ESR ≤ 6 mΩ, ideally ≤ 3 mΩ. A 1000 µF aluminium electrolytic at
50 mΩ is useless here. Use polymer (10–20 mΩ) in parallel, or more of them.

Choose 4 × 470 µF polymer at 15 mΩ each:

```
C = 1.88 mF  ✓ (above 1.6 mF)
ESR = 15/4 = 3.75 mΩ  →  ΔV_esr = 30 mV  ✓ (leaves 20 mV for the ceramics)
```

Bulk ripple current: at 12 A DC with 30 % ripple, `Irms ≈ 3.6 A`; four caps rated 2 A each at 105 °C
→ 8 A capability ✓.

---

## 3. Ceramics

The bulk covers DC to its SRF. For 470 µF with 3 nH mounting:

```
f_SRF = 1/(2π√(3e−9 × 470e−6)) = 1/(2π × 1.19e−6) = 134 kHz
```

Above 134 kHz the bulk is inductive. The ceramics must take over.

Try 10 µF 0805, ESL 1.2 nH:

```
f_SRF = 1/(2π√(1.2e−9 × 10e−6)) = 1/(2π × 1.095e−7) = 1.45 MHz
|Z| at 1 MHz = √(ESR² + (2πfL − 1/(2πfC))²)
            = √(0.002² + (7.54e−3 − 0.0159)²)
            = √(4e−6 + 6.98e−5) = 8.6 mΩ
```

8.6 mΩ at 1 MHz is above the 6 mΩ target. Parallel `n` of them: `Z/n`. For `n = 4`:

```
Z = 8.6/4 = 2.2 mΩ  ✓
```

But four 10 µF is only 40 µF, which does not cover the bulk's 134 kHz–1.45 MHz gap well. Add
100 nF parts for the 10–100 MHz band:

100 nF 0402, ESL 0.6 nH → `f_SRF = 1/(2π√(0.6e−9 × 100e−9)) = 20.5 MHz`.
At 20 MHz: `|Z| = √(0.005² + 0) ≈ 5 mΩ`; 8 of them → 0.6 mΩ ✓.

---

## 4. Anti-resonance check

Between 470 µF (SRF 134 kHz) and 10 µF (SRF 1.45 MHz) there is a parallel resonance:

```
f_anti ≈ 1/(2π√(L_bulk × C_ceramic)) = 1/(2π√(3e−9 × 10e−6)) = 919 kHz
```

At 919 kHz the impedance **rises**. Estimate the peak: `Z_peak ≈ √(L_bulk/C_ceramic) = √(3e−9/10e−6)
= √3e−4 = 17 mΩ`. That is **3× the target**.

**Fix:** damp it. Add 1 Ω in series with one of the 10 µF parts (or use a lossy polymer), which drops
the Q. Or move the bulk SRF closer by using more, smaller bulk parts.

Verify after damping: peak ≈ 6–8 mΩ, acceptable. This is the step most designs skip, and it is why
boards fail at a specific frequency.

---

## 5. Plane capacitance

Plane pair under the FPGA, 40 × 40 mm, 0.1 mm dielectric, `εr = 4.2`:

```
C = 8.854e−12 × 4.2 × 1.6e−3 / 1e−4 = 596 pF
```

596 pF is negligible below 100 MHz but becomes the dominant path above ~300 MHz, where the ceramics'
mounting inductance limits them. It is not a substitute for capacitors; it is the top of the ladder.

---

## 6. Final BOM and placement

| Band | Part | Qty | Placement |
|---|---|---|---|
| DC–134 kHz | 470 µF polymer, 15 mΩ | 4 | within 20 mm of the load, shortest loop |
| 134 kHz–1.5 MHz | 10 µF 0805 | 4 | around the load, vias in pads |
| 1.5–30 MHz | 100 nF 0402 | 8 | one per power pin, closest to the pin |
| > 300 MHz | plane pair | — | 0.1 mm dielectric under the FPGA |

One 10 µF gets a 1 Ω series resistor (or a lossy part) to damp the 919 kHz anti-resonance.

---

## 7. Verification

| Check | Expected | Method |
|---|---|---|
| `|Z|` at 100 kHz | < 6 mΩ | VNA / 50 Ω injector |
| `|Z|` at 919 kHz | < 8 mΩ (damped) | same; look for the peak |
| `|Z|` at 20 MHz | < 1 mΩ | same |
| Load-step droop | < 50 mV | current probe + scope |
| Bulk temperature | < 20 °C rise | thermal camera |

If the 919 kHz peak is still above target after damping, the fix is a different bulk value or more
damping — **not** more capacitors, which would deepen the resonance.

---

## 8. What was learned

1. The target is a number, not a feeling: 6 mΩ.
2. ESR, not capacitance, set the bulk requirement (48 mV of the 50 mV budget).
3. The anti-resonance at 919 kHz was the real risk, and it needed a resistor, not a capacitor.
4. Plane capacitance was 596 pF — useful, but not a substitute for anything.

## Related

`formulas/pdn-target-impedance.md` · `references/decoupling-and-pdn.md` ·
`checklists/power-integrity-review.md` · `calculators/pdn-target-z.md`
