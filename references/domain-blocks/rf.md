# RF

Block rules for sub-6 GHz RF: impedance, matching, keep-outs, and the layout discipline that makes
a matching network mean anything.

Source keys as in `../../references/signal-integrity.md`.

---

## RULE RF-101 — RF is a controlled-impedance problem at every node, not only on the trace
- **Confidence:** MANDATORY
- **Applies to:** RF, routing, stackup
- **Check:** Every node from the transceiver to the antenna is 50 Ω (or the design's impedance):
  trace, pad, connector, filter, switch, antenna feed.
- **Fix:** Use coplanar waveguide with ground (CPWG) or microstrip with a solid reference; keep the
  pad and via transitions compensated.
- **Why:** A single 20 Ω pad in a 50 Ω chain is a reflection that costs link budget and distorts
  the match; the chain is only as good as its worst node.
- **Source:** `[Bogatin]` Ch. 5 (UNVERIFIED); RF vendor layout guides (authoritative)

## RULE RF-102 — Keep the RF trace short, straight, and on one layer
- **Confidence:** STRONG
- **Applies to:** RF, routing
- **Check:** Count layer changes and length between the radio and the antenna. Each via is an
  inductance and a discontinuity.
- **Fix:** Place the antenna connector or antenna at the board edge nearest the radio; route on the
  top layer; avoid vias entirely where possible.
- **Why:** At 2.4 GHz, 1 nH is ~15 Ω; a via is a lumped element that must be tuned out, and tuning
  is done on the bench, not in the CAD tool.
- **Source:** `[Johnson]` Ch. 5 (UNVERIFIED); module datasheets

## RULE RF-103 — Ground the coplanar structure with dense stitching
- **Confidence:** MANDATORY (for CPWG)
- **Applies to:** RF, routing
- **Check:** Stitching via spacing along the CPWG ground: typically ≤ λ/20, in practice 0.5–1 mm at
  2.4 GHz and 0.3 mm at 5 GHz.
- **Fix:** Add a via fence on both sides; connect top ground to the reference plane everywhere.
- **Why:** CPWG depends on the top-side ground being at the same potential as the bottom reference;
  sparse stitching turns it into a slotline with an undefined mode.
- **Source:** RF layout guides (authoritative)

## RULE RF-104 — Keep a copper-free keep-out under and around the antenna
- **Confidence:** MANDATORY (module-specific)
- **Applies to:** RF, placement, mechanical
- **Check:** The module datasheet specifies a keep-out (often 5–15 mm) with no copper, no battery,
  no metal, and sometimes no ground plane on any layer.
- **Fix:** Enforce it in the CAD as a keep-out on all layers; verify with a 3D check against the
  enclosure and the battery.
- **Why:** Copper and metal near the antenna detune it and absorb radiated power; the result is
  reduced range that no matching network can recover.
- **Source:** module datasheets (authoritative)

## RULE RF-105 — Match at the antenna feed, and keep the matching network's ground solid
- **Confidence:** STRONG
- **Applies to:** RF, schematic, placement
- **Check:** The matching network (π or T) sits at the antenna feed, with its ground vias directly
  at the shunt elements.
- **Fix:** Place shunt elements first; use 0402 or smaller; keep the ground via within 0.5 mm.
- **Why:** Above 1 GHz the shunt element's ground inductance is part of the match; a distant via
  changes the impedance you tuned.
- **Source:** RF layout guides (authoritative)

## RULE RF-106 — Shield the radio from the digital and power sections
- **Confidence:** STRONG
- **Applies to:** RF, placement, EMC
- **Check:** Distance and shielding between the PA/LNA and switching regulators, DDR, and high-speed
  digital. Check for a shield can footprint.
- **Fix:** Separate by placement and a shield can bonded around its perimeter; filter the supply into
  the radio.
- **Why:** The radio's receive sensitivity is set by noise at its input; a nearby switching regulator
  raises the noise floor across the band.
- **Source:** `[Ott]` Ch. 13 (UNVERIFIED)

## RULE RF-107 — Do not route digital signals under the RF section
- **Confidence:** STRONG
- **Applies to:** routing, RF
- **Check:** Any digital or power trace on any layer under the RF area, especially under the antenna
  and the matching network.
- **Fix:** Keep the region clear on all layers; if a plane is needed, use ground only.
- **Why:** A digital trace under an RF node couples through the dielectric and the plane; the
  coupling is worst exactly where the RF impedance is highest.
- **Source:** `[Ott]` Ch. 11 (UNVERIFIED)

## RULE RF-108 — Treat the crystal/TCXO as an RF component
- **Confidence:** STRONG
- **Applies to:** placement, RF, timing
- **Check:** Reference clock phase noise versus the radio's requirement; placement and supply
  filtering.
- **Fix:** Dedicated LDO, guard ring, short clock trace, no crossing under the radio.
- **Why:** Reference phase noise sets the radio's error vector magnitude and its adjacent-channel
  performance; it cannot be fixed downstream.
- **Source:** RF IC datasheets (authoritative)

## RULE RF-109 — Verify the stackup's RF properties, not only its impedance
- **Confidence:** CHECK
- **Applies to:** stackup, RF
- **Check:** `Dk` and `Df` at the operating frequency (they differ from 1 MHz values), copper
  roughness, and the reference plane's continuity.
- **Fix:** Use the material's RF datasheet; for a long feed, prefer a lower-loss laminate.
- **Why:** Loss and phase shift depend on `Df` at the actual frequency; a material that is fine at
  100 MHz can be lossy at 5 GHz.
- **Source:** laminate datasheets (authoritative); `[Bogatin]` Ch. 7 (UNVERIFIED)

## RULE RF-110 — Antenna keep-out is a mechanical constraint as much as an electrical one
- **Confidence:** MANDATORY
- **Applies to:** mechanical, RF
- **Check:** Enclosure material, battery position, hand position, and the ground plane's size and
  shape near the antenna.
- **Fix:** Design the keep-out into the mechanical model; test with the final enclosure, not a bare
  board.
- **Why:** An antenna tuned on a bare board detunes in the product; the enclosure and the user's hand
  are part of the antenna system.
- **Source:** module/antenna datasheets (authoritative)

---

## Conflict notes

- **"50 Ω everywhere"** is the default, but the antenna feed is often not 50 Ω; the matching network
  exists to transform it. Do not force 50 Ω at the antenna and then add a match.
- **CPWG vs microstrip.** CPWG is more tolerant of thin substrates and easier to keep 50 Ω, but it
  needs dense stitching. Microstrip is simpler but its impedance depends strongly on `h`.

## Related

`../../references/transmission-lines.md` · `../../calculators/microstrip-z0.md` ·
`../../references/emc-emi.md`
