# DFM and fab rules

Manufacturability limits, clearances, and release checks. Numbers here are **typical** and must be
replaced with the current capability document of the fab actually used. Treat every number as
`CHECK` against that document before you rely on it.

Source keys as in `references/signal-integrity.md`; fab values from published capability pages
(JLCPCB, PCBWay, Eurocircuits) and IPC-2221/2222.

---

## RULE DFM-101 — Get the fab's current capability document before layout
- **Confidence:** MANDATORY (process)
- **Applies to:** DFM, stackup
- **Check:** Minimum trace, space, drill, annular ring, aspect ratio, layer count, and available
  stackups for the tier you are ordering (standard vs advanced).
- **Fix:** Set the EDA design rules from that document, not from memory. Re-check when the order
  tier changes.
- **Why:** Capability changes by process and price tier; a rule from a blog is a rule for someone
  else's board.
- **Source:** fab capability pages (authoritative); `[pcb-skill]` JLC manufacturing reference

## RULE DFM-102 — Minimum trace and space: 0.127 mm (5 mil) standard, 0.09 mm (3.5 mil) advanced
- **Confidence:** CHECK (tier dependent)
- **Applies to:** routing, DFM
- **Check:** Confirm against the current tier. Typical: 5/5 mil standard, 3.5/3.5 mil advanced,
  some fabs 4/4 mil.
- **Fix:** Design at the tier you will actually order; leaving margin costs nothing on a digital
  board and everything on a dense one.
- **Why:** Below capability, the fab either rejects, charges more, or yields poorly — and the last
  one shows up as an intermittent open.
- **Source:** fab capability pages; `[pcb-layout-skill]` DFM checklist

## RULE DFM-103 — Annular ring: 0.15 mm preferred, 0.05 mm is the IPC floor
- **Confidence:** CHECK
- **Applies to:** DFM, pads
- **Check:** `AR = (pad diameter − drill diameter)/2`. Typical fab minimum 0.13–0.15 mm for
  standard process; IPC Class 3 permits less with breakout limits.
- **Fix:** Enlarge the pad or reduce the drill. Do not trade annular ring for routing space on a
  via that carries current.
- **Why:** Thin rings crack at the drill exit and fail thermally; they are also the first thing a
  fab's DFM check flags.
- **Source:** IPC-6012 (annular ring classes) — verify class; fab capability pages

## RULE DFM-104 — Board-edge copper clearance: 0.3 mm minimum, 0.5 mm preferred
- **Confidence:** CHECK
- **Applies to:** DFM, routing
- **Check:** Copper (including pours) to the routed/V-scored edge.
- **Fix:** Pull back pours and traces; if a plane must reach the edge (edge plating), say so
  explicitly in the fab notes.
- **Why:** Routers and V-score tools chip copper at the edge; exposed copper also creates a
  creepage and shorting risk.
- **Source:** fab capability pages; `[pcb-skill]` JLC manufacturing

## RULE DFM-105 — Solder mask clearance: 0.05–0.1 mm per side
- **Confidence:** HEURISTIC
- **Applies to:** DFM, pads
- **Check:** Mask opening versus pad. Too small → mask on the pad → poor solder joint. Too large →
  exposed copper and possible bridging.
- **Fix:** Use the fab's default (usually 0.05 mm/2 mil per side) unless there is a reason not to.
- **Why:** Mask registration tolerance is the constraint; the opening must cover the tolerance.
- **Source:** fab capability pages

## RULE DFM-106 — Silkscreen: no silk on pads, minimum line 0.15 mm, text ≥ 0.8 mm
- **Confidence:** STRONG
- **Applies to:** DFM, assembly
- **Check:** Silk over a pad is clipped by the fab, leaving unreadable or absent markings; thin lines
  disappear.
- **Fix:** Clip silk to mask; use 0.15 mm lines and 1 mm text; put reference designators where they
  survive assembly.
- **Why:** Illegible silk is an assembly and debug cost, not a fab reject, so it slips through.
- **Source:** `[pcb-skill]` JLC manufacturing; `[pcb-layout-skill]` release checks

