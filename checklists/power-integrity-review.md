# Checklist — power integrity review

A PDN review is a sequence of numbers, not a sequence of opinions. Do not start until you have the
target impedance and the load's current step.

---

## Pass 0 — Preconditions

- [ ] **BLOCKING** Every rail has `V`, tolerance, and `ΔIstep`. (RULE PI-101)
- [ ] **BLOCKING** Every rail has a computed `Ztarget` and a frequency band. (FORMULA PDN-001)
- [ ] **BLOCKING** The regulator's response time `Δt` and loop bandwidth are known. (RULE PI-102)

## Pass 1 — Target and band

- [ ] **BLOCKING** `Ztarget` is recorded per rail and per band: DC–100 kHz, 100 kHz–100 MHz, > 100 MHz.
      (RULE DEC-101)
- [ ] **BLOCKING** The bands overlap; there is no frequency where the impedance is undefined. (RULE
      DEC-101)
- [ ] **BLOCKING** `f_max = 0.35/tr` is computed for the fastest load. (FORMULA PDN-007)

## Pass 2 — Bulk

- [ ] **BLOCKING** Bulk capacitance ≥ `ΔI·Δt/ΔV`. (FORMULA PDN-003)
- [ ] **BLOCKING** Bulk ESR drop `ΔI·ESR` is within the budget — often the binding constraint. (FORMULA
      PDN-003)
- [ ] **BLOCKING** Bulk ripple current rating ≥ actual ripple at temperature. (RULE GE-107)
- [ ] **BLOCKING** Bulk is placed at the load, not only at the regulator. (RULE DEC-104)

## Pass 3 — Ceramics

- [ ] **BLOCKING** Each ceramic's self-resonant frequency is above the band it is meant to serve.
      (FORMULA PDN-004)
- [ ] **BLOCKING** DC-bias derating applied: effective capacitance, not nominal. (RULE DEC-109)
- [ ] **BLOCKING** Mounting loop < 1 nH for high-frequency parts; vias in or beside pads. (RULE
      DEC-103)
- [ ] **BLOCKING** No undamped anti-resonance peak above target between adjacent values. (RULE
      DEC-105, FORMULA PDN-006)
- [ ] **ADVISORY** Values are spread across bands rather than repeated. (RULE PI-106)

## Pass 4 — Planes and package

- [ ] **BLOCKING** Plane-pair capacitance computed; it is hundreds of pF, not µF. (RULE PAR-103)
- [ ] **BLOCKING** Plane cavity resonance is above the band of interest, or damped/stitched. (FORMULA
      PAR-007, RULE DEC-107)
- [ ] **BLOCKING** Stitching via spacing < λ/20 at the highest frequency. (RULE DEC-107)
- [ ] **ADVISORY** Embedded capacitance considered where the band needs it. (RULE PAR-103)

## Pass 5 — Distribution

- [ ] **BLOCKING** Every power path's DC drop is within budget at max current. (FORMULA CUR-005)
- [ ] **BLOCKING** Every power path's current density meets the allowed rise. (FORMULA CUR-001)
- [ ] **BLOCKING** No plane neck narrower than the current requires. (RULE PI-108)
- [ ] **BLOCKING** Power vias counted for current. (FORMULA CUR-006)
- [ ] **ADVISORY** Power and its return are on adjacent layers. (RULE GND-104)

## Pass 6 — Regulator-specific

- [ ] **BLOCKING** Input capacitor loop is minimal (2–3 mm, same layer). (RULE PI-103)
- [ ] **BLOCKING** Switch node copper is minimal and not poured. (RULE PI-109)
- [ ] **BLOCKING** Feedback divider is Kelvin-connected at the load, away from the switch node. (RULE
      PI-109)
- [ ] **BLOCKING** Output capacitor meets the regulator's stability requirement, not just the
      transient one.
- [ ] **ADVISORY** Enable/soft-start timing is defined and does not fight the sequencing. (RULE
      PI-104)

## Pass 7 — Verification

- [ ] **BLOCKING** `|Z(f)|` is measured (VNA or 50 Ω injector) at the load, powered, and compared with
      the target curve. (RULE PI-110)
- [ ] **BLOCKING** Load-step response is measured with a current probe and a scope at the load.
- [ ] **ADVISORY** Thermal image of the board under load; no unexpected hot spot.

---

## Exit criteria

The PDN passes when the measured `|Z(f)|` is below target across the whole band, the load-step droop
is within the rail's tolerance, and no component exceeds its ripple or temperature rating.

## Failure → cause table

| Symptom | Likely cause | Rule |
|---|---|---|
| Impedance peak at ~10 MHz | Anti-resonance between bulk and ceramic | DEC-105 |
| Droop on a fast load step | Bulk too far / too little, or ESR too high | DEC-104, PDN-003 |
| Rail collapses at high frequency | No plane capacitance, or split under the load | PAR-103, DEC-108 |
| Regulator oscillates | Output cap outside the stable ESR window | PI-103 |
| Board hot near the regulator | Input loop too large, or copper too small | PI-103, CUR-001 |

## Related

`references/power-integrity.md` · `references/decoupling-and-pdn.md` ·
`formulas/pdn-target-impedance.md` · `examples/pdn-example.md`
