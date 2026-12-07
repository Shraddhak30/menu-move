# Menu Move

**An agent that moves a salon's service menu from its old booking system into a new one, and checks every service before it goes live. A person approves every fix.**

![Menu Move: review queue and go-live gate](docs/screenshot.png)

## The problem

When a salon switches booking software, its service menu has to come along: every service, variant, price and duration, sometimes hundreds of them. Today an onboarding person usually retypes or cleans this by hand, line by line.

That's slow, and mistakes are costly. If the owner opens her new calendar on day one and sees balayage at $18, a manicure at $4,500 or a blowout that blocks 15 hours, she stops trusting the product before she has used it.

Exports from tools like Square and Vagaro are messy in predictable ways:

| What goes wrong | Example from a real-style export |
|---|---|
| Decimal slips | `Balayage, $18.00` (meant $180) |
| Prices in cents | `Gel Manicure, 4500` |
| Extra zero in duration | `Brazilian Blowout, 900 min` |
| Hours written as minutes | `Full Color, 2` |
| Missing durations | `Keratin Treatment, $250, (blank)` |
| Duplicates under different spellings | `Women's Haircut` / `Womens Hair Cut` |
| Same service, two prices | `Gel Manicure 4500` / `Gel manicure $45.00` |
| Typos | `Brow Laminaton` |
| $0 services | `Deep Conditioning, $0.00` |
| Missing categories | `Express Facial, (blank)` |

## What Menu Move does

```
 Old export (CSV)          Agent                         Person                  Zoca
 ───────────────     ──────────────────────      ───────────────────────     ──────────
 Square / Vagaro  →  1. Map columns          →   Review queue:            →  Clean menu
 / any CSV           2. Normalise services       accept fix / keep /         (JSON) +
                     3. Rule checks              edit / undo                 go-live
                     4. Agent review (LLM)       Go-live gate                report
```

1. **Import:** paste a CSV, upload a file, or load one of the sample exports.
2. **Map columns:** the old export's headers are matched to Zoca fields (name, variant, category, price, duration). Each match is labelled *Matched*, *Guessed* or *Missing*, and a person can override any of them.
3. **Normalise:** prices like `$65.00`, `65-95` and `From $150`, and durations like `1h 30m`, `1:30`, `90 min` and `2`, are parsed into one clean format. Missing categories are inferred from the service name.
4. **Rule checks:** deterministic checks flag anything that would show the owner a wrong price, a wrong duration or a duplicate. Every flag comes with a suggested fix where one can be inferred.
5. **Agent review (optional):** an LLM reads the cleaned menu like a salon manager would. It catches judgment errors that rules can't, such as a *Long Hair* variant priced below the standard cut, or a duration that's wrong for that type of service.
6. **Human approval:** every flag needs a decision: accept the fix, confirm it's correct as is, or edit it. Decisions can be undone.
7. **Go-live gate:** nothing is marked ready while any *Must fix* or *Check* item is open. The result is a clean import file plus a go-live report.

## Design principles

- **Agents do the work, people check it.** The agent never changes data on its own. Every change is a suggestion a person accepts.
- **Severity follows customer impact.** *Must fix* means the owner would see something clearly wrong. *Check* means a person should look. *Auto-cleaned* items need no action.
- **Rules first, LLM second.** Format errors are caught by deterministic rules, which are fast, free and explainable. The LLM only covers what needs judgment, and it's told what the rules already flagged so it doesn't repeat them.
- **Every flag explains itself.** Each card shows the service, the reason, the original raw row, and whether a rule or the agent raised it.
- **The work is measured.** The gate shows the team-time estimate (manual retyping vs. reviewing flags), so the cost of each migration is visible.

## Results on the sample data

| Sample | Services | Must fix | To check | Auto-cleaned |
|---|---|---|---|---|
| `samples/square-export.csv` | 28 | 4 | 4 | 1 |
| `samples/vagaro-export.csv` | 17 | 2 | 3 | 4 |

All planted errors in both samples are flagged, with no false positives on correctly priced services. On the Square sample, the time estimate drops from about 42 minutes of manual entry to about 7 minutes of review.

> The time estimate assumes 90 s to retype and check one service by hand, 30 s to review one flag, and 6 s to spot-check each service. These are assumptions, not measurements.

## Running it

It's a single, dependency-free HTML file.

```bash
git clone https://github.com/Shraddhak30/menu-move.git
cd menu-move
open index.html        # macOS. Or just double-click the file.
```

You can also enable **GitHub Pages** (Settings → Pages → deploy from `main`, root folder) to get a public URL.

**About the agent review step:** the LLM review uses the Claude artifact runtime (`claude.use("sample")`) and runs when the page is opened as a Claude artifact. Outside that environment (locally or on GitHub Pages) the button is hidden automatically and everything else works, because the rules engine needs no network or API key. Swapping in a direct API call is covered in [docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md#swapping-the-llm-provider).

## Using your own data

Export your services from your booking tool as CSV, with a header row. Then paste it or upload it. Commas and tabs are both supported, as are quoted fields. You need at least these columns, under any reasonable header names:

- Service name *(required)*
- Price *(required)*
- Duration *(required)*
- Category and Variant *(optional)*

## Output

**Copy Zoca import (JSON)** gives you:

```json
{
  "source_columns": ["Item Name", "Variation Name", "Category", "Price", "Duration"],
  "services": [
    {
      "name": "Balayage",
      "category": "Color",
      "price": 180,
      "price_display": "fixed",
      "duration_minutes": 180,
      "status": "ready"
    }
  ]
}
```

**Copy go-live report** gives a plain-text summary of counts, open items and the agent's notes, ready to paste into a ticket or a message to the salon owner.

## Repository layout

```
menu-move/
├── index.html            # the whole app: UI, parser, rules engine, agent call
├── samples/
│   ├── square-export.csv # Square-style export with planted errors
│   └── vagaro-export.csv # Vagaro-style export with planted errors
├── docs/
│   ├── HOW-IT-WORKS.md   # every check, threshold and design decision
│   └── screenshot.png
├── LICENSE
└── README.md
```

## Roadmap

- [ ] Clients and appointment history, not just the service menu
- [ ] Staff-level pricing (stylist levels) and add-on relationships
- [ ] Learning from reviewer decisions: when a fix is always accepted, auto-apply it
- [ ] Per-migration metrics logged over time: flags per 100 services, acceptance rate, minutes per migration
- [ ] Direct import into the target system's API instead of copy/paste

## Notes

The sample data is made up for this demo. Built with AI assistance (Claude).

## License

MIT. See [LICENSE](LICENSE).
