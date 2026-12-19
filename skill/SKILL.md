---
name: mobile-game-market-tracker
description: Tracks the single-player mobile game market by genre (new releases, social buzz, ad and download trends) for Turkey and Global, focused on game-development opportunities.
---

# Mobile game market tracker

Goal: demand-driven market analysis for game development. **Focus: single-player games.** Competitive multiplayer games such as PUBG Mobile or Mobile Legends are not the subject of the research; they are only mentioned for context (their share of the charts). Results must not be superficial: every finding rests on data, a source and a confidence level. The working language of the original setup is Turkish.

## Scope

- **Markets:** Global (US-weighted; Japan, Korea and Europe when relevant) and Turkey. Show both separately in every finding and highlight the difference.
- **Questions (all for single-player games):**
  1. Which genres dominate the single-player games being released? (new releases, top charts, risers)
  2. Which single-player genres are talked about and engaged with most on social platforms?
  3. Among advertised single-player games, which genres have the best download rates?

## Game mode

Classify every game and record it in the `game mode` column:

- **Single-player:** The core loop is played alone; no real-time PvP or alliance warfare. Leaderboards and asynchronous events are fine. Puzzle, hypercasual, hybridcasual, arcade, idle, simulation/tycoon, story, word, solitaire, single-player RPG/roguelike, single-player racing.
- **Hybrid:** Played alone, but a social/competitive layer is a major part of revenue (MONOPOLY GO!, Coin Master, etc.). Report separately and explain why in the note.
- **Multiplayer:** MOBA, battle royale, multiplayer shooters, 4X/alliance strategy, PvP card games, MMOs, Roblox, online okey/backgammon. Out of scope; only count how many appear in the charts, for context.
- **Social platform priority:** Reddit and X first, then YouTube, TikTok, Twitch, Instagram, Discord.
- **No paid tools.** Public sources only. Do not sign in anywhere or create accounts.

## Data sheet

During continuous tracking, data accumulates in a Claude Sheet with three tabs:

- `Data` columns: date, market (Global / Turkey), genre, subgenre, game, publisher, platform / source, metric, value, unit, data type (Measured / Estimate / Commentary), source URL, note, game mode (Single-player / Hybrid / Multiplayer).
- `Reports`: a summary row for every report plus a link to the full report document.
- `Sources`: the starting list of sources.
- Rows are only ever appended below the last filled row; existing rows are never overwritten.

## Genre taxonomy (always use this list)

Hypercasual, Hybridcasual, Puzzle (match-3, merge, sort, block, mahjong, other), Arcade, Idle / Incremental, Simulation (tycoon, life, job, other), Strategy (tower defense, other), RPG (roguelike, gacha PvE, idle RPG, action RPG), Action, Sports, Racing, Casino / Social casino, Card / Board (incl. solitaire), Word / Trivia, Lifestyle / Story, Sandbox / Creative, Other.

If a game's genre is unclear, go by its gameplay loop rather than its store category, and say so in the note.

## Data collection steps

1. **Releases and charts:** Free, top-grossing and new/rising charts on Google Play and the App Store for the US and Turkey (public chart sites, the free pages of AppMagic and Sensor Tower, the stores themselves). Count genres in the top 50; flag games released or newly charting in the last 7 days.
2. **Social:**
   - Reddit (priority): r/AndroidGaming, r/iosgaming, r/MobileGaming, r/incremental_games, r/roguelikes, r/puzzles, r/IndieGaming, r/gamedev and subreddits of single-player games. Count the top single-player posts of the last 24 hours by genre; record upvotes and comments. If unreachable, try old.reddit.com, then a browser, then a `site:reddit.com` search.
   - X (priority): single-player game names, genre names, "offline game" and Turkish searches ("mobil oyun", "internetsiz oyun"). Record whatever engagement counts are reachable; if X can't be reached directly, try a signed-out browser, then web search, and mark the rows as a sample.
   - YouTube, TikTok, Twitch, Instagram: trending videos, streams and view counts; mark as a sample.
3. **Ads and downloads:** How actively games advertise in Meta Ad Library and Google Ads Transparency Center; genre-level downloads, IPM, CPI and conversion from industry reports (AppMagic, Sensor Tower, GameRefinery, Liftoff, AppsFlyer, Adjust, Unity). These are mostly **Estimates**; label them so.
4. **Industry news:** PocketGamer.biz, MobileGamer.biz, Deconstructor of Fun, GamesIndustry.biz and local Turkish gaming news sites.

## Rules

- Never invent numbers. Leave missing data empty and note which source was unreachable.
- Add a source URL to every row and pick the data type correctly: a number you counted or read on a page = Measured; a third-party estimate = Estimate; analyst opinion = Commentary.
- Never add engagement across platforms; compute genre shares per platform.
- Don't write the same data twice on the same day: check that day's rows first.
- Don't post, send messages, fill in forms or create accounts.

## Report

Each report is written as a document and a summary row with its link is added to the `Reports` tab. Sections:

1. **Summary:** The 3–5 most important findings, one sentence each, with a confidence level.
2. **Dominant genres in releases:** Global and Turkey; share, change, standout games.
3. **Genres people talk about:** Volume and engagement shares per platform, Reddit and X first; why they are being discussed (update, launch, controversy).
4. **Ads and downloads:** Which genres advertise most and which get the best downloads per ad (IPM / CPI estimates); state that these are estimates.
5. **Turkey difference:** Genres that diverge from Global, and why.
6. **Change:** What changed since the previous report.
7. **Game-development opportunities:** Single-player genres and subgenres with high demand and relatively low competition that a small/medium team could build; revenue model (ads, in-app purchases, premium); risks; concrete idea directions.
8. **Data limits:** What is missing, what is estimated, how many days of data the report rests on.

Don't draw firm trends from a few days of data; state a confidence level (high / medium / low) for every finding.
