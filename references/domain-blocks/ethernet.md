# Ethernet

Block rules for 10/100/1000BASE-T and the magnetics around them. Numbers come from IEEE 802.3 and
PHY vendor application notes, which are authoritative; verify against the specific PHY datasheet.

Source keys as in `../../references/signal-integrity.md`.

---

## RULE ETH-101 — Route the MDI pairs as 100 Ω differential, with the PHY's own tolerance
- **Confidence:** MANDATORY (spec + PHY)
- **Applies to:** routing, high-speed
- **Check:** `Zdiff = 100 Ω ±10 %` (typical), computed from the actual stackup. Each pair is a
  separate differential pair; the four pairs are not coupled to each other.
- **Fix:** Tune width/gap per pair; keep intra-pair coupling; do not route pairs as a bus.
- **Why:** The transformer and the cable are 100 Ω; a mismatch at the board end reflects and
  reduces the link margin, which shows up as retransmits at long cable lengths.
- **Source:** IEEE 802.3; PHY datasheets (authoritative)

## RULE ETH-102 — Keep the PHY-to-magnetics distance short and the pairs matched
- **Confidence:** STRONG
- **Applies to:** placement, routing
- **Check:** PHY to magnetics typically < 25 mm; intra-pair skew matched to a few tens of ps;
  inter-pair skew is not critical for 1000BASE-T because the pairs are independent.
- **Fix:** Place the magnetics close to the PHY and the connector close to the magnetics.
- **Why:** The segment between PHY and magnetics is unshielded and unbalanced to the outside world;
  length there is both loss and an EMI path.
- **Source:** PHY application notes (authoritative)

## RULE ETH-103 — Terminate the cable-side centre taps (Bob Smith termination)
- **Confidence:** STRONG
- **Applies to:** schematic, EMC
- **Check:** The cable-side centre taps of the four pairs are joined and terminated to chassis
  through a 75 Ω resistor and a 1 nF / 2 kV capacitor (per pair or common, per vendor).
- **Fix:** Add the termination; use a high-voltage-rated capacitor.
- **Why:** The termination equalises the common-mode impedance of the four pairs, which suppresses
  common-mode current on the cable — the dominant Ethernet EMC mechanism.
- **Source:** PHY/magnetics application notes; `[Ott]` Ch. 12 (UNVERIFIED)

## RULE ETH-104 — Do not cross the isolation barrier with copper
- **Confidence:** MANDATORY (safety)
- **Applies to:** placement, routing, DFM
- **Check:** The magnetics define an isolation barrier; no trace, plane, or pour may cross it. Check
  creepage and clearance across the barrier per the applicable standard (e.g. 802.3 isolation,
  IEC 60950/62368 for the product).
- **Fix:** Keep a slot under the transformer; place the PHY side and cable side clearly apart; verify
  the transformer's isolation rating.
- **Why:** The barrier is a safety function; copper across it defeats the isolation and creates a
  creepage path.
- **Source:** IEEE 802.3 isolation requirements; IEC 62368-1 (authoritative)

## RULE ETH-105 — Keep the crystal/clock and the PHY's reference clean
- **Confidence:** STRONG
- **Applies to:** placement, timing
- **Check:** The PHY reference clock (25 MHz typically) jitter budget; crystal placement per
  `PR-103`; no switching regulator coupling into the clock.
- **Fix:** Dedicated LDO or filter for the PHY's analog supply; guard the clock.
- **Why:** Ethernet PHYs are jitter-sensitive; a noisy reference increases the link's error rate
  without any visible analog symptom.
- **Source:** PHY datasheets (authoritative); ST AN2867 for crystal rules

## RULE ETH-106 — The RJ45 shield and the LED returns are not signal ground
- **Confidence:** STRONG
- **Applies to:** schematic, EMC
- **Check:** Shield tied to chassis at the connector; LEDs driven from the PHY side with their own
  return, not shared with the MDI pairs.
- **Fix:** Use a shielded connector with a chassis bond; keep LED traces away from the pairs.
- **Why:** The shield carries the cable's common-mode current; tying it to signal ground injects
  that current into the board.
- **Source:** `[Ott]` Ch. 12 (UNVERIFIED)

## RULE ETH-107 — Magnetics are not optional, and their rating matters
- **Confidence:** MANDATORY
- **Applies to:** schematic
- **Check:** Integrated magnetics or a discrete transformer with the correct turns ratio, isolation
  voltage, and centre taps. Check the common-mode choke rating.
- **Fix:** Match the magnetics to the PHY's recommended part; do not substitute a "similar" one.
- **Why:** The magnetics set the isolation, the impedance transformation, and the common-mode
  rejection; a wrong part produces a link that works on a short cable and fails on a long one.
- **Source:** PHY datasheets; magnetics datasheets

## RULE ETH-108 — Do not route the MDI pairs over a split or under the transformer
- **Confidence:** STRONG
- **Applies to:** routing
- **Check:** Reference plane continuous under each pair up to the magnetics; the isolation slot is
  under the transformer only.
- **Fix:** Re-route; keep the pairs on the surface layer where possible.
- **Why:** The pair's return must stay under it; a split or a slot turns the pair into a radiator,
  and Ethernet cables are efficient antennas.
- **Source:** `[Bogatin]` Ch. 10; `[Ott]` Ch. 12 (UNVERIFIED)

---

## Conflict notes

- **"Ethernet is robust, layout does not matter"** is false at 1000BASE-T and above: the link
  margin is consumed by return loss and crosstalk, and the failure mode is retransmits under load,
  not a dead link.
- **Isolation distance** depends on the product standard (62368 vs 60950) and the pollution degree.
  The magnetics datasheet gives the component rating; the board layout must meet the system
  standard. Do not use a single number for both.

## Related

`../../references/emc-emi.md` · `../../references/grounding-and-return-paths.md` ·
`../../checklists/placement-review.md`
