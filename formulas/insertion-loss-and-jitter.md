# Formulas — insertion loss and jitter

Loss and jitter are the two independent ways a serial link closes or fails its eye. Both are additive
budgets; both must be computed at the link's Nyquist frequency, not at the bit rate.

All formulas use SI internally; present results in dB, GHz, ps, and inches.

---

### FORMULA LOSS-001: Skin-effect resistance and conductor loss
- **Formula:** `R_skin(f) = ρ / (w · δ)` per unit length, with `δ = √(ρ / (π · f · μ))`; the matched-line
  attenuation is `α_c ≈ R / (2 · Z0)`
- **Variables:** `ρ` = copper resistivity (`1.72e−8 Ω·m`), `w` = trace width, `δ` = skin depth,
  `f` = frequency, `μ = μ0 = 4πe−7 H/m`, `Z0` = line impedance
- **Units:** `ρ` in Ω·m, `w` and `δ` in m → `R` in Ω/m; `α_c` in Np/m
- **Assumptions:** the return plane is wide and close; surface roughness is ignored (add STK-105 factor);
  for microstrip add a current-crowding factor of 1.3–1.7
- **Use when:** estimating conductor loss for a microstrip or stripline at high frequency
- **Do not use when:** the trace is narrower than ~3× the skin depth (then DC resistance dominates) or
  the return path is not a plane
- **Example:** `w = 0.2 mm`, `f = 5 GHz`, `Z0 = 50 Ω`
  → `δ = √(1.72e−8 / (π · 5e9 · 4πe−7)) = √(1.72e−8 / 1.974e4) = √8.71e−13 = 0.93 µm`
  → `R = 1.72e−8 / (0.2e−3 · 0.93e−6) = 92 Ω/m`
  → `α_c = 92 / (2 · 50) = 0.92 Np/m = 8.0 dB/m = **0.20 dB/inch**`
  → microstrip factor 1.5 gives `**0.30 dB/inch**`. Note the `R/(2Z0)`: a raw `Ω/m` value is not a
  loss in dB.
- **Source:** `[Bogatin]` Ch. 7 (UNVERIFIED)

### FORMULA LOSS-002: Dielectric loss per unit length
- **Formula:** `α_d(dB/in) ≈ 2.3 · f(GHz) · √εeff · Df`
- **Variables:** `f` = frequency, `εeff` = effective dielectric constant, `Df` = loss tangent at `f`
- **Units:** `f` in GHz, result in dB/inch
- **Assumptions:** low-loss dielectric (`Df ≪ 1`); the field is mostly in the dielectric; the `2.3`
  already contains the Np→dB and per-metre→per-inch conversions
- **Use when:** estimating the dielectric part of trace loss, which dominates above ~1 GHz
- **Do not use when:** the trace is mostly in air (CPW without a close ground) or `Df` is strongly
  frequency-dependent and only a 1 MHz value is available (the GHz value is higher)
- **Example:** `f = 5 GHz`, `εeff = 4.0` (so `√εeff = 2`), `Df = 0.012`
  → `α_d = 2.3 · 5 · 2 · 0.012 = **0.28 dB/inch**`
  At `Df = 0.004` the same trace gives `**0.09 dB/inch**` — a 3× reduction in the dielectric term, but
  see LOSS-003: the conductor term does not shrink.
- **Source:** `[Bogatin]` Ch. 7 (UNVERIFIED); material datasheets

### FORMULA LOSS-003: Total insertion loss of a channel
- **Formula:** `IL(f) = L · (α_c(f) + α_d(f)) + N_via · IL_via(f) + IL_conn(f) + IL_cap(f) + IL_cable(f)`
- **Variables:** `L` = trace length, `α_c` from LOSS-001 converted to dB, `α_d` from LOSS-002,
  `N_via` = via count, per-term loss from measurement or model
- **Units:** dB
- **Assumptions:** terms are additive in dB (true for a cascade of matched 2-ports); reflections are
  small
- **Use when:** building the loss budget (ARC-104)
- **Do not use when:** the channel has a strong resonance (via stub, connector cavity) — then use the
  full S-parameter cascade
- **Example:** 24 in backplane trace at 8 GHz. Low-loss (`0.35 + 0.18 = 0.53 dB/in`) → `12.7 dB`;
  4 vias at `0.3 dB` → `1.2 dB`; 2 connectors at `0.5 dB` → `1.0 dB`; 2 AC caps → `0.3 dB`
  → `IL ≈ **15.2 dB**` at 25 °C, `17.5 dB` at 85 °C (×1.15). Against a 22 dB limit the margin is
  `4.5 dB (20 %)` — just passes.
  The same channel on standard FR4 (`0.35 + 0.44 = 0.79 dB/in`) gives `19.0 dB` PCB, `21.5 dB` total,
  `24.7 dB` hot — **fails**. This is where material choice decides the design.
- **Source:** `[Bogatin]` Ch. 7 (UNVERIFIED)

### FORMULA LOSS-004: Nyquist frequency
- **Formula:** `f_Nyquist = bit_rate / 2` (NRZ); `f_Nyquist = symbol_rate / 2 = bit_rate / 4` (PAM4)
- **Variables:** `bit_rate` = line rate in b/s
- **Units:** Hz
- **Assumptions:** NRZ has one bit per symbol; PAM4 has two
- **Use when:** converting a protocol's line rate to the frequency at which loss is specified
- **Do not use when:** the spec defines its loss at a different reference frequency — use the spec's
  frequency