## RULE DFM-107 — Fiducials: 1 mm copper, 2 mm clear, three, asymmetric
- **Confidence:** STRONG
- **Applies to:** DFM, assembly
- **Check:** Global fiducials for the panel, local for fine-pitch parts. Clear area free of mask and
  copper, contrast against the plane.
- **Fix:** Three fiducials, not collinear, at the board corners; add local ones for 0.5 mm pitch.
- **Why:** Pick-and-place needs at least three non-collinear references to solve rotation and
  scaling; two cannot.
- **Source:** `[pcb-skill]` JLC manufacturing; assembly house guidelines

## RULE DFM-108 — Panelisation: rails, V-score vs route, and depanel stress
- **Confidence:** STRONG
- **Applies to:** DFM, mechanical
- **Check:** Rail width (≥ 5 mm), mouse-bite or V-score choice, and whether components sit near the
  break line.
- **Fix:** Keep tall or fragile parts ≥ 3 mm from a break line; use mouse-bites for irregular
  outlines; add tooling holes.
- **Why:** Depanelisation stress cracks MLCCs and solder joints; the break line is a mechanical
  hazard zone.
- **Source:** `[pcb-skill]` mechanical reference; assembly guidelines

## RULE DFM-109 — Test points: 1.0–1.5 mm, on a 2.54 mm grid where possible
- **Confidence:** HEURISTIC
- **Applies to:** DFM, bring-up
- **Check:** Every rail, ground, and critical net has a probe-able point that is not under a
  component.
- **Fix:** Add test pads on a grid; keep them clear of tall parts; label them on silk.
- **Why:** A board without test points cannot be debugged without rework, which is the most
  expensive kind of debug.
- **Source:** `[pcb-skill]` bring-up reference

## RULE DFM-110 — Aspect ratio: keep plated holes ≤ 8:1, never exceed 10:1
- **Confidence:** CHECK
- **Applies to:** DFM, stackup
- **Check:** `AR = board thickness / drill diameter`. A 1.6 mm board with a 0.2 mm drill is 8:1.
- **Fix:** Increase drill or reduce thickness; use laser vias (HDI) beyond that.
- **Why:** Plating solution cannot penetrate a deep narrow hole reliably; the barrel plates thin and
  fails in thermal cycling.
- **Source:** fab capability pages; IPC-2221 (aspect ratio guidance)

## RULE DFM-111 — Creepage and clearance are not the same number
- **Confidence:** MANDATORY (safety)
- **Applies to:** DFM, safety, power
- **Check:** Clearance is through air (shortest path); creepage is along the surface. Both depend on
  voltage, pollution degree, coating, and altitude. IPC-2221 Table 6-1 gives minimum spacing versus
  voltage for coated/uncoated, internal/external.
- **Fix:** For mains or high voltage, use the table for the actual pollution degree and coating, and
  add margin. Slot the board if surface creepage cannot be met.
- **Why:** Tracking across a contaminated surface is the failure mode; air clearance alone does not
  prevent it.
- **Source:** IPC-2221 §6 (Table 6-1) — verify the edition; `[pcb-layout-skill]` clearance table

## RULE DFM-112 — Via-in-pad must be filled and capped, or it wicks solder
- **Confidence:** MANDATORY (assembly)
- **Applies to:** DFM, pads, HDI
- **Check:** Any via inside a component pad. Unfilled, it draws paste away and leaves a void or an
  open.
- **Fix:** Specify "via-in-pad, filled and plated over" (VIPPO) or move the via out of the pad.
- **Why:** Capillary action pulls molten solder into the barrel; the joint starves.
- **Source:** fab capability pages; assembly guidelines

---

## Conflict notes

- **Fab rules override generic rules, always.** If a rule here says 0.15 mm and the fab's document
  says 0.2 mm, use 0.2 mm.
- **IPC classes.** Class 2 vs Class 3 changes annular ring, plating thickness, and inspection.
  State the class you are designing to; do not assume Class 3 margins on a Class 2 order.
- **"0.1 mm trace is fine"** is true for some advanced processes and false for a cheap prototype
  tier. The tier, not the technology, decides.

## Related

`references/placement-and-routing.md` · `checklists/pre-fab-review.md` ·
`formulas/current-density-and-voltage-drop.md`
