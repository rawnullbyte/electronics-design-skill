# Checklist — SerDes review

For any lane ≥ 5 Gb/s, or any channel whose loss budget is within 20 % of the limit. Run it after
routing, before release.

---

## Pass 0 — Spec and budget

- [ ] **BLOCKING** Protocol, generation, lane count, rate, encoding recorded. (RULE SER-101)
- [ ] **BLOCKING** Nyquist computed correctly (NRZ vs PAM4). (RULE SER-102)
- [ ] **BLOCKING** Loss budget at Nyquist, with temperature multiplier, ≤ the spec limit minus 20 %.
      (RULE SER-103/104)
- [ ] **BLOCKING** Jitter budget at the target BER. (RULE ARC-108)

## Pass 1 — Stackup and impedance

- [ ] **BLOCKING** Differential impedance per the spec, computed from the actual stack.
      (RULE SER-108)
- [ ] **BLOCKING** Impedance tolerance within the spec's window. (RULE STK-106)
- [ ] **BLOCKING** Material `Df` adequate at Nyquist; copper roughness included. (RULE STK-104/105)

## Pass 2 — Routing

- [ ] **BLOCKING** Pair coupled through the whole channel; no long split. (RULE SER-108)
- [ ] **BLOCKING** Intra-pair skew within the spec. (RULE SI-110)
- [ ] **BLOCKING** Inter-pair (lane) skew within the spec. (RULE SER-109)
- [ ] **BLOCKING** No stubs on the lane; test points are on the pair or absent. (RULE SI-104)
- [ ] **BLOCKING** Reference plane continuous under the pair, connector to PHY. (RULE SI-105)

## Pass 3 — Transitions

- [ ] **BLOCKING** Via stub resonance computed; backdrill or blind vias where needed. (RULE SER-106)
- [ ] **BLOCKING** Ground vias within 0.5 mm of every signal via, symmetric. (RULE SER-107)
- [ ] **BLOCKING** Connector footprint provides return vias. (RULE SI-113)
- [ ] **ADVISORY** Layer transitions minimised; each is a discontinuity.

## Pass 4 — AC coupling and power

- [ ] **BLOCKING** AC coupling on the correct side, correct value, close to the transmitter.
      (RULE SER-105)
- [ ] **BLOCKING** No AC caps at both ends.
- [ ] **BLOCKING** PHY rail PDN meets target; supply-induced jitter considered. (RULE SER-113)
- [ ] **BLOCKING** Reference clock isolated from switching returns. (RULE SER-114)

## Pass 5 — Evidence

- [ ] **BLOCKING** Channel simulation (or vendor-validated layout) attached, with model revisions.
      (RULE ARC-109)
- [ ] **BLOCKING** Connector/cable S-parameters used, with reference planes stated. (RULE SER-111)
- [ ] **BLOCKING** Compliance test plan defined: eye mask, BER, jitter, return loss. (RULE SER-112)

---

## Exit criteria

Release only when every **BLOCKING** item passes and the simulation evidence is attached. "It
enumerated on the bench" is not evidence.

## The failures this catches

| Failure | Rule | Cost if missed |
|---|---|---|
| Stub resonance inside the band | SER-106 | Eye closure at one rate only |
| No return vias at a transition | SER-107 | Common-mode radiation, EMC fail |
| AC caps on both ends | SER-105 | Link fails to train |
| Loss budget without temperature | SER-103 | Fails in the chamber |
| Lane skew over the limit | SER-109 | Link trains down or fails |

## Related

`references/high-speed-serial.md` · `formulas/insertion-loss-and-jitter.md` ·
`calculators/via-stub-resonance.md` · `calculators/insertion-loss-budget.md` ·
`checklists/routing-review.md`
