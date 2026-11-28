# Part selection, datasheets, and sourcing

Rules for getting the *right* part with the *right* document attached. A schematic built from
memory and a BOM built from a search box is how a board ends up with a 5 V part on a 12 V rail, a
datasheet for the wrong temperature grade, or a part that is out of stock on assembly day.

Confidence classes: MANDATORY / STRONG / HEURISTIC / CHECK. See `SKILL.md`.

Source keys as in `references/signal-integrity.md`.

---

## Datasheet discipline

## RULE DAT-101 — No part enters the BOM without a datasheet for its exact MPN
- **Confidence:** MANDATORY (process)
- **Applies to:** schematic, BOM, all classes
- **Check:** For every BOM line, a datasheet exists and its title/first page names the **exact** MPN
  including all suffixes (package code, temperature grade, speed grade, tape/reel). The document is
  stored with the design and its revision or date is recorded.
- **Fix:** If you cannot find the datasheet, the part is not selected yet. Substitute a part that has
  one, or record it as a risk item (DAT-110).
- **Why:** Datasheets differ *within a family*: the same base part number can be a 1.8 V or 5 V
  variant, an industrial or automotive grade, or a different pinout package. Designing from the
  family page is how a "5 V tolerant" input turns out to be the non-tolerant suffix.
- **Source:** vendor datasheets (authoritative); `[H&H]` (datasheet-first practice)

## RULE DAT-102 — Read the min/max columns, never the typical
- **Confidence:** MANDATORY
- **Applies to:** schematic, all calculations
- **Check:** Every number used in a design decision comes from a Min or Max column at the operating
  temperature, or from a curve you have read at the right point. The "Typical" column is for
  explanation, not for design.
- **Fix:** Re-derive every budget (timing, current, voltage, thermal) using min/max. If only typicals
  are published, treat the value as `CHECK` and add margin.
- **Why:** Typical values are one sigma-ish at 25 °C. A 3.3 V regulator with a ±2 % typical is ±5 %
  worst case, which is the difference between a rail in spec and a rail that browns out the load.
- **Source:** vendor datasheets; `references/design-classes-and-budgets.md` (ARC-105)

## RULE DAT-103 — Absolute maximum ratings are not operating conditions
- **Confidence:** MANDATORY
- **Applies to:** schematic, protection design
- **Check:** The design keeps every pin inside the *recommended operating* range, and the absolute
  maximum is only the survival limit for transients. Confirm input clamp levels, ESD ratings, and
  latch-up immunity separately.
- **Fix:** Add clamps, series resistance, or a higher-rated part. Never design a pin to sit at its
  absolute maximum "because it survives".
- **Why:** Absolute maximum is a single-parameter, one-at-a-time limit at 25 °C with no guarantee of
  function or lifetime. Parts degrade or latch up long before they fail outright.
- **Source:** vendor datasheets (absolute maximum ratings section)

## RULE DAT-104 — Check pinout, package, and thermal pad against the symbol and footprint
- **Confidence:** MANDATORY
- **Applies to:** schematic, footprint, DFM
- **Check:** Pin count, pin numbering direction, exposed pad presence and its net, and the package
  body size all match between datasheet, symbol, and footprint. For QFN/DFN, confirm whether the pad
  is thermal-only or also electrical (often GND, sometimes a second pad).
- **Fix:** Fix the symbol/footprint before layout. Cross-check against the vendor's recommended land
  pattern, not a generic library part.
- **Why:** A mismatched pinout is a respin; a floating thermal pad is a thermal and sometimes an
  electrical failure that only shows up on the bench.
- **Source:** vendor datasheets (package/land pattern); IPC-7351

## RULE DAT-105 — Verify the datasheet's revision and date match the silicon you are buying
- **Confidence:** STRONG
- **Applies to:** schematic, bring-up
- **Check:** The datasheet revision is recorded, and the erratum/silicon-revision notes are checked
  for the stepping you will receive. Distributor stock can be older or newer than the document.
- **Fix:** Pin the revision in the design record. If a known erratum affects your use, either work
  around it or choose another part.
- **Why:** Errata describe behaviour the datasheet does not, and they are the most common cause of
  "the datasheet says it should work".
- **Source:** vendor datasheets and errata documents

## RULE DAT-106 — The datasheet's reference schematic beats your memory of the circuit
- **Confidence:** STRONG
- **Applies to:** schematic
- **Check:** For every IC, walk the datasheet's typical application circuit and confirm each external
  component: bypass capacitors, bootstrap capacitor, feedback divider, compensation network,
  pull-ups, series resistors, and any "do not leave floating" pin.
- **Fix:** Copy the reference values, then adjust for your operating point using the datasheet's
  design equations. Note every deviation and why.
