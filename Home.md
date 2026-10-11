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
  | `NhlUpdate` | Re-fetches and overwrites everything |
  | `NextDayOdds` | Daily: upcoming game odds (The Odds API + Kalshi) |
  | `KalshiFetch` | Current Kalshi odds for upcoming games |
  | `LineupSnapshot` | Every 30 min on game days: lineups, partner odds, NHL.com articles |
  | `CleanAll` | Re-cleans every game into model features |
  | `BackfillOdds` / `BackfillKalshi` | Historical bookmaker odds |
  | `BackfillGame` | Re-fetches the listed games and overwrites them |
  | `BackfillGameDetails` | Fills in missing rosters, shift charts and goal replays for all games |
  | `BackfillRaw` | Fetches and stores raw NHL API responses |
  | `Reparse` | Rebuilds games from the stored responses, no API calls |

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

Runs on a K3s cluster. CronJobs run Entry each morning (`NhlAdd`, then `NextDayOdds` and the predictor, once a day). The Admin page can start jobs on demand. See [[Updates]] for how images, the cluster and its nodes stay patched.

## Deployment

- [Local development](https://github.com/cole-titze/nhl-odds/blob/main/deployment/local/README.md)
- [Docker (production)](https://github.com/cole-titze/nhl-odds/blob/main/deployment/docker/README.md)
- [Kubernetes](https://github.com/cole-titze/nhl-odds/blob/main/deployment/kubernetes/README.md)
