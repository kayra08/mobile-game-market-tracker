# Mobile Game Market Tracker

An automated research pipeline that tracks the **single-player mobile game market** in two markets — **Global (US-weighted)** and **Turkey** — to find game-development opportunities based on real demand.

It answers three questions, always for single-player games:

1. **Releases:** Which genres dominate the games that are being released and charting?
2. **Social:** Which genres do players talk about and engage with most on social platforms (Reddit and X first, then YouTube, TikTok, Twitch, Instagram)?
3. **Ads & downloads:** Among advertised games, which genres convert ad spend into downloads best (ad volume, IPM, CPI, retention)?

Competitive multiplayer games (MOBA, battle royale, multiplayer shooters, 4X/alliance strategy, PvP card games, MMOs) are out of scope and are only counted for context.

Only free, public sources are used — no paid market-intelligence subscriptions.

## How it works

The pipeline runs on Claude as a set of scheduled tasks:

| Task | Schedule (Europe/Istanbul) | What it does |
|---|---|---|
| Daily data collection | Every day 08:43 | Collects store charts, social signals, ad and download data; appends rows to the data sheet |
| Interim reports | Dec 19, 21 and 23, 10:17 | Analyses the collected data and writes a full report |
| Weekly report | Every Monday 10:17 | Same analysis on a weekly cadence |
| Desktop Excel sync | 11:13, 16:13, 21:13 | Keeps a local `.xlsx` copy of the data sheet up to date |

Every row is tagged with its **data type** so measured numbers are never confused with third-party estimates:

- `Measured` — counted or read directly from a public page (chart positions, ad counts, view counts)
- `Estimate` — third-party estimates (AppMagic, Sensor Tower, AppsFlyer, Adjust, SocialPeta …)
- `Commentary` — analyst opinion

Every game is also classified by **game mode**: `Single-player`, `Hybrid` (played solo but with a strong social/competitive layer, e.g. MONOPOLY GO!) or `Multiplayer`.

## Repository layout

```
data/
  market_data.csv        All collected data points (one metric per row)
  sources_tr.csv         Starting list of public sources (Turkish)
reports/
  2026-12-19-report-tr.md  Full interim report (Turkish)
skill/
  SKILL.md               The Claude skill that defines the method
automation/
  daily-collection.md    Instructions for the daily collection task
  report.md              Instructions for the report tasks
  desktop-sync.md        Instructions for the local Excel sync task
```

### `data/market_data.csv` columns

| Column | Meaning |
|---|---|
| `date` | Collection date (YYYY-MM-DD) |
| `market` | `Global` or `Turkey` |
| `genre`, `subgenre` | Fixed genre taxonomy (see `skill/SKILL.md`) |
| `game`, `publisher` | Filled for game-level rows |
| `platform_source` | Where the number comes from (e.g. Google Play US, Reddit, AppsFlyer Q3 2026) |
| `metric`, `value`, `unit` | The data point itself (metric names are in Turkish) |
| `data_type` | `Measured`, `Estimate` or `Commentary` |
| `source_url` | Link to the source |
| `note_tr` | Collector's note (Turkish) |
| `game_mode` | `Single-player`, `Hybrid` or `Multiplayer` |

The first commit holds data for **2026-12-17 and 2026-12-18**; later days are added as the pipeline runs.

Game-mode values for **2026-12-17** were classified after collection, partly from genre alone, so treat them as approximate.

## Findings so far

### 2026-12-19 interim report (Dec 17–19, 3 days of data)

- **Global:** 80–89% of free-chart games are single-player; ~60% of those are puzzle (sort, tidy/organize, mahjong, block). On grossing charts puzzle holds 65–76% of single-player titles (match-3, merge-2).
- **Turkey:** 69–77% of free-chart games are single-player, but only 27–30% of grossing-chart games — revenue sits in multiplayer (okey, 4X, football). Locally themed job/life simulators (e.g. *Hırt Simulator*, #1 for three days) have no Global equivalent.
- **Ads:** Puzzle accounts for ~86% of tracked ads on Google Play US. Estimated US Android CPI: hypercasual $1.55, simulation $2.50, puzzle $4.81, match-3 $10.71. Racing has the best IPM (16.2 vs 8.62 average). All third-party estimates.
- **Social:** Reddit data could not be collected yet and X data is a very small sample, so the social picture is still weak.
- **Opportunities (confidence):** 1) Turkey-specific local job/life simulator (medium) · 2) Tidy-room / hidden-object puzzle (medium) · 3) Physics/smash hybridcasual puzzle (medium-low) · 4) Premium / ad-free single-player (low) · 5) Single-player racing (low).

Overall confidence: **medium-low** — only three days of data, no Reddit data, very limited X data, and genre/mode classification is partly estimated.

## Limitations

- A few days of data are a snapshot, not a trend; at least 2–4 weeks are needed for reliable comparisons.
- Download, revenue, CPI and IPM figures are third-party estimates.
- Some sites (notably Reddit and X) are hard to reach without signing in, so social coverage may be incomplete.
- Reports and collector notes are written in Turkish.

## Data sources

Google Play and App Store charts (via AppBrain, Appfigures, Applyra), AppMagic and Sensor Tower public pages, SocialPeta, Google Ads Transparency Center, Meta Ad Library, AppsFlyer, Adjust, PocketGamer.biz, MobileGamer.biz, Esports Charts, Twitch, YouTube, Reddit, X and Turkish industry news (Webrazzi). Each data row links to its exact source.
