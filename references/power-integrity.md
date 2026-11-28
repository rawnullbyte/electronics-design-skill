# Power integrity

Rules for stable rails: target impedance, transient response, planes, sequencing, and thermal.
Decoupling topology lives in `decoupling-and-pdn.md`; current capacity in `formulas/`.

Source keys as in `references/signal-integrity.md`.

---

## RULE PI-101 — Define a target impedance before choosing capacitors
- **Confidence:** MANDATORY (the number must exist before the cap list does)
- **Applies to:** PDN, schematic, routing
- **Check:** Compute `Ztarget = Vrail · ripple% / ΔIstep` (FORMULA PDN-001). Record the frequency
  band it must hold over: from the regulator's crossover up to the highest edge frequency of
  interest (`≈ 0.35/tr`).
- **Fix:** Set the PDN spec as "|Z| < Ztarget from DC to fmax". Every capacitor choice is then
  judged against that curve, not against a habit.
- **Why:** Without a target, decoupling becomes a ritual. With it, each capacitor has a job:
  bulk covers low frequency, ceramics cover mid, plane capacitance covers high.
- **Source:** `[Bogatin]` Ch. 14 (PDN) — chapter number UNVERIFIED

## RULE PI-102 — Size bulk capacitance for the transient, not for the ripple
- **Confidence:** STRONG
- **Applies to:** PDN, schematic
- **Check:** `C ≥ ΔI · Δt / ΔV` (FORMULA PDN-003), where `Δt` is the regulator's response time
  (datasheet, typically 10–100 µs) and `ΔV` the allowed droop.
- **Fix:** Choose the next standard value up, and check the capacitor's ESR and ripple-current
  rating at the actual ripple frequency. Electrolytics age; derate.
- **Why:** The bulk cap is the reservoir that carries the load until the control loop reacts.
  Sizing it for output ripple instead of load step is the classic under-sizing error.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED); `[H&H]` Ch. 9 (power) — UNVERIFIED chapter no.

## RULE PI-103 — Keep the regulator's input loop physically small
- **Confidence:** MANDATORY (layout)
- **Applies to:** placement, routing, power
- **Check:** For a buck, identify the loop: input cap → high-side switch → inductor → return →
  input cap. Its area must be minimised. The high-`di/dt` path is input cap to switch and switch
  to ground.
- **Fix:** Put the input ceramic within 2–3 mm of the IC's VIN and PGND pins, on the same layer,
  with a direct copper path. No vias in the commutation loop if avoidable.
- **Why:** Loop area sets the radiated field and the parasitic inductance that produces switch-node
  ringing and EMI. This is the single largest layout contributor to a buck's emissions.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED); vendor layout guides (authoritative)

## RULE PI-104 — Give every rail a defined power-up and power-down order
- **Confidence:** STRONG (MANDATORY where the datasheet specifies an order)
- **Applies to:** schematic, power
- **Check:** List rails and their required order from each IC's datasheet. Check what happens if
  a rail is absent: back-powering through ESD diodes, latch-up, or bus contention.
- **Fix:** Sequence with an enable chain, a supervisor, or a load switch. Add a discharge path so
  a fast power-down does not leave a rail floating.
- **Why:** Unordered rails forward-bias internal ESD diodes, injecting current into an unpowered
  die. The failure is latent and shows up as a field return, not a bench failure.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); IC datasheets (authoritative)

## RULE PI-105 — Reference every ADC/DAC analog supply to the same quiet plane as its ground
- **Confidence:** STRONG
- **Applies to:** analog, PDN, stackup
- **Check:** Trace the analog supply from regulator to pin. Does it cross a digital plane? Does it
  share a via with a switching load? Is the return adjacent?
- **Fix:** Feed analog rails from a dedicated LDO or filter, route over the analog ground region,
  and keep the return continuous under the part.
