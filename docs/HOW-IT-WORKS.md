# How Menu Move works

This doc covers every step of the pipeline, every check and its threshold, and the reasoning behind them. All logic lives in the `<script>` at the bottom of `index.html`.

## Pipeline

```
parseCSV → autoMap → compute()
                       ├─ normalise rows (+ apply reviewer overrides)
                       ├─ category medians (price, duration)
                       ├─ per-row rule checks
                       ├─ duplicate + near-duplicate checks
                       ├─ merge agent (LLM) issues
                       └─ row status = worst open issue
           → render (steps, mapping, queue, gate, table)
```

`compute()` is a pure function of the input data, the column mapping and the reviewer's decisions. It re-runs from scratch on every change, so the UI can never drift out of sync with the data. Reviewer actions are stored as:

- **overrides:** `{rowId: {price | dur | name | cat | removed}}`, the corrected values
- **decisions:** `{"rowId:checkCode": "accepted" | "kept" | "edited"}`, which hide that issue from then on

Undo keeps a stack of snapshots of both maps.

## 1. CSV parsing

- Detects the delimiter (tab or comma) from the header row
- Handles quoted fields, escaped quotes (`""`) and CRLF line endings
- Drops fully blank lines

## 2. Column mapping

Each header is normalised to lowercase letters only (`"Time (min)"` → `timemin`) and matched against a synonym list per field:

| Field | Synonyms (normalised) |
|---|---|
| Service name | `itemname, servicename, servicetitle, service, name, item, title, menuitem` |
| Variant | `variationname, variation, variant, option, level` |
| Category | `category, servicecategory, servicegroup, group, department, menusection` |
| Price | `price, amount, cost, baseprice, serviceprice, retailprice` |
| Duration | `duration, durationmins, durationmin, timemin, time, length, minutes, mins` |

The matching runs in two passes:
1. **Exact pass:** a header that equals a synonym is labelled *Matched*.
2. **Partial pass:** for fields still unmatched, a header that contains a synonym of 4+ characters is labelled *Guessed*.

Each header is used at most once. A reviewer can override any mapping, which resets the review so stale decisions don't carry over.

## 3. Normalisation

**Name:** whitespace is collapsed. A variant is appended (`Women's Haircut – Long Hair`) unless it's `Regular`, `Standard` or `Default`.

**Price:**

| Input | Parsed |
|---|---|
| `$65.00`, `65` | 65, fixed |
| `65-95`, `$65 – $95`, `65 to 95` | 65 (max 95), range |
| `From $150`, `starting 150`, `150+` | 150, from |
| `free`, `comp`, `complimentary` | 0 |
| blank / no number | missing |

**Duration** (in minutes):

| Input | Parsed |
|---|---|
| `90 min`, `90` | 90 |
| `1h`, `1 hr`, `1.5 hours` | 60, 60, 90 |
| `2h 30m`, `1h30` | 150, 90 |
| `1:30` | 90 |
| `2` (no unit) | 2, marked *unitless* (see checks) |

**Category inference** (only when the export has none), first match wins:

| Keywords in the name | Category |
|---|---|
| wax | Waxing |
| brow, lash | Brows & Lashes |
| facial, peel, dermapl, hydra, skin | Skin |
| mani, pedi, nail, acrylic | Nails |
| massage | Massage |
| fade, beard, shave, barber | Barbering |
| balayage, highlight, color/colour, ombre, gloss, toner, root | Color |
| keratin, blowout, treatment, olaplex | Treatments |
| cut, style, blow, updo, trim, braid | Hair |
| *(none)* | Other |

Order matters: *Brazilian Wax* → Waxing, but *Brazilian Blowout* → Treatments.

## 4. Reference values

Computed over services that haven't been removed:

- **Category price median:** prices > $0 and < $1,000 in that category
- **Global price median:** the same across all categories (fallback: $50)
- **Category duration median:** durations of 5–480 min with a unit, when there are at least 2 in the category (fallback: 60 min)

## 5. Rule checks

Severity:
- **Must fix (block):** publishing would show the owner something clearly wrong
- **Check (review):** possibly wrong; a person must confirm
- **Auto-cleaned (info):** fixed or interpreted automatically; no action needed

