# Checklist — DDR review

For any DDR3/4/5 or LPDDR4/5 interface. Run it at schematic (topology), placement (fly-by), and routing
(length matching) — the three points where DDR is decided.

---

## Pass 0 — Topology and controller

- [ ] **BLOCKING** Standard, speed, rank count, and topology recorded. (RULE DDR-101)
- [ ] **BLOCKING** Controller supports the required training (write leveling for fly-by).
      (RULE DDR-106)
- [ ] **BLOCKING** Controller's layout guide revision is the one being followed.

## Pass 1 — Schematic

- [ ] **BLOCKING** ODT and drive strength set for the topology and rank count. (RULE DDR-104)
- [ ] **BLOCKING** `VREF` / `VTT` / `VPP` generated correctly for the standard. (RULE DDR-105)
- [ ] **BLOCKING** `VTT` regulator sized for the termination current.
- [ ] **BLOCKING** Decoupling per the controller's table, not a generic count. (RULE DDR-108)
- [ ] **BLOCKING** Reset, boot straps, and debug access defined. (RULE DDR-110)

## Pass 2 — Placement

- [ ] **BLOCKING** Fly-by order matches the controller's pin order; stub lengths within the guide.
- [ ] **BLOCKING** DRAM placed close to the controller; total channel length within the guide.
- [ ] **BLOCKING** Clock/CA group separated from DQ switching current. (RULE DDR-107)
- [ ] **ADVISORY** Thermal placement away from the hottest part. (RULE DDR-111)

## Pass 3 — Routing

- [ ] **BLOCKING** Single-ended and differential impedance per the standard. (RULE DDR-102)
- [ ] **BLOCKING** DQ/DQS/DM matched within each byte lane (± 5 mil typical). (RULE DDR-103)
- [ ] **BLOCKING** CA bus matched to the clock within the guide.
- [ ] **BLOCKING** Clock pair intra-pair skew within tolerance.
- [ ] **BLOCKING** DQS spacing ≥ 4W from aggressors, or guarded. (RULE DDR-109)
- [ ] **BLOCKING** Reference plane continuous under every group; no split crossings.
      (RULE SI-105/115)
- [ ] **BLOCKING** Vias matched within the group (a layer change adds `tpd`).

## Pass 4 — Power and signal integrity

- [ ] **BLOCKING** DRAM rail PDN meets target impedance for the burst current. (RULE DDR-108)
- [ ] **BLOCKING** Simulation (or vendor-validated layout) covers the full net for ≥ 1600 MT/s.
      (RULE ARC-109)
- [ ] **ADVISORY** Crosstalk simulation for DQS and clock.

## Pass 5 — Bring-up readiness

- [ ] **BLOCKING** Training status and error counters readable (JTAG/UART/debug). (RULE DDR-110)
- [ ] **BLOCKING** Test points on all DRAM rails and reset.
- [ ] **BLOCKING** Margin test plan: read/write at the target rate across temperature.

---

## Exit criteria

Release only when every **BLOCKING** item passes and the length-matching report covers every lane and
the CA bus. A DDR interface that "boots" is not a passing interface until it passes the margin test.

## The failures this catches

| Failure | Rule | Cost if missed |
|---|---|---|
| Fly-by without write leveling | DDR-106 | Bus cannot train |
| VTT from a resistor divider | DDR-105 | Fails at high activity |
| DQ matched across lanes | DDR-103 | Wasted length, added loss |
| DQS routed next to the clock | DDR-109 | Strobe jitter, eye closure |
| No training visibility | DDR-110 | Undebuggable bring-up |

## Related

`references/domain-blocks/ddr.md` · `references/power-architecture.md` ·
`calculators/length-match.md` · `checklists/placement-review.md` · `checklists/bringup-review.md`
