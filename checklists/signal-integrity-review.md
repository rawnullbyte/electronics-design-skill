# Checklist — signal integrity review

Review the nets that can actually fail, not all of them. Start from the fastest edge and work down
until you run out of budget.

---

## Pass 0 — Classify the nets

- [ ] **BLOCKING** Fastest edge rate in the design is known (from datasheets, at the actual load).
      (RULE TL-102)
- [ ] **BLOCKING** Every net is classified: lumped (below critical length) or distributed (above).
      (RULE SI-101)
- [ ] **BLOCKING** The critical length is computed and recorded with the criterion used. (FORMULA
      TL-001/002/003)

## Pass 1 — Topology

- [ ] **BLOCKING** Every distributed net has a defined topology: point-to-point, multi-drop, or
      bus. Termination follows from it. (RULE SI-102, SI-103)
- [ ] **BLOCKING** No unmatched stub longer than the stub limit. (RULE SI-104)
- [ ] **BLOCKING** Every net with a reflection problem has a termination, not a capacitor. (RULE
      TL-110)

## Pass 2 — Impedance

- [ ] **BLOCKING** Every distributed net's `Z0` matches the driver and receiver environment. (RULE
      TL-103)
- [ ] **BLOCKING** Reflection coefficient `|Γ| < 0.1` at each end, or a documented reason. (FORMULA
      TL-005)
- [ ] **BLOCKING** Differential pairs use the differential impedance, not `2 × Z0`. (RULE TL-104)
- [ ] **ADVISORY** Common-mode impedance considered for pairs that leave the board. (RULE TL-105)

## Pass 3 — Return path

- [ ] **BLOCKING** Continuous reference under every distributed net, for the whole route. (RULE
      SI-105)
- [ ] **BLOCKING** Return via at every layer change. (RULE SI-112)
- [ ] **BLOCKING** No split crossing. (RULE SI-115)
- [ ] **ADVISORY** Connector pinout interleaves grounds. (RULE SI-113)

## Pass 4 — Crosstalk

- [ ] **BLOCKING** 3W minimum, 4W for clocks/resets/analog. (RULE SI-106)
- [ ] **BLOCKING** No switching node adjacent to a high-impedance input. (RULE PI-109)
- [ ] **ADVISORY** Parallel run length limited, not just spacing. (RULE SI-107)

## Pass 5 — Timing

- [ ] **BLOCKING** Skew budget converted to length and matched. (RULE SI-110, FORMULA TL-008)
- [ ] **BLOCKING** Setup/hold checked against the actual flight time, not the ideal. (RULE TL-108)
- [ ] **ADVISORY** Clock and strobe relationships verified with the slow and fast corner.

## Pass 6 — Eye and channel

- [ ] **BLOCKING** For anything above ~1 Gb/s, an eye budget exists with loss, jitter, and crosstalk
      terms. (RULE SI-114)
- [ ] **BLOCKING** Connector and package parasitics are in the budget. (RULE PAR-108)
- [ ] **ADVISORY** Channel simulated or measured; not assumed.

---

## Exit criteria

Every distributed net has a termination that matches its topology, a continuous return, a computed
impedance, and a skew number. Everything else is documented as lumped.

## Symptom → first check

| Symptom | First check | Rule |
|---|---|---|
| Overshoot/undershoot | Termination value vs `Z0` | TL-103 |
| Mid-edge plateau | Stub or connector discontinuity | SI-104, TL-107 |
| Ringing tail | Under-termination | SI-102 |
| Random bit errors at temperature | Reference plane / return via | SI-112 |
| Crosstalk between neighbours | Spacing and parallel length | SI-106 |
| Eye closed at the far end | Loss and via stubs | PAR-105, SI-114 |

## Related

`references/signal-integrity.md` · `references/transmission-lines.md` ·
`checklists/routing-review.md` · `examples/high-speed-route-example.md`