| Code | Check | Severity | Suggested fix |
|---|---|---|---|
| `name` | No service name | Must fix | Edit |
| `pmiss` | No readable price | Must fix | Edit |
| `free` | Price is $0 | Check | Confirm or edit |
| `pmag` | Magnitude slip (see below), with a plausible correction | Must fix | Set to corrected price |
| `pout` | Price outlier with no plausible correction | Must fix if ≥ $1,000, else Check | Edit |
| `range` / `from` | Variable price | Auto-cleaned | Shown as "from $X" |
| `dmiss` | No duration | Check | Category median duration |
| `dhrs` | Unitless duration ≤ 8 (probably hours) | Must fix | × 60 |
| `dlong` | Duration > 480 min | Must fix | ÷ 10, if the result is 10–480 |
| `dshort` | Duration < 5 min | Must fix | Edit |
| `cat` | Category was inferred | Auto-cleaned | — |
| `dup` | Duplicate name, same price and duration | Check | Remove duplicate |
| `dupx` | Duplicate name, different price or duration | Must fix | Remove this copy / keep both |
| `near` | Name similarity ≥ 0.85 (likely typo) | Check | Remove as duplicate / keep both |

### Price magnitude slips

A price is suspicious if:
- it's **≥ $1,000**, or
- its category has **at least 3 priced services** and the price is **more than 3.5× or less than 1/3.5** of the category median.

The 3-service minimum matters. A category like Waxing with only two services (e.g. $18 brow wax and $65 Brazilian wax) has no reliable "normal" price, so a cheap service there isn't flagged.

For a suspicious price, the candidates **÷100, ÷10 and ×10** are tried. A candidate is plausible if it falls between **0.3× and 4×** the reference median and between $5 and $1,000. The candidate closest to the median (by log ratio) becomes the suggested fix. Examples:

| Service | Price | Reference median | Suggestion |
|---|---|---|---|
| Balayage | $18 | Color ≈ $85 | $180 (×10) |
| Gel Manicure | 4500 | Nails ≈ $55 | $45 (÷100) |
| Hydrafacial | 1990 | Skin ≈ $108 | $199 (÷10) |

### Duplicates

Names are compared on a normalised key: lowercase, apostrophes removed, `&` → `and`, punctuation stripped, `hair cut` → `haircut`, `womens` → `women`, `mens` → `men`. So `Women's Haircut`, `Womens Hair Cut` and `WOMENS HAIRCUT` all match.

Near-duplicates use Levenshtein similarity (`1 − distance / longer length`) of at least 0.85, on keys of 6+ characters. That catches `Brow Laminaton` vs `Brow Lamination` without matching `Women's Haircut` to `Women's Haircut – Long Hair` (similarity 0.6).

Checks interact. In the Square sample, `Gel Manicure 4500` and `Gel manicure $45` start as a **two-price conflict**. Once the reviewer accepts the ÷100 fix, they become a **same-price duplicate** that can be removed in one click.

## 6. Agent review (LLM)

Triggered by the reviewer, never automatically. The agent receives:

- every live service: `id, name, category, price, price_type, duration_min`
- every issue the rules already flagged, so it doesn't repeat them
- the allowed category list
- instructions to look for judgment errors: variant pricing that makes no sense, durations wrong for the service type, misspellings, wrong categories, $0 services that probably aren't free, and prices far outside typical US salon ranges

It must return JSON only:

```json
{
  "summary": "two short sentences for the reviewer",
  "issues": [
    {"id": 2, "severity": "review", "field": "price",
     "message": "Long Hair variant ($55) is cheaper than the standard women's cut ($65).",
     "suggested": 75}
  ]
}
```

The response is validated before use. Unknown IDs are dropped. At most 10 issues are kept. Severity is limited to block/review. A suggested price or duration must be a number between 0 and 5,000. A suggested category must be in the allowed list. A suggested name is trimmed to 80 characters. Agent issues appear in the same queue as rule issues, labelled **Agent**, with the same accept/keep/edit controls.

If the call fails or is rate-limited, the page says so, and the rule-based results are unaffected.

### Swapping the LLM provider

The only provider-specific code is `runAgent()`:

```js
out = await sampleFn.json(prompt, { modelTier: 'default' });
```

To run it outside the Claude artifact runtime, replace that line with a call to your own backend, which then calls the model API. Don't put an API key in client-side code. For example:

```js
const res = await fetch('/api/review-menu', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ prompt })
});
out = await res.json();
```

Then make sure `sampleFn` is set (e.g. `sampleFn = { json: ... }`) so the button shows.

## 7. Go-live gate

- **Row status** is the worst open issue on that row: Must fix, then Check, then Ready.
- **Gate:** *Ready to go live* only when there are zero open Must fix and Check items.
- **Time estimate:**
  - manual = services × 1.5 min
  - with agent = services × 0.1 min + flagged services × 0.5 min

  These are assumptions, shown on the page.

## Known limitations

- The service menu only. Clients, appointment history, staff and add-on links aren't migrated.
- Category inference is keyword-based. Unusual names fall into *Other* and get a review flag.
- Price thresholds assume US salon pricing in USD.
- Reviewer decisions live in page memory and are lost on reload. Export the JSON or report before closing.
