# Checklist — bring-up review

The plan for the first power-on. Written before layout, executed on the first article. A board that
cannot be brought up safely is a board that cannot be debugged.

---

## Pass 0 — Before power

- [ ] **BLOCKING** Visual inspection: no solder bridges, no missing parts, no reversed polarity.
- [ ] **BLOCKING** Continuity: every rail to ground is not a short (measure resistance before power).
- [ ] **BLOCKING** Input polarity and voltage confirmed against the schematic.
- [ ] **BLOCKING** Current-limited bench supply set to the expected current plus margin.
- [ ] **BLOCKING** All rail enables default to off or are controllable. (RULE PWR-111)

## Pass 1 — Input and first rail

- [ ] **BLOCKING** Apply input; measure input voltage and current. Compare with the power tree.
      (RULE PWR-101)
- [ ] **BLOCKING** Enable the first converter only; measure its output and current.
- [ ] **BLOCKING** Check for monotonic ramp and no overshoot. (RULE PWR-102)
- [ ] **BLOCKING** Check inrush did not trip the source or stress the FET. (RULE PWR-103)

## Pass 2 — Rail by rail

- [ ] **BLOCKING** Enable rails in the specified order; measure each V and I against the tree.
- [ ] **BLOCKING** Check `PGOOD` and reset at each step. (RULE PWR-105)
- [ ] **BLOCKING** Check for back-powering between rails (RULE PWR-104, USB-110).
- [ ] **BLOCKING** Measure ripple on each rail; compare with the PDN target. (FORMULA PDN-001)

## Pass 3 — Clocks and reset

- [ ] **BLOCKING** Reference clocks present, correct frequency, correct amplitude. (RULE SER-114)
- [ ] **BLOCKING** Reset asserts and releases cleanly; no glitch on power-down.
- [ ] **BLOCKING** Boot straps read correctly.

## Pass 4 — Interfaces

- [ ] **BLOCKING** Debug interface (JTAG/UART) responds. (RULE DDR-110)
- [ ] **BLOCKING** Each high-speed link trains or enumerates; record the negotiated rate.
      (RULE SER-112)
- [ ] **BLOCKING** DDR trains; record training status and any error counters.
- [ ] **BLOCKING** I2C/PMBus devices enumerate at their assigned addresses. (RULE PWR-112)

## Pass 5 — Stress and margin

- [ ] **BLOCKING** Run at the maximum load and the maximum ambient; re-check `Tj` on the hot parts.
      (RULE THM-101)
- [ ] **BLOCKING** Run the link at temperature; re-check the eye or the error rate. (RULE SER-103)
- [ ] **BLOCKING** Hot-plug test: inrush, sequencing, and recovery. (RULE PWR-103)
- [ ] **ADVISORY** Power-cycle 100× and check for boot failures.

---

## Exit criteria

A board is "brought up" when every rail, clock, reset, and interface has been measured against its
budget, and the stress test passes at the worst-case ambient. "It boots" is the start, not the end.

## The failures this catches

| Failure | Rule | Cost if missed |
|---|---|---|
| Rail short at first power | Pass 0 | Destroyed board |
| Inrush trips the supply | PWR-103 | Cannot boot on the real source |
| Rail order wrong | PWR-102 | Latch-up, dead part |
| Link trains down silently | SER-112 | Field failures |
| No thermal margin | THM-101 | Fails in the enclosure |

## Related

`references/power-architecture.md` · `references/thermal-and-reliability.md` ·
`checklists/pre-fab-review.md` · `checklists/ddr-review.md` · `checklists/serdes-review.md`