- **Why:** Reference circuits encode the vendor's knowledge of stability, startup, and edge cases
  that are not obvious from the block diagram.
- **Source:** vendor datasheets (application information)

## RULE DAT-107 — The datasheet's layout guidance overrides generic rules in this skill
- **Confidence:** MANDATORY (precedence)
- **Applies to:** placement, routing, stackup
- **Check:** Where the datasheet gives a layout recommendation (thermal pad vias, keep-out under an
  antenna, ground plane under a crystal, switching loop area), follow it even if a rule here says
  otherwise.
- **Fix:** Record the deviation in the review record. Precedence is datasheet > this skill.
- **Why:** The vendor characterised the part on their layout; a generic rule cannot know the part's
  internal parasitics.
- **Source:** vendor datasheets; `SKILL.md` precedence table

## RULE DAT-108 — Do not infer a specification that the datasheet does not state
- **Confidence:** MANDATORY
- **Applies to:** all
- **Check:** If a parameter you need is absent, it is unknown — not "probably fine". Examples:
  capacitance vs DC bias, ESR at the switching frequency, thermal resistance with your copper,
  output impedance over frequency.
- **Fix:** Measure it, ask the vendor, choose a part that specifies it, or record the assumption in
  the risk register (ARC-110).
- **Why:** The most expensive errors are the specs nobody published: an MLCC that loses 60 % of its
  capacitance at rated voltage, or an inductor whose saturation current is half its RMS rating.
- **Source:** vendor datasheets; `references/design-classes-and-budgets.md` (ARC-110)

## RULE DAT-109 — Keep the datasheet set with the design, not in a browser tab
- **Confidence:** STRONG
- **Applies to:** all
- **Check:** The design record contains the datasheets for every BOM line, named by MPN, with the
  revision. Anyone reviewing the design can open them offline.
- **Fix:** Store them next to the schematic or in a `datasheets/` folder in the project.
- **Why:** Reviews happen weeks later and often by someone else; a link that 404s after a distributor
  changes its site is not documentation.
- **Source:** engineering practice

## RULE DAT-110 — A part with no usable datasheet is a risk item, not a part
- **Confidence:** STRONG
- **Applies to:** modules, obscure parts, clones, no-name equivalents
- **Check:** If the only documentation is a marketplace listing, a single-page "spec sheet", or a
  Chinese-only PDF with no min/max, treat it as undocumented.
- **Fix:** Characterise it yourself (pinout, quiescent current, drop-out, thermal) before committing,
  or select a documented equivalent. Record it in the risk register with the closure method.
- **Why:** Undocumented parts change between lots; a design that depends on them cannot be
  reproduced or supported.
- **Source:** engineering practice; `references/design-classes-and-budgets.md` (ARC-110)

---

## Sourcing and LCSC / JLCPCB

Use the **jlcsearch** API (`https://jlcsearch.tscircuit.com`) to look up LCSC parts instead of
guessing part numbers or scraping the distributor site. It is an unofficial, community-run index of
JLCPCB's in-stock catalogue. The endpoints below were verified working; treat the service as
best-effort and re-check anything that matters.

## RULE SRC-101 — Search by MPN or LCSC number through the API, not by memory
- **Confidence:** MANDATORY (process)
- **Applies to:** BOM, schematic
- **Check:** Look up the part and confirm it exists, is in stock, and matches your package and
  specification. The API accepts either a manufacturer part number or an LCSC number with or without
  the `C` prefix.
- **Fix:** Use the returned `lcsc` number as the BOM key and the returned `mfr` as the MPN. Do not
  type a C-number from a forum post.
- **Why:** LCSC numbers are opaque and get reused/retired; searching by number catches the case where
  the part you meant is a different variant of the one you typed.
- **Source:** `https://jlcsearch.tscircuit.com` (verified)

## RULE SRC-102 — Prefer Basic, then Preferred, then Extended
- **Confidence:** STRONG
- **Applies to:** BOM, cost, assembly
- **Check:** The API returns `is_basic` and `is_preferred` per part. JLCPCB charges a per-part-type
  loading/feeder fee for **Extended** parts and stocks Basic parts without that fee.
- **Fix:** For values with no functional difference (pull-ups, decoupling, LEDs, generic logic), pick
  a Basic part. Reserve Extended parts for the parts that actually need to be that part.
- **Why:** A BOM of 40 extended parts adds cost and lead time for no electrical benefit; a BOM of
  Basic parts assembles cheaply and predictably. Verify the current fee schedule — it changes.
- **Source:** `https://jlcsearch.tscircuit.com`; JLCPCB assembly documentation

