# Formulas — transmission-line thresholds

When a trace stops being a wire. Three criteria exist; they answer slightly different questions and
disagree by up to 3×. State which one you used.

---

### FORMULA TL-001: Critical length — 1/6 rule (Bogatin)
- **Formula:** `Lcrit = tr · v / 6`, where `v = c / √εeff`
- **Variables:** `tr` = 10–90 % rise time of the driver at the load, `v` = propagation velocity,
  `εeff` = effective permittivity
- **Units:** `Lcrit` in m (or in/mm); `tr` in s; `v` in m/s
- **Assumptions:** single driver, single receiver; the edge is roughly linear; no termination yet
- **Use when:** deciding whether to treat a net as a distributed line, especially when you cannot
  simulate. This is the most conservative of the three criteria.
- **Do not use when:** the net is already terminated and you are checking whether termination is
  needed (then use TL-003), or `tr` is unknown (use the datasheet's fastest edge)
- **Example:** FR4, `εeff = 4` → `v = 3e8/2 = 1.5e8 m/s = 5.9 in/ns`. `tr = 1 ns`
  → `Lcrit = 1 × 5.9 / 6 = **0.98 in (25 mm)**`
  For `tr = 200 ps`: `Lcrit = **0.20 in (5 mm)**`
- **Source:** `[Bogatin]` Ch. 6 (UNVERIFIED)

---

### FORMULA TL-002: Critical length — 1/3 rise-time rule (common industry)
- **Formula:** `Lcrit = tr · v / 3`
- **Variables:** as TL-001
- **Units:** as TL-001
- **Assumptions:** same as TL-001, but tolerates a larger reflection before it matters
- **Use when:** a vendor or a company standard specifies it, or the design has generous margin
- **Do not use when:** the link is marginal, or the receiver has a tight threshold — then TL-001
- **Example:** `tr = 1 ns`, FR4 → `Lcrit = **1.97 in (50 mm)**`. Twice TL-001.
- **Source:** `[Johnson]` Ch. 4 (UNVERIFIED); vendor guidance

---

### FORMULA TL-003: Critical length — round-trip criterion (Johnson)
- **Formula:** `Lcrit = tr / (2 · tpd)` where `tpd` = delay per unit length
- **Variables:** `tr` = rise time, `tpd` = propagation delay per unit length (`1/v`)
- **Units:** `Lcrit` in the unit of `1/tpd` (e.g. if `tpd` is ps/in, `Lcrit` is in)
- **Assumptions:** the reflection must return within the edge to distort it; a lumped load at the end
- **Use when:** reasoning about *why* the line matters (this is the physical criterion), and for
  stub length limits
- **Do not use when:** there are multiple loads (the round trip is not the only path)
- **Example:** `tr = 1 ns`, `tpd = 170 ps/in` → `Lcrit = 1000/(2 × 170) = **2.94 in**`
  This is the most permissive of the three; it is the point at which the reflection is fully formed,
  not the point at which it starts to matter.
- **Source:** `[Johnson]` Ch. 4 (UNVERIFIED)

---

### FORMULA TL-004: Propagation delay from effective permittivity
- **Formula:** `tpd = 84.7 · √εeff` ps/in, or `tpd = 3.33 · √εeff` ps/mm
- **Variables:** `εeff` = effective permittivity of the structure
- **Units:** ps/in or ps/mm
- **Assumptions:** TEM/quasi-TEM; `εeff` from FORMULA IMP-005 for microstrip, or `εr` for stripline
- **Use when:** converting a skew budget to a length, computing critical length, computing wavelength
- **Do not use when:** the structure is not a transmission line (e.g. a lumped pad)
- **Example:** microstrip `εeff = 3.13` → `tpd = 84.7 × 1.769 = **149.9 ps/in**` (5.90 ps/mm).
  Stripline `εr = 4.2` → `tpd = 84.7 × 2.049 = **173.6 ps/in**` (6.83 ps/mm).
- **Source:** `[Bogatin]` Ch. 5 (UNVERIFIED)

---

### FORMULA TL-005: Reflection coefficient
- **Formula:** `Γ = (ZL − Z0) / (ZL + Z0)`
- **Variables:** `ZL` = load impedance, `Z0` = line impedance
- **Units:** dimensionless; `|Γ|` 0 to 1
- **Assumptions:** linear, time-invariant load; a single reflection (first order)
- **Use when:** quantifying how much of an incident wave returns, and what termination achieves
- **Do not use when:** the load is strongly nonlinear (a diode clamp, an ESD structure) — then
  simulate
- **Example:** `Z0 = 50 Ω`, `ZL = 75 Ω` → `Γ = 25/125 = **0.20**` (20 % overshoot).
  `ZL = ∞` (open) → `Γ = **+1.0**` (full reflection, doubling at the end).
  `ZL = 0` (short) → `Γ = **−1.0**` (inverted reflection).
  For `|Γ| < 0.1`, `ZL` must be within ±22 % of `Z0` (37.5–67.5 Ω for a 50 Ω line).
- **Source:** `[Johnson]` Ch. 6 (UNVERIFIED)

---

### FORMULA TL-006: Source (series) termination value
- **Formula:** `Rs = Z0 − Rout`
- **Variables:** `Rout` = driver output impedance (datasheet or measured), `Z0` = line impedance
- **Units:** Ω
- **Assumptions:** point-to-point; the receiver is high impedance; `Rout` is roughly constant during
  the edge
- **Use when:** a single CMOS driver into a single receiver, and the net exceeds the critical length
- **Do not use when:** `Rout` varies strongly with drive strength (choose the weakest setting first),
  or the net is multi-drop
- **Example:** `Z0 = 50 Ω`, `Rout = 10 Ω` → `Rs = **40 Ω**` → use the nearest E-series value, **39 Ω**.
  With `Rout = 25 Ω` → `Rs = 25 Ω` → use **24 Ω**.
- **Source:** `[Johnson]` Ch. 6 (UNVERIFIED)

---

### FORMULA TL-007: Bandwidth from rise time
- **Formula:** `f_knee ≈ 0.35 / tr`
- **Variables:** `tr` = 10–90 % rise time
- **Units:** `f_knee` in Hz, `tr` in s
- **Assumptions:** a single-pole (exponential) edge; a Gaussian edge gives ~0.34, a linear ramp ~0.5
- **Use when:** deciding the highest frequency the stackup, connector, and EMC filter must handle
- **Do not use when:** the edge is a shaped (pre-emphasised) edge, or you need the exact spectrum
- **Example:** `tr = 500 ps` → `f_knee = **700 MHz**`. A 10 MHz clock with this edge has content to
  700 MHz, which is why "it is only 10 MHz" is not a valid argument.
- **Source:** `[Johnson]` Ch. 1 (UNVERIFIED)

---

### FORMULA TL-008: Skew to length
- **Formula:** `ΔL = Δt · v = Δt / tpd`
- **Variables:** `Δt` = allowed skew, `v` = velocity, `tpd` = delay per unit length
- **Units:** `ΔL` in the length unit of `tpd`
- **Assumptions:** both legs are the same structure (same `εeff`)
- **Use when:** converting a protocol's skew budget into a routing constraint
- **Do not use when:** the two legs are on different layers with different `εeff` (then convert each
  separately)
- **Example:** `Δt = 50 ps`, microstrip `tpd = 150 ps/in` → `ΔL = **0.33 in (8.5 mm)**`.
  `Δt = 5 ps` → `ΔL = **0.033 in (0.85 mm)**` — which is why PCIe matching is a different problem.
- **Source:** `[Bogatin]` Ch. 12 (UNVERIFIED)

---

## Conflict table

| Criterion | Formula | 1 ns edge in FR4 | Conservatism |
|---|---|---|---|
| 1/6 rule | `tr·v/6` | 0.98 in | highest |
| 1/3 rule | `tr·v/3` | 1.97 in | medium |
| round trip | `tr/(2·tpd)` | 2.94 in | lowest |

Use 1/6 when you cannot simulate; use round-trip to explain the physics and to size stubs; use 1/3
when a standard or vendor mandates it.

## Related

`references/transmission-lines.md` · `calculators/critical-length.md` ·
`examples/high-speed-route-example.md`
