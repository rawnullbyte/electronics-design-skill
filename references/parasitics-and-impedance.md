# Parasitics and impedance

Where the impedance, capacitance, and inductance actually come from, and how to estimate them
before you have a field solver. Formulas are stated in `formulas/impedance.md` and
`formulas/parasitics.md`; this file is the reasoning and the rules.

Source keys as in `references/signal-integrity.md`.

---

## RULE PAR-101 — Treat every trace as a transmission line with L and C per unit length
- **Confidence:** MANDATORY (conceptual basis for all impedance work)
- **Applies to:** stackup, routing, high-speed
- **Check:** For a controlled-impedance trace, verify `Z0 = √(L/C)` and `tpd = √(LC)` are
  consistent with the stackup. Compute one from the geometry, derive the other.
- **Fix:** If a stackup change is proposed, recompute both. Changing `h` changes `C` strongly and
  `L` weakly, so `Z0` moves.
- **Why:** The line is not a resistor; it is a distributed LC. Every impedance rule follows from
  this pair.
- **Source:** `[Bogatin]` Ch. 4–5 (UNVERIFIED); `[Johnson]` Ch. 4

## RULE PAR-102 — Estimate 50 Ω microstrip as ~3 pF/in and ~8 nH/in
- **Confidence:** HEURISTIC (order-of-magnitude sanity check only)
- **Applies to:** routing, parasitics
- **Check:** `C = tpd/Z0`, `L = Z0·tpd`. For `εeff ≈ 3.5`, `tpd ≈ 158 ps/in`, so
  `C ≈ 3.2 pF/in`, `L ≈ 7.9 nH/in`. Stripline at `εr = 4.2` gives `tpd ≈ 173 ps/in`, so
  `C ≈ 3.5 pF/in`, `L ≈ 8.7 nH/in`.
- **Fix:** Use these to sanity-check a field solver or a fab calculator. A result 3× away is wrong.
- **Why:** These are invariant for 50 Ω in FR4-class dielectric; they are the fastest way to catch
  a unit error.
- **Source:** `[Bogatin]` Ch. 5 (UNVERIFIED)

## RULE PAR-103 — Plane pairs are capacitors, and their capacitance is small
- **Confidence:** STRONG
- **Applies to:** stackup, PDN
- **Check:** `C = ε0·εr·A/h`. For FR4 at 4 mil (0.1 mm) and `εr = 4.2`, that is about
  236 pF/in² (≈ 37 pF/cm²). A 2 in × 2 in pair gives ~940 pF.
- **Fix:** Do not count on plane capacitance below ~300 MHz; it is too small. Use it as the
  high-frequency element above where discrete caps stop working, and use thin dielectric
  (or embedded capacitance material) if you need more.
- **Why:** The dielectric is thin but the area is limited, so the total is hundreds of pF, not
  microfarads. Designers routinely overestimate this by 100×.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED); `[Ott]` Ch. 11 (UNVERIFIED)

## RULE PAR-104 — Count the via as an inductor first, a capacitor second
- **Confidence:** STRONG
- **Applies to:** routing, stackup, high-speed
- **Check:** `L ≈ 5.08·h·[ln(4h/d)+1]` nH with `h`, `d` in inches (FORMULA PAR-004). A 62 mil
  board with a 10 mil via gives ~1.3 nH. Capacitance is typically 0.3–0.7 pF and rarely matters.
- **Fix:** For a fast edge, minimise via count on the critical net, use the smallest drill the fab
  allows (which reduces `L` only logarithmically), and use back-drilling for long stubs.
- **Why:** At 1 ns edges, 1.3 nH is a few ohms; at 100 ps it is tens of ohms. The via, not the
  trace, becomes the discontinuity.
- **Source:** `[Johnson]` Ch. 5 (UNVERIFIED); `[Bogatin]` Ch. 9 (UNVERIFIED)

## RULE PAR-105 — A via stub longer than the edge is worse than the via itself
- **Confidence:** STRONG
- **Applies to:** stackup, high-speed
- **Check:** On a through-via from layer 1 to layer 3 in a 16-layer board, the unused barrel is a
  stub of the remaining thickness. Compare its round-trip delay with the edge.
- **Fix:** Use blind/buried vias, back-drill, or route on layers that make the stub short.
- **Why:** The stub is an open-circuited transmission line; it resonates at `f = v/(4·Lstub)` and
  produces a notch that can swallow a harmonic of the data.
