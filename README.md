# Pegasus

A single-user manual trading terminal for OKX USDT perpetual swaps, with a built-in paper exchange that runs on OKX's live market data. React front end, Node/TypeScript back end, pnpm monorepo.

> Personal research project. Nothing here is financial advice. By default it trades on paper: simulated accounts, no orders sent to OKX.

![Terminal with the Signals tab](docs/screenshots/terminal-signals.png)

<details>
<summary>More screenshots</summary>

**Strategies:** paper books settled on OKX public prices
![Strategies tab](docs/screenshots/strategies.png)

**Plan:** the regime switch and volatility sizing against its buy-and-hold control
![Plan tab](docs/screenshots/plan.png)

</details>

```
pegasus/
├── apps/
│   ├── api/          Fastify back end: OKX market data and account, risk engine, orders, WebSocket fan-out, persistence
│   └── web/          React + Vite terminal: per-coin signals, chart, order book, trades, order ticket, exits, positions, trade journal, risk panel
├── packages/
│   ├── shared/       Domain types, zod schemas, the web⇄api WS protocol, contract sizing, signal and campaign rules
│   ├── okx/          OKX v5 REST + WebSocket client (signing, login, ping/pong, reconnect, resubscribe, order-book continuity by seqId)
│   ├── mock-okx/     Local simulated OKX exchange (REST + WS + matching) for offline development and end-to-end tests
│   ├── paper/        Paper exchange: OKX live market data + a local simulated account (orders, positions, stops, funding)
│   └── backtest/     Backtester: the campaign replay and the archived 55-day breakout framework
├── docs/api.md       HTTP/WS contract between web and api
├── docs/okx-api-notes.md  Reference notes on OKX wire behaviour
├── docker-compose.yml     Postgres (optional)
└── .env.example
```

## Design

- **Money is decimal strings.** Arithmetic uses decimal.js, the database uses NUMERIC. No JS `number` for money.
- **OKX `sz` is in contracts.** `packages/shared/src/sizing.ts` converts coin amount / USDT notional ⇄ contracts, rounds down to `lotSz` and checks `minSz`, `maxLmtSz`, `maxMktSz`. The UI preview and the server use the same code.
- **Risk checks are enforced server-side** (`apps/api/src/services/risk-engine.ts`): per-order notional, per-instrument and total position notional, max leverage, limit-price band around the mark, estimated market-order slippage, open-order count, a daily loss breaker (resets at 00:00 UTC) and a manual kill switch. With the kill switch on, new opening orders are refused (closing/reducing orders still go through) and open orders are cancelled. Its state and the day's equity baseline persist in `data/pegasus-state.json`.
- **The exchange is the source of truth.** The private WebSocket pushes orders, positions and balances; a REST reconcile runs every 60 seconds and after every reconnect.
- **API keys stay on the server**, read from `.env`. The page talks to the API with a shared token (`API_TOKEN`). The API listens on 127.0.0.1 by default and only accepts requests addressed to localhost from origins listed in `WEB_ORIGINS`.
- **Demo first:** `OKX_DEMO=1` uses OKX demo trading.
- **English and Chinese UI:** the `EN / 中文` switch in the header changes the whole page; texts live in `apps/web/src/i18n/`.

## Features

- **Signals tab:** ten coins under the campaign rule, those with a signal first. Per coin: state and reason, entry line (20-day high), exit line (10-day low, the trailing stop), next add price, and a follow plan (contracts, leverage, margin, liquidation price, risk in USDT and % of equity).
- **Follow a signal:** a confirmation sheet with every field pre-filled and editable (type, size or risk %, leverage, stop, take-profit, trailing stop), with live checks. Nothing is sent until you confirm.
- **Manual orders** with single or laddered take-profits (up to 5 legs), stop to break-even after the first leg, percentage or channel trailing stops.
- **Trade journal:** every trade from flat to flat with its source (campaign / signal / manual / external), entry, size, leverage, initial stop, exit plan, exit reason, P&L and R, plus the full fill timeline.
- **Campaign:** an automated rule (10x isolated longs, pyramiding with open profit, banking on a ladder) run on its own paper account, with a scoreboard, a buy-and-hold BTC comparison, a decision log and a fill-by-fill reconciliation against the replay. Rule: `packages/shared/src/campaign.ts`.
- **Claude auto trader** (paper only, optional): asks a Claude model for decisions on BTC and ETH, under code guardrails in `packages/shared/src/trader.ts`.
- **Paper strategy books:** several virtual ledgers (regime, funding carry, dip buying, ladder) settled on OKX public prices.

## Quick start

Requirements: Node ≥ 22, pnpm 10 (`corepack enable`).

```bash
pnpm install
cp .env.example .env        # set API_TOKEN to a random string; OKX keys only if you trade on OKX
pnpm start --paper          # on Windows you can double-click start-paper.bat
```

