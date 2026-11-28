# Transmission lines

Thresholds, reflections, terminations, and differential behavior. Every formula here has a
validity range; violating it silently is the most common calculation error in this skill.

Source keys as in `references/signal-integrity.md`.

---

## RULE TL-101 — Compute the critical length with the edge, not the clock
- **Confidence:** MANDATORY (the criterion must be applied)
- **Applies to:** routing, high-speed, schematic
- **Check:** `Lcrit = tr · v / 6` (1/6 rule), where `v = c/√εeff`. For FR4 (`εeff ≈ 4`),
  `v ≈ 5.9 in/ns`, so a 1 ns edge gives `Lcrit ≈ 1 in`. A 200 ps edge gives ~0.2 in.
- **Fix:** Any net longer than `Lcrit` gets impedance control and termination. Below it, lumped
  analysis is adequate and termination is unnecessary.
- **Why:** `Lcrit` is the distance the edge travels in a sixth of its rise time; shorter than that,
  the line cannot develop a reflection during the edge.
- **Source:** `[Bogatin]` Ch. 6 (UNVERIFIED); `[Johnson]` Ch. 4

## RULE TL-102 — Do not confuse clock frequency with bandwidth
- **Confidence:** STRONG
- **Applies to:** high-speed, EMC
- **Check:** The highest significant frequency of a digital signal is `f ≈ 0.35/tr` (10–90 % rise),
  not the clock rate. A 10 MHz clock with a 500 ps edge has content to ~700 MHz.
- **Fix:** Size the stackup, the connector, and the EMC filter for the edge bandwidth, not the
  clock. A "10 MHz board" can fail at 700 MHz.
- **Why:** The spectrum of a trapezoid rolls off as `1/f²` above `1/(π·tr)`; the edge, not the
  repetition rate, sets where that knee is.
- **Source:** `[Johnson]` Ch. 1; `[Ott]` Ch. 11 (UNVERIFIED)

## RULE TL-103 — Match the termination to the line, and the line to the load
- **Confidence:** STRONG
- **Applies to:** routing, high-speed
- **Check:** Compute `Z0` from the stackup. Compare with the driver's `Rout` and the receiver's
  `Cin`/`Rin`. The reflection coefficient is `Γ = (ZL − Z0)/(ZL + Z0)`.
- **Fix:** `Rs = Z0 − Rout` for series; `Rt = Z0` for parallel. Aim for `|Γ| < 0.1` (≈ −20 dB).
- **Why:** `Γ` is the fraction of the incident wave that returns. `|Γ| = 0.1` means 10 % overshoot,
  which is usually acceptable; `|Γ| = 0.3` means 30 %, which is not.
- **Source:** `[Johnson]` Ch. 6

## RULE TL-104 — A differential pair's impedance is not twice the single-ended impedance
- **Confidence:** STRONG
- **Applies to:** routing, high-speed
- **Check:** `Zdiff = 2·Z0·(1 − k·e^(−m·s/h))`, with `k = 0.48`, `m = 0.96` for microstrip
  (IPC-2141). Only when `s → ∞` does `Zdiff → 2·Z0`. At `s = h`, it is about 0.82 × `2·Z0`.
- **Fix:** Compute `Zdiff` from the pair geometry directly; do not take `2 ×` the single-ended
  number. For 100 Ω differential, the single-ended lines are typically ~55–60 Ω, not 50 Ω.
- **Why:** The coupling reduces the differential impedance; ignoring it makes the pair too high
  and produces reflections at the receiver.
- **Source:** IPC-2141 formulas; `[Bogatin]` Ch. 12 (UNVERIFIED)

## RULE TL-105 — Keep the pair's even-mode (common) impedance in mind
- **Confidence:** HEURISTIC
- **Applies to:** routing, high-speed, EMC
- **Check:** Common-mode impedance is roughly `Zeven/2`, and is higher than differential. Skew,
  asymmetry, and a shared reference plane convert differential energy into common mode.
- **Fix:** Match lengths, keep the pair symmetric, and provide a continuous reference under both
  traces. Do not route one leg over a plane edge.
- **Why:** Common-mode current is what radiates from a cable; differential current largely
  cancels. Most "differential" EMC failures are common-mode failures.
