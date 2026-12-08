# Scalpticks

Bloomberg-terminal-inspired live high-tick-rate screener for Bybit USDT perpetual markets.

## Features
- Live individual executed-trade counts from Bybit public WebSocket `publicTrade.{symbol}`.
- Live ticker updates and automatic market-universe refresh every 5 minutes.
- Activity windows: 5, 10, 15 minutes, or a custom 1–60 minute window.
- Per-symbol baseline from up to 60 minutes of observed trade events immediately before the selected activity window.
- Sortable market table, turnover filter, spike threshold, search, and recent spike alerts.
- Custom SVG favicon.
- No Telegram integration, API keys, database, or backend required.

## Deploy to Vercel through GitHub
1. Create a GitHub repository.
2. Put `index.html`, `favicon.svg`, and this `README.md` in the repository root.
3. Import the GitHub repository into Vercel.
4. Deploy as a static site. No build command or environment variables are required.

## Data and measurement notes
- Trade counts are based on individual public trade records received from Bybit, not candle volume or estimated trade counts.
- Counts are Bybit-specific, not consolidated across exchanges.
- The screener begins collecting observations when the page is opened. It does not backfill historical trades.
- A baseline needs at least 5 minutes of observed data before a spike ratio is shown. It uses up to 60 minutes of observed trades immediately before the selected activity window.
- Custom activity windows accept whole numbers from 1 to 60 minutes.
- Keep the page open for continuous live updates. The browser WebSocket reconnects automatically, and the market universe is refreshed every 5 minutes.

## Local preview
Open `index.html` in a modern browser. If the browser restricts network requests from `file://`, serve the folder with any simple static HTTP server.