- **Why:** Converter PSRR falls with frequency; supply noise above a few MHz couples straight into
  the code. A separate LDO does nothing if the return path is shared.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED); converter datasheets

## RULE PI-106 — Do not parallel capacitors of the same value expecting a lower impedance
- **Confidence:** HEURISTIC
- **Applies to:** PDN
- **Check:** Look at the impedance curve, not the count. `n` identical caps give `Z/n` only below
  their self-resonance; above it, their inductance dominates and they give `Z·n`.
- **Fix:** Use a spread of values (e.g. 10 µF, 1 µF, 100 nF, 10 nF) to cover a band, and rely on
  plane capacitance above ~500 MHz.
- **Why:** Each capacitor is an RLC; above SRF it is an inductor. Adding more of the same value
  adds parallel inductance, which can create a new anti-resonance with the plane.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

## RULE PI-107 — Place the smallest capacitor closest to the pin
- **Confidence:** STRONG
- **Applies to:** placement, PDN
- **Check:** Measure the loop from the pin through the capacitor to the ground via. It should be
  under ~1–2 mm for the highest-frequency cap.
- **Fix:** Order by loop inductance, not by capacitance value: the cap with the smallest package and
  shortest loop goes nearest. Put the ground via next to the pad, not at the end of a trace.
- **Why:** Above a few hundred MHz the capacitor's own mounting inductance dominates. A 100 nF cap
  5 mm away is an inductor at 500 MHz and does nothing.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED); `[Johnson]` Ch. 7 (UNVERIFIED)

## RULE PI-108 — Do not run a high-current path through a plane neck
- **Confidence:** STRONG
- **Applies to:** routing, PDN, DFM
- **Check:** Find the narrowest copper width on each power path, including plane necks between
  via fields and around connector cutouts. Compute current density and drop (FORMULA CUR-001).
- **Fix:** Widen the neck, add copper on another layer in parallel, or move the constraint.
- **Why:** A neck is a resistor and a hot spot; it also raises the local impedance the PDN must
  hold, which is invisible in a schematic review.
- **Source:** `[Ritchey-1]`; IPC-2221 (FORMULA CUR-001)

## RULE PI-109 — Give switching nodes the smallest possible copper
- **Confidence:** STRONG
- **Applies to:** routing, EMC, power
- **Check:** The switch node (inductor input on a buck, drain of a low-side switch) is a `dV/dt`
  radiator. Check its copper area and whether it runs under or near anything sensitive.
- **Fix:** Keep the node to the minimum area that carries the current; do not pour it; keep it away
  from the feedback divider, the enable pin, and any analog trace.
- **Why:** It is the largest `dV/dt` node on the board. Capacitive coupling from it into a
  high-impedance node (FB, EN, ADC) is a common cause of jitter and false trips.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED)

## RULE PI-110 — Measure the PDN, do not only simulate it
- **Confidence:** CHECK
- **Applies to:** PDN, bring-up
- **Check:** With a VNA or a 50 Ω injector, measure `|Z(f)|` at the load with the board powered.
  Compare against the target curve.
- **Fix:** If a peak exceeds target, identify its frequency and add damping or a capacitor at that
  band. A peak is a resonance, not a shortage of capacitance.
- **Why:** Simulation misses package, via, and mounting inductance. A measured peak tells you which
  element to change.
- **Source:** `[Bogatin]` Ch. 15 (UNVERIFIED)

---

## Conflict notes

- **"More capacitance is better"** is false above the self-resonant frequency. Bulk is about charge;
  ceramics are about loop inductance; planes are about area. Do not trade one for another.
- **Vendor layout guides override generic rules.** If a regulator datasheet says "place CIN within
  1 mm", that number beats any rule here.

## Related

`references/decoupling-and-pdn.md` · `formulas/pdn-target-impedance.md` ·
`calculators/pdn-target-z.md` · `checklists/power-integrity-review.md` · `examples/pdn-example.md`