- **Source:** `[Bogatin]` Ch. 12 (UNVERIFIED); `[Ott]` Ch. 12 (UNVERIFIED)

## RULE TL-106 — Do not terminate a differential pair with two resistors to ground
- **Confidence:** STRONG
- **Applies to:** routing, high-speed
- **Check:** Look for `2 × 50 Ω` to ground on a 100 Ω pair. That terminates each leg to 50 Ω
  single-ended, which is correct only if the pair is uncoupled and the common mode is defined.
- **Fix:** Use a single `100 Ω` across the pair (differential termination), or a T (two 50 Ω to a
  mid-rail capacitor) if the common mode must be set.
- **Why:** A differential receiver senses the difference; terminating each leg to ground loads the
  common mode and wastes current without controlling the differential reflection.
- **Source:** `[Johnson]` Ch. 6; protocol specs

## RULE TL-107 — Reflections are visible as steps, not only as ringing
- **Confidence:** STRONG
- **Applies to:** high-speed, bring-up
- **Check:** A mid-edge plateau or a double step indicates a reflection arriving mid-transition,
  usually from a stub, a connector, or a plane split. Ringing after the edge indicates an
  under-terminated line.
- **Fix:** For a step: find the discontinuity (TDR if available) and remove it. For ringing: add or
  correct the termination.
- **Why:** The shape of the distortion tells you which mechanism is present; treating a step as
  ringing leads to adding resistance that does not fix it.
- **Source:** `[Johnson]` Ch. 4; `[Bogatin]` Ch. 8 (UNVERIFIED)

## RULE TL-108 — Skew budget is a timing calculation, not a routing habit
- **Confidence:** CHECK
- **Applies to:** routing, high-speed
- **Check:** `ΔL = Δt · v`. Convert the protocol's skew allowance into a length. For 100 ps in FR4
  microstrip, that is ~0.6 in.
- **Fix:** Match to that number. Tighter matching costs area and adds meanders that can themselves
  be discontinuities.
- **Why:** Over-matching is not free; a serpentine with too-tight spacing couples to itself and
  changes the local impedance.
- **Source:** `[Bogatin]` Ch. 12 (UNVERIFIED); protocol specs

## RULE TL-109 — Serpentine meanders must respect their own spacing
- **Confidence:** STRONG
- **Applies to:** routing
- **Check:** Meander amplitude and gap: keep the gap ≥ 3× trace width and the amplitude ≤ 4× the
  gap. Avoid 90° corners; use 45° or arcs.
- **Fix:** Spread the meander over a longer section rather than concentrating it; keep it away from
  other traces.
- **Why:** A tight meander couples to itself, raising the local capacitance and lowering `Z0`, which
  creates exactly the reflection the length matching was meant to prevent.
- **Source:** `[Johnson]` Ch. 10; `[Ritchey-2]`

## RULE TL-110 — A transmission line can be a filter; do not add capacitance to "clean" it
- **Confidence:** HEURISTIC
- **Applies to:** high-speed, EMC
- **Check:** Adding a capacitor at a receiver pin creates an impedance discontinuity and a
  low-pass knee. Compute `f = 1/(2πRC)` with the driver's `Rout` and the added `C`.
- **Fix:** If you need filtering, do it deliberately with a series resistor, and place it where the
  reflection it creates is absorbed.
- **Why:** A capacitor at the end of a line is a short at high frequency; it reflects, and the
  "cleanup" cap often makes the eye worse.
- **Source:** `[Johnson]` Ch. 6; `[H&H]` Ch. 12 (UNVERIFIED)

---

## Conflict notes

- **Critical-length rules disagree by 3×.** 1/6, 1/3, and round-trip criteria are all in use. They
  answer slightly different questions (when does the line start to matter, when does it matter
  enough to fail, when is the reflection complete). State which you used. For a design you cannot
  simulate, 1/6 is the safe choice.
- **Differential impedance formulas vary by source.** IPC-2141, Hammerstad, and field solvers
  disagree by 5–10 % for the same geometry. Above 1 Gb/s, use the solver and let the fab coupon
  confirm.

## Related

`formulas/transmission-line-thresholds.md` · `calculators/critical-length.md` ·
`calculators/differential-impedance.md` · `examples/high-speed-route-example.md`
