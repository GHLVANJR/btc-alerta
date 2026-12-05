# BTC Alerta

A small, free Bitcoin monitor that runs on GitHub Actions every 30 minutes.

It uses only the Python standard library and public, key-free APIs. **Read-only:** it never places orders, never signs transactions, and stores no API keys in the repository.

This is a personal study project. It is **not** financial advice and **not** a trading bot.

## What it checks

| Trigger | Fires when |
| --- | --- |
| Closed 1h candle | The median open-to-close move across exchanges is **≥ 2%** |
| ATR spike | 1h ATR(3) divided by the average true range of the last 24 one-hour candles is **≥ 1.8** |
| Price deviation | An exchange’s price or 1h wick is **> 0.25%** away from the median |
| Extreme funding | Average 8h funding is **> 0.03%** in either direction |
| Divergent funding | The gap between the highest and lowest 8h funding is **> 0.02 percentage points** |
| 24h move | Bitcoin’s 24h change is **≥ +5%** or **≤ −5%** |

Spot prices use the median of **Binance, Bybit, OKX, and Kraken**. If fewer than three of those respond, **Coinbase** is used as a fallback. Funding uses **Binance, Bybit, and OKX**, with **Deribit** and **Hyperliquid** as fallbacks if fewer than two respond. The 24h change comes from **CoinGecko**, with consensus candles as a fallback.

## How an alert is delivered

When a trigger fires, the script:

1. Prints a clear message in the Actions log.
2. Exits with code `1`. The workflow then **fails the job on purpose**. GitHub emails the repository owner about the failed run. A red X on the Actions tab often means “there was a signal,” not that the code is broken. A true crash uses a different exit code and is treated as a warning, not as an alert.
3. Optionally sends the same text to Telegram or Discord, if you have configured repository secrets.

`state.json` stores the last alert of each type so the same signal is not repeated immediately. The same type alerts again only after its waiting period — or sooner if the value gets **50% worse**:

| Type | Wait |
| --- | --- |
| 1h candle ≥ 2% | Once per candle |
| ATR | 3 hours |
| Deviation | 2 hours |
| Average / divergent funding | 8 hours |
| BTC 24h | 24 hours |

The workflow commits an updated `state.json` by itself.

## How to run

### On GitHub Actions (intended use)

1. Fork or copy this repository (it can stay **public**).
2. In **Settings → Actions → General**, allow Actions and grant **Read and write** permissions (needed so the workflow can update `state.json`).
3. Open the **Actions** tab → **btc-alerta** → **Run workflow**.

The GitHub cron job is scheduled every 30 minutes, but it often runs late (minutes to hours). That is normal.

### On your computer

```bash
python3 btc_alerta.py
```

No packages to install. Exit code `1` means an alert was raised; `0` means no alert.

### Optional Telegram / Discord

In **Settings → Secrets and variables → Actions**, add:

- `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` (create a bot with [@BotFather](https://t.me/BotFather))
- `DISCORD_WEBHOOK_URL`

Without these secrets, alerts still arrive by GitHub email and in the Actions log. **Never paste tokens into the code or the README.**

## Changing the thresholds

All limits live at the top of `btc_alerta.py` (`MOV_1H_PCT`, `ATR_RATIO`, `DESVIO_PCT`, `FUNDING_EXTREMO`, `FUNDING_DIVERG`, `MOV_24H_PCT`, `ESPERA_H`). Edit and commit.

## Tech

- Python 3, standard library only (`urllib`, `json`, `statistics`)
- GitHub Actions (`ubuntu-latest`, cron `*/30 * * * *`, plus manual `workflow_dispatch`)
- Public market APIs (no keys):

| Use | Source |
| --- | --- |
| Spot price / 1h candles | Binance (`api.binance.com`, fallback `data-api.binance.vision`), Bybit, OKX, Kraken (`XBTUSDT`, fallback `XBTUSD`) |
| Extra price fallback | Coinbase Exchange (`BTC-USD`) |
| Funding / open interest | Binance Futures, Bybit, OKX; fallbacks Deribit `BTC-PERPETUAL` and Hyperliquid |
| BTC 24h change | CoinGecko Simple Price |

## Limits (please read)

- GitHub Actions runners are in the United States. **Binance** (`api.binance.com` and `fapi`) and **Bybit** often block those IPs, which is why the fallbacks exist. Without Binance Futures and Bybit, funding may come only from OKX plus Deribit/Hyperliquid.
- Prices mix **USDT** and **USD** pairs (Kraken/Coinbase). The USDT/USD difference is usually well below 0.25%, but a USDT depeg can trigger a deviation alert.
- The deviation alert does **not** fire if fewer than three exchanges respond.
- A 30-minute cron is not real-time: a fast move can appear and revert between two runs.
- This project does not execute trades and does not give investment advice.

## License

No license file is included in the repository today. Treat the code as a public study example until a license is added.