## RULE SRC-103 — Check stock, and revalidate before release
- **Confidence:** MANDATORY (process)
- **Applies to:** BOM, pre-fab
- **Check:** `stock` is returned per part. It is refreshed by a nightly sync, so a value can be up to
  a day stale, and can be `null` if the part has not been checked recently (`stock_checked_at` gives
  the timestamp). Confirm stock again at order time.
- **Fix:** Choose parts with stock comfortably above your build quantity (a rule of thumb is 10× for
  small runs), and have a second source for anything critical.
- **Why:** A BOM that is correct but unbuildable is a delay measured in weeks; stock is the single
  most common reason a design cannot ship.
- **Source:** `https://jlcsearch.tscircuit.com` (nightly stock snapshot); JLCPCB

## RULE SRC-104 — The LCSC number is not the MPN, and neither is the description
- **Confidence:** MANDATORY
- **Applies to:** BOM
- **Check:** The BOM carries both: the LCSC number (for the assembler) and the exact MPN (for the
  datasheet and for alternates). The `description` field is a scraped, space-separated parameter
  dump — useful for filtering, not authoritative for anything.
- **Fix:** Cross-check the MPN against the datasheet title page (DAT-101) and against the package you
  placed in the footprint.
- **Why:** Descriptions are machine-generated and occasionally wrong or incomplete; the MPN is what
  the assembler actually loads.
- **Source:** `https://jlcsearch.tscircuit.com` (field semantics); vendor datasheets

## RULE SRC-105 — Get the datasheet from the LCSC product page, and verify it is the right one
- **Confidence:** STRONG
- **Applies to:** schematic, BOM
- **Check:** The LCSC product page links a PDF on `datasheet.lcsc.com`. Fetch it and confirm the first
  page names your MPN, package, and temperature grade.
- **Fix:** If the linked document is for a different variant or a sibling part, get the correct one
  from the manufacturer's site by MPN. Record which document you used.
- **Why:** Distributor datasheet links are frequently attached at the *family* level and can point at
  a different part in the series (a module's page linking the chip's datasheet, or a -3.3 variant
  linking the -5.0 document). This is a real, observed failure — see the ESP32 example below.
- **Source:** LCSC product pages; vendor datasheets

## RULE SRC-106 — Prefer parts that are second-sourced or have a known alternate
- **Confidence:** HEURISTIC
- **Applies to:** BOM, Class B and above
- **Check:** For every part that is single-source, note an alternate MPN with the same footprint and
  function, and check that the alternate is also in stock.
- **Fix:** Add the alternate to the BOM notes; for pin-compatible alternates, verify the pinout
  matches (they often do not, despite the claim).
- **Why:** A single-source part that goes on allocation stops the line; the alternate costs nothing
  to record at design time and a lot to find during a shortage.
- **Source:** engineering practice

---

## API reference (verified)

Base: `https://jlcsearch.tscircuit.com`. No authentication. `GET`, JSON responses.

### Search — the general entry point

```bash
curl 'https://jlcsearch.tscircuit.com/api/search?q=NE555&limit=5'
curl 'https://jlcsearch.tscircuit.com/api/search?q=C7593'            # LCSC number, C prefix optional
curl 'https://jlcsearch.tscircuit.com/api/search?q=NE555&package=SOIC-8'
```

Response shape:

```json
{"components": [
  {"lcsc": 7593, "mfr": "NE555DR", "package": "SOIC-8",
   "is_basic": false, "is_preferred": true,
   "description": "0℃~+70℃ 10mA 4.5V~16V SOIC-8 555 Timers / Counters ROHS",
   "stock": 197287, "price": 0.1263}
]}
```

| Parameter | Behavior |
|---|---|
| `q` | MPN, LCSC number, or free text. Empty `q` returns the catalogue head. |
| `limit` | Page size. Default 100; 500 accepted. |
| `package` | Exact package string, e.g. `SOIC-8`, `0402`. |
| `offset` | **Not supported** — verified to return the same page. Paginate by narrowing the query. |

`stock` may be `null` with a `stock_checked_at` timestamp when the part was not in the latest sync.

### Typed category lists — better for parameterised selection

Each category has a derived table with numeric filters, which is what you want for "a 10 kΩ 0402
resistor" rather than free-text search.

```bash
curl 'https://jlcsearch.tscircuit.com/resistors/list.json?resistance=10000&package=0402'
curl 'https://jlcsearch.tscircuit.com/capacitors/list.json?capacitance=100e-9&package=0402'
curl 'https://jlcsearch.tscircuit.com/microcontrollers/list.json?has_usb=true&flash_size_bytes=262144'
```

- Filters take **SI numeric values**: `resistance=10000` (Ω), `capacitance=100e-9` (F). Passing
  `10k` or `100nF` silently matches the wrong thing or nothing.
