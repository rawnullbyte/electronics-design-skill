# Grounding and return paths

Ground is a circuit, not a symbol. Every rule here follows from one idea: current returns by the
path of least impedance, and at high frequency that path is directly under the signal.

Source keys as in `references/signal-integrity.md`.

---

## RULE GND-101 — Treat "ground" as a net with impedance, not as a reference
- **Confidence:** MANDATORY (conceptual basis)
- **Applies to:** schematic, grounding, EMC, analog
- **Check:** For every ground net, ask: what current flows in it, and where? Compute the drop:
  `V = I·R` at DC, `V = L·di/dt` at high frequency.
- **Fix:** Draw the return current explicitly on a sketch. If you cannot, the design has an
  undefined return path.
- **Why:** Most "ground noise" is a real voltage across a real impedance. Naming it ground does not
  make it zero.
- **Source:** `[Ott]` Ch. 10 (UNVERIFIED); `[Bogatin]` Ch. 10

## RULE GND-102 — Prefer a continuous plane over a star ground above ~1 MHz
- **Confidence:** STRONG
- **Applies to:** grounding, stackup
- **Check:** Star grounds work when the wavelengths are long compared with the wiring; above a few
  MHz, the inductance of the star's spokes dominates and the star becomes a set of antennas.
- **Fix:** Use a single continuous plane for digital and mixed-signal above ~1 MHz; partition by
  placement (keep noisy parts away from quiet ones), not by cutting the plane.
- **Why:** Return current takes the path of least impedance, which at high frequency is the path
  of least inductance — directly under the trace. A star forces a long detour.
- **Source:** `[Ott]` Ch. 10 (UNVERIFIED)

## RULE GND-103 — Split analog and digital only when the partition is real
- **Confidence:** HEURISTIC (STRONG when done correctly)
- **Applies to:** grounding, analog, stackup
- **Check:** A split is justified when there is a genuine galvanic or noise boundary (isolated
  interface, high-power switching, precision front end with a defined single-point reference).
  It is not justified merely because the design is "mixed signal".
- **Fix:** If you split, join the two grounds at exactly one point, under the converter, with a
  bridge wide enough for the return current. If you cannot name that point, do not split.
- **Why:** A split without a defined bridge creates a dipole antenna and forces every crossing
  signal to detour. Many "mixed-signal" boards are better with one plane and careful placement.
- **Source:** `[Ott]` Ch. 10 (UNVERIFIED); `[Bogatin]` Ch. 10

## RULE GND-104 — Route the return under the signal, and keep the layer adjacent
- **Confidence:** MANDATORY (for controlled impedance)
- **Applies to:** stackup, routing
- **Check:** Signal layer must have a plane within one dielectric layer. Check the stackup: no
  signal-signal adjacency for high-speed nets.
- **Fix:** Reorder the stackup so every signal layer has an adjacent plane. A 4-layer board should
  be SIG-GND-PWR-SIG, not SIG-SIG-GND-PWR.
- **Why:** The return current spreads in the nearest plane; if the nearest conductor is another
  signal layer, the return is undefined and crosstalk is severe.
- **Source:** `[Bogatin]` Ch. 10; `[Ritchey-1]`

## RULE GND-105 — Every layer change needs a return via within ~0.1 in
- **Confidence:** STRONG
- **Applies to:** routing, EMC
- **Check:** Count signal vias and return vias in a bus transition. Add a ground via adjacent to
  each signal via, or a distributed ground via field.
- **Fix:** Place a ground via within 2.5 mm of each signal via, ideally in the same via field.
- **Why:** The return current must change layers too. Without a nearby path it detours, creating a
  loop that radiates and an inductance that reflects.
- **Source:** `[Bogatin]` Ch. 10; `[Johnson]` Ch. 5 (UNVERIFIED)

## RULE GND-106 — Do not cross a plane split with a fast edge
- **Confidence:** STRONG
- **Applies to:** routing, EMC
- **Check:** Overlay the route on the reference plane; find any gap under a fast net.
- **Fix:** Re-route, move the split, or (last resort) stitch with capacitors at the crossing.
- **Why:** Return current cannot cross the gap, so it detours around it; the loop area grows by
  orders of magnitude and the structure radiates.
- **Source:** `[Ritchey-1]`; `[Ott]` Ch. 10 (UNVERIFIED)

## RULE GND-107 — Chassis ground and signal ground meet at one controlled point
- **Confidence:** STRONG
- **Applies to:** grounding, EMC, connectors
- **Check:** Find every connection between signal ground and chassis. There should be one, or a
  defined network (capacitor + resistor) at the connector.
- **Fix:** Bond at the I/O connector with a low-inductance connection; avoid multiple random bonds
  that create ground loops.
- **Why:** Multiple bonds form loops that pick up ambient fields; a single bond defines the
  reference and keeps the loop area small.
- **Source:** `[Ott]` Ch. 12 (UNVERIFIED)

## RULE GND-108 — Guard traces need stitching vias to be guards
- **Confidence:** STRONG
- **Applies to:** routing, analog, RF
- **Check:** A guard trace with no vias is a floating conductor and can couple noise *into* the
  victim. Count vias along the guard.
- **Fix:** Stitch every λ/20 (≈ 0.3 in at 1 GHz in FR4) or more densely, and connect both ends.
- **Why:** An unstitched guard is an antenna; a stitched guard is a shield.
- **Source:** `[Ott]` Ch. 10 (UNVERIFIED)

## RULE GND-109 — Kelvin-connect current-carrying shunts and sense points
- **Confidence:** STRONG
- **Applies to:** analog, power, sensors
- **Check:** Current-sense traces must tap the shunt at the inside of the pads, not share the
  high-current copper. Look for a shared segment between force and sense.
- **Fix:** Route sense traces as a separate pair from the pad centres, ideally on a different layer
  with a via at the pad.
- **Why:** Shared copper adds `I·R` to the sensed voltage; a 1 mΩ shared segment at 10 A is 10 mV,
  which is a large error on a 50 mV shunt.
- **Source:** `[H&H]` Ch. 4 (UNVERIFIED); `[Bogatin]` Ch. 10

## RULE GND-110 — Ground the exposed pad, and ground it well
- **Confidence:** MANDATORY (thermal and electrical)
- **Applies to:** placement, routing, DFM
- **Check:** QFN/DFN exposed pads need a via array to the ground plane, plus solder paste
  coverage. Check the via count against the thermal requirement.
- **Fix:** 3×3 to 5×5 via array, 0.3 mm drill, tented or plugged, with paste divided into windows
  to avoid voiding.
- **Why:** The pad is both the thermal path and the RF/return reference; a poorly grounded pad
  causes both overheating and instability.
- **Source:** package datasheets (authoritative); `[H&H]` Ch. 9 (UNVERIFIED)

---

## Conflict notes

- **Single-point vs multipoint ground.** Single-point is correct below ~1 MHz and for safety
  isolation; multipoint (plane) is correct above. Mixed-signal designs usually need a plane with a
  defined single-point tie at the converter, which is both, in different frequency bands.
- **"Never split the ground"** and **"split analog and digital"** are both stated as absolutes in
  different sources. Both are wrong as absolutes. The question is whether a real boundary exists
  and whether you can define the bridge. See GND-103.

## Related

`references/emc-emi.md` · `references/parasitics-and-impedance.md` ·
`formulas/parasitics.md` · `checklists/routing-review.md`
