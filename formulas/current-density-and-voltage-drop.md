# Formulas — current density and voltage drop

Copper sizing. The two independent limits are **heating** (how much current before the trace gets too
hot) and **drop** (how much voltage is lost). They are not the same calculation and one can bind while
the other is comfortable.

---

### FORMULA CUR-001: IPC-2221 trace current capacity
- **Formula:** `I = k · ΔT^0.44 · A^0.725`
- **Variables:** `I` = current (A), `ΔT` = temperature rise above ambient (°C), `A` = cross-sectional
  area (mil²), `k` = 0.048 for **external** layers, 0.024 for **internal** layers
- **Units:** A, °C, mil²
- **Assumptions:** a single isolated trace in still air, 1 oz or similar copper, steady state;
  the classic IPC-2221 chart fit
- **Use when:** sizing a power trace or a polygon for a DC or low-frequency current
- **Do not use when:** the copper is in a plane (planes run cooler), the current is pulsed with a high
  crest factor, the board is in a hot enclosure, or the trace is in a bundle of adjacent hot traces —
  in those cases derate and verify thermally
- **Example:** `I = 1 A`, `ΔT = 10 °C`, external, 1 oz (`t = 1.37 mil`)
  → `ΔT^0.44 = 10^0.44 = 2.754`; `k·ΔT^0.44 = 0.048 × 2.754 = 0.1322`
  → `A = (1/0.1322)^(1/0.725) = 7.565^1.379 = **16.3 mil²**`
  → `w = 16.3/1.37 = **11.9 mil (0.30 mm)**` — the familiar "12 mil per amp at 10 °C".
- **Source:** IPC-2221 §6.2; `[pcb-layout-skill]` `pcbcalc.py` (implementation)

---

### FORMULA CUR-002: Required copper area for a given current
- **Formula:** `A = ( I / (k · ΔT^0.44) )^(1/0.725)`, then `w = A / t`
- **Variables:** as CUR-001; `t` = copper thickness (1 oz = 1.37 mil = 34.8 µm; 0.5 oz = 0.69 mil;
  2 oz = 2.74 mil)
- **Units:** mil², mil, mil
- **Assumptions:** as CUR-001
- **Use when:** going from a current requirement to a width — the normal direction
- **Do not use when:** as CUR-001
- **Example:** `I = 3 A`, `ΔT = 20 °C`, external, 1 oz
  → `20^0.44 = 3.727`; `k·ΔT^0.44 = 0.1789`; `A = (3/0.1789)^1.379 = 16.77^1.379 = **48.9 mil²**`
  → `w = 48.9/1.37 = **35.7 mil (0.91 mm)**`
  Internal (k = 0.024) would need `A = 97.9 mil²`, `w = 71 mil` — **twice as wide** for the same
  current. This is why power is routed on outer layers when possible.
- **Source:** IPC-2221 §6.2

---

### FORMULA CUR-003: Trace resistance
- **Formula:** `R = ρ · L / (w · t)`
- **Variables:** `ρ` = resistivity (copper 1.72e−8 Ω·m at 20 °C, 2.14e−8 at 85 °C), `L` = length,
  `w` = width, `t` = thickness
- **Units:** Ω, m, m, m
- **Assumptions:** uniform cross-section, DC (no skin effect), `ρ` at the operating temperature
- **Use when:** computing DC drop, sense-resistor error, or heating
- **Do not use when:** the frequency is high enough that skin depth (FORMULA PAR-008) is less than the
  copper thickness, or the trace is short compared with its width (spreading resistance)
- **Example:** `L = 50 mm`, `w = 0.3 mm`, `t = 35 µm`, `ρ = 1.72e−8`
  → `R = 1.72e−8 × 0.050 / (3.0e−4 × 3.5e−5) = 8.6e−10 / 1.05e−8 = **0.082 Ω**`
  At 1 A that is 82 mV. At 85 °C it is ~0.102 Ω.
- **Source:** `[H&H]` Ch. 1 (UNVERIFIED); `[pcb-layout-skill]` power paths

---

### FORMULA CUR-004: Sheet resistance
- **Formula:** `R_sheet = ρ / t`, and `R = R_sheet · (L/w)` (number of squares)
- **Variables:** `ρ` = resistivity, `t` = copper thickness
- **Units:** Ω/square
- **Assumptions:** uniform thickness
- **Use when:** quick mental estimates; "how many squares is this trace?"
- **Do not use when:** the current path is not a simple rectangle (use CUR-003 or a solver)
- **Example:** 1 oz copper → `R_sheet = 1.72e−8/3.48e−5 = **0.494 mΩ/square**`
  → 10 squares = 4.9 mΩ. At 5 A, 25 mV.
  At 85 °C: `0.615 mΩ/square`.
- **Source:** `[H&H]` Ch. 1 (UNVERIFIED)

