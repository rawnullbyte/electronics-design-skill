# Worked example — Class C board, end to end

A single walkthrough that exercises the class gate, the budgets, the stackup, the power tree, the
SerDes budget, DDR, thermal, and isolation. The numbers are illustrative but internally consistent;
every step names the rule or formula that produced it.

**Board:** industrial vision controller.
**Interfaces:** AC mains input (90–264 V), isolated 12 V rail, SoC with DDR4-2666 (1 rank, 4 devices),
PCIe Gen4 x4 to an M.2 SSD, 10GBASE-KR, USB 3.2 Gen 2, 4 supply rails.
**Size:** 120 × 80 mm, 8 layers.

---

## Step 1 — Classify (ARC-101)

| Question | Answer | Implication |
|---|---|---|
| Layers / feature | 8 layers, 0.1 mm | Class C |
| Fastest edge / interface | PCIe Gen4 (16 GT/s, 8 GHz Nyquist) | Class C |
| Rails / sequencing | 5 rails, SoC requires core-before-I/O | Class C |
| Power | ~ 60 W in, SoC 8 W, flyback 9 W loss | Class C |
| Highest voltage | 264 V AC, reinforced barrier | Class C + safety |
| Regulatory | CE, EN 62368-1, EN 55032 | Class C + D artifacts |

**Class: C.** Required artifacts: stackup, coupon, interface table, power tree, loss budgets, timing
budgets, thermal budgets, simulation evidence, risk register, bring-up plan, isolation review.
(ARC-102)

---

## Step 2 — Stackup and impedance tolerance (STK-101..106)

```
L1  signal (PCIe/DDR)   0.035 mm Cu   prepreg 0.10 mm  low-loss
L2  ground              0.035 mm Cu   core    0.20 mm
L3  signal (PCIe/DDR)   0.035 mm Cu   prepreg 0.10 mm  low-loss
L4  ground              0.035 mm Cu   core    0.20 mm
L5  power (core)        0.035 mm Cu   prepreg 0.10 mm
L6  signal (general)    0.035 mm Cu   core    0.20 mm
L7  ground              0.035 mm Cu   prepreg 0.10 mm
L8  signal (general)    0.035 mm Cu
```

Symmetric about L4/L5 (STK-102). Every signal layer has an adjacent plane (STK-103). High-speed layers
use low-loss prepreg (`Df ≈ 0.005` at 1 MHz, ~0.008 at 8 GHz); general layers standard FR4 (STK-104).

**Impedance tolerance** (`calculators/stackup-tolerance.md`):

| Term | Tolerance | Sensitivity | Contribution |
|---|---|---|---|
| Dielectric thickness | ±10 % | 0.9 | 9.0 % |
| Trace width (etch) | ±10 % | 0.8 | 8.0 % |
| `Dk` | ±5 % | — | 1.9 % |
| Copper thickness | ±10 % | 0.6 | 6.0 % |

Linear worst case **24.9 %**; RSS **13.6 %**. A ±10 % spec is not achievable on this stack; the design
specifies **±15 %** and the link budgets are checked against that. (STK-106, STK-005)

---

## Step 3 — Power tree (ARC-106, PWR-101)

| Rail | V | I max | Loads | Converter | Order |
|---|---|---|---|---|---|
| 12 V (isolated) | 12.0 | 5.0 A | downstream converters | flyback, 85 % | 1 |
| 5 V | 5.0 | 3.0 A | USB VBUS, fans, 3.3 V | buck, 92 % | 2 |
| 3.3 V | 3.3 | 2.0 A | I/O, PHY, M.2 | buck, 90 % | 3 |
| 1.8 V | 1.8 | 0.6 A | DDR4 `VPP` (2.5 V via LDO), analog | LDO/buck | 4 |
| 1.0 V | 1.0 | 10 A | SoC core | multiphase buck, 88 % | 3 (before 1.8 V) |

Order per the SoC datasheet: core (1.0 V) before I/O (3.3 V / 1.8 V). `PGOOD` chaining with 2 ms
delays (PWR-102, PWR-008).

**Losses:** flyback `60 · (1/0.85 − 1) ≈ 10.6 W`; core buck `10 · (1/0.88 − 1) ≈ 1.4 W`. Both need
thermal treatment (PWR-108).

**Inrush:** 12 V rail has 2200 µF. `I_peak = 12 / 0.05 = 240 A` without limiting (PWR-001). The
flyback's soft-start and an input eFuse limit it to 3 A; `t_ramp = 2200e−6 · 12 / 3 ≈ 8.8 ms`
(PWR-004). FET SOA checked against `E = ½ · 2200e−6 · 144 = 158 mJ` (PWR-002).

---

## Step 4 — PCIe Gen4 loss budget (SER-102..104, ARC-104)

16 GT/s NRZ → `f_Nyquist = **8 GHz**` (LOSS-004).

| Term | Value | Source |
|---|---|---|
| Trace, 8 in, low-loss (`α_c = 0.39`, `α_d = 0.18`) | 4.6 dB | LOSS-001/002 |
| 4 vias × 0.3 dB | 1.2 dB | vendor model |
| Connectors (2×) | 1.0 dB | vendor S-params |
| AC caps (2×) | 0.3 dB | typical |
| **Total at 25 °C** | **7.1 dB** | LOSS-003 |
| × 1.15 at 85 °C | **8.2 dB** | SER-103 |
| Gen4 limit | 28 dB | SER-104 |
| **Margin** | **19.8 dB (71 %)** | pass (≥ 20 %) |

