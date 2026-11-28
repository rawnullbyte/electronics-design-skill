# Isolation and safety

Mains, battery, medical, and any design with a galvanic barrier. `DFM-111` gives the spacing principle;
this file gives the barrier design. **This is a safety area: a qualified person must review the final
design, and the applicable standard governs over anything here.**

Confidence classes: MANDATORY / STRONG / HEURISTIC / CHECK. See `SKILL.md`.

Source keys as in `references/signal-integrity.md`. Standard values are typical and must be **verified
against the current edition** of the applicable standard.

---

## RULE ISO-101 — Draw the barrier before you draw the circuit
- **Confidence:** MANDATORY (process)
- **Applies to:** any design with a galvanic barrier
- **Check:** A barrier diagram marks every conductor that crosses from one side to the other: power,
  signal, ground, shield, and any mechanical part. Each crossing is classified as basic, supplementary,
  double, or reinforced insulation.
- **Fix:** Redraw the schematic with the barrier as a visible line. Anything that crosses without a
  classification is a defect.
- **Why:** The barrier is the safety function; it must be designed as a unit, not assembled from
  individually-safe parts.
- **Source:** IEC 62368-1 (safety of audio/video, IT, and communication equipment); IEC 60664-1
  (insulation coordination)

## RULE ISO-102 — Classify the insulation: functional, basic, supplementary, double, reinforced
- **Confidence:** MANDATORY (standard)
- **Applies to:** barrier design
- **Check:** Each crossing has one class:

| Class | Meaning | Typical use |
|---|---|---|
| Functional | isolates for function only, no shock hazard | signal isolation between two SELV domains |
| Basic | protects against shock from one fault | primary to secondary in some topologies |
| Supplementary | second, independent layer added to basic | — |
| Double | basic + supplementary | where the standard requires two layers |
| Reinforced | single layer with double the withstand | mains to SELV in most IT/AV products |

- **Fix:** Use the class the standard requires for the circuit's voltage and environment; do not
  downgrade to save space.
- **Why:** The class sets the spacing, the test voltage, and the component ratings. A reinforced barrier
  built to basic spacing fails the hipot test.
- **Source:** IEC 62368-1; IEC 60664-1

## RULE ISO-103 — Clearance and creepage come from a table, not from memory
- **Confidence:** MANDATORY (standard)
- **Applies to:** all barriers
- **Check:** Look up the values for: working voltage, pollution degree, overvoltage category, material
  group, and altitude. Typical values for **250 Vrms working, pollution degree 2, OVC II, material
  group IIIa** (verify against the current standard):

| Insulation | Clearance (through air) | Creepage (along surface) |
|---|---|---|
| Functional | 0.5–1.0 mm | 1.0–1.5 mm |
| Basic | ~ 2.0 mm | ~ 2.5 mm |
| Reinforced | ~ 4.0 mm | ~ 5.0 mm |

At 400 Vrms the values increase by roughly 50–100 %. At 600 Vrms they increase again; do not
extrapolate linearly.
- **Fix:** Use the table for the actual conditions; add margin for manufacturing and contamination.
- **Why:** Clearance and creepage are different physics (air breakdown vs surface tracking) and have
  different tables; using one for the other is the classic barrier error.
- **Source:** IEC 62368-1 Annex (tables); IEC 60664-1

## RULE ISO-104 — Slot the board when surface creepage cannot be met
- **Confidence:** STRONG
- **Applies to:** tight barriers
- **Check:** If the required creepage does not fit, a slot or cutout through the board increases the
  surface path. The slot must be wide enough that contamination cannot bridge it (typically ≥ 1 mm).
- **Fix:** Add a routed slot, or move the barrier to a connector or an isolation component.
- **Why:** Creepage is measured along the surface; a slot forces the path around it, which is often
  cheaper than a bigger board.
- **Source:** IEC 60664-1; `references/dfm-and-fab-rules.md` (DFM-111)

## RULE ISO-105 — Y-capacitors bridge the barrier; X-capacitors do not
- **Confidence:** MANDATORY (safety)
- **Applies to:** mains input, EMI filtering
- **Check:** Y-caps (line-to-chassis or across the barrier) are safety-rated (Y1/Y2) and their leakage
  current is within the standard's limit. X-caps are line-to-line and are not a barrier component.
- **Fix:** Use the correct class; compute the leakage current at the line frequency and compare with
  the limit (lower for medical).
- **Why:** A Y-cap is the one component that intentionally connects the two sides; a non-safety part
  there is a single-fault shock hazard.
- **Source:** IEC 60384-14 (EMI capacitors); IEC 62368-1 (leakage current)

## RULE ISO-106 — Transformers and optocouplers must be rated for the barrier, not just the voltage
- **Confidence:** MANDATORY (component)
- **Applies to:** isolated supplies, isolated interfaces
- **Check:** The isolation component's datasheet states the insulation class, the working voltage, the
  creepage and clearance, and the test voltage. It must meet the barrier class from ISO-102.
- **Fix:** Choose a part certified for the class; check the pin spacing and the internal construction.
- **Why:** A transformer with the right turns ratio but the wrong insulation class is a safety defect,
  not an electrical one.
