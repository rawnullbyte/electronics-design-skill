# High-speed serial links (SerDes)

Rules for multi-gigabit serial channels: PCIe, USB 3.x/4, SATA, HDMI, DisplayPort, and multi-gigabit
Ethernet. These are the links where "it enumerates on the bench" is not evidence that it works.

Confidence classes: MANDATORY / STRONG / HEURISTIC / CHECK. See `SKILL.md`.

Source keys as in `references/signal-integrity.md`. Protocol numbers are from the respective
specifications; **verify against the current revision** — they change.

---

## RULE SER-101 — Identify the protocol, its rate, and its encoding before any layout rule
- **Confidence:** MANDATORY (process)
- **Applies to:** schematic, routing, Class C
- **Check:** Record: protocol and generation, lane count, signalling rate in GT/s or Gb/s, encoding
  (NRZ or PAM4), and the spec's channel loss and jitter limits. Every later rule depends on these.
- **Fix:** Get the spec section number and revision. Do not apply a rule from this file without
  knowing which generation it is for.
- **Why:** PCIe Gen3 and Gen5 differ by 4× in Nyquist and by 14 dB in loss budget; the same layout
  passes one and fails the other.
- **Source:** PCI-SIG, USB-IF, SATA-IO, HDMI Forum, VESA, IEEE 802.3 (authoritative)

## RULE SER-102 — Compute the Nyquist frequency, not the bit rate
- **Confidence:** MANDATORY
- **Applies to:** all serial links
- **Check:** For NRZ, `f_Nyquist = bit_rate / 2`. For PAM4, `f_Nyquist = symbol_rate / 2` (the symbol
  rate equals the bit rate / 2, so `f_Nyquist = bit_rate / 4`). Loss budgets are specified at Nyquist.
- **Fix:** Use `f_Nyquist` for every loss and material calculation. Confusing bit rate with Nyquist
  overstates the required bandwidth by 2× (NRZ) or 4× (PAM4).
- **Why:** A 16 GT/s NRZ lane has its worst-case loss at 8 GHz, not 16 GHz; budgeting at 16 GHz makes
  every material look inadequate.
- **Source:** `formulas/insertion-loss-and-jitter.md` (LOSS-004)

## RULE SER-103 — Budget insertion loss in dB against the spec's channel limit
- **Confidence:** STRONG
- **Applies to:** Class C
- **Check:** Sum PCB, via, connector, AC-cap, and cable loss at Nyquist (ARC-104). Compare with the
  protocol's allowed channel loss. Keep ≥ 20 % margin, and re-check at the maximum operating
  temperature because `Df` rises with temperature.
- **Fix:** Attack the largest term. If PCB trace loss dominates, shorten the route or change material;
  if vias dominate, reduce layer transitions or backdrill.
- **Why:** Loss is additive in dB and roughly linear in length. A link 1 dB over at 25 °C is typically
  15–25 % higher at 85 °C because `Df` rises with temperature.
- **Source:** `formulas/insertion-loss-and-jitter.md` (LOSS-003); protocol specs

## RULE SER-104 — Use the spec's loss limit, not a generic rule of thumb
- **Confidence:** MANDATORY (spec)
- **Applies to:** Class C
- **Check:** The channel loss limit is protocol- and generation-specific. Typical values (verify the
  current revision and the exact reference plane and frequency):

| Protocol | Rate | Encoding | `f_Nyquist` | Typical channel loss limit |
|---|---|---|---|---|
| USB 2.0 HS | 480 Mb/s | NRZ | 240 MHz | ~ 8 dB (cable + board) |
| USB 3.2 Gen 1 | 5 Gb/s | NRZ | 2.5 GHz | ~ 8–10 dB |
| USB 3.2 Gen 2 | 10 Gb/s | NRZ | 5 GHz | ~ 10–12 dB |
| PCIe Gen 1 | 2.5 GT/s | NRZ | 1.25 GHz | ~ 12 dB |
| PCIe Gen 3 | 8 GT/s | NRZ | 4 GHz | ~ 22 dB |
| PCIe Gen 4 | 16 GT/s | NRZ | 8 GHz | ~ 28 dB |
| PCIe Gen 5 | 32 GT/s | NRZ | 16 GHz | ~ 36 dB |
| SATA 3.0 | 6 Gb/s | NRZ | 3 GHz | ~ 12 dB |
| HDMI 2.0 | 6 Gb/s/lane | NRZ | 3 GHz | ~ 12 dB |
| DisplayPort 1.4 | 8.1 Gb/s/lane | NRZ | 4.05 GHz | ~ 15 dB |
| 10GBASE-KR | 10.3 Gb/s | NRZ | 5.16 GHz | ~ 20 dB |
| 25GBASE-KR | 25.8 Gb/s | NRZ | 12.9 GHz | ~ 25 dB |

