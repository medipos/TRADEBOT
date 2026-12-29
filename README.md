# TradeBot v22.5 (built on Paisa v21.39)

Live market scanner with signals, charts, footprint order flow, breaking news ticker, options OI, Reversal Lab, risk manager, **Groww API**, **Delta Exchange API & AlgoBot (Testnet/Paper + 2-tap Live)**, **permanent Daily + Monthly History (Jan–Dec 2026+)**, and **Loss AI (walk-forward self-fix engine)**.

## What's new in v22.5
- **Built cleanly on Paisa v21.39**: Keeps `pt.jrnl` trade journal, `breaking` feed ticker, `window.paisaFeedGet` footprint viewer, and causal `hvArr` volume detection.
- **Delta Exchange API & AlgoBot (`AlgoBot` tab)**:
  - Segmented switcher inside **AlgoBot**: **Delta Exchange AlgoBot** | **Upstox Options AlgoBot** (original Upstox options robot preserved untouched).
  - Defaults to **Testnet / Demo (Paper Trading)** (`https://cdn-ind.testnet.deltaex.org`) and **Dry-Run Sim** mode.
  - Signs REST requests with Web Crypto **HMAC-SHA256** (`method + timestamp + path + query + body`).
  - Validates every bracket order before sending: verified product ID, `size >= 1`, strict `SL < Entry < TP` (BUY) / `SL > Entry > TP` (SELL), tick-size rounding, `RR >= 0.8`, and `feeR <= 0.20R`.
  - **Quick Order Tester** + **Live Signal → Order Tickets** + **Open Positions / Orders** + **Cancel** + **2-tap Emergency Close All** + **Order Verification Audit Log**.
  - Optional **Auto-mirror to Testnet** is strictly locked to **Testnet only** (`CFG.deltaEnv !== 'prod' && DALGO.mode === 'testnet'`). Production real-money orders are **never** sent unattended and require explicit **2-tap manual confirmation**.
  - Device-local safety: `pt.dlog`, `pt.dmode`, and `pt.dAutoMir` stay local per device so a second open tab/phone never duplicates Testnet orders.
- **Groww API (Settings → Groww API)**:
  - Live Indian quotes & candles (`Fallback` or `Primary` mode alongside Upstox). Remember Groww access tokens expire daily at **6:00 AM IST**.
- **6-Secret Cloud Isolation (`auth.js`)**:
  - `token`, `fkey`, `growwKey`, `growwToken`, `deltaKey`, and `deltaSecret` are stripped from `state/main`, JSON backups, and Git, and stored only in Firestore `users/{uid}/private/secrets`.
- **History Tab (Daily + Monthly Jan–Dec 2026+)**:
  - Archives closed trades before the 30-day `pt.log` trim and recovers historical entries from Paper Ledger, Lab, and server feeds.
  - Shows **Daily Trade PnL Summary** (green/red days, tap a date to filter exact trades), **Monthly PnL Summary** (`My Live`, `2026 5m/15m K7` backtest ref, `2026 1H Full Year` backtest ref), and paginated **All Trades Till Date**.
- **Loss AI Tab & K7 Engine Defaults**:
  - Fixed `stepTrade()` breakeven/profit R calculation, `0.20R` fee guard, `1.3 ATR` min SL, early `+0.65R → +0.05R` BE lock, `16`-bar max hold, `ADX >= 20`, `A/D 4/7` block + auto-exit, SMC Sweep & Structure align, 2-stop pause, and NSE 5m bad-hour filter (`09, 10, 13 IST`).
  - Smoothness fixes: lazy `smcAt`, debounced `saveLog` / `saveHistSoon` / `scheduleV22Render`, O(1) `HIST_IDX` lookup, removed `backdrop-filter: blur(10px)` on scrolling `.panel` cards, `contain: layout style`, `content-visibility: auto`, and visibility-aware polling.

## Delta Exchange Testnet (Paper Trading) Quick Setup
1. Sign up on Delta Exchange India Testnet (`https://testnet.delta.exchange` / `https://cdn-ind.testnet.deltaex.org`) and create a **Testnet API Key + Secret** with **Read + Trading** permissions (never withdrawal permissions).
2. Open TradeBot → **Settings → Delta Exchange API**.
3. Leave Environment on **Testnet / Demo (Paper)**. Paste API Key + Secret.
4. Click **Save & test**. If the browser blocks direct CORS calls, follow [API_PROXY_NOTE.md](API_PROXY_NOTE.md).
5. Open **AlgoBot → Delta Exchange AlgoBot**:
   - Start in **Dry-Run Sim** to confirm ticket validation.
   - Switch to **Testnet Orders** and use **Quick Order Tester** to place a small `1`-contract bracket order with Entry, SL, and TP, then confirm it appears under **Open Orders / Positions** and on Delta Testnet itself.
   - Optionally toggle **Auto-mirror new signals to Delta TESTNET (Paper)** to verify automated signal placement.

## App files (upload changed files to `medipos/TRADEBOT`)
- `index.html`, `auth.js`, `sw.js`, `README.md`, `API_PROXY_NOTE.md`

Educational tool, not investment advice. Paper/Testnet results do not guarantee live fills.
