# Daily data collection

**Schedule:** every day at 08:43 (Europe/Istanbul) · **Runs in:** the cloud

Each run starts fresh, so the task carries the full method (see `../skill/SKILL.md`). In short:

1. Read the data sheet, check whether today's rows already exist, and only append new rows below the last filled row.
2. **Charts:** Google Play and App Store, US and Turkey — top free, top grossing and new/rising. Classify every game by game mode and record, per chart: the number of single-player games, the single-player count per genre, and the multiplayer count (context only). Record newly released or newly charting single-player games one by one (rank, estimated installs).
3. **Reddit (priority):** top single-player mobile game posts of the last 24 hours by genre, with upvotes and comments. Fallbacks: old.reddit.com → cloud browser → `site:reddit.com` web search.
4. **X (priority):** searches for single-player game and genre names, "offline game", and Turkish terms. Fallbacks: signed-out browser → web search; rows are marked as a sample.
5. **YouTube, TikTok, Twitch, Instagram:** trending single-player content and view counts (sample).
6. **Ads and downloads:** active ad counts from Meta Ad Library and Google Ads Transparency Center (Measured); genre-level downloads, IPM, CPI, retention from industry reports (Estimate).
7. **Turkey:** local sources (Webrazzi, Turkish gaming news, studio announcements), especially Turkish-made single-player games.

**Rules:** never invent numbers, link every row to its source, never add engagement across platforms, aim for 60–150 meaningful rows a day with at least 80% about single-player games. No sign-ins, posts, messages or form submissions.

The run ends with a short summary: rows added, whether Reddit and X data was reachable (and why not), and anything notable.