- **Fix:** Quote the spec section in the budget. If the spec gives a loss mask (a curve), compare
  against the curve, not a single number.
- **Why:** These limits include the transmitter and receiver equalisation assumptions. A board that
  exceeds them cannot be recovered by a better connector.
- **Source:** protocol specifications (authoritative)

## RULE SER-105 — Place AC coupling capacitors where the spec puts them
- **Confidence:** MANDATORY (spec)
- **Applies to:** schematic, routing
- **Check:** Determine which side owns the AC coupling for each lane (TX or RX) and place the
  capacitors on that side, close to the transmitter. Typical value 100 nF; some protocols use 220 nF
  or specify a range.
- **Fix:** Follow the controller datasheet and the spec. Do not add capacitors at both ends.
- **Why:** Two capacitors in series halve the effective capacitance and add a second discontinuity;
  the wrong side breaks the common-mode definition.
- **Source:** protocol specs; controller datasheets

## RULE SER-106 — Calculate and control via stub resonance
- **Confidence:** STRONG
- **Applies to:** Class C, any layer transition on a lane > 5 Gb/s
- **Check:** A through via from the top to the bottom of the board is a stub of the unused length. Its
  first resonance is `f = v / (4 · L_stub)`. Compare with the lane's Nyquist and its harmonics.
- **Fix:** Backdrill the stub, use blind/buried vias, or route the lane on layers adjacent to the
  connector so the stub is short. Backdrill to leave < 0.25 mm of stub for 10 Gb/s and < 0.1 mm for
  25 Gb/s.
- **Why:** A quarter-wave stub is a short at its resonance; it removes energy at exactly the frequency
  the eye needs.
- **Source:** `formulas/insertion-loss-and-jitter.md` (LOSS-005); `calculators/via-stub-resonance.md`;
  `[Johnson]` Ch. 5 (UNVERIFIED)

## RULE SER-107 — Every lane layer transition needs a return via within 0.5 mm
- **Confidence:** STRONG
- **Applies to:** routing, Class C
- **Check:** Count signal vias and ground vias per transition. Ground vias should be within 0.5 mm and
  symmetric about the differential pair.
- **Fix:** Add ground vias, or use a connector footprint that provides them.
- **Why:** The return current of a differential pair also changes layers; without a nearby via it
  detours, creating a common-mode component and a resonance.
- **Source:** `[Bogatin]` Ch. 10 (UNVERIFIED); `references/signal-integrity.md` (SI-112)

## RULE SER-108 — Keep the pair coupled through the whole channel; mode conversion is loss
- **Confidence:** STRONG
- **Applies to:** routing, Class C
- **Check:** Measure the gap variation along the pair. Any split longer than the edge's spatial extent
  creates a differential-to-common-mode conversion that the receiver cannot recover.
- **Fix:** Re-route around obstacles with the pair coupled; if a split is unavoidable, keep it short
  and compensate the impedance.
- **Why:** Mode conversion shows up as eye closure and as radiated emission; it is not fixed by
  equalisation.
- **Source:** `[Bogatin]` Ch. 12 (UNVERIFIED); `references/transmission-lines.md` (TL-104/105)

## RULE SER-109 — Match inter-pair (lane-to-lane) skew to the protocol's limit
- **Confidence:** STRONG
- **Applies to:** multi-lane links (PCIe x4/x8/x16, USB4, DisplayPort)
- **Check:** Compute skew from length difference: `t_skew = ΔL / v`. Compare with the spec's lane-to-lane
  skew limit. For PCIe Gen3/4 the limit is a few ns; for some links it is much tighter.
- **Fix:** Add serpentine on the short lanes; keep meander amplitude ≤ 3× the pair spacing.
- **Why:** Lane-to-lane skew is corrected by the receiver's lane deskew only within its elastic buffer;
  beyond that the link trains down or fails.
- **Source:** protocol specs; `formulas/insertion-loss-and-jitter.md` (LOSS-008)

