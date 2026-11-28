# Calculator — LCSC part lookup via jlcsearch

**Purpose:** resolve an MPN or LCSC number to a verified part record, and fetch its datasheet. This is
the runnable form of `RULE SRC-101..105`.

**Source:** `https://jlcsearch.tscircuit.com` (unofficial, community-run index of JLCPCB stock).
Verified against the live API.

**Inputs**

| name | meaning | unit |
|---|---|---|
| `query` | MPN, LCSC number (with or without `C`), or free text | — |
| `package` | optional exact package filter, e.g. `SOIC-8` | — |
| `limit` | page size (default 10, max 500) | — |
| `fetch_datasheet` | also resolve and download the datasheet PDF | bool |

**Outputs:** per part: `lcsc`, `mfr`, `package`, `stock`, `price`, `is_basic`, `is_preferred`,
`stock_checked_at`; plus `datasheet_url` and `datasheet_is_pdf` when requested.

**Assumptions:** network access to `jlcsearch.tscircuit.com` and `www.lcsc.com`. The service is
best-effort; stock is refreshed nightly (SRC-103).

**Python**

```python
import json, re, sys, urllib.parse, urllib.request

UA = {"User-Agent": "Mozilla/5.0"}


def _get(url, timeout=30):
    req = urllib.request.Request(url, headers=UA)
    with urllib.request.urlopen(req, timeout=timeout) as r:
        return r.read()


def search(query, limit=10, package=None):
    """Search by MPN, LCSC number, or free text. Returns a list of part dicts."""
    url = ("https://jlcsearch.tscircuit.com/api/search"
           f"?q={urllib.parse.quote(str(query))}&limit={limit}")
    if package:
        url += f"&package={urllib.parse.quote(package)}"
    return json.loads(_get(url)).get("components", [])


def category(table, **filters):
    """Typed list query. Filters take SI numeric values (ohms, farads).

    Example: category('resistors', resistance=10000, package='0402')
    """
    qs = urllib.parse.urlencode({k: v for k, v in filters.items() if v is not None})
    data = json.loads(_get(f"https://jlcsearch.tscircuit.com/{table}/list.json?{qs}"))
    return data.get(table, [])


def datasheet_url(lcsc):
    """Resolve the datasheet PDF for an LCSC number from the product page."""
    c = str(lcsc).lstrip("C")
    html = _get(f"https://www.lcsc.com/product-detail/C{c}.html").decode("utf-8", "replace")
    m = re.search(r"https://datasheet\.lcsc\.com/datasheet/pdf/[a-f0-9]+\.pdf\?productCode=C" + c, html)
    return m.group(0) if m else None


def lookup(query, package=None, limit=5, fetch_datasheet=False):
    out = []
    for part in search(query, limit=limit, package=package):
        row = {k: part.get(k) for k in
               ("lcsc", "mfr", "package", "stock", "price", "is_basic", "is_preferred")}
        if fetch_datasheet:
            try:
                url = datasheet_url(part["lcsc"])
                row["datasheet_url"] = url
                if url:
                    row["datasheet_is_pdf"] = _get(url)[:5] == b"%PDF-"
            except Exception as e:                      # network / 404 — not fatal
                row["datasheet_url"] = None
                row["datasheet_error"] = str(e)[:80]
        out.append(row)
    return out


if __name__ == "__main__":
    q = sys.argv[1] if len(sys.argv) > 1 else "NE555"
    for r in lookup(q, limit=5, fetch_datasheet=True):
        tier = "basic" if r["is_basic"] else ("preferred" if r["is_preferred"] else "extended")
        print(f"C{r['lcsc']:<9} {r['mfr']:<22} {r['package']:<14} "
              f"stock={str(r['stock']):<9} ${r['price']}  {tier}")
        if r.get("datasheet_url"):
            print(f"{'':11}datasheet: {r['datasheet_url']}  pdf={r.get('datasheet_is_pdf')}")
```

**Worked example:** `python3 lcsc_part_lookup.py NE555`

```
C7593      NE555DR                SOIC-8         stock=197287    $0.1263  preferred
           datasheet: https://datasheet.lcsc.com/datasheet/pdf/351bc9dfa58444c8ac1abb0fb5d36ad8.pdf?productCode=C7593  pdf=True
C18723595  NE555DTR(XBLW)         SOP-8          stock=186984    $0.0382  extended
C695838    NE555DR                SOP-8          stock=101897    $0.0654  extended
```

Parameterised selection instead of free text:

```python
# a 10 kΩ 0402 resistor
for r in category("resistors", resistance=10000, package="0402")[:5]:
    print(r["lcsc"], r["mfr"], r["tolerance_fraction"], r["is_basic"])

# a 100 nF 0402 capacitor — note SI farads, not "100nF"
for r in category("capacitors", capacitance=100e-9, package="0402")[:5]:
    print(r["lcsc"], r["mfr"], r["voltage_rating"], r["temperature_coefficient"])

# an MCU with USB and >=256 KB flash
for r in category("microcontrollers", has_usb=True, flash_size_bytes=262144)[:5]:
    print(r["lcsc"], r["mfr"], r["flash_size_bytes"], r["supply_voltage_min"])
```

**Sanity check:** a real part returns 1–20 rows and a non-null `stock`. Zero rows means the query is
too narrow or the part is not in the JLCPCB catalogue — do not assume it exists. If `stock` is `null`,
read `stock_checked_at`: the part was not in the latest nightly sync and must be re-checked at order
time (SRC-103).

**Gotchas verified against the live API:**
- `offset` is not supported; paginate by narrowing the query.
- `limit` is honoured on `/api/search` but ignored on `<table>/list.json`.
- Filters need SI numbers: `resistance=10000`, `capacitance=100e-9`. `10k` and `100nF` do not work.
- `https://www.lcsc.com/datasheet/C7593.pdf` returns HTML (SPA route); use the
  `datasheet.lcsc.com/datasheet/pdf/...` link from the product page.
- Distributor datasheet links can point at the wrong variant — always confirm the MPN on page one
  (SRC-105).

**Related:** `references/part-selection-and-datasheets.md` · `checklists/pre-fab-review.md` ·
`checklists/schematic-review.md`