---

### FORMULA CUR-005: Voltage drop along a power path
- **Formula:** `V_drop = I · R`, with `R` from CUR-003 or CUR-004
- **Variables:** `I` = current, `R` = path resistance (include vias, connectors, and the return path)
- **Units:** V, A, Ω
- **Assumptions:** DC or low frequency; the return path has comparable resistance and must be counted
- **Use when:** checking a rail's DC accuracy, especially for a low-voltage core or an analog supply
- **Do not use when:** the drop is dominated by a switching transient (then use the PDN impedance)
- **Example:** 3.3 V rail, 2 A, 20 squares of 1 oz on the forward path and 20 on the return
  → `R = 40 × 0.494 mΩ = 19.8 mΩ`; `V_drop = 2 × 0.0198 = **39.5 mV (1.2 %)**`
  Add two connector contacts at 20 mΩ each → `+80 mV` — the connector dominates.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); `[pcb-layout-skill]` power budget

---

### FORMULA CUR-006: Via current capacity
- **Formula:** `A_barrel = π · d · t_plating`, then apply CUR-001 with `A_barrel`
- **Variables:** `d` = drill diameter, `t_plating` = plating thickness (typically 20–25 µm, 0.8–1 mil)
- **Units:** mil² for `A`, mil for `d` and `t`
- **Assumptions:** the barrel is the conductor; the pad is not counted; no thermal relief
- **Use when:** sizing power vias, or checking a via array
- **Do not use when:** the via is filled/plated solid (then use the full area), or it is a microvia
  with a different aspect ratio
- **Example:** `d = 10 mil`, `t = 1 mil` → `A = π × 10 × 1 = **31.4 mil²**`
  → `I = 0.048 × 10^0.44 × 31.4^0.725 = 0.1322 × 12.13 = **1.6 A**` per via at 10 °C rise.
  For 5 A, use **4 vias** (and check the drop, which usually binds first at ~0.3 mΩ/via).
- **Source:** IPC-2221 method applied to the barrel; `[pcb-layout-skill]` via current

---

### FORMULA CUR-007: Copper power dissipation and temperature rise
- **Formula:** `P = I² · R`, `ΔT ≈ P / (h · A_surface)` with `h ≈ 10 W/(m²·K)` for natural convection
  (very rough)
- **Variables:** `P` in W, `R` in Ω, `A_surface` = exposed copper area (both sides), `h` = heat
  transfer coefficient
- **Units:** W, Ω, m², W/(m²·K)
- **Assumptions:** natural convection, still air, no enclosure, emissivity ~0.9 for solder mask
- **Use when:** a first check that a hot trace or a shunt will not overheat
- **Do not use when:** the board is in an enclosure, forced air, or a vacuum — then use a thermal
  model or measurement
- **Example:** `I = 5 A` through `R = 10 mΩ` → `P = **0.25 W**`. With `A_surface = 2 × 100 mm² =
  2e−4 m²` and `h = 10`: `ΔT ≈ 0.25/(10 × 2e−4) = **125 °C**` — far too hot. Widen the copper or use a
  shunt with a heatsink.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); `[pcb-layout-skill]` `power_thermal.md`

---

### FORMULA CUR-008: Fusing current of a trace (order of magnitude only)
- **Formula:** no reliable closed form is given by the sources; the Preece-type relation
  `I_fuse ∝ d^1.5` for round wire does not transfer to PCB traces with known accuracy.
- **Variables:** trace width, thickness, copper purity, thermal environment
- **Units:** —
- **Assumptions:** none that can be trusted
- **Use when:** **never** as a design basis. Use a fuse, an eFuse, or a current-limited source.
- **Do not use when:** always — a trace must not be the safety element
- **Example:** a 10 mil trace may survive 5 A for milliseconds and fail at 2 A continuously; the
  spread between samples is large. Do not design to it.
- **Source:** **no formula given in the sources — do not invent one.** Marked as a deliberate gap.

---

## Sanity ranges

| Current | 1 oz external, 10 °C rise | 1 oz internal, 10 °C rise |
|---|---|---|
| 0.5 A | 7 mil (0.18 mm) | 12 mil (0.30 mm) |
| 1 A | 12 mil (0.30 mm) | 20 mil (0.51 mm) |
| 2 A | 20 mil (0.51 mm) | 34 mil (0.86 mm) |
| 3 A | 28 mil (0.71 mm) | 48 mil (1.22 mm) |
| 5 A | 44 mil (1.12 mm) | 74 mil (1.88 mm) |

These are heating limits at 10 °C rise. **Always also check the drop** (CUR-005): a 5 A path that is
thermally fine can still lose 200 mV.

## Related

`references/dfm-and-fab-rules.md` · `references/domain-blocks/motor-drivers.md` ·
`checklists/power-integrity-review.md`