- **Example:** PCIe Gen4 at 16 GT/s NRZ → `f_Nyquist = **8 GHz**`. PCIe Gen6 at 64 GT/s PAM4 →
  `f_Nyquist = **16 GHz**`.
- **Source:** `[Johnson]` Ch. 1 (UNVERIFIED); protocol specs

### FORMULA LOSS-005: Via stub resonance
- **Formula:** `f_res = v / (4 · L_stub)`, with `v = c / √εeff`
- **Variables:** `L_stub` = unused via length, `εeff` = effective dielectric constant of the via's
  environment (use ~4.0 for FR4)
- **Units:** `L` in m → `f` in Hz
- **Assumptions:** the stub is an open-circuited transmission line; the via barrel is uniform
- **Use when:** checking whether a through via's stub hits the link's Nyquist or a harmonic
- **Do not use when:** the stub is shorter than ~1/20 of the wavelength (then it is lumped)
- **Example:** `L_stub = 1.5 mm`, `εeff = 4` → `v = 3e8/2 = 1.5e8 m/s`
  → `f_res = 1.5e8 / (4 · 1.5e−3) = **25 GHz**`. Safe for 10 Gb/s, marginal for 25 Gb/s.
  At `L_stub = 3.0 mm` → `12.5 GHz`, which is inside the band of a 25 Gb/s lane — backdrill required.
- **Source:** `[Johnson]` Ch. 5 (UNVERIFIED); `calculators/via-stub-resonance.md`

### FORMULA LOSS-006: Eye height budget
- **Formula:** `Eye_height = V_swing − 2·(V_noise + V_isi + V_reflection + V_crosstalk)`, compared with
  the mask's minimum
- **Variables:** each term is a peak-to-peak voltage at the receiver
- **Units:** V or mV
- **Assumptions:** the terms add worst-case (conservative); for a statistical estimate, RSS them
- **Use when:** a first-pass eye-height check before simulation
- **Do not use when:** the link is loss-dominated (then eye width/jitter is the binding constraint)
- **Example:** `V_swing = 800 mV`, noise `50 mV`, ISI `80 mV`, reflection `40 mV`, crosstalk `30 mV`
  → `Eye = 800 − 2·200 = **400 mV**`. If the mask needs 300 mV, margin is 100 mV.
- **Source:** `[Bogatin]` Ch. 13 (UNVERIFIED); protocol eye masks

### FORMULA LOSS-007: Jitter combination
- **Formula:** `J_total = J_DJ_pp + Q · J_RJ_rms`, with `Q = 7.03` for BER 1e−12 (one-sided) or 7.03
  for the common 1e−12 definition
- **Variables:** `J_DJ_pp` = deterministic jitter peak-to-peak, `J_RJ_rms` = random jitter RMS
- **Units:** ps
- **Assumptions:** DJ terms add linearly (worst case); RJ is Gaussian
- **Use when:** combining measured or budgeted jitter terms against a total-jitter spec
- **Do not use when:** DJ terms are correlated (then RSS the uncorrelated ones and add the correlated
  ones linearly)
- **Example:** `J_DJ = 20 ps`, `J_RJ = 2 ps rms`, BER 1e−12
  → `J_total = 20 + 7.03 · 2 = **34 ps**`. Against a 40 ps limit, margin is 6 ps.
- **Source:** `[Johnson]` Ch. 8 (UNVERIFIED); Fibre Channel / PCIe jitter methodology

### FORMULA LOSS-008: Length matching from a skew budget
- **Formula:** `ΔL_max = t_skew · v`, with `v = c / √εeff`
- **Variables:** `t_skew` = allowed skew, `εeff` = effective dielectric constant
- **Units:** `t` in s, `v` in m/s → `ΔL` in m
- **Assumptions:** the two traces have the same `εeff` and the same layer
- **Use when:** converting a protocol's skew limit into a layout tolerance
- **Do not use when:** the traces are on different layers (then `tpd` differs and must be accounted for)
- **Example:** `t_skew = 5 ps`, `εeff = 4` → `v = 1.5e8 m/s` → `ΔL = **0.75 mm (30 mil)**`.
  For a 50 ps budget → `7.5 mm (0.3 in)`.
- **Source:** `[Johnson]` Ch. 7 (UNVERIFIED); protocol specs

---

## Sanity ranges

| Quantity | Typical value |
|---|---|
| FR4 conductor loss at 5 GHz | 0.2–0.4 dB/in |
| FR4 dielectric loss at 5 GHz (`Df ≈ 0.012`) | 0.2–0.35 dB/in |
| FR4 total at 5 GHz | 0.5–0.8 dB/in |
| Low-loss total at 5 GHz (`Df ≈ 0.005`) | 0.3–0.5 dB/in |
| Microstrip vs stripline | microstrip has lower dielectric loss but radiates |
| Via loss at 10 Gb/s | 0.2–0.5 dB per transition |
| Connector loss at 5 GHz | 0.3–1.0 dB |
| AC coupling cap loss | 0.05–0.3 dB |

If a computed channel loss is below ~0.1 dB/in at 5 GHz, the material is unrealistically good; if it is
above ~2 dB/in, the trace is too narrow or the model is wrong.

## Related

`references/high-speed-serial.md` · `references/stackup-and-materials.md` ·
`calculators/insertion-loss-budget.md` · `calculators/via-stub-resonance.md` ·
`calculators/length-match.md`
