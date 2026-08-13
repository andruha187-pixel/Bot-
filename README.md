# Powerwinner Wallet Observer v2

Tracks the public Polymarket activity of:

`0xf3531b23b504cf0aed4ff21325232b2a2d496685`

## What it collects

- Public Data API trades with `takerOnly=false`
- BUY / SELL, outcome, price, size, transaction hash
- BTC / ETH classification
- Current and closed position snapshots
- Public Polymarket CLOB order-book updates for token IDs seen in the wallet's trades
- Heuristic `MAKER_LIKELY / TAKER_LIKELY / UNKNOWN`
- Persistent SQLite history
- One ZIP report to Telegram each UTC hour

## Important limitation

The bot cannot see another user's private outstanding limit orders.

`MAKER_LIKELY` and `TAKER_LIKELY` are estimates based on the public order book near the observed trade execution. They should be used for strategy research, not treated as proof of a private order.

## Telegram ZIP contents

- `trades.csv`
- `markets_summary.csv`
- `book_events.csv`
- `positions.csv`
- `report.txt`
- `metadata.json`

These are intentionally easy to upload to ChatGPT for later analysis.

## Render setup

1. Create a new GitHub repository.
2. Upload all files from this project.
3. Create a new **Web Service** on Render from the repository.
4. Build command:
   `pip install -r requirements.txt`
5. Start command:
   `python main.py`
6. Add environment variables:
   - `TELEGRAM_BOT_TOKEN`
   - `TELEGRAM_CHAT_ID`
   - `WALLET` (already defaults to Powerwinner)
7. Add a persistent disk and mount it at:
   `/var/data`

Without a persistent disk, a Render restart can delete the SQLite history.

## How to get TELEGRAM_CHAT_ID

Send any message to your Telegram bot. Then open:

`https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates`

Find:

`"chat":{"id":123456789,...}`

That number is `TELEGRAM_CHAT_ID`.

## Health check

Open the Render URL or `/health`.

The bot returns JSON with:
- status
- tracked wallet
- database path
- number of saved trades
- last observed trade
- number of WebSocket assets

## First launch behavior

At first launch it starts with a short recent trade window to discover token IDs and then continues continuously.

The first hourly report covers the period from launch until the next UTC hour. Later reports are hour-to-hour.

## Notes

Polymarket public APIs can change. The bot logs non-200 responses rather than silently ignoring them, so API changes are visible in Render logs.
