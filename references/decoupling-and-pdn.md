# Decoupling and PDN

The capacitor ladder: what each part does, where it goes, and how the PDN is assembled from bulk,
ceramic, and plane capacitance. Target-impedance math is in `formulas/pdn-target-impedance.md`.

Source keys as in `references/signal-integrity.md`.

---

## RULE DEC-101 — Build the PDN as a ladder of three frequency bands
- **Confidence:** STRONG
- **Applies to:** PDN, schematic
- **Check:** Assign each element a band:
  - bulk (electrolytic/polymer, 10–1000 µF): DC to ~100 kHz, regulator loop and load steps
  - ceramic (1 µF–10 nF): ~100 kHz to ~100 MHz, pin-local transient
  - plane pair + package: above ~100 MHz
- **Fix:** Ensure each band's impedance is below target where it operates, and that the bands
  overlap (no gap where impedance rises).
- **Why:** No single capacitor covers the whole band; a gap between bands is a resonance peak that
  the load step will excite.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

## RULE DEC-102 — One 100 nF per power pin is a starting point, not a rule
- **Confidence:** HEURISTIC
- **Applies to:** schematic, PDN
- **Check:** The number that matters is `Ztarget` at the pin, which depends on `ΔI`, edge rate, and
  package inductance. A 100 nF per pin is a default that is often too much (wasteful) or too little
  (a fast FPGA bank).
- **Fix:** For each rail, compute the required `C` from the transient, then distribute it per pin
  by proximity to the load.
- **Why:** Capacitors are only useful where their loop inductance is small; a cap on the far side
  of the package is not a cap at the die.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED); `[Johnson]` Ch. 7 (UNVERIFIED)

## RULE DEC-103 — The mounting loop is the capacitor
- **Confidence:** MANDATORY (layout)
- **Applies to:** placement, PDN
- **Check:** Loop area from the pad, through the via, into the plane, back to the other pad. Target
  loop inductance < 1 nH for a high-frequency cap; a 0402 with vias in the pads achieves ~0.5 nH.
- **Fix:** Vias in or immediately beside the pads; no trace between pad and via; ground via as close
  as the pad allows.
- **Why:** Above SRF, the capacitor is its mounting inductance. Two caps with the same value but
  different mounting are different components.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

## RULE DEC-104 — Place bulk capacitance at the load, not at the regulator
- **Confidence:** STRONG
- **Applies to:** placement, PDN
- **Check:** Where does the load step originate? The bulk cap should be within a few cm of it,
  between it and the regulator, so the loop from cap to load is short.
- **Fix:** Move bulk near the load; keep a smaller ceramic at the regulator output for stability.
- **Why:** The bulk cap supplies charge during the regulator's response time; the closer it is, the
  lower the `L·di/dt` droop the load sees.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

## RULE DEC-105 — Do not let two capacitors create an anti-resonance above target
- **Confidence:** CHECK
- **Applies to:** PDN
- **Check:** Two caps of different values in parallel produce a parallel resonance between their
  SRFs, where impedance *rises*. Compute `f = 1/(2π√(L_eff·C_eff))` and check the peak against
  target.
- **Fix:** Add a damping resistor (a few hundred mΩ to a few Ω) in series with the larger cap, or
  choose values whose SRFs are close, or rely on plane capacitance to fill the band.
- **Why:** The anti-resonance peak is where the PDN is worst, and it is exactly where a switching
  load has energy. Adding capacitors can make it worse.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

## RULE DEC-106 — Decouple at the point of load, not at the board edge
- **Confidence:** STRONG
- **Applies to:** placement
- **Check:** For each IC, the nearest capacitor should be within a few mm, and its ground should
  return to the same plane the IC uses.
- **Fix:** Move the cap; if the pinout does not allow it, use a cap array or an embedded
  capacitance layer.
- **Why:** The PDN's job is to hold the voltage at the die, not at the connector. Distance is
  inductance.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED)

## RULE DEC-107 — Stitch ground planes, not just power planes
- **Confidence:** STRONG
- **Applies to:** stackup, PDN, EMC
- **Check:** Count stitching vias per plane pair; spacing should be < λ/20 at the highest frequency
  of concern. At 1 GHz in FR4, λ ≈ 6 in, so spacing < 0.3 in.
- **Fix:** Add a via grid at the board edge and around large plane regions; 0.5 in pitch is a
  practical default, 0.1–0.2 in near connectors and clock regions.
- **Why:** Stitching keeps the two ground planes at the same potential and prevents the plane pair
  from becoming a cavity resonator.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED); `[Bogatin]` Ch. 10

## RULE DEC-108 — Do not split the ground plane under a converter or a high-speed part
- **Confidence:** STRONG
- **Applies to:** stackup, grounding, analog
- **Check:** Any split under an IC forces return current to detour. Check that no split passes
  under a package footprint.
- **Fix:** Keep the plane continuous under the part; partition by placement and by routing, not by
  cutting copper.
- **Why:** A split under a package raises the inductance of every return in that package at once,
  which is the worst possible place for it.
- **Source:** `[Ott]` Ch. 10 (UNVERIFIED); `[Bogatin]` Ch. 10

## RULE DEC-109 — Capacitor voltage rating and derating are not optional
- **Confidence:** MANDATORY (reliability)
- **Applies to:** schematic, PDN
- **Check:** For ceramics, derate to ≤ 50–70 % of rated voltage for Class II dielectrics (X5R/X7R),
  because capacitance falls with DC bias — a 10 µF 6.3 V X5R at 5 V may be 40 % of nominal.
- **Fix:** Use a higher voltage rating or a larger case, or a polymer for bulk. Check the vendor's
  DC-bias curve, not the nominal value.
- **Why:** Effective capacitance, not marked capacitance, is what holds the rail. Under-sizing by
  ignoring DC bias is a common cause of droop.
- **Source:** capacitor datasheets (authoritative); `[H&H]` Ch. 1 (UNVERIFIED)

## RULE DEC-110 — Ferrite beads are filters, not decoupling
- **Confidence:** STRONG
- **Applies to:** PDN, analog, EMC
- **Check:** A bead's impedance is resistive at high frequency and inductive below; it forms an LC
  with the downstream capacitance. Compute the resonance and check for a peak in the band of
  interest.
- **Fix:** Add damping (a resistor in parallel with the bead, or a lossy capacitor) if the bead
  creates a resonance. Do not use a bead where DC drop matters.
- **Why:** An undamped bead-plus-cap is a high-Q resonator; it can amplify noise at its resonance
  instead of attenuating it.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED); `[H&H]` Ch. 9 (UNVERIFIED)

---

## Conflict notes

- **"Bypass every pin with 100 nF"** is a heuristic that survives because it is cheap and usually
  harmless. It is not a PDN design. Where `Ztarget` is tight, compute.
- **Bulk near regulator vs near load.** Regulator datasheets often show bulk at the output for
  loop stability; that is a control-loop requirement, not a transient requirement. Both may be
  needed; they serve different purposes.

## Related

`references/power-integrity.md` · `formulas/pdn-target-impedance.md` ·
`calculators/pdn-target-z.md` · `checklists/power-integrity-review.md` · `examples/pdn-example.md`
