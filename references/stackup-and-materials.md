# Stackup and materials

Impedance formulas tell you what width gives 50 Ω. This file tells you how to build a stack that makes
that width manufacturable, lossy only where you can afford it, and stable over temperature and
process.

Confidence classes: MANDATORY / STRONG / HEURISTIC / CHECK. See `SKILL.md`.

Source keys as in `references/signal-integrity.md`.

---

## RULE STK-101 — The stackup is a design artifact, not a fab default
- **Confidence:** MANDATORY (process)
- **Applies to:** Class B and above
- **Check:** A released stackup drawing exists with: layer number, function (signal/plane/mixed),
  material and grade, dielectric thickness, copper weight, and target impedance per signal layer.
  The fab quotes against it; it is not chosen by the fab's cheapest option.
- **Fix:** Draw the stack before routing. Derive trace widths from it. Send the drawing with the order.
- **Why:** The default 1.6 mm 4-layer stack (0.2 mm prepreg / 1.2 mm core / 0.2 mm prepreg) puts signal
  layers far from their reference and gives a wide, lossy 50 Ω trace. A designed stack puts them close.
- **Source:** `[pcb-layout-skill]` stackup discipline; fab capability documents

## RULE STK-102 — Build the stack symmetrically about its centre
- **Confidence:** STRONG
- **Applies to:** Class B and above, any board > 1.0 mm thick
- **Check:** Mirror the copper weights and dielectric thicknesses about the mid-plane. Count prepreg
  and core plies on each side. A 0.1 mm / 1.2 mm / 0.1 mm build is symmetric; 0.2 / 1.2 / 0.1 is not.
- **Fix:** Rebalance by moving copper or changing a ply. If symmetry is impossible (odd layer count),
  say so and expect bow.
- **Why:** Asymmetric copper and resin distribution causes bow and twist during lamination and reflow.
  It shows up as assembly yield loss and as coplanarity failures on fine-pitch parts.
- **Source:** IPC-2221 / IPC-6012 (bow and twist); fab capability documents

## RULE STK-103 — One solid reference plane per signal layer, adjacent
- **Confidence:** MANDATORY (for controlled impedance)
- **Applies to:** stackup, routing
- **Check:** Every signal layer has a continuous plane on an adjacent layer. In a 4-layer stack, the
  classic signal–ground–power–signal build leaves the bottom signal referencing power; that is
  acceptable only if the power plane is solid under it.
- **Fix:** Prefer signal–ground–signal–ground for 4 layers when impedance matters; accept the extra
  cost of 6 layers when both inner layers need to be signal.
- **Why:** Impedance and return path are defined by the adjacent plane. A layer with no adjacent plane
  has no defined impedance and no defined return.
- **Source:** `[Bogatin]` Ch. 10 (UNVERIFIED); `[Ritchey-1]`

## RULE STK-104 — Choose Dk and Df by the loss at the link's Nyquist, not by "low loss"
- **Confidence:** STRONG
- **Applies to:** Class C, any link > 5 Gb/s or > 10 in
- **Check:** Compute dielectric loss at Nyquist with LOSS-002 using the candidate material's `Df` at
  the operating temperature. Compare the total loss budget (ARC-104).
- **Fix:** Step up the material only where the budget demands it: standard FR4 → mid-loss (e.g.
  `Df ≈ 0.012`) → low-loss (`Df ≈ 0.005`) → ultra-low-loss (`Df ≈ 0.002`). A mixed stack (low-loss
  only on the high-speed layers) is often the cheapest solution.
- **Why:** `Df` dominates loss above ~1 GHz; `Dk` sets impedance and propagation delay. Paying for
  ultra-low-loss everywhere when only two layers need it is a common cost error.
- **Source:** `formulas/insertion-loss-and-jitter.md` (LOSS-002); `[Bogatin]` Ch. 7 (UNVERIFIED)

