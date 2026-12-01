# Global Markets Monitor

A daily briefing site that answers "how is the X market doing?" for the **US, UK, Europe, Japan, China & Hong Kong, India, South Korea and Emerging Markets**.

Each region page shows:

1. **The 30-second answer**: a ready-to-say summary plus the headline index, monthly and YTD change, policy rate, 10Y government bond yield and cycle phase.
2. **Market performance**: the main indices, what each represents, how to read it, and why it moved.
3. **Macroeconomics**: GDP growth, CPI inflation and unemployment.
4. **Targets vs actual**: inflation target, unemployment benchmark, policy rate vs the estimated neutral rate, GDP target, with an interpretation of each.
5. **Monetary policy & bond yields**: central bank, rate, last and next move, stance, and the UK equivalent.
6. **Economic cycle**: where the region sits (Recovery → Expansion → Slowdown → Contraction) and which sectors tend to benefit.
7. **Sectors**: news and an outperforming / underperforming / in-line status.
8. **Structural characteristics**, things to monitor, and sources.

There is also an **Overview** (all regions side by side), a **Targets vs actual** scorecard, a **Currencies** page (strongest → weakest board, who sets each currency, the authorities' outlook, each currency vs the dollar, and how to read a move), and a **Playbook & glossary** (cycle, central-bank responses, rates → equities, US ↔ UK terms).

## How it's built

| Path | What it is |
|---|---|
| `site/index.html` | The whole page (HTML, CSS, JS). It renders everything from the data file. |
| `site/data/markets.json` | All content and numbers. **This is the only file the daily refresh changes.** |
| `.github/workflows/deploy.yml` | Validates `markets.json` and publishes `site/` to GitHub Pages on every push. |

## How the data stays current

Market narrative (why markets moved, sector news, central-bank expectations) has no free structured feed, so a **Claude scheduled task** researches the latest closes, data releases and news every weekday morning (06:41 London), rewrites `site/data/markets.json`, and pushes it. The push triggers the deploy. An open browser tab re-checks for new data every 30 minutes.

To edit by hand, change `site/data/markets.json` and push. The deploy job refuses a file with missing sections.

## One-time setup

Settings → Pages → Build and deployment → Source: **GitHub Actions**. After that, every push to `main` redeploys.

Figures come from public sources linked on each page. Cycle phases and sector statuses are editorial assessments. Not investment advice.
