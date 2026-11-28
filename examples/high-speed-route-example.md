# Example — high-speed route

One complete routing decision, from the datasheet numbers to the layout instruction. The pattern is
what matters; substitute your own geometry.

**Scenario:** a 100 MHz SPI-like interface, 4 inch route from an MCU to a connector, 1 ns edges, then a
second case at 200 ps edges to show how the answer changes.

---

## 1. Get the edge rate, not the clock

Datasheet: rise time 1 ns (10–90 %) at 3.3 V. Clock is 100 MHz (10 ns period), so the edge is 10 % of
the period — a fast part.

```
f_knee = 0.35/tr = 0.35/1e−9 = 350 MHz
```

The board must behave to 350 MHz, not to 100 MHz. That is the first correction most people miss.

---

## 2. Is it a transmission line?

FR4 microstrip, `εeff = 3.5` → `tpd = 158.5 ps/in`, `v = 6.31 in/ns`.

| Criterion | `Lcrit` | 4 in exceeds? |
|---|---|---|
| 1/6 rule | 1.05 in | yes |
| 1/3 rule | 2.10 in | yes |
| round trip | 3.15 in | yes |

All three say yes. **Terminate.** (Cite TL-001 and state the criterion.)

---

## 3. Impedance and termination

Target 50 Ω. From `examples/impedance-calculations.md`, on a 0.20 mm dielectric that is `w = 0.34 mm`.

Driver output impedance from the datasheet: 25 Ω (typical at 3.3 V, full drive). Choose the weakest
drive setting that meets timing first: at half drive, `Rout ≈ 40 Ω`.

```
Rs = Z0 − Rout = 50 − 40 = 10 Ω → use 10 Ω, or select a drive strength giving ~10 Ω
```

If the weakest setting gives `Rout = 50 Ω`, then `Rs = 0` and the driver matches directly — the best
case. **Rule:** pick the drive strength that makes `Rs` a standard value, then add it within 0.5 in of
the pin.

Verify `|Γ|`: with `Rout + Rs = 50 Ω`, `Γ = 0`. With 10 % error (45 Ω), `Γ = −5/95 = −0.053` → 5 %
reflection, well under the 10 % limit.

---

## 4. Return path

The route changes layer once (L1 → L4). Both layers are microstrip over planes, but the reference
changes from L2 to L3.

```
Layer change requires a return via within 2.5 mm.
If L2 and L3 are both ground: one ground via beside the signal via.
If L2 is ground and L3 is power: a stitching capacitor or a ground via that connects both.
```

Check the stackup: if L2 is ground and L3 is power, the return current must transfer from the L2 plane
to the L3 plane, which requires a via between them — usually at the decoupling capacitor, not at the
signal via. **That is a design error waiting to happen**: route the signal on layers that share the
same reference, or add a stitching via near the transition.

---

## 5. Crosstalk

Adjacent SPI nets run in parallel for 3 inches. Spacing is 2W (0.68 mm centre-to-centre).

```
2W gives roughly 50 % of the 1W crosstalk — not enough for a clock.
Fix: 4W (1.36 mm) for the clock, and break the parallel run with a jog at the halfway point.
```

Estimated near-end crosstalk at 4W: a few percent of the swing, acceptable for 3.3 V CMOS with ~1 V of
noise margin.

---

## 6. Skew (if it were a differential or parallel bus)

For a source-synchronous bus with a 200 ps skew budget:

```
ΔL = Δt × v = 200e−12 × 6.31 in/ns = 1.26 in
```

Generous. But at 100 ps budget: `0.63 in`; at 20 ps: `0.13 in`. Always convert the budget; never match
"as tight as possible".

---

## 7. Stubs

The connector has a 0.3 in stub to an unused pin. Compare with the stub limit:

```
1/6 rule: 1.05 in → 0.3 in is fine at 1 ns.
Round trip: 3.15 in → fine.
```

At 200 ps edges, the 1/6 limit is 0.21 in, and 0.3 in now exceeds it. **The same stub is legal at 1 ns
and illegal at 200 ps.** Remove it or terminate it.

---

## 8. The 200 ps case — what changes

Same board, faster part (200 ps edges, `f_knee = 1.75 GHz`):

| Item | 1 ns verdict | 200 ps verdict | Action |
|---|---|---|---|
| 4 in trace | terminate | terminate | same |
| 1 layer change, 1.3 nH via | 5.7 Ω, ok | 29 Ω, marginal | add return via, shorten stub |
| 0.3 in stub | ok | exceeds 0.21 in | remove |
| 2.54 mm connector, 5 nH | 11 Ω, ok | 55 Ω, dominant | change connector |
| 4W spacing | ok | marginal | 5W or ground guard |
| Series `Rs` | 10 Ω | 10 Ω + tune | may need to be 0 Ω with a different driver |

**The lesson:** the trace does not change, the edge does, and every parasitic's impedance doubles with
frequency. The design that passed at 1 ns fails at 200 ps for reasons that are not in the trace.

---

## 9. The routing instruction (what you hand to layout)

```
Net: SPI_CLK, 4 in, L1 to L4 at the connector end
- 50 Ω microstrip, w = 0.34 mm on L1, w = 0.34 mm on L4
- series 10 Ω within 0.5 in of the MCU pin
- one layer change at X = 42 mm, with a ground via 1 mm away
- no stubs > 0.2 in; connector pin 7 is the clock, pin 8 must be ground
- 4W spacing from SPI_MOSI for the first 40 mm
- do not cross the power-plane split at Y = 55 mm
```

---

## 10. Checks performed

| Check | Rule | Result |
|---|---|---|
| Edge bandwidth computed | TL-102 | 350 MHz |
| Critical length, criterion stated | TL-001 | 1.05 in, exceeded |
| Termination matches topology | SI-102 | series 10 Ω |
| `|Γ|` < 0.1 | TL-005 | 0.05 |
| Return via at layer change | SI-112 | added |
| Stub limit | SI-104 | 0.3 in fails at 200 ps |
| Spacing | SI-106 | 4W for clock |
| Skew converted to length | TL-008 | 1.26 in at 200 ps |

## Related

`references/signal-integrity.md` · `references/transmission-lines.md` ·
`checklists/signal-integrity-review.md` · `examples/parasitic-estimates.md`