## RULE STK-105 — Account for copper foil roughness at high frequency
- **Confidence:** CHECK
- **Applies to:** Class C, > 5 Gb/s
- **Check:** Standard foil has roughness comparable to skin depth above ~5 GHz, which raises conductor
  loss by 20–100 %. Ask the fab for the foil type (standard, RTF, VLP, HVLP) and the roughness model
  the field solver uses.
- **Fix:** Use smoother foil on high-speed layers; include the roughness factor in the loss budget.
- **Why:** A link budgeted with smooth-copper loss can be 30 % optimistic on a standard-foil board.
- **Source:** `[Bogatin]` Ch. 7 (UNVERIFIED); material datasheets

## RULE STK-106 — Budget the impedance tolerance stack, not just the nominal
- **Confidence:** STRONG
- **Applies to:** any controlled-impedance net
- **Check:** The fabricated `Z0` varies with etch (width), dielectric thickness, `Dk`, and plating.
  Combine them (STK-001..005) and compare the worst case with the spec tolerance (usually ±10 %).
- **Fix:** If the stack cannot meet ±10 %, narrow the width tolerance, specify a tighter dielectric,
  or accept ±15 % and re-check the link budget.
- **Why:** A nominal 50 Ω design with ±15 % process spread is 42.5–57.5 Ω; the reflection coefficient
  at 57.5 Ω is 7 %, which is a visible discontinuity on a fast edge.
- **Source:** `formulas/stackup-tolerance.md`; fab capability documents

## RULE STK-107 — Balance copper and keep soldermask off impedance-critical traces
- **Confidence:** HEURISTIC
- **Applies to:** Class B and above
- **Check:** Copper density per layer within ~20 % across the panel; soldermask openings uniform.
  Soldermask over a trace lowers `Z0` by roughly 2–5 %.
- **Fix:** Add thieving or adjust pour density; keep mask off high-speed traces or include the mask
  effect in the field-solver model.
- **Why:** Uneven copper causes uneven resin flow and thickness, which is an impedance variation the
  fab cannot control after the fact.
- **Source:** fab capability documents; `[Bogatin]` Ch. 5 (UNVERIFIED)

## RULE STK-108 — Assign power planes as plane pairs, not as fat traces
- **Confidence:** STRONG
- **Applies to:** Class B and above
- **Check:** Each high-current rail has a plane (or a wide pour) on a layer adjacent to its return
  plane. The pair forms a low-inductance capacitor and a low-impedance path.
- **Fix:** Put the core rail on a plane adjacent to ground. Do not route a 20 A rail as a 2 mm trace
  across the board.
- **Why:** Plane pairs give both low DC resistance and low high-frequency impedance; a trace gives
  only DC and is an inductor at the frequencies that matter.
- **Source:** `[Bogatin]` Ch. 14 (UNVERIFIED); `references/power-integrity.md`

## RULE STK-109 — Specify prepreg flow and resin content for thin dielectrics
- **Confidence:** CHECK
- **Applies to:** Class C, HDI, any dielectric < 0.1 mm
- **Check:** Thin prepreg over heavy copper or dense features can starve (resin starvation) or flow
  excessively (thickness loss). Ask the fab for the recommended prepreg style and flow for the feature
  density.
- **Fix:** Use a fab-qualified build; do not invent a stack the fab has not built before.
- **Why:** A stack that is electrically correct but not manufacturable yields voids and delamination.
- **Source:** fab capability documents; IPC-4101 (prepreg specification)

## RULE STK-110 — Include an impedance coupon in the panel
- **Confidence:** STRONG
- **Applies to:** Class B and above with controlled impedance
- **Check:** The fab adds a coupon with the same trace widths and stack as the board, and measures
  `Z0` (TDR). The measurement is reported with the shipment.
- **Fix:** Specify "impedance control with coupon, report required" in the fab notes.
- **Why:** The coupon is the only evidence that the stack you designed is the stack you received. It
  also lets you correlate simulation with measurement on the next spin.
