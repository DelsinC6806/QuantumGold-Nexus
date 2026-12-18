# QuantumGold-Nexus

QuantumGold-Nexus is a Python repository for MetaTrader 5 (MT5) trading
experiments and historical analysis. It contains several independent live
strategies, indicator and order helpers, and many backtest variants. There is
no single launcher or shared configuration that applies to every script.

> **Risk warning:** Automated trading can lose money. Leverage, gaps, spread,
> slippage, broker settings, and software errors can cause losses beyond what a
> backtest suggests. This project is for research and educational use only; it
> is not financial advice or a guarantee of results. Validate strategies
> independently and use a demo account before considering live trading.

## Repository map

| Path | Description |
| --- | --- |
| `src/main.py` | MT5 live strategy with H1 EMA(50/200) trend context, an M15 EMA(50) pullback condition, and ATR-based stop and target distances. |
| `src/live_trade_kalman_vp_highrisk.py` | Separate HKT-scheduled Kalman-drift and volume-profile live strategy. Its current instance configuration sets risk to 2% of balance per trade; review the risk and alert text before use. |
| `src/live_trade_time_based_vp.py` | HKT-scheduled Kalman-drift and volume-profile live strategy for the configured index symbols. No symbol-specific blocked slots are configured. |
| `src/simple.py` | Another standalone live-trading experiment. |
| `src/strategy.py` | EMA, ATR, RSI, Fibonacci, and other strategy helpers. |
| `src/placetrade.py` | MT5 order submission, trade logging, and optional Discord notifications. |
| `src/config_loader.py` | Helper for reading an optional `config.ini`; live scripts do not all use it. |
| `src/backtest/` | Experimental backtests with different strategies, parameters, and assumptions. |
| `src/backtest_advance.py` | Additional backtesting code. |
| `src/extractData.py` | MT5 history exporter; currently contains unresolved merge-conflict markers and is not ready to run. |
| `src/trainHMM.py` | HMM regime-model training and evaluation. Requires `hmmlearn`, which is not listed in `requirements.txt`. |
| `src/verify_timezone.py` | Timezone verification utility. |
| `time_session_analysis.py` | Trade-session analysis script; currently reads `src/backtest_trades.csv`. |
| `tests/` | Focused tests for selected backtest and shutdown behavior. |

These are separate scripts, not a unified application. Review the selected
script's source, dependencies, inputs, and settings before running it.

## Requirements

- Windows and a locally installed MetaTrader 5 terminal for the MT5 Python
  integration.
- A compatible 64-bit Python version for the pinned dependencies.
- Dependencies from [`requirements.txt`](requirements.txt).

Some research utilities have additional dependencies not included in the main
requirements file. For example, `src/trainHMM.py` imports `hmmlearn`, and
`time_session_analysis.py` imports `seaborn`.

## Installation

From the repository root, create a virtual environment in PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Use the same environment to install any optional packages required by the
specific utility you plan to run. If a pinned package cannot be installed,
check that your Python version and platform are compatible with it.

## Prepare MT5 before live use

1. Install and open the MT5 terminal, and sign in to a demo account.
2. Confirm that the broker's symbol names and historical data match the
   selected script.
3. In that script, check the terminal executable path, symbols, broker name,
   risk percentage, schedule, and order parameters. These settings are
   generally embedded in the script rather than loaded from a shared config.
4. Confirm the account permits algorithmic trading and that the terminal is
   connected before starting the process.
5. To enable Discord alerts, set `DISCORD_WEBHOOK_URL` in the environment.
   This is optional; never commit webhook URLs, passwords, or other credentials.

The MT5 executable path is hardcoded in several scripts and may need to be
changed for your installation. Broker-specific symbol names and order rules
also vary.

## Run a live strategy

For `src/main.py`, run from the `src` directory so its local imports resolve:

```powershell
Set-Location .\src
python .\main.py
```

Other live scripts use different strategies, schedules, symbols, and risk
settings. Do not assume the settings for `main.py` apply to them. In
particular, review the 2% per-trade risk configured in
`live_trade_kalman_vp_highrisk.py` before using that script.

Stop a running process with `Ctrl+C`. Confirm the correct account and demo/live
mode in MT5 before launching any script that can place orders.

## Backtests and historical data

The backtests are research variants and may use different CSV schemas,
execution assumptions, and output formats. Inspect the selected script's
parameters and `__main__` block before running it.

For example, `src/backtest/backtest_time_based_vp.py` reads
`history_data.csv` from the current working directory:

```powershell
python .\src\backtest\backtest_time_based_vp.py
```

Provide data in the format expected by the specific script. Local market data,
trade logs, model files, and generated charts are ignored by Git and may not be
available in a fresh checkout. The `src/extractData.py` exporter currently has unresolved merge conflicts, so
prepare or obtain historical data separately until that script is repaired.

Backtest results depend on data quality, timezone conversion, spread,
slippage, commission, and modeling assumptions. Historical performance does
not predict future results.

## Tests

Install `pytest` in the active environment if necessary, then run the focused
test suite from the repository root:

```powershell
python -m pytest tests
```

The root-level `test_deployment.py` is a Docker environment check that expects
an already-built image and running container; it is not part of the focused
unit test suite. A passing test run does not validate trading performance,
broker compatibility, or live execution.

## Configuration and logs

- Live strategy settings are mostly constants or instance dictionaries in
  each script. `src/config_loader.py` reads `config.ini`, but it is not a
  universal configuration layer.
- `src/placetrade.py` reads the optional `DISCORD_WEBHOOK_URL` environment
  variable.
- Successful orders are appended to `trade_log.txt` in the process's current
  working directory.
- Keep account credentials and webhook URLs out of source control. The root
  `.gitignore` excludes INI files, local data, and generated outputs.

## Known limitations

- `src/extractData.py` contains unresolved merge-conflict markers and should
  not be run until repaired and reviewed.
- Live scripts have separate hardcoded settings and no shared launcher.
- Backtests are experimental and do not share one input or results format.
- HMM and analysis utilities have dependencies absent from
  `requirements.txt`.
- Docker-related files and checks do not constitute a maintained deployment
  workflow.

Review the exact code and parameters you intend to run. Test changes with
historical data and on a demo account, and verify broker behavior before any
live deployment.