## RULE SER-110 — Equalisation compensates loss; it does not fix impedance discontinuities
- **Confidence:** STRONG
- **Applies to:** Class C
- **Check:** Distinguish continuous loss (trace, dielectric) from discrete reflections (vias,
  connectors, stubs). CTLE/DFE/FFE can recover the former; they cannot recover the latter beyond a
  small amount.
- **Fix:** Fix reflections in layout. Use equalisation settings from the vendor's validated
  configuration, not from trial and error on the bench.
- **Why:** A reflection at a given delay produces a fixed ISI pattern; the DFE can cancel a few taps
  but not a strong reflection at an arbitrary delay.
- **Source:** protocol specs; `[Johnson]` Ch. 8 (UNVERIFIED)

## RULE SER-111 — Use S-parameters for connectors and cables; de-embed the fixture
- **Confidence:** CHECK
- **Applies to:** Class C, any measurement or simulation
- **Check:** Connector and cable models are touchstone files with a stated reference plane and valid
  frequency range. Measurements are de-embedded to the device under test, not the fixture.
- **Fix:** Request S-parameters from the vendor; if only an RLC model is available, treat it as valid
  only below its stated frequency.
- **Why:** An un-de-embedded measurement includes fixture loss and reflections, which can be larger
  than the effect being measured.
- **Source:** `[Bogatin]` Ch. 7 (UNVERIFIED); vendor S-parameter files

## RULE SER-112 — Verify against the compliance test, not the bench link
- **Confidence:** MANDATORY (process)
- **Applies to:** Class C
- **Check:** The link has a compliance plan: eye mask at the specified BER, jitter tolerance, return
  loss, and (for some protocols) transmitter output. The test points and fixtures are defined.
- **Fix:** Run pre-compliance on the first article; do not ship on "it enumerated".
- **Why:** A link can enumerate at BER 1e−9 and fail the spec at 1e−12; the margin only appears under
  the compliance test.
- **Source:** protocol compliance test specifications

## RULE SER-113 — Power and ground noise on the SerDes supply is part of the jitter budget
- **Confidence:** STRONG
- **Applies to:** Class C
- **Check:** The PHY/SerDes rail has a PDN target (PDN-001) and the supply-induced jitter is estimated
  or measured. Power-supply ripple at the clock frequency modulates the edge position.
- **Fix:** Add local decoupling, a ferrite or LDO for the PHY rail if the switcher noise is too high,
  and keep the return path under the lane continuous.
- **Why:** Supply noise is one of the largest contributors to random jitter on high-speed PHYs, and it
  is invisible in a loss budget.
- **Source:** `references/decoupling-and-pdn.md`; `[Bogatin]` Ch. 15 (UNVERIFIED)

## RULE SER-114 — Route reference clocks as their own controlled-impedance, isolated net
- **Confidence:** STRONG
- **Applies to:** Class C
- **Check:** The reference clock (100 MHz HCSL/LP-HCSL, or the protocol's clock) has a continuous
  reference plane, is isolated from switching returns, and meets the jitter spec at the receiver.
- **Fix:** Keep it short, terminate per the driver's requirement, and never share a plane slot with a
  switching regulator return.
- **Why:** Reference-clock jitter passes almost directly into the serial output; a noisy clock destroys
  the link margin that the layout just bought.
- **Source:** `[Ott]` Ch. 10 (UNVERIFIED); `references/signal-integrity.md` (SI-109)

---

## Conflict notes

- **"SerDes is self-equalising, so layout matters less"** is backwards. Equalisation extends reach; it
  does not remove the need for a controlled impedance and a return path.
- **Backdrill vs blind vias.** Backdrill is cheaper for through-hole boards; blind/buried vias are
  better for HDI. Both are valid; the choice is a fab-capability and cost decision.
- **Spec limits vs vendor limits.** The protocol limit is the maximum the standard allows; the
  controller vendor often specifies a tighter board-level limit for their part. Use the tighter one.

## Related

`references/design-classes-and-budgets.md` · `references/stackup-and-materials.md` ·
`formulas/insertion-loss-and-jitter.md` · `calculators/via-stub-resonance.md` ·
`calculators/insertion-loss-budget.md` · `calculators/length-match.md` ·
`checklists/serdes-review.md` · `references/domain-blocks/usb.md` · `references/domain-blocks/ethernet.md`
