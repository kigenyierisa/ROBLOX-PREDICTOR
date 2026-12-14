# ROBLOX Predictor

ROBLOX Predictore is a TypeScript forecasting entry point for predicting the next top-10 Roblox game rankings. It reads ranked game snapshots, analyzes recent momentum and rank volatility, and writes a probability forecast to `forecast.json`.

The archive `transcript.tar.gz` contains the agent session transcript used during the project submission process.

## How it works

- Loads a task from `task.json`.
- Loads chronological snapshot data from `history.ndjson`.
- Uses the latest valid snapshot as the forecast cutoff.
- Estimates short-, medium-, and long-term rank momentum.
- Accounts for rank volatility and player-count growth.
- Ranks 10 unique valid Roblox universe IDs.
- Produces normalized probability rows for places 1 through 10.
- Validates the final forecast before writing it.

## Requirements

- Node.js 18 or newer
- A TypeScript runner such as [`tsx`](https://github.com/privatenumber/tsx)

Install the runner with:

```bash
npm install --global tsx
```

## Input

The program reads environment-defined directories:

| Variable | Default | Purpose |
| --- | --- | --- |
| `MAKEFUN_INPUT_DIR` | `/input` | Directory containing `task.json` and `history.ndjson` |
| `MAKEFUN_OUTPUT_DIR` | `/output` | Directory where the forecast is written |

### `task.json`

This project expects exactly:

```json
{
  "places": 10,
  "output": "forecast.json"
}
```

### `history.ndjson`

Each non-empty line must contain a JSON snapshot:

```json
{"top_trending":[{"rank":1,"universe_id":4924922222,"playing":250000},{"rank":2,"universe_id":10670156,"playing":180000}]}
```

The snapshot fields are:

- `rank`: integer ranking within the snapshot.
- `universe_id`: positive integer Roblox universe ID.
- `playing`: non-negative active-player count.

Malformed NDJSON lines are ignored. A usable history must contain at least 10 unique valid games.

## Run

```bash
MAKEFUN_INPUT_DIR=./input MAKEFUN_OUTPUT_DIR=./output tsx main.ts
```

On Windows PowerShell:

```powershell
$env:MAKEFUN_INPUT_DIR = ".\input"
$env:MAKEFUN_OUTPUT_DIR = ".\output"
tsx main.ts
```

## Output

The output file is `forecast.json` and has this shape:

```json
{
  "probabilities": [
    {
      "universe_id": 4924922222,
      "place": 1,
      "p": 0.42
    }
  ],
  "top10": [
    4924922222,
    10670156
  ]
}
```

- `probabilities` contains universe/place probability rows.
- `p` is a probability between 0 and 1.
- `top10` contains 10 unique universe IDs.
- The program rejects invalid, duplicate, or over-normalized forecast rows.

## License

MIT. See [LICENSE](LICENSE).
