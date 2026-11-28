# Formulas — thermal

Junction temperature, thermal resistance paths, via arrays, copper spreading, transient response, and
electrolytic life. Everything is a resistance network: heat is current, temperature is voltage.

---

### FORMULA THM-001: Junction temperature
- **Formula:** `Tj = Ta + P · Rθ_ja`
- **Variables:** `Ta` = ambient, `P` = dissipated power, `Rθ_ja` = junction-to-ambient thermal
  resistance (effective, for the actual board and airflow)
- **Units:** `Ta` in °C, `P` in W, `Rθ` in °C/W → `Tj` in °C
- **Assumptions:** steady state; a single heat source; `Rθ_ja` includes the board and convection
- **Use when:** the first check on any part above 0.5 W
- **Do not use when:** the load is pulsed (use THM-005) or two hot parts couple (add their contribution)
- **Example:** `Ta = 55 °C`, `P = 2 W`, `Rθ_ja = 40 °C/W` → `Tj = 55 + 80 = **135 °C**`.
  With `Tj_max = 150 °C`, the margin is 15 °C (10 %) — below the 20 % policy (THM-107). Add copper or
  airflow.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); JEDEC JESD51

### FORMULA THM-002: Thermal resistance network
- **Formula:** `Rθ_ja = Rθ_jc + Rθ_cs + Rθ_sa`
- **Variables:** `Rθ_jc` = junction-to-case, `Rθ_cs` = case-to-heatsink (interface), `Rθ_sa` =
  heatsink/board-to-ambient
- **Units:** °C/W
- **Assumptions:** the resistances are in series; the dominant path is the one described
- **Use when:** deciding where to spend thermal effort
- **Do not use when:** there are parallel paths (e.g. leads plus pad) — then combine in parallel
- **Example:** `Rθ_jc = 2`, `Rθ_cs = 1`, `Rθ_sa = 37` → `Rθ_ja = **40 °C/W**`; the board-to-ambient
  term is 92 % of the total, so copper and airflow are the levers, not the interface material.
- **Source:** JEDEC JESD51; component datasheets

### FORMULA THM-003: Thermal via resistance
- **Formula:** `R_via = L / (k · A)`, with `A = π · d · t_plating` (thin-wall barrel)
- **Variables:** `L` = board thickness, `k` = copper conductivity (`385 W/(m·K)`), `d` = drill
  diameter, `t_plating` = plating thickness (typically 25 µm)
- **Units:** `L`, `d`, `t` in m → `R` in K/W
- **Assumptions:** the via is a copper tube filled with air or solder; no convection inside
- **Use when:** sizing a thermal via array under a pad
- **Do not use when:** the vias are filled with a low-conductivity material or the array is sparse
  enough that spreading in the pad dominates
- **Example:** `L = 1.6 mm`, `d = 0.3 mm`, `t = 25 µm`
  → `A = π · 0.3e−3 · 25e−6 = 2.36e−8 m²`
  → `R = 1.6e−3 / (385 · 2.36e−8) = **176 K/W** per via`
  Nine vias in parallel → `19.6 K/W`; that is the difference between a 39 °C and a 4 °C rise at 2 W.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); `calculators/thermal-via-array.md`

### FORMULA THM-004: Copper spreading to ambient
- **Formula:** `Rθ_sa ≈ 1 / (h · A_eff)`, with `h` = convection coefficient, `A_eff` = effective
  copper area (both sides plus spreading)
- **Variables:** `h ≈ 5–10 W/(m²·K)` still air, `10–25` with airflow; `A_eff` in m²
- **Units:** `Rθ` in K/W
- **Assumptions:** natural convection, horizontal board, no enclosure; `A_eff` includes a spreading
  factor of ~1.5–2× the pad area
- **Use when:** a first estimate of how much copper a part needs
- **Do not use when:** the board is in a closed enclosure (then the enclosure-to-ambient term dominates)
- **Example:** `A_eff = 10 cm² = 1e−3 m²`, `h = 10` → `Rθ_sa ≈ **100 K/W**`.
  To reach 40 K/W you need ~25 cm² or airflow. This is why "add a pour" is not always enough.
- **Source:** `[H&H]` Ch. 9 (UNVERIFIED); engineering practice

### FORMULA THM-005: Transient thermal impedance
- **Formula:** `Tj(t) = Ta + P · Zθ(t)`, where `Zθ(t)` is the datasheet's transient curve
- **Variables:** `Zθ(t)` = thermal impedance at pulse duration `t`
- **Units:** °C/W
- **Assumptions:** the pulse is a single rectangular event; duty cycle is handled by the curve's
  duty-cycle family
- **Use when:** pulsed loads (motor drive, RF burst, LED)
- **Do not use when:** the pulse is shorter than the curve's resolution or the load is repetitive at a
  rate the curve does not cover
- **Example:** `P = 20 W` for `10 ms`, `Zθ(10 ms) = 0.5 °C/W` → `Tj rise = **10 °C**`.
  The same part at 20 W continuous with `Rθ = 5 °C/W` would rise 100 °C — the pulse is safe, the
  continuous rating is not.
- **Source:** datasheet transient thermal curves; JEDEC JESD51-14

### FORMULA THM-006: Electrolytic capacitor life (Arrhenius)
- **Formula:** `L2 = L1 · 2^((T1 − T2)/10)`
- **Variables:** `L1` = rated life at `T1` (often 105 °C), `T2` = actual core temperature
- **Units:** hours
- **Assumptions:** the dominant wear-out is the electrolyte; `Ea ≈ 0.7–0.8 eV`; every 10 °C halves the
  rate
- **Use when:** estimating the life of an electrolytic in a power supply
- **Do not use when:** the capacitor is polymer or the failure is mechanical (vibration, inrush)
- **Example:** `L1 = 2000 h` at 105 °C, actual `T2 = 75 °C`
  → `L2 = 2000 · 2^3 = **16 000 h**` (~1.8 years continuous). At `T2 = 65 °C` → `32 000 h`.
  This is why electrolytics are the first wear-out item in a hot supply.
- **Source:** capacitor datasheets; `[H&H]` Ch. 9 (UNVERIFIED)

### FORMULA THM-007: Thermal derating check
- **Formula:** `Tj_allow = 0.8 · Tj_max` (in °C), `P_allow = 0.7 · P_rated`,
  `I_allow = 0.8 · I_rated`
- **Variables:** ratings from the datasheet at the actual ambient
- **Units:** °C, W, A
- **Assumptions:** the policy from ARC-113
- **Use when:** every part, every review
- **Do not use when:** the standard for the product specifies a different derating (Class D)
- **Example:** `Tj_max = 150 °C` → `Tj_allow = **120 °C**`. `P_rated = 5 W` → `P_allow = **3.5 W**`.
  A part at 4 W is over the policy even if it is under the absolute rating.
- **Source:** `references/design-classes-and-budgets.md` (ARC-113); MIL-derating practice

---

## Sanity ranges

| Package | Typical `Rθ_ja` (still air, 1 in²) |
|---|---|
| SOT-23 | 200–350 °C/W |
| SOIC-8 | 120–160 °C/W |
| QFN with pad, 9 vias | 20–40 °C/W |
| DPAK on 1 in² | 40–60 °C/W |
| BGA with thermal balls | 15–30 °C/W |
| TO-220 with heatsink | 2–5 °C/W |

If a computed `Rθ_ja` is below 5 °C/W without a heatsink, the model is optimistic; if above 400 °C/W,
check the copper area.

## Related

`references/thermal-and-reliability.md` · `calculators/thermal-via-array.md` ·
`references/power-architecture.md`
