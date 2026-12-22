# nhl-recap
Rust-based program to get daily NHL recaps - highlighting scores, standout individual performances, goalie shutouts, and the best game to watch highlights for.

- **The Goal:** Type `nhl-recap` in the terminal and get an instant, newspaper-style digest of everything that happened around the league last night.
- **The Rust Focus:** Practice idiomatic Rust—specifically `serde` JSON deserialization, `enum` data modeling, iterator pipelines, error handling, and concurrent HTTP requests.

## Target CLI Experience

```text
\$ nhl-recap

🏒 NHL MORNING BRIEFING — Last Night's Slate (9 Games)
══════════════════════════════════════════════════════════════════════

🔥 GAME OF THE NIGHT
  COL 5 @ EDM 4 (OT)  |  Hype: 9.4/10
  ↳ 82 total shots • 3 lead changes • MacKinnon OT winner (2G, 2A)

🏆 AROUND THE LEAGUE
  FINAL     NYR  4 - 1  NJD    (Shesterkin: 34 SV, .971 SV%)
  FINAL/OT  COL  5 - 4  EDM    (McDavid: 1G, 2A | Makar: 3A)
  FINAL     TOR  2 - 5  BOS    (Pastrnak: Hat Trick 🎩)
  FINAL     FLA  4 - 0  TBL    (Bobrovsky: 29-save Shutout 🧱)

⭐ TOP PERFORMERS
  1. David Pastrnak (BOS)   3G, 1A (+3, 7 SOG)
  2. Nathan MacKinnon (COL) 2G, 2A (OT Winner, 8 SOG)
  3. Sergei Bobrovsky (FLA) 29 SV, 0 GA (Shutout)

💡 WATCH RECOMMENDATION
  If you only watch one 10-minute recap today: COL @ EDM.
```

## Public NHL API Endpoints (No Key Required)
- **Scores by Date:** `https://nhle.com`
- **Game Boxscore:** `https://nhle.com{gameId}/boxscore`
- **Play-by-Play:** `https://nhle.com{gameId}/play-by-play`
- **Current Standings:** `https://nhle.com`

## Planned Crate Stack
- `tokio` — Async runtime for concurrent API requests
- `reqwest` — HTTP client
- `serde` & `serde_json` — JSON deserialization
- `clap` — CLI flag parsing
- `chrono` — Calculating yesterday's date cleanly
- `anyhow` — Clean application-level error handling
- `colored` — Terminal text styling