The launcher builds the page, starts the services and opens http://localhost:5174. Enter the `API_TOKEN` from `.env`. Closing the window or Ctrl+C stops everything. Logs go to the console and to `logs/`.

| Flag | Effect |
| --- | --- |
| `--paper` | Paper trading: OKX live market data, a simulated account, no API key needed |
| `--campaign` | The campaign on its own paper account (page 5175, API 8788, paper exchange 9201) |
| `--trader` | The Claude auto trader on its own paper account (page 5176; needs `ANTHROPIC_API_KEY` in `.env`) |
| `--mock` | No OKX at all: a local mock exchange (BTC and ETH swaps only) |
| `--dev` | Vite dev server instead of a build |
| `--no-open` | Do not open the browser |

`--paper --campaign --trader` (or `start-all.bat`) starts all three stacks from one window.

### Paper trading

- **Market data is real:** candles, order book, trades, mark price, funding and open interest come from OKX's public live feeds.
- **The account is simulated** by `packages/paper` (port 9200) and saved in `data/paper-account.json`. Keys in `.env` are never used in this mode.
- **Matching:** market and marketable limit orders walk OKX's real top-5 book and pay the taker fee (default 0.05%); resting limits fill at their price when the opposite best price reaches them (maker fee 0.02%, no queue model). Stops trigger on the real mark price. Funding is settled at OKX's actual rates.
- **Downtime is replayed:** time the program was not running is replayed from OKX candles on the next start (1-minute candles up to 50 hours, coarser beyond).
- **Liquidation:** isolated positions only, tier 1, per OKX's published formula. Not simulated: cross liquidation, ADL, queue position, coin-margined contracts, spot.

Paper settings (`PAPER_BALANCE`, `PAPER_LEVERAGE`, fees, position mode, instruments, port) are listed in `.env.example` and `docs/api.md`.

### OKX demo or live

1. Create an API key on OKX (demo trading keys are separate from live ones).
2. Put it in `.env`; keep `OKX_DEMO=1` for demo, `OKX_DEMO=0` for live (the log prints `LIVE TRADING MODE`; lower the `RISK_*` limits first).
3. `pnpm start`. A read-only key works too: market data and account, no orders.

Take-profit and trailing exits are available only on the paper and mock exchanges for now (`EXITS_UNAVAILABLE` elsewhere).

### Persistence

Without `DATABASE_URL`, order history is kept in memory and rebuilt from OKX on restart. To store it in Postgres:

```bash
docker compose up -d postgres
echo 'DATABASE_URL=postgres://pegasus:pegasus@127.0.0.1:5432/pegasus' >> .env
pnpm db:migrate
```

## Configuration

See `.env.example` and `docs/api.md`. Main entries:

| Variable | Meaning |
| --- | --- |
| `OKX_DEMO` | `1` demo trading, `0` live |
| `INSTRUMENTS` | Instruments tracked at start, e.g. `BTC-USDT-SWAP,ETH-USDT-SWAP` |
| `DEFAULT_TD_MODE` | Default margin mode, `cross` / `isolated` |
| `API_TOKEN` | Shared secret between page and API |
| `WEB_ORIGINS` | Allowed page origins (exact match), default `http://localhost:5174,http://127.0.0.1:5174` |
| `RISK_MAX_ORDER_NOTIONAL` | Max notional per order (USD) |
| `RISK_MAX_POSITION_NOTIONAL_PER_INSTRUMENT` | Max position notional per instrument |
| `RISK_MAX_TOTAL_POSITION_NOTIONAL` | Max total position notional |
| `RISK_MAX_LEVERAGE` | Max leverage |
| `RISK_DAILY_LOSS_LIMIT` | Daily loss breaker, measured from the day's equity baseline |
| `RISK_MAX_OPEN_ORDERS` | Max open orders |
| `RISK_PRICE_BAND_PCT` | Allowed limit-price distance from the mark (`0.05` = 5%) |
| `RISK_MAX_SLIPPAGE_PCT` | Max estimated market-order slippage (`0.005` = 0.5%) |

## Commands

```bash
pnpm typecheck          # type-check every package
pnpm test               # unit and end-to-end tests (e2e against the mock exchange)
pnpm build              # build
pnpm backtest:campaign  # replay the campaign rule (--help for flags)
pnpm backtest:campaign --check packages/backtest/reference/campaigns-okx.json   # reproduce the 497 reference campaigns
pnpm backtest           # archived 55-day breakout framework on BTC and ETH
```

## Known limits

- Perpetual swaps only (no futures, options or spot trading on OKX).
- The paper exchange simulates only isolated, tier-1 liquidation.
- Take-profit and trailing exits are paper/mock only.
- Stop orders can change their trigger price, not their size.
- Designed for desktop screen widths.