At this length the link is easy: even standard FR4 (`α_d = 0.44`) gives 9.2 dB total and 10.6 dB hot,
still 62 % margin. The lesson is that **the connector and via terms (2.2 dB) are 31 % of the total** —
at short reach, layout and connector choice dominate `Df`. The low-loss material on L1/L3 is chosen for
margin and for a Gen5 upgrade path, not because Gen4 over 8 in requires it. On a 24 in backplane the
same arithmetic flips (LOSS-003): FR4 fails and low-loss passes.

**Via stub:** the M.2 connector is on L1; the signal enters L3 and the unused stub is 1.0 mm.
`f_res = 1.5e8 / (4 · 1.0e−3) = **37.5 GHz**`, ratio 4.7 → acceptable, no backdrill
(LOSS-005, SER-106). If the connector were on L8, the stub would be 1.6 mm → 23 GHz, ratio 2.9 →
backdrill required.

---

## Step 5 — DDR4-2666 (DDR-101..109)

- **Topology:** fly-by, 1 rank, 4 devices, VTT at the far end (DDR-101).
- **Controller:** supports write leveling — required for fly-by (DDR-106).
- **Impedance:** 40 Ω single-ended, 80 Ω differential for DQS/clock (DDR-102).
- **Matching:** DQ/DQS/DM within each byte lane ± 5 mil; CA to clock ± 10 mil; clock intra-pair ± 5 mil
  (DDR-103).
- **ODT:** 48 Ω, set per the controller guide for 1 rank (DDR-104).
- **Power:** `VDDQ = 1.2 V`, `VPP = 2.5 V`, `VTT = 0.6 V` from a sink/source regulator sized for the
  termination current (DDR-105).
- **Crosstalk:** DQS ≥ 4W from DQ and clock (DDR-109).
- **Training visibility:** JTAG + UART error counters (DDR-110).

Timing budget (ARC-105): at 2666 MT/s the UI is 375 ps; DQ/DQS matching of 5 mil is 33 ps; the
remaining budget is consumed by driver, package, and receiver setup. Confirm with the controller's
timing calculator before release.

---

## Step 6 — Thermal (ARC-107, THM-101..104)

| Part | P | `Rθ_ja` eff | `Ta` | `Tj` | Limit | Margin |
|---|---|---|---|---|---|---|
| Flyback FET + diode | 10.6 W (shared) | 8 °C/W (with copper + airflow) | 55 °C | 140 °C | 150 °C | 10 °C — **fail policy** |
| SoC | 8 W | 3 °C/W (heatsink) | 55 °C | 79 °C | 105 °C | 26 °C — pass |
| Core buck | 1.4 W | 25 °C/W | 55 °C | 90 °C | 125 °C | 35 °C — pass |
| DDR4 (4 devices) | 2 W total | 30 °C/W | 55 °C | 115 °C | 95 °C (case) | **fail** |

Two failures. Fixes: move the flyback loss into a larger copper area and add airflow (target
`Rθ ≈ 5 °C/W` → `Tj = 108 °C`); spread the DDR devices and add copper (target 20 °C/W →
`Tj = 95 °C`, still tight — reduce to 2400 MT/s or add airflow). This is exactly the kind of finding
that only appears in a thermal budget, not in a DRC.

---

## Step 7 — Isolation and safety (ISO-101..112)

- **Barrier:** reinforced, mains to SELV (ISO-102).
- **Working voltage:** 264 V AC; pollution degree 2; OVC II; material group IIIa.
- **Clearance / creepage:** ~4.0 mm / ~5.0 mm (verify the standard's table) (ISO-103).
- **Transformer:** reinforced-rated, ≥ 8 mm creepage, hipot ≥ 3 kVAC (ISO-106).
- **Y-cap:** Y2, 2.2 nF; leakage current within the limit (ISO-105).
- **Layout:** keepout on all 8 layers, 5.2 mm including tolerance; no plane crosses (ISO-107).
- **Production test:** 3 kVAC, 1 min, leakage limit per the standard (ISO-112).

---

## Step 8 — Risk register (ARC-110)

| # | Assumption | Closure | Impact if wrong |
|---|---|---|---|
| 1 | M.2 connector model valid to 8 GHz | vendor rev check before release | link fails, respin |
| 2 | Enclosure ambient ≤ 55 °C | measure first article | thermal derating |
| 3 | DDR4 controller training range covers the fly-by delay | controller timing calculator | topology change |
| 4 | Flyback `Rθ` 8 °C/W achievable in the enclosure | CFD or first-article measurement | thermal redesign |

---

## Gate summary

| Gate | Artifact | Status |
|---|---|---|
| Architecture | class, interface table, power tree, budgets, register | required before schematic |
| Stackup | drawing + tolerance + coupon | required before routing |
| Routing | impedance, length match, return paths | required before release |
| SerDes | loss/jitter budget + simulation | required before release |
| DDR | topology + matching report + training plan | required before release |
| Thermal | `Tj` table for every part > 0.5 W | required before release |
| Safety | barrier diagram + spacing + hipot plan | required before certification |
| Bring-up | plan + test points | required before first power |

A Class C board is not "reviewed" by walking the rules; it is reviewed by confirming that every
artifact above exists and every budget closes. The rules explain the numbers; the artifacts are what
make the design defensible.

---

## Related

`references/design-classes-and-budgets.md` · `references/stackup-and-materials.md` ·
`references/high-speed-serial.md` · `references/domain-blocks/ddr.md` ·
`references/power-architecture.md` · `references/thermal-and-reliability.md` ·
`references/isolation-and-safety.md` · `checklists/architecture-review.md`