- **Source:** component datasheets; IEC 62368-1; UL 60950/62368 certification

## RULE ISO-107 — No copper crosses the barrier; keep a documented keepout
- **Confidence:** MANDATORY
- **Applies to:** layout
- **Check:** Every layer has a barrier keepout with no copper, no plane, and no via. The keepout width
  equals the required clearance plus manufacturing tolerance. Check inner layers and plane splits.
- **Fix:** Add a keepout on every layer; verify in the Gerber, not only in the EDA.
- **Why:** An inner-layer plane that crosses the barrier defeats it while looking correct on the top
  layer.
- **Source:** IEC 62368-1; `checklists/pre-fab-review.md` (isolation check)

## RULE ISO-108 — Plan for common-mode transients and surge across the barrier
- **Confidence:** STRONG
- **Applies to:** mains-connected or cable-connected equipment
- **Check:** The barrier sees common-mode surge (IEC 61000-4-5) and EFT (61000-4-4). The Y-cap and the
  isolation component must survive the transient; the creepage must not flash over.
- **Fix:** Add a spark gap or a varistor on the mains side, keep the Y-cap short, and verify the
  barrier's transient rating.
- **Why:** A barrier that passes the hipot test can still flash over during a surge if the transient
  path is long and inductive.
- **Source:** IEC 61000-4-4/-5; IEC 62368-1

## RULE ISO-109 — Protective earth and chassis bonding are part of the safety function
- **Confidence:** MANDATORY
- **Applies to:** Class I equipment (earthed)
- **Check:** PE conductor size, bonding resistance, and the connection to chassis are per the standard.
  The PE path must carry the fault current without opening.
- **Fix:** Use a dedicated PE stud or a wide copper bond; test the bonding resistance.
- **Why:** PE is the backup for basic insulation failure; a high-resistance bond makes the chassis live.
- **Source:** IEC 62368-1; IEC 60950-1 (PE requirements)

## RULE ISO-110 — Battery safety is a separate barrier problem
- **Confidence:** MANDATORY (safety)
- **Applies to:** Li-ion and other high-energy cells
- **Check:** The cell has protection (over/under voltage, overcurrent, temperature), and the board adds
  a second, independent layer where the standard requires it. Charging is inhibited outside the
  temperature window.
- **Fix:** Use a protected cell or a protection IC; add a fuse and a charge-enable FET; verify the
  charger's fault behaviour.
- **Why:** A single protection failure on a Li-ion cell is a fire, not a reset; the second layer is the
  safety function.
- **Source:** IEC 62133 (cells and batteries); `references/domain-blocks/lithium-chargers.md`

## RULE ISO-111 — Derate clearance for altitude
- **Confidence:** MANDATORY (standard)
- **Applies to:** equipment rated above 2000 m
- **Check:** Air clearance must be multiplied by the altitude correction factor: ~1.0 at 2000 m,
  ~1.14 at 3000 m, ~1.29 at 4000 m, ~1.48 at 5000 m (verify the table in the standard).
- **Fix:** Apply the factor to the clearance (not the creepage) and re-check the layout.
- **Why:** Lower air pressure reduces breakdown voltage; a barrier that passes at sea level can flash
  over at altitude.
- **Source:** IEC 60664-1 (altitude correction); IEC 62368-1

## RULE ISO-112 — Define the production hipot test and the marking
- **Confidence:** MANDATORY (process)
- **Applies to:** all products with a barrier
- **Check:** The production test applies the standard's test voltage for the barrier class, for the
  specified time, with the specified leakage limit. The test points are accessible. The product is
  marked with its safety class and ratings.
- **Fix:** Write the test into the assembly/test procedure; provide test pads or a test fixture.
- **Why:** The barrier is only proven by the test; a design that cannot be tested cannot be certified.
- **Source:** IEC 62368-1 (routine tests); product certification requirements

---

## Worked example — 250 V mains to 5 V SELV

- Barrier class: reinforced (mains to SELV, IT/AV product).
- Working voltage: 250 Vrms; pollution degree 2; OVC II; material group IIIa.
- Clearance: ~ 4.0 mm; creepage: ~ 5.0 mm (verify the table).
- Transformer: reinforced-rated, ≥ 8 mm creepage, hipot ≥ 3 kVAC.
- Y-cap: Y2, 2.2 nF, leakage current within the limit.
- Layout: keepout on all layers, 5.0 mm plus 0.2 mm tolerance; no plane crossing.
- Production test: 3 kVAC for 1 min (or the standard's routine-test equivalent).

---

## Conflict notes

- **60950 vs 62368.** IEC 62368-1 replaced 60950-1 and 60065; the tables and the hazard-based approach
  differ. Use the edition the product is certified to.
- **Clearance vs creepage.** They are not interchangeable and one does not bound the other; both must
  be met independently.
- **"The optocoupler is rated 5 kV"** does not mean the barrier is 5 kV; the board spacing, the
  transformer, and the Y-cap set the barrier, and the weakest element governs.

## Related

`references/dfm-and-fab-rules.md` (DFM-111) · `references/thermal-and-reliability.md` (REL-106) ·
`references/domain-blocks/lithium-chargers.md` · `checklists/architecture-review.md` ·
`checklists/pre-fab-review.md`
