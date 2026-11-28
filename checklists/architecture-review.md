# Checklist — architecture review

The gate before schematic capture and before layout. This is where complex boards are won or lost: the
decisions here are cheap to change now and impossible to change later.

Run it for Class B and above. For Class A, Pass 0 and Pass 5 are enough.

---

## Pass 0 — Class and scope

- [ ] **BLOCKING** Design class recorded (A/B/C/D) with the six ARC-101 answers. (RULE ARC-101)
- [ ] **BLOCKING** Regulatory scope named (CE/FCC, medical, automotive, none).
- [ ] **BLOCKING** Artifact list for the class exists and each item has an owner. (RULE ARC-102)

## Pass 1 — Interface and block architecture

- [ ] **BLOCKING** Block diagram shows power flow, signal flow, and every external interface.
- [ ] **BLOCKING** Interface allocation table: every external interface mapped to connector pins and
      controller pins. (RULE ARC-111)
- [ ] **BLOCKING** No pin conflicts: alternate functions, boot straps, and shared pins resolved.
- [ ] **ADVISORY** Each block has a named owner and a datasheet revision.

## Pass 2 — Power architecture

- [ ] **BLOCKING** Power tree lists every rail: source, converter, V, I, loads, sequence, enable.
      (RULE ARC-106, PWR-101)
- [ ] **BLOCKING** Each converter rated ≥ 1.3× the summed worst-case load at the worst-case input and
      temperature.
- [ ] **BLOCKING** Sequencing order defined where any load requires it; monotonic ramp ensured.
      (RULE PWR-102)
- [ ] **BLOCKING** Inrush calculated and limited; source, connector, and FET SOA checked.
      (RULE PWR-103)
- [ ] **BLOCKING** Every branch that can short has a current-limited path. (RULE PWR-109)
- [ ] **ADVISORY** Current monitoring on debug-critical rails. (RULE PWR-107)

## Pass 3 — Signal architecture

- [ ] **BLOCKING** Every high-speed link identified with protocol, rate, Nyquist, and spec limit.
      (RULE SER-101..104)
- [ ] **BLOCKING** Loss budget written for every link, with temperature margin. (RULE ARC-104)
- [ ] **BLOCKING** Timing/skew budget written for every parallel bus. (RULE ARC-105)
- [ ] **BLOCKING** Simulation triggers evaluated; required simulations listed with owner.
      (RULE ARC-109)
- [ ] **ADVISORY** Jitter budget for every SerDes lane. (RULE ARC-108)

## Pass 4 — Stackup, thermal, and safety

- [ ] **BLOCKING** Stackup drawing exists: layers, materials, thickness, copper, impedance targets.
      (RULE STK-101, ARC-114)
- [ ] **BLOCKING** Stack is symmetric; every signal layer has an adjacent plane. (RULE STK-102/103)
- [ ] **BLOCKING** Impedance tolerance computed and within spec. (RULE STK-106)
- [ ] **BLOCKING** Thermal budget for every part > 0.5 W; `Tj ≤ 0.8 · Tj_max`. (RULE ARC-107, THM-101)
- [ ] **BLOCKING** Barrier diagram drawn if any galvanic isolation; insulation class assigned.
      (RULE ISO-101/102)
- [ ] **BLOCKING** Clearance and creepage from the standard's table, including altitude.
      (RULE ISO-103/111)

## Pass 5 — Risk and bring-up

- [ ] **BLOCKING** Risk and assumption register exists with owner and closure for each item.
      (RULE ARC-110)
- [ ] **BLOCKING** Bring-up plan written: rail order, expected V/I, test points. (RULE PWR-111)
- [ ] **BLOCKING** Test-point map covers every rail, reset, PGOOD, and debug interface.
      (RULE DFM-109)
- [ ] **ADVISORY** Debug interfaces (JTAG/UART/I2C) accessible without rework.

---

## Exit criteria

Proceed to schematic only when every **BLOCKING** item passes. Proceed to layout only when the stackup,
budgets, and thermal calculations exist and the register has no open high-impact item.

## The failures this catches

| Failure | Rule | Cost if missed |
|---|---|---|
| Core rail sequenced after I/O | PWR-102 | Latch-up, dead first article |
| Inrush trips the source | PWR-103 | Fails to boot on plug-in |
| Link 3 dB over at temperature | ARC-104 | Works on bench, fails in chamber |
| No adjacent plane on an inner layer | STK-103 | Uncontrolled impedance, EMC fail |
| Barrier crossed by a plane | ISO-107 | Safety certification fail |
| No test points on a rail | PWR-111 | Undebuggable bring-up |

## Related

`references/design-classes-and-budgets.md` · `checklists/schematic-review.md` ·
`checklists/placement-review.md` · `checklists/serdes-review.md` · `checklists/ddr-review.md` ·
`checklists/bringup-review.md`