- **Source:** IPC-2141 / IPC-6012 (impedance testing); fab capability documents

## RULE STK-111 — Select the material's temperature class for the assembly and environment
- **Confidence:** STRONG
- **Applies to:** all
- **Check:** `Tg` (glass transition), `Td` (decomposition), and `CTE-z` (through-thickness expansion)
  must survive the reflow profile and the operating temperature. Lead-free reflow peaks at ~245–260 °C.
- **Fix:** Standard FR4 (`Tg ≈ 130–140 °C`) for simple boards; mid-`Tg` (`Tg ≈ 150–170 °C`) for
  lead-free and multilayer; high-`Tg` (`Tg ≥ 170 °C`) for thick boards, many reflows, or high
  operating temperature. Check `CTE-z` for plated-through-hole reliability on thick boards.
- **Why:** A low-`Tg` material in a thick board can delaminate or crack barrels during assembly or
  thermal cycling.
- **Source:** IPC-4101; material datasheets; IPC-6012

## RULE STK-112 — Match the material family to the fabrication capability
- **Confidence:** CHECK
- **Applies to:** Class C
- **Check:** Not every fab can process every material. Rogers/hydrocarbon laminates need different
  drilling, desmear, and lamination. Ask before designing.

| Family | Typical `Df` | Typical use | Fab caveat |
|---|---|---|---|
| Standard FR4 | 0.018–0.025 | ≤ 1 Gb/s, short links | cheapest, lossy |
| Mid-loss FR4 | 0.010–0.014 | 1–5 Gb/s | widely available |
| Low-loss FR4 | 0.004–0.008 | 5–10 Gb/s | needs tighter process |
| Ultra-low-loss | 0.002–0.004 | 10–25 Gb/s | limited fabs, higher cost |
| PTFE / Rogers | 0.001–0.004 | RF, mm-wave | special drilling/plating |

- **Fix:** Confirm the fab has a qualified build for the chosen material and layer count before
  committing.
- **Why:** A material the fab cannot process reliably is a yield problem disguised as an electrical
  choice.
- **Source:** material datasheets; fab capability documents

---

## Worked stack example (8-layer, Class C)

```
L1  signal (high-speed)     0.035 mm Cu    prepreg 0.10 mm
L2  ground plane            0.035 mm Cu    core    0.20 mm
L3  signal (high-speed)     0.035 mm Cu    prepreg 0.10 mm
L4  ground plane            0.035 mm Cu    core    0.20 mm
L5  power plane (core)      0.035 mm Cu    prepreg 0.10 mm
L6  signal (general)        0.035 mm Cu    core    0.20 mm
L7  ground plane            0.035 mm Cu    prepreg 0.10 mm
L8  signal (general)        0.035 mm Cu
```

Total ≈ 1.6 mm. L1/L3 reference L2/L4 at 0.10 mm → narrow traces for 50 Ω; L6/L8 reference L5/L7.
Symmetric about the centre (L4/L5). High-speed layers use low-loss prepreg; general layers standard.
This is the shape of a stack that a fab can build and a field solver can model.

---

## Conflict notes

- **"More layers is better"** is false. More layers means more via stubs and more cost. The right
  number is the minimum that gives every signal an adjacent plane and every rail a plane pair.
- **Fab default vs designed stack.** The fab's default is optimised for cost, not for your impedance
  or loss. Use it only for Class A.
- **`Df` at 1 MHz vs at 10 GHz.** Datasheet `Df` is often at 1 MHz; the value at the link's Nyquist is
  higher. Use the material's frequency-dependent model, not the single number.

## Related

`references/design-classes-and-budgets.md` (ARC-114) · `formulas/impedance.md` ·
`formulas/stackup-tolerance.md` · `formulas/insertion-loss-and-jitter.md` ·
`calculators/stackup-tolerance.md` · `checklists/pre-fab-review.md`
