# Checklist — schematic review

Run in order. Each item names the rule it enforces. **Blocking** items must pass before layout starts;
**advisory** items are recorded and may be accepted with a written reason.

Time box: 20–40 minutes for a small board, 2–4 hours for a dense one. Do not skip the first pass.

---

## Pass 0 — Preconditions

- [ ] **BLOCKING** Every IC has a datasheet revision recorded. A pinout from memory is not a pinout.
      (RULE DAT-101)
- [ ] **BLOCKING** Each datasheet names the **exact** MPN and suffix (package, temperature grade,
      speed grade) that is on the BOM. (RULE DAT-101, DAT-105)
- [ ] **BLOCKING** The datasheet revision or date is stored with the design, not left in a browser
      tab. (RULE DAT-109)
- [ ] **BLOCKING** Every number used in a design decision comes from a Min/Max column, not Typical.
      (RULE DAT-102)
- [ ] **BLOCKING** Every pin sits inside the recommended operating range, not at absolute maximum.
      (RULE DAT-103)
- [ ] **BLOCKING** The power tree is drawn as a diagram: every rail, its source, its loads, its
      current. (RULE PI-104)
- [ ] **BLOCKING** Connectors are listed with pin 1, mating part, and cable orientation.

## Pass 1 — Power and ground

- [ ] **BLOCKING** Every rail has a defined voltage, tolerance, and current. Any rail without a
      current number is a guess. (RULE PI-101)
- [ ] **BLOCKING** Every IC's supply pins are connected, including the ones the symbol hides (exposed
      pad, thermal pad, VDDIO banks). (RULE GND-110)
- [ ] **BLOCKING** Power sequencing matches every datasheet that specifies an order. (RULE PI-104)
- [ ] **BLOCKING** No rail is back-powered through an unpowered IC's ESD diode. (RULE PI-104)
- [ ] **BLOCKING** Battery/charger path cannot reverse-feed its source. (RULE LI-106)
- [ ] **ADVISORY** Bulk capacitance sized from the load step, not from habit. (RULE PI-102)
- [ ] **ADVISORY** Ceramic derating checked for DC bias. (RULE DEC-109)

## Pass 2 — Digital interfaces

- [ ] **BLOCKING** Every logic interface has `VOH(min) > VIH(min)` and `VOL(max) < VIL(max)`, computed
      from min/max columns. (RULE GE-104)
- [ ] **BLOCKING** Every external connector has a defined ESD path. (RULE GE-112, EMC-109)
- [ ] **BLOCKING** Every unused input is tied to a rail; no floating CMOS inputs. (RULE GE-108)
- [ ] **BLOCKING** Every reset/boot strap has a defined level at power-up and during reset. (RULE
      GE-105)
- [ ] **ADVISORY** Pull-up values computed from bus capacitance and speed. (RULE GE-105)

## Pass 3 — Timing and clocks

- [ ] **BLOCKING** Crystal load capacitors computed from `CL` and stray. (RULE GE-109, FORMULA FIL-006)
- [ ] **BLOCKING** Oscillator gain margin `g_m/g_mcrit ≥ 5` verified. (RULE GE-109, FORMULA FIL-005)
- [ ] **ADVISORY** Clock tree: every clock has one driver and a defined load.
- [ ] **ADVISORY** Any clock that leaves the board has series termination or a defined driver.

## Pass 4 — Analog

- [ ] **BLOCKING** Every ADC input has a settling check (`R·C` versus acquisition time). (RULE
      SEN-101, FORMULA FIL-009)
- [ ] **BLOCKING** Every reference has its specified decoupling and a quiet return. (RULE SEN-103)
- [ ] **BLOCKING** Every current-sense shunt is Kelvin-connected. (RULE GND-109, SEN-105)
- [ ] **ADVISORY** Anti-alias corner computed against the sample rate. (RULE SEN-102)
- [ ] **ADVISORY** High-impedance nodes identified and guarded. (RULE SEN-104)

