# nhl-odds

Collects NHL data, predicts game outcomes with ML, and shows the odds in a web app.

## Frontend

React 19 + TypeScript + Vite + Tailwind, served by nginx (`frontend/`). Shows game odds, team stats, team detail pages and model accuracy, plus a key-protected Admin page for starting jobs.

## Backend

- **Web API** (`src/WebApi`) — ASP.NET Core API that serves odds, team stats and log loss to the frontend.
- **Entry** (`src/Entry`) — .NET data collector. Pulls from the NHL API, The Odds API and Kalshi. What it does is set by `RUN_MODE`:

  | Mode | Does |
  |---|---|
  | `NhlAdd` | Daily: adds new games (skips existing), re-fetches the last few days for stat fixes |
  | `NhlUpdate` | Re-fetches and overwrites games and their details (all, `SEASON_START`–`SEASON_END`, or `BACKFILL_GAME_IDS`), then re-cleans. `FROM_STORED=true` rebuilds from stored raw responses instead |
  | `NextDayOdds` / `NextDayKalshi` | Daily: upcoming game odds (The Odds API / Kalshi) |
  | `ClosingOdds` | Every 5 min: every Odds API bookmaker's moneyline, spread and total just before puck drop (skips spread, then total, when the month's free credits run short) |
  | `LineupSnapshot` | Every 30 min on game days: lineups, partner odds, NHL.com articles |
  | `CleanAll` | Re-cleans every game into model features |
  | `SearchIndex` | Hourly: rebuilds the site-search indices in Elasticsearch (teams, players, games, NHL.com articles) from Postgres |
  | `BackfillOdds` / `BackfillKalshi` | Historical bookmaker odds |
  | `BackfillClosingOdds` | Historical Odds API closing odds since 2020-06 (paid key, `API_BACKFILL_KEY`) |

- **Game predictor** (`game_predictor/`) — Python models for win probability, spread and total. Modes: `predict` (upcoming games), `backfill` (walk-forward over history), `test` (compare experiments).

## Database

PostgreSQL 18 (CloudNativePG in Kubernetes). Holds raw NHL data, cleaned features, bookmaker odds, predictions and job status. Schema: `database/Scripts/CreateTables.sql`.

## Architecture

```
NHL API / The Odds API / Kalshi
        │
     Entry (.NET)  ──►  PostgreSQL  ◄──  Game predictor (Python)
                            │
                       Web API (.NET)
                            │
                     Frontend (React)
```

Runs on a K3s cluster. CronJobs run Entry each morning (`NhlAdd`, then `NextDayOdds`, `NextDayKalshi` and the predictor, once a day). The Admin page can start jobs on demand. See [[Updates]] for how images, the cluster and its nodes stay patched.

## Deployment

- [Local development](https://github.com/cole-titze/nhl-odds/blob/main/deployment/local/README.md)
- [Docker (production)](https://github.com/cole-titze/nhl-odds/blob/main/deployment/docker/README.md)
- [Kubernetes](https://github.com/cole-titze/nhl-odds/blob/main/deployment/kubernetes/README.md)
- [Adding cluster nodes](Adding-Cluster-Nodes) — flash, SSH key, inventory and playbooks for a new worker or control-plane Pi
- [Replacing a node SSD](Replacing-a-Node-SSD) — SMART alerts, then clone (or reflash + rejoin) one node's NVMe drive
- [Runbooks](Runbooks) — what to do for each homelab alert, the SLOs and their error budgets, rolling back a deploy
