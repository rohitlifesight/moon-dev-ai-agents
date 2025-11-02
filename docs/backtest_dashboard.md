# Backtest Dashboard

Dark-mode command center for running, organising, and monitoring Moon Dev algo agents.

## What It Does
- Live stats cards summarising strategy performance (returns, drawdown, Sortino, etc.)
- Backtest explorer with search, filters, custom sort, and quick copy for file paths
- Multi-select workflow to build curated folders of strategies for follow-up
- Agent launchpad with one-click copy commands for orchestrator, trading, risk, RBI, and swarm agents
- Modal runner to trigger new RBI batch backtests directly from the UI with background status toasts
- Data portal tab with Moon Dev dataset downloads and a browser for local test CSVs
- Polymarket intelligence tab (sweeps + expiring) and live Binance liquidation radar via WebSocket
- Theme toggle (🌗) for instant light/dark switching (defaults to dark)

## Quick Start

### 1. Generate Backtest Data
Run the RBI agent to create fresh backtest results:

```bash
python src/agents/rbi_agent_pp_multi.py
```

This writes to `src/data/rbi_pp_multi/backtest_stats.csv`.

### 2. Launch the Dashboard

All paths resolve automatically relative to the repo. No manual edits required.

```bash
python src/scripts/backtestdashboard.py
```

Open `http://localhost:8001` in your browser.

> Tip: export `BACKTEST_DASHBOARD_*` environment variables if you keep data elsewhere. See **Configuration** below.

## Features

### Dashboard Tab
- Stats cards: total tests, unique strategies, data sources, average return/sortino, max return
- Backtest explorer table: search, sort, filters, checkbox multi-select, quick copy of paths
- Strategy folders: save selections, copy folder paths, delete folders, auto-save after runs
- Agent launchpad: copy commands for `main.py`, `trading_agent`, `risk_agent`, `rbi_agent_pp_multi`, `swarm_agent`
- Environment checklist: inline README-driven guide for setup → live deployment

### Data Portal Tab
- Live Moon Dev API download status (liquidations + open interest) with refresh control
- Download buttons for ready CSVs
- Local test dataset browser (auto-reads `src/data/test_data/*.csv`)

### Polymarket Tab
- Sweeps table (aggressive buyers) with quick refresh
- Expiring markets table (hours until resolution)

### Live Liquidations Tab
- Rolling 1h/4h/12h/24h liquidation volume summary
- Real-time WebSocket feed from Binance with colour-coded severity
- Clear button + automatic reconnection on drops

## Configuration

Defaults assume you are inside the repository. Override any location with environment variables:

```bash
# Optional overrides
export BACKTEST_DASHBOARD_BASE_DIR=/abs/path/to/rbi_pp_multi
export BACKTEST_DASHBOARD_STATS=/abs/path/to/backtest_stats.csv
export BACKTEST_DASHBOARD_FOLDERS=/abs/path/to/user_folders
export BACKTEST_DASHBOARD_DOWNLOADS=/abs/path/to/downloads
export BACKTEST_DASHBOARD_TESTDATA=/abs/path/to/test_data
```

Key thresholds (unchanged):

```python
TARGET_RETURN = 50          # Optimization goal for RBI agent
SAVE_IF_OVER_RETURN = 1.0   # Minimum return to save results
```

## Port Settings
- Default: `8001`
- Change at line 625: `uvicorn.run(app, host="0.0.0.0", port=8001)`

## Requirements
- FastAPI
- Uvicorn
- APScheduler
- Pandas
- NumPy

All already listed in `requirements.txt`.

## File Structure

```
src/data/rbi_pp_multi/
├── backtest_stats.csv
├── downloads/
├── user_folders/
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── data.html
│   ├── polymarket.html
│   └── liquidations.html
└── static/
    ├── css/style.css
    └── js/
        ├── shared.js
        ├── dashboard.js
        ├── data.js
        ├── polymarket.js
        └── liquidations.js
```

## Tips
- **Strategy column**: Button copies file path to clipboard
- **Multi-select**: Use checkboxes or Shift/Cmd-click to bulk add rows
- **Folders**: Auto-created after each new run; duplicate rows for easy review
- **Agent launchpad**: Copy button gives you the exact `python` command
- **Theme toggle**: 🌗 button in header saves preference to `localStorage`
- **Large returns**: Values ≥ 1000% auto-round to whole numbers

## Troubleshooting

**Port already in use:**
- Change port in line 625
- Update browser URL accordingly

**No data showing:**
- Confirm `src/data/rbi_pp_multi/backtest_stats.csv` exists (or override env var)
- Run the RBI agent to generate fresh results
- Ensure CSV has headers `Return %`, `Data`, etc.

**Templates not found:**
- Delete the auto-generated `templates/` + `static/` folders and rerun (they regenerate automatically)
- Make sure you are executing `python src/scripts/backtestdashboard.py` from repository root
