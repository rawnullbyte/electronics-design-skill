# USB and USB-C

Block rules for USB 2.0, USB 3.x, and USB-C. Connector and protocol numbers come from the USB-IF
specifications and are authoritative; verify against the current revision.

Source keys as in `../../references/signal-integrity.md`.

---

## RULE USB-101 — USB-C sink needs 5.1 kΩ on each CC pin, independently
- **Confidence:** MANDATORY (spec)
- **Applies to:** schematic
- **Check:** A device that only sinks power (UFP) must present `Rd = 5.1 kΩ ±10 %` from CC1 to GND
  and from CC2 to GND. Two separate resistors, not one shared.
- **Fix:** Add both. A single resistor on both pins tells the source the cable is e-marked and can
  cause the port to supply VBUS incorrectly or not at all.
- **Why:** The source detects `Rd` to decide it may supply VBUS and how much current to advertise.
  Two independent `Rd` values are what makes the connector orientation-agnostic.
- **Source:** USB Type-C Cable and Connector Specification (authoritative)

## RULE USB-102 — USB-C source advertises current with `Rp`, not with a fixed resistor to 5 V
- **Confidence:** MANDATORY (spec)
- **Applies to:** schematic
- **Check:** A source (DFP) presents `Rp` on CC: 56 kΩ (default, 500 mA), 22 kΩ (1.5 A), 10 kΩ
  (3 A) to VBUS, or an active current source equivalent.
- **Fix:** Use a proper CC controller or the correct `Rp`; do not tie CC to VBUS directly.
- **Why:** The sink reads the `Rp` divider to learn the available current. A wrong `Rp` either
  over-advertises (violating the cable's rating) or under-advertises (slow charging).
- **Source:** USB Type-C specification

## RULE USB-103 — VBUS bulk capacitance must absorb a hot-plug inrush
- **Confidence:** STRONG
- **Applies to:** schematic, PDN
- **Check:** `C` limits `dV/dt`; too much capacitance trips the source's overcurrent. The spec caps
  sink capacitance at 10 µF for a UFP (verify current revision).
- **Fix:** Stay within the limit; add a soft-start or an eFuse for a large downstream load.
- **Why:** A large uncharged capacitor looks like a short at plug-in; the source either current-limits
  or drops VBUS, causing a failed enumeration.
- **Source:** USB 2.0 / Type-C specification

## RULE USB-104 — Route D+/D− as a 90 Ω differential pair, 45 Ω single-ended
- **Confidence:** MANDATORY (for USB 2.0 HS)
- **Applies to:** routing, high-speed
- **Check:** `Zdiff = 90 Ω ±10 %` for USB 2.0 HS; USB 3.x SuperSpeed is 90 Ω differential as well.
  Compute from the stackup with `calculators/differential-impedance.md`.
- **Fix:** Tune width and gap; keep the pair coupled; no stubs to the connector.
- **Why:** The receiver's squelch and eye mask assume the specified impedance; a mismatch shows as
  eye closure and, at the limit, enumeration failure.
- **Source:** USB 2.0 specification; `[Bogatin]` Ch. 12 (UNVERIFIED)

## RULE USB-105 — Keep the pair length-matched and the intra-pair skew small
- **Confidence:** STRONG
- **Applies to:** routing
- **Check:** USB 2.0 HS tolerates roughly 50 ps of intra-pair skew (~0.3 in in FR4); SuperSpeed is
  tighter. Verify against the spec revision.
- **Fix:** Match within the budget; avoid meanders tighter than 3W.
- **Why:** Skew is common-mode conversion, which radiates and reduces the differential eye.
- **Source:** USB specification; `[Bogatin]` Ch. 12 (UNVERIFIED)

## RULE USB-106 — Do not run USB data under the connector or across a plane split
- **Confidence:** STRONG
- **Applies to:** routing
- **Check:** Reference plane continuous under the pair from connector to PHY; no split, no void.
- **Fix:** Re-route or move the split; keep the pair on one layer as far as possible.
- **Why:** The pair's return current must stay under it; a split turns the pair into a radiator,
  which is a common cause of USB EMC failures.
- **Source:** `[Ott]` Ch. 12 (UNVERIFIED); `[Bogatin]` Ch. 10

## RULE USB-107 — Shield and VBUS need their own protection and filtering
- **Confidence:** STRONG
- **Applies to:** schematic, EMC
- **Check:** ESD on VBUS, D+/D−, CC, and SBU; a common-mode choke on SuperSpeed pairs if EMC is
  marginal; shield bonded to chassis, not to signal ground, at the connector.
- **Fix:** TVS array at the connector; series ferrite only where it does not unbalance the pair.
- **Why:** A cable is the antenna; the connector is where the outside world enters, so protection
  and filtering belong there.
- **Source:** `[Ott]` Ch. 12, 15 (UNVERIFIED)

## RULE USB-108 — SuperSpeed lanes need AC coupling and a defined reference
- **Confidence:** STRONG
- **Applies to:** schematic, high-speed
- **Check:** AC coupling capacitors (typically 100 nF) on the TX pairs, placed per the spec; RX
  pairs are usually AC-coupled inside the host/device. Confirm which side owns the caps.
- **Fix:** Follow the controller datasheet; do not add caps on both ends.
- **Why:** The common-mode voltage differs between transmitter and receiver; the coupling capacitor
  is what allows the link to work across that difference.
- **Source:** USB 3.x specification; controller datasheets

## RULE USB-109 — PD (Power Delivery) is a protocol, not a resistor divider
- **Confidence:** MANDATORY (spec)
- **Applies to:** schematic
- **Check:** If the design negotiates more than 5 V or more than 3 A, it needs a PD controller on CC
  with BMC signalling, plus VBUS switching and protection rated for the negotiated voltage.
- **Fix:** Use a certified PD controller; size VBUS FETs, caps, and TVS for 20 V (or 48 V for
  EPR) and the advertised current.
- **Why:** PD messages are modulated on CC; a resistor network cannot request a voltage, and a
  mis-rated VBUS path fails at the first high-voltage contract.
- **Source:** USB PD specification (authoritative)

## RULE USB-110 — Do not power a sink from VBUS without a defined path
- **Confidence:** STRONG
- **Applies to:** schematic
- **Check:** A bus-powered device draws from VBUS through a regulator; a self-powered device must not
  back-feed VBUS.
- **Fix:** Add an ideal diode or a load switch to prevent back-powering; check reverse current
  through the regulator.
- **Why:** Back-feeding VBUS into an unpowered host is a spec violation and can damage the host.
- **Source:** USB 2.0 specification; `[H&H]` Ch. 9 (UNVERIFIED)

---

## Conflict notes

- **USB 2.0 vs 3.x impedance.** Both are 90 Ω differential, but the allowed tolerance and the
  loss budget differ sharply. Do not apply USB 2.0's relaxed rules to a SuperSpeed pair.
- **"5.1 kΩ on CC" is for a sink only.** A source with 5.1 kΩ will never supply VBUS; the two roles
  use different resistors. Mixing them is the most common USB-C schematic error.

## Related

`../../checklists/schematic-review.md` · `../../calculators/differential-impedance.md` ·
`../../references/signal-integrity.md` · `[pcb-layout-skill]` USB-C fan-out reference
