# bw-replay Design

## Overview
A Haskell library + CLI tool that parses StarCraft: Brood War `.rep` replay files and saves the data to a SQLite database. The goal is to replace storing raw replay files with a queryable database.

## Language & Tools
- **Language:** Haskell, Stack project
- **Database:** SQLite via `sqlite-simple`
- **Binary parsing:** `binary` + `zlib` (replay body is zlib-compressed)
- **Alias config:** TOML via `tomland`
- **Replay format reference:** [screp](https://github.com/icza/screp)

---

## Public API (Deep Module)
Two functions form the entire public surface — all complexity is internal.

```haskell
parseReplay :: FilePath -> IO (Either ParseError Replay)
saveReplay  :: Connection -> Replay -> IO (Either DbError GameId)
```

---

## Project Layout
```
bw-replay/
  src/BwReplay.hs          -- public API: parseReplay, saveReplay
  src/BwReplay/Parser.hs   -- binary parsing internals
  src/BwReplay/Db.hs       -- sqlite-simple internals
  src/BwReplay/Types.hs    -- internal data types
  app/Main.hs              -- CLI
  aliases.toml             -- example alias config
  bw-replay.cabal
  stack.yaml
```

---

## CLI
```
bw-replay import <file|dir> [<file|dir>...] [--db ./replays.db] [--aliases ./aliases.toml]
```

- Accepts one or more files or directories; recursively discovers `.rep` files in directories
- `--db` defaults to `./replays.db`
- `--aliases` defaults to `./aliases.toml` (silently skipped if file does not exist)
- On every run: reads `aliases.toml` and upserts into `player_aliases` / `map_aliases`
- Duplicate detection via SHA256 `file_hash` — skips with warning if already imported
- Summary output on completion:
  ```
  Imported:  4
  Skipped:   1  (already in database)
  Failed:    0
  Total:     5
  ```

---

## Database Schema

```sql
players          (id, name)
player_aliases   (id, player_id, alias TEXT UNIQUE)

maps             (id, name, width_tiles, height_tiles)
map_aliases      (id, map_id, alias TEXT UNIQUE)

command_types    (id, name)
unit_types       (id, name, category)
                 -- category: unit | building | upgrade | research

games            (id, map_id, played_at, duration_frames, game_type, speed, file_hash TEXT UNIQUE)

game_players     (id, game_id, player_id, team_id, race, color,
                  is_observer BOOLEAN, is_winner BOOLEAN, apm INTEGER, eapm INTEGER)

commands         (id, game_id, player_id, frame, command_type_id,
                  unit_type_id, tile_x, tile_y)

unit_events      (id, game_id, player_id, frame, unit_type_id, event_type)
                 -- event_type: created | died

chat_messages    (id, game_id, player_id, frame, message TEXT)
```

---

## Key Business Rules

### Observer Detection
- A player is marked `is_observer = true` if they issued **zero unit-training commands** (Train, Build, Morph).
- No manual override needed.

### Winner Determination
1. Exclude all observers.
2. Find the non-observer player with the **latest leave frame** (disconnects count as leaves).
3. All non-observer players on the **same team** as that player get `is_winner = true`.
4. If the result is inconsistent (e.g. winners found on multiple teams) → `is_winner = NULL` for all players in that game.

### Command Filtering
Only store commands relevant to build orders and map display:
- `Build`, `Train`, `Morph`, `Research`, `Upgrade`
- Coordinates (`tile_x`, `tile_y`) stored for Build/Morph commands
- Random click / move / attack commands are discarded

### APM
- `apm` and `eapm` (Effective APM) are pre-calculated over the full game duration and stored on `game_players`.
- BW runs at **24 frames/second** at Fastest speed.
- All other time-based aggregations (APM over time, supply over time) are computed on demand from raw data.

### Alias Resolution
- `aliases.toml` maps raw replay names → canonical names for players and maps.
- On every CLI run, this file is read and upserted into `player_aliases` / `map_aliases`.
- During import: raw name → look up `player_aliases` → use existing `player_id`, or insert new `players` row.

### Alias Config Format (`aliases.toml`)
```toml
[players]
"Sloth[iY]" = "Sloth"
"Sl0th"     = "Sloth"

[maps]
"Fighting Spirit 1.3" = "Fighting Spirit"
```

---

## Graphs / Stats Supported by This Schema
- **Supply over time** (up + down) — via `unit_events` (created/died), filtered to supply-cost units
- **Units built over time** — `unit_events` where `event_type = 'created'`
- **Buildings placed on map** — `commands` where `command_type = 'Build'` with `tile_x`, `tile_y`
- **Build order** — `commands` ordered by `frame`
- **Research / upgrades timeline** — `commands` filtered to Research/Upgrade
- **Player wins** — `COUNT(*) WHERE is_winner = true` joined to `players`
- **Games per map / player / replay count** — aggregate queries on `games` / `game_players`
- **APM stats** — pre-stored on `game_players`
- **Chat / GG detection** — `chat_messages` ordered by `frame`