- The response key is the table name (`resistors`, `capacitors`, `microcontrollers`, …).
- `limit` is ignored on these endpoints (100 rows returned).
- Available categories are listed on the site (`/categories/list`); examples: resistors, capacitors,
  resistor_arrays, potentiometers, inductors, diodes, leds, mosfets, bjt_transistors, ldos,
  voltage_regulators, boost_converters, buck_boost_converters, led_drivers, microcontrollers,
  arm_processors, risc_v_processors, fpgas, adcs, dacs, opamps, analog_switches, io_expanders,
  gyroscopes, accelerometers, gas_sensors, ethernet_controllers, wifi_modules, ble_modules,
  drams, psrams, usb_c_connectors, headers, jst_connectors, fpc_connectors, relays, fuses,
  stepper_motor_drivers, lcd_display, oled_display, buzzers, microphones.

### Symbol / footprint data

```bash
curl 'https://jlcsearch.tscircuit.com/api/easyeda_components/C7593'
curl 'https://jlcsearch.tscircuit.com/api/footprinter_strings/C7593'
```

- `easyeda_components` returns the EasyEDA component JSON (`easyeda_json.dataStr.head.c_para` holds
  `Manufacturer Part`, `Supplier Part`, `JLCPCB Part Class`, `Value`). Useful for pin mapping and
  for confirming the manufacturer part number without leaving the API.
- `footprinter_strings` returns a tscircuit footprint descriptor, e.g.
  `soic8_pillpads_w7mm_pw0.59mm_pl1.8mm_pin1location(leftside,bottom)`. `200` with a null string
  means processed without a good match; `404` means not processed yet.

### Datasheet retrieval

The search response does **not** include a datasheet URL. Get it from the LCSC product page:

```bash
curl -s -A 'Mozilla/5.0' 'https://www.lcsc.com/product-detail/C7593.html' \
  | grep -oE 'https://datasheet\.lcsc\.com/datasheet/pdf/[a-f0-9]+\.pdf\?productCode=C7593'
```

The result is a real PDF:

```
https://datasheet.lcsc.com/datasheet/pdf/351bc9dfa58444c8ac1abb0fb5d36ad8.pdf?productCode=C7593
```

Notes:
- `https://www.lcsc.com/datasheet/C7593.pdf` is an SPA route and returns HTML, not a PDF.
- The JLCPCB part page (`https://jlcpcb.com/partdetail/<MPN>/C<lcsc>`) also embeds a
  `smtDataManualFile` PDF link, but that URL is signed and returns `403` when fetched out of session.
- Always apply DAT-101 and SRC-105 to whatever you download.

---

## Worked example — select and document a 3.3 V LDO

1. **Search.** `q=AMS1117-3.3&limit=5` → `C6068481`, SOT-223, stock 109 088, $0.063, extended.
2. **Check the spec you actually need.** Drop-out at 1 A, quiescent current, thermal resistance in
   SOT-223, and minimum load. AMS1117 has ~1.3 V drop-out — acceptable from 5 V, not from 3.7 V.
3. **Fetch the datasheet** via the product page and confirm the first page says `AMS1117-3.3`,
   SOT-223, and gives min/max drop-out (DAT-101, DAT-102).
4. **Check the reference circuit** (DAT-106): the datasheet's 10 µF output capacitor and the
   requirement that it be a tantalum or low-ESR type. An MLCC may need a series resistor for
   stability — this is exactly the kind of note that is in the datasheet and not in the family page.
5. **Thermal check** (THM-101): 1.3 V × 1 A = 1.3 W in SOT-223 → `Tj` far above limit without
   copper. Record the required copper area or reduce the current.
6. **Record** the MPN, LCSC number, datasheet revision, and the stock check date in the BOM.

---

## Conflict notes

- **Distributor stock vs the fab's stock.** JLCPCB's assembly stock is not LCSC's retail stock and not
  the manufacturer's allocation. Check the stock for the service you are actually ordering from.
- **API data vs the datasheet.** When the API `description` and the datasheet disagree, the datasheet
  wins. The description is scraped and space-separated; it drops parameters and sometimes attaches a
  neighbour's values.
- **Basic vs cheapest.** The cheapest extended part can be more expensive in total than a Basic part
  once the per-part-type fee is counted. Compare landed cost, not unit price.
- **"Pin compatible"** claims from alternates are frequently wrong on the exposed pad, the pin 1
  orientation, or a NC pin that is internally connected. Verify against both datasheets (SRC-106).

## Related

`references/design-classes-and-budgets.md` (ARC-110 risk register, ARC-102 artifacts) ·
`calculators/lcsc-part-lookup.md` · `checklists/schematic-review.md` ·
`checklists/pre-fab-review.md` · `references/dfm-and-fab-rules.md` (DFM-101)