- **Source:** `[Bogatin]` Ch. 9 (UNVERIFIED)

## RULE PAR-106 — Mutual inductance falls with distance faster than mutual capacitance
- **Confidence:** STRONG
- **Applies to:** routing, crosstalk
- **Check:** In a microstrip, forward crosstalk is dominated by mutual capacitance; in stripline,
  the inductive and capacitive terms nearly cancel and forward crosstalk is small. Backward
  crosstalk is present in both.
- **Fix:** For stripline, worry about backward crosstalk (near-end) and spacing. For microstrip,
  worry about both, and about the air above the trace (which breaks the symmetry).
- **Why:** The coupling mechanism differs by geometry; applying a microstrip rule to stripline
  over- or under-designs by a large factor.
- **Source:** `[Johnson]` Ch. 10; `[Bogatin]` Ch. 11 (UNVERIFIED)

## RULE PAR-107 — The reference plane's impedance is not zero
- **Confidence:** STRONG
- **Applies to:** grounding, PDN, EMC
- **Check:** For a plane carrying return current, estimate spreading inductance from the via to the
  plane edge, and the plane's sheet resistance. A plane is ~0.5 mΩ/square per ounce.
- **Fix:** Keep return current close to the signal; avoid long detours to a stitching via; use
  multiple ground vias in parallel.
- **Why:** "Ground is ground" is the most expensive misconception in PCB design. A plane is a
  conductor with inductance and resistance, and its voltage moves when current flows.
- **Source:** `[Ott]` Ch. 10 (UNVERIFIED); `[Bogatin]` Ch. 10

## RULE PAR-108 — Connector and package parasitics usually dominate the channel
- **Confidence:** STRONG
- **Applies to:** schematic, routing, high-speed
- **Check:** Get the connector's `L` and `C` per pin from its datasheet or model. Compare with the
  trace's per-inch values over the trace length.
- **Fix:** Choose a connector with a ground pin adjacent to each signal, and a package with a
  ground paddle or exposed pad. Do not spend effort on trace geometry if the connector is the
  bottleneck.
- **Why:** A 5 nH connector pin is equivalent to ~6 inches of 50 Ω microstrip. The channel is only
  as good as its worst element.
- **Source:** `[Johnson]` Ch. 5; `[Ritchey-1]`

## RULE PAR-109 — Pads and antipads are discontinuities; compensate, do not ignore
- **Confidence:** HEURISTIC
- **Applies to:** routing, stackup
- **Check:** A pad on a 50 Ω line adds capacitance; an antipad removes plane copper and adds
  inductance. Both shift the local impedance.
- **Fix:** For critical nets, use the smallest pad the assembly allows, and tune the antipad
  diameter. For non-critical nets, ignore.
- **Why:** The eye does not care about the average impedance; it cares about the worst local
  reflection, which is usually a pad or a via field.
- **Source:** `[Bogatin]` Ch. 9 (UNVERIFIED)

## RULE PAR-110 — Dielectric loss and copper roughness set the loss at high frequency
- **Confidence:** CHECK
- **Applies to:** stackup, high-speed
- **Check:** Attenuation has a conductor term (∝ √f, set by `tan δ`-independent copper loss and
  roughness) and a dielectric term (∝ f, set by `tan δ`). Compare `tan δ` of candidate materials
  (FR4 ≈ 0.02, mid-loss ≈ 0.008, low-loss ≈ 0.002).
- **Fix:** For long channels, move to lower `Df` and smoother copper; for short channels, FR4 is
  fine and cheaper.
- **Why:** Loss is exponential in length; a material change that halves `Df` can double the
  reachable length at the same data rate.
- **Source:** `[Bogatin]` Ch. 7 (UNVERIFIED)

---

## Conflict notes

- **"Impedance is set by trace width"** is only half true. It is set by width *and* dielectric
  height *and* `εr` *and* copper thickness. Two boards with the same width and different `h` have
  different `Z0`; always compute from the actual stackup.
- **Fab calculators vs closed-form formulas.** The IPC closed forms are ±10 %; a 2D field solver
  is ±2 %. When the target tolerance is ±10 %, the closed form is adequate. When it is ±5 %
  (USB HS, Ethernet), use the solver or the fab's calculator and have the fab coupon verify it.

## Related

`formulas/impedance.md` · `formulas/parasitics.md` · `calculators/microstrip-z0.md` ·
`calculators/via-inductance.md` · `examples/impedance-calculations.md`