## Pass 5 — Protection and safety

- [ ] **BLOCKING** Every external input has a clamp with a defined current path. (RULE GE-106)
- [ ] **BLOCKING** Every inductive load has a freewheel path. (RULE MOT-107)
- [ ] **BLOCKING** FETs used in linear mode have an SOA check. (RULE GE-111)
- [ ] **BLOCKING** Creepage/clearance computed for the actual voltage, pollution degree, and coating.
      (RULE DFM-111)
- [ ] **BLOCKING** Isolation barriers have no copper crossing. (RULE ETH-104)

## Pass 6 — Domain blocks

- [ ] **BLOCKING** USB-C: `Rd = 5.1 kΩ` on **each** CC pin for a sink; `Rp` on CC for a source; no
      shared resistor. (RULE USB-101, USB-102)
- [ ] **BLOCKING** Ethernet: magnetics present, centre taps terminated, isolation barrier intact.
      (RULE ETH-103, ETH-104, ETH-107)
- [ ] **BLOCKING** Li-ion: `4.2 V ±1 %` at the cell, NTC present, protection present. (RULE LI-102,
      LI-104, LI-105)
- [ ] **BLOCKING** Motor drive: bulk at the bridge, bootstrap sized, dead time defined. (RULE MOT-102,
      MOT-103, MOT-104)
- [ ] **ADVISORY** RF: keep-out and matching network defined at the feed. (RULE RF-104, RF-105)

## Pass 7 — Values and BOM

- [ ] **BLOCKING** No value is a placeholder (`R?`, `C?`, `TBD`).
- [ ] **BLOCKING** Every part has a real MPN and a package that exists.
- [ ] **BLOCKING** Every IC's external components match the datasheet's reference circuit: bypass,
      bootstrap, feedback, compensation, pull-ups, and any pin marked "do not float". (RULE DAT-106)
- [ ] **BLOCKING** Any deviation from the datasheet's layout or application guidance is recorded with
      a reason. (RULE DAT-107)
- [ ] **BLOCKING** No specification is inferred where the datasheet is silent (bias derating, ESR at
      frequency, thermal with your copper). (RULE DAT-108)
- [ ] **BLOCKING** Every polarized part has its polarity marked in the symbol.
- [ ] **BLOCKING** Every LCSC part was looked up, not typed from memory, and the returned MPN matches
      the BOM. (RULE SRC-101, SRC-104)
- [ ] **BLOCKING** Every BOM line has stock above the build quantity, checked within the last day.
      (RULE SRC-103)
- [ ] **BLOCKING** The LCSC datasheet was opened and its first page names this MPN. (RULE SRC-105)
- [ ] **ADVISORY** Every resistor and capacitor has a tolerance and a voltage/temperature rating.
- [ ] **ADVISORY** Basic parts used wherever the value is generic; extended parts justified.
      (RULE SRC-102)
- [ ] **ADVISORY** Every single-source part has a recorded alternate. (RULE SRC-106)
- [ ] **ADVISORY** Undocumented parts are in the risk register with a closure method. (RULE DAT-110)
- [ ] **ADVISORY** No part is used outside its datasheet's recommended operating conditions.

---

## Exit criteria

The schematic may proceed to layout only when:

1. Every **BLOCKING** item is checked.
2. Every **ADVISORY** item is either checked or has a one-line written acceptance with a reason.
3. The power tree, the clock tree, and the interface list exist as documents, not as memory.

## Recording findings

Use this form for each finding:

```
FINDING: <one line>
RULE:    RULE <ID> (<confidence>)
EVIDENCE: <net, pin, value, page>
ACTION:  <fix or accept-with-reason>
OWNER:   <who>
```

## Related

`references/part-selection-and-datasheets.md` · `references/general-electronics.md` ·
`references/domain-blocks/*` · `checklists/placement-review.md`
