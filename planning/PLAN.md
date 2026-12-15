# FinAlly — AI Trading Workstation

## Project Specification

## 1. Vision

FinAlly (Finance Ally) is a visually stunning AI-powered trading workstation that streams live market data, lets users trade a simulated portfolio, and integrates an LLM chat assistant that can analyze positions and execute trades on the user's behalf. It looks and feels like a modern Bloomberg terminal with an AI copilot.

This is the capstone project for an agentic AI coding course. It is built entirely by Coding Agents demonstrating how orchestrated AI agents can produce a production-quality full-stack application. Agents interact through files in `planning/`.

## 2. User Experience

### First Launch

The user runs a single Docker command (or a provided start script). A browser opens to `http://localhost:8000`. No login, no signup. They immediately see:

- A watchlist of 10 default tickers with live-updating prices in a grid
- $10,000 in virtual cash
- A dark, data-rich trading terminal aesthetic
- An AI chat panel ready to assist

### What the User Can Do

- **Watch prices stream** — prices flash green (uptick) or red (downtick) with subtle CSS animations that fade
- **View sparkline mini-charts** — price action beside each ticker in the watchlist, accumulated on the frontend from the SSE stream since page load (sparklines fill in progressively)
- **Click a ticker** to see a larger detailed chart in the main chart area
- **Buy and sell shares** — market orders only, instant fill at current price, no fees, no confirmation dialog
- **Monitor their portfolio** — a heatmap (treemap) showing positions sized by weight and colored by P&L, plus a P&L chart tracking total portfolio value over time
- **View a positions table** — ticker, quantity, average cost, current price, unrealized P&L, % change
- **Chat with the AI assistant** — ask about their portfolio, get analysis, and have the AI execute trades and manage the watchlist through natural language
- **Manage the watchlist** — add/remove tickers manually or via the AI chat

### Visual Design

- **Dark theme**: backgrounds around `#0d1117` or `#1a1a2e`, muted gray borders, no pure black
- **Price flash animations**: brief green/red background highlight on price change, fading over ~500ms via CSS transitions
- **Connection status indicator**: a small colored dot (green = connected, yellow = reconnecting, red = disconnected) visible in the header
- **Professional, data-dense layout**: inspired by Bloomberg/trading terminals — every pixel earns its place
- **Responsive but desktop-first**: optimized for wide screens, functional on tablet

### Color Scheme
- Accent Yellow: `#ecad0a`
- Blue Primary: `#209dd7`
- Purple Secondary: `#753991` (submit buttons)

## 3. Architecture Overview

### Single Container, Single Port

```
┌─────────────────────────────────────────────────┐
│  Docker Container (port 8000)                   │
│                                                 │
│  FastAPI (Python/uv)                            │
│  ├── /api/*          REST endpoints             │
│  ├── /api/stream/*   SSE streaming              │
│  └── /*              Static file serving         │
│                      (Next.js export)            │
│                                                 │
│  SQLite database (volume-mounted)               │
│  Background task: market data polling/sim        │
└─────────────────────────────────────────────────┘
```

- **Frontend**: Next.js with TypeScript, built as a static export (`output: 'export'`), served by FastAPI as static files
- **Backend**: FastAPI (Python), managed as a `uv` project
- **Database**: SQLite, single file at `db/finally.db`, volume-mounted for persistence
- **Real-time data**: Server-Sent Events (SSE) — simpler than WebSockets, one-way server→client push, works everywhere
- **AI integration**: LiteLLM → OpenRouter (Cerebras for fast inference), with structured outputs for trade execution
- **Market data**: Environment-variable driven — simulator by default, real data via Massive API if a (paid-plan) key is provided

### Why These Choices

| Decision | Rationale |
|---|---|
| SSE over WebSockets | One-way push is all we need; simpler, no bidirectional complexity, universal browser support |
| Static Next.js export | Single origin, no CORS issues, one port, one container, simple deployment |
| SQLite over Postgres | No auth = no multi-user = no need for a database server; self-contained, zero config |
| Single Docker container | Students run one command; no docker-compose for production, no service orchestration |
| uv for Python | Fast, modern Python project management; reproducible lockfile; what students should learn |
| Market orders only | Eliminates order book, limit order logic, partial fills — dramatically simpler portfolio math |

---

## 4. Directory Structure

```
finally/
├── frontend/                 # Next.js TypeScript project (static export)
├── backend/                  # FastAPI uv project (Python)
│   ├── app/                  # All server code (the only packaged directory)
│   │   ├── market/           # Market data (complete)
│   │   └── db/               # Schema definitions, seed data, data access
│   └── tests/
├── planning/                 # Project-wide documentation for agents
│   ├── PLAN.md               # This document
│   └── ...                   # Additional agent reference docs
├── scripts/
│   ├── start_mac.sh          # Launch Docker container (macOS/Linux)
│   ├── stop_mac.sh           # Stop Docker container (macOS/Linux)
│   ├── start_windows.ps1     # Launch Docker container (Windows PowerShell)
│   └── stop_windows.ps1      # Stop Docker container (Windows PowerShell)
├── test/                     # Playwright E2E tests (run from the host)
├── db/                       # SQLite location for local, non-Docker runs
│   └── .gitkeep              # Directory exists in repo; finally.db is gitignored
├── Dockerfile                # Multi-stage build (Node → Python)
├── .env                      # Environment variables (gitignored)
├── .env.example              # Committed template for .env
└── .gitignore
```

### Key Boundaries

- **`frontend/`** is a self-contained Next.js project. It knows nothing about Python. It talks to the backend via `/api/*` endpoints and `/api/stream/*` SSE endpoints, following the contract in section 8. Internal structure is up to the Frontend Engineer agent.
- **`backend/`** is a self-contained uv project with its own `pyproject.toml`. It owns all server logic including database initialization, schema, seed data, API routes, SSE streaming, market data, and LLM integration. Internal structure is up to the Backend/Market Data agents.
- **`backend/app/db/`** contains schema SQL definitions, seed logic and data access code.
- **`db/`** at the top level holds `finally.db` when the backend runs outside Docker. In Docker, the file lives in a named volume mounted at `/app/db` instead.
- **`planning/`** contains project-wide documentation, including this plan. All agents reference files here as the shared contract.
- **`test/`** contains Playwright E2E tests. Unit tests live within `frontend/` and `backend/` respectively, following each framework's conventions.
- **`scripts/`** contains start/stop scripts that wrap Docker commands.

---

## 5. Environment Variables

```bash
# OpenRouter API key. Needed for AI chat; everything else works without it
OPENROUTER_API_KEY=your-openrouter-api-key-here

# Optional: Massive (Polygon.io) API key for real market data. Requires a paid plan
# If not set, the built-in market simulator is used (recommended for most users)
MASSIVE_API_KEY=

# Optional: Set to "true" for deterministic mock LLM responses (testing)
LLM_MOCK=false

# Optional: SQLite file path. Defaults to db/finally.db in the project root
# The Dockerfile sets this to /app/db/finally.db
# DB_PATH=
```

### Behavior

- If `MASSIVE_API_KEY` is set and non-empty → backend uses Massive REST API for market data
- If `MASSIVE_API_KEY` is absent or empty → backend uses the built-in market simulator
- If `LLM_MOCK=true` → backend returns deterministic mock LLM responses (for E2E tests)
- If `OPENROUTER_API_KEY` is absent → chat replies with a friendly "not configured" message; the rest of the app works normally
- In Docker, variables come from `--env-file .env`. Outside Docker, the backend calls `load_dotenv()` once at startup, before any configuration is read, to load `.env` from the project root. `python-dotenv` is a direct dependency. Real environment variables take precedence over `.env`, so tests can override them

---

## 6. Market Data

### Two Implementations, One Interface

Both the simulator and the Massive client implement the same abstract interface. The backend selects which to use based on the environment variable. All downstream code (SSE streaming, price cache, frontend) is agnostic to the source.

### Tracked Tickers

The market data source tracks the **union of the watchlist and all held positions**.

- At startup, the source starts with this union
- Adding to the watchlist starts tracking the ticker
- Removing from the watchlist stops tracking only if there is no open position
- Selling out of a position stops tracking only if the ticker is not on the watchlist

This matters because `remove_ticker()` also deletes the cached price, and a held position must always be valued and sellable.

Tickers are trimmed, uppercased and validated against `^[A-Z][A-Z0-9.\-]{0,9}$` once, at the service boundary shared by REST and chat. A valid ticker with no price yet has `price: null`, which the UI shows as "awaiting price". In Massive mode a new ticker stays in this state until the next poll, and an unknown symbol stays in it indefinitely.

### Simulator (Default)

- Generates prices using geometric Brownian motion (GBM) with configurable drift and volatility per ticker
- Updates at ~500ms intervals
- Correlated moves across tickers (e.g., tech stocks move together)
- Occasional random "events" — sudden 2-5% moves on a ticker for drama
- Starts from realistic seed prices (e.g., AAPL ~$190, GOOGL ~$175, etc.)
- Tickers without a seed price start at a price in the $50–300 range derived from a stable hash of the symbol (not Python's `hash()`, which varies per process), so re-adding or restarting gives the same start
- Prices return to their seeds when the backend restarts, so P&L can jump. This is accepted
- Runs as an in-process background task — no external dependencies

### Massive API (Optional)

- Requires a paid plan: the [snapshot endpoint](https://massive.com/docs/rest/stocks/snapshots/full-market-snapshot) is not included in the free plan. Starter and Developer plans return 15-minute delayed data
- REST API polling (not WebSocket), one call for all tracked tickers, every 15 seconds by default
- Price is the first available non-zero value of: last trade, latest minute close, day close, previous day close. Last trade is only returned on plans that include trades
- If a poll returns no usable price for a ticker, the last cached price is kept
- Parses REST response into the same format as the simulator

### Shared Price Cache

- A single background task (simulator or Massive poller) writes to an in-memory price cache
- The cache holds the latest price, previous price, reference price and timestamp for each ticker
- **Reference price** is the baseline for daily change %: the starting price in the simulator, the previous day's close in Massive
- SSE streams read from this cache and push updates to connected clients

### SSE Streaming

- Endpoint: `GET /api/stream/prices`
- Long-lived SSE connection; client uses native `EventSource` API
- Each event holds a map of **all** tracked tickers (format in section 8). The server checks every ~500ms and sends an event when the cache has changed
- The stream may include held tickers that are not on the watchlist, so the UI renders the watchlist from `/api/watchlist`, not from the stream
- The server sends an SSE comment (`: keep-alive`) after 10 seconds without an event, since Massive updates can be 15 seconds apart
- Client handles reconnection automatically (EventSource has built-in retry)

### Required Changes to the Completed Component

The market data component in `backend/app/market/` predates some of the decisions above and needs these changes:

1. **Bug: Massive mode never updates a price.** `massive_client.py` reads `last_trade.timestamp`, which does not exist in the `massive` 2.2.0 library, so every snapshot is skipped. Use `sip_timestamp`, which is in nanoseconds, not milliseconds. Test with real `TickerSnapshot.from_dict(...)` objects; the current `MagicMock` tests hide the bug
2. Add the Massive price fallback order
3. Add `reference_price` and `day_change_percent` to `PriceUpdate`, the cache and the SSE payload
4. Derive starting prices for unknown tickers deterministically
5. Add the SSE keep-alive comment

---

## 7. Database

### SQLite, Initialized at Startup

On startup, before the background tasks begin, the backend creates any missing tables and seeds default data if there is no profile row. This means:

- No separate migration step
- No manual database setup
- Fresh Docker volumes start with a clean, seeded database automatically

The app is single-user, so there are no user IDs. It runs as a single uvicorn worker, because the price cache and background tasks live in the process.

### Schema

All timestamps are REAL Unix seconds (UTC), matching the SSE stream and REST API.

**profile** — User state (always exactly one row)
- `id` INTEGER PRIMARY KEY (always `1`)
- `cash_balance` REAL (default: `10000.0`)
- `created_at` REAL

**watchlist** — Tickers the user is watching
- `ticker` TEXT PRIMARY KEY
- `added_at` REAL

**positions** — Current holdings (one row per ticker)
- `ticker` TEXT PRIMARY KEY
- `quantity` REAL (fractional shares supported)
- `avg_cost` REAL
- `updated_at` REAL

**trades** — Trade history (append-only log)
- `id` INTEGER PRIMARY KEY AUTOINCREMENT
- `ticker` TEXT
- `side` TEXT (`"buy"` or `"sell"`)
- `quantity` REAL (fractional shares supported)
- `price` REAL
- `executed_at` REAL

**portfolio_snapshots** — Portfolio value over time (for P&L chart). Recorded at startup, every 30 seconds by a background task, and immediately after each trade execution. Skipped while any held position is still awaiting a price.
- `id` INTEGER PRIMARY KEY AUTOINCREMENT
- `total_value` REAL
- `recorded_at` REAL

**chat_messages** — Conversation history with LLM
- `id` INTEGER PRIMARY KEY AUTOINCREMENT
- `role` TEXT (`"user"` or `"assistant"`)
- `content` TEXT
- `actions` TEXT (JSON array of action results, as in section 8; null for user messages)
- `created_at` REAL

### Default Seed Data

- One profile row: `cash_balance=10000.0`
- Ten watchlist entries: AAPL, GOOGL, MSFT, AMZN, TSLA, NVDA, META, JPM, V, NFLX

---

## 8. API Endpoints

This section is the contract between frontend and backend. Change it here first.

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/stream/prices` | SSE stream of live price updates |
| GET | `/api/portfolio` | Current positions, cash balance, total value, unrealized P&L |
| POST | `/api/portfolio/trade` | Execute a trade |
| GET | `/api/portfolio/history` | Latest 1,000 portfolio value snapshots, oldest first |
| GET | `/api/watchlist` | Current watchlist tickers with latest prices |
| POST | `/api/watchlist` | Add a ticker |
| DELETE | `/api/watchlist/{ticker}` | Remove a ticker |
| GET | `/api/chat` | Latest 100 chat messages, oldest first (restores the panel after a refresh) |
| POST | `/api/chat` | Send a message, receive complete JSON response (message + executed actions) |
| GET | `/api/health` | Health check (for Docker/deployment) |

### Conventions

- Timestamps are Unix seconds (UTC) everywhere
- Percentages are in percent units: `1.25` means 1.25%
- Errors use one format: `{"error": {"code": "insufficient_cash", "message": "Need $1,905.00, have $500.00"}}`. FastAPI's default validation errors are converted to it

| Status | Codes |
|---|---|
| 404 | `not_found` |
| 409 | `insufficient_cash`, `insufficient_shares`, `price_unavailable` |
| 422 | `invalid_request` (bad ticker, quantity, side, or body) |

### Shapes

**SSE event** — `change` and `change_percent` are since the previous update; `day_change_percent` is against the reference price:

```json
{"AAPL": {"ticker": "AAPL", "price": 191.2, "previous_price": 191.1, "reference_price": 190.0,
          "timestamp": 1765700000.5, "change": 0.1, "change_percent": 0.0523,
          "day_change_percent": 0.6316, "direction": "up"}}
```

**`GET /api/portfolio`**

```json
{"cash_balance": 8095.0, "positions_value": 1912.0, "total_value": 10007.0, "unrealized_pnl": 7.0,
 "positions": [{"ticker": "AAPL", "quantity": 10, "avg_cost": 190.5, "current_price": 191.2,
                "market_value": 1912.0, "unrealized_pnl": 7.0, "unrealized_pnl_percent": 0.3675}]}
```

If a position is awaiting a price, `current_price` is `null` and it is valued at `avg_cost`.

**`POST /api/portfolio/trade`** — request `{"ticker": "AAPL", "side": "buy", "quantity": 10}`. The response includes the updated portfolio, in the same shape as `GET /api/portfolio`:

```json
{"trade": {"id": 1, "ticker": "AAPL", "side": "buy", "quantity": 10, "price": 190.5, "executed_at": 1765700000.5},
 "portfolio": {}}
```

**`GET /api/portfolio/history`**

```json
{"snapshots": [{"total_value": 10000.0, "recorded_at": 1765700000.5}]}
```

**`GET /api/watchlist`** — price fields are `null` while awaiting a price:

```json
{"tickers": [{"ticker": "AAPL", "price": 191.2, "previous_price": 191.1, "reference_price": 190.0,
              "day_change_percent": 0.6316, "added_at": 1765700000.5}]}
```

**`POST /api/watchlist`** — request `{"ticker": "PYPL"}`. Returns one entry in the shape above: 201 if added, 200 if already present. **`DELETE /api/watchlist/{ticker}`** returns 204, or 404 if it is not on the watchlist.

**`POST /api/chat`** — request `{"message": "Buy 5 AAPL and watch PYPL"}`. Returns the stored assistant message. `GET /api/chat` returns `{"messages": [...]}` with entries in this same shape; `actions` is `null` for user messages:

```json
{"id": 2, "role": "assistant", "content": "Buying 5 AAPL and adding PYPL to your watchlist.",
 "actions": [
   {"type": "watchlist", "ticker": "PYPL", "action": "add", "status": "executed", "error": null},
   {"type": "trade", "ticker": "AAPL", "side": "buy", "quantity": 5, "price": null, "status": "failed",
    "error": {"code": "insufficient_cash", "message": "Need $952.50, have $500.00"}}],
 "created_at": 1765700000.5}
```

**`GET /api/health`** — `{"status": "ok"}`

### Trade Rules

REST and chat call the same trade function and the same watchlist function, so validation is identical.

- `quantity` must be a finite number greater than 0; fractions are allowed
- Trades fill at the cached price. A ticker must be tracked (on the watchlist or held) and have a price; otherwise the trade fails with `price_unavailable`, and the message suggests adding it to the watchlist
- Buys need enough cash and re-average `avg_cost` by quantity. Sells need enough shares and leave `avg_cost` unchanged
- When the remaining quantity is below `1e-6`, the position row is deleted
- The cash, position and trade-log changes happen in one database transaction

---

## 9. LLM Integration

When writing code to make calls to LLMs, use cerebras-inference skill to use LiteLLM via OpenRouter to the `openrouter/openai/gpt-oss-120b` model with Cerebras as the inference provider. Structured Outputs should be used to interpret the results.

The skill's examples use the synchronous `completion()`. Use `acompletion()` with a 30-second timeout instead, so a slow call cannot freeze price streaming.

There is an OPENROUTER_API_KEY in the .env file in the project root.

### How It Works

When the user sends a chat message, the backend:

1. Loads the user's current portfolio context (cash, positions with P&L, watchlist with live prices, total portfolio value)
2. Loads the last 20 messages from the `chat_messages` table, including the results of past actions
3. Constructs a prompt with a system message, portfolio context, conversation history, and the user's new message
4. Calls the LLM via LiteLLM → OpenRouter, requesting structured output, using the cerebras-inference skill
5. Parses the complete structured JSON response
6. Auto-executes any trades or watchlist changes specified in the response
7. Stores the user message, the reply and the action results in `chat_messages`
8. Returns the complete JSON response to the frontend (no token-by-token streaming — Cerebras inference is fast enough that a loading indicator is sufficient)

### Structured Output Schema

The LLM is instructed to respond with JSON matching this schema:

```json
{
  "message": "Your conversational response to the user",
  "trades": [
    {"ticker": "AAPL", "side": "buy", "quantity": 10}
  ],
  "watchlist_changes": [
    {"ticker": "PYPL", "action": "add"}
  ]
}
```

- `message` (required): The conversational text shown to the user
- `trades` (optional): Array of trades to auto-execute. Each trade goes through the same validation as manual trades (see Trade Rules in section 8)
- `watchlist_changes` (optional): Array of watchlist modifications; `action` is `"add"` or `"remove"`

### Auto-Execution

Trades specified by the LLM execute automatically — no confirmation dialog. This is a deliberate design choice:
- It's a simulated environment with fake money, so the stakes are zero
- It creates an impressive, fluid demo experience
- It demonstrates agentic AI capabilities — the core theme of the course

Actions are applied in a fixed order: watchlist additions, then trades in the order listed, then watchlist removals. Each action succeeds or fails on its own; one failure does not stop the rest.

There is one LLM call per message, so `message` is written *before* the actions run and cannot report their outcome. The `actions` array is the source of truth: the UI shows each action's status and error below the message, and the LLM sees the results in the history on the next turn.

### Failure Handling

If the API key is missing, or the call times out, is rate limited, or returns invalid JSON, the endpoint returns HTTP 200 with a friendly assistant message and an empty `actions` array. The cause is logged on the server. No actions are executed.

### System Prompt Guidance

The LLM should be prompted as "FinAlly, an AI trading assistant" with instructions to:
- Analyze portfolio composition, risk concentration, and P&L
- Suggest trades with reasoning
- Execute trades when the user asks or agrees
- Describe trades as being submitted, not as completed, since results are shown separately
- Add a ticker to the watchlist in the same response when trading one that is not tracked
- Manage the watchlist proactively
- Be concise and data-driven in responses
- Always respond with valid structured JSON

### LLM Mock Mode

When `LLM_MOCK=true`, the backend returns deterministic mock responses instead of calling OpenRouter. This enables fast, free, reproducible E2E tests, development without an API key, and CI/CD pipelines.

The mock replaces only the LLM call; its actions are executed normally. It matches the message case-insensitively:

| Message contains | Mock response |
|---|---|
| `buy <quantity> <ticker>` | `message`: "Mock: buying.", plus that trade |
| `sell <quantity> <ticker>` | `message`: "Mock: selling.", plus that trade |
| `add <ticker>` | `message`: "Mock: adding.", plus that watchlist change |
| `remove <ticker>` | `message`: "Mock: removing.", plus that watchlist change |
| anything else | `message`: "Mock: hello from FinAlly.", no actions |

The first matching row wins.

---

## 10. Frontend Design

### Layout

The frontend is a single-page application with a dense, terminal-inspired layout. The specific component architecture and layout system is up to the Frontend Engineer, but the UI should include these elements:

- **Watchlist panel** — grid/table of watched tickers with: ticker symbol, current price (flashing green/red on change), daily change % (`day_change_percent`), and a sparkline mini-chart (accumulated from SSE since page load)
- **Main chart area** — larger chart of price over time for the currently selected ticker. Clicking a ticker in the watchlist selects it here; the first watchlist ticker is selected on load. It uses the same data as the sparklines, so it starts empty and fills in; there is no historical price data
- **Portfolio heatmap** — treemap visualization where each rectangle is a position, sized by its share of invested value (cash excluded), colored by P&L (green = profit, red = loss)
- **P&L chart** — line chart showing total portfolio value over time, using data from `portfolio_snapshots`
- **Positions table** — tabular view of all positions: ticker, quantity, avg cost, current price, unrealized P&L, % change
- **Trade bar** — simple input area: ticker field, quantity field, buy button, sell button. Market orders, instant fill. Errors from the API are shown inline.
- **AI chat panel** — docked/collapsible sidebar. Message input, scrolling conversation history (loaded from `GET /api/chat`), loading indicator while waiting for LLM response. Each trade and watchlist change is shown inline with its status: a confirmation if executed, the error if failed.
- **Header** — portfolio total value (updating live), connection status indicator, cash balance

### Technical Notes

- Use `EventSource` for SSE connection to `/api/stream/prices`
- Connection status follows `EventSource.readyState`: `OPEN` = green, `CONNECTING` = yellow, `CLOSED` = red. Do not infer it from message age
- Between portfolio fetches, recompute position values, P&L and total value in the browser from streamed prices. Refetch after trades and chat actions
- Charts: Lightweight Charts (canvas) for the main chart, P&L chart and sparklines; Recharts `Treemap` (SVG) for the heatmap. Lightweight Charts has no treemap
- Price flash effect: on receiving a new price, briefly apply a CSS class with background color transition, then remove it
- In production all API calls go to the same origin (`/api/*`), so no CORS configuration is needed. For `next dev`, proxy `/api/*` to `http://localhost:8000` with a development-only rewrite, since rewrites are not supported in a static export
- Tailwind CSS for styling with a custom dark theme

---

## 11. Docker & Deployment

### Multi-Stage Dockerfile

```
Stage 1: Node 24 slim
  - Copy frontend/
  - npm ci && npm run build (produces static export)

Stage 2: Python 3.12 slim
  - Install uv
  - Copy backend/
  - uv sync --frozen (install Python dependencies from lockfile)
  - Copy frontend build output into a static/ directory
  - Set DB_PATH=/app/db/finally.db
  - Expose port 8000
  - CMD: uvicorn serving FastAPI app, single worker
```

FastAPI serves the static frontend files and all API routes on port 8000. API routes are registered before the static files, which are mounted at `/`.

### Docker Volume

The SQLite database persists in a named Docker volume, mounted at `/app/db`:

```bash
docker run -v finally-data:/app/db -p 127.0.0.1:8000:8000 --env-file .env finally
```

The port is published on localhost only. The app has no authentication, so anyone who can reach it can trade and spend the OpenRouter credit. Cloud deployment is out of scope for the same reason.

### Start/Stop Scripts

**`scripts/start_mac.sh`** (macOS/Linux):
- Creates `.env` from `.env.example` if it does not exist
- Builds the Docker image if not already built (or if `--build` flag passed)
- Runs the container with the volume mount, port mapping, and `.env` file
- Prints the URL to access the app
- Optionally opens the browser

**`scripts/stop_mac.sh`** (macOS/Linux):
- Stops and removes the running container
- Does NOT remove the volume (data persists)

**`scripts/start_windows.ps1`** / **`scripts/stop_windows.ps1`**: PowerShell equivalents for Windows.

All scripts should be idempotent — safe to run multiple times. There is no `docker-compose.yml`; the scripts cover the same need.

---

## 12. Testing Strategy

### Unit Tests (within `frontend/` and `backend/`)

**Backend (pytest)**:
- Market data: simulator generates valid prices, GBM math is correct, Massive API response parsing works on real library objects, both implementations conform to the abstract interface
- Portfolio: trade execution logic, P&L calculations, edge cases (selling more than owned, buying with insufficient cash, selling at a loss, selling out completely, invalid quantities)
- Tracked tickers: removing a held ticker from the watchlist keeps its price; selling an unwatched position stops tracking it
- LLM: structured output parsing handles all valid schemas, graceful handling of malformed responses, missing key and timeouts, trade validation within chat flow, action ordering and partial failure
- API routes: correct status codes, response shapes, error handling

**Frontend (React Testing Library or similar)**:
- Component rendering with mock data
- Price flash animation triggers correctly on price changes
- Watchlist CRUD operations
- Portfolio display calculations
- Chat message rendering, action status and loading state

### E2E Tests (in `test/`)

**Infrastructure**: Playwright runs from the host against the production Docker image. Each run starts a new container without a volume, so it gets a fresh database, and publishes it on port 8001 to avoid clashing with a running app.

**Environment**: Tests run with `LLM_MOCK=true` and no `MASSIVE_API_KEY`.

**Assertions**: Simulated prices are random, so check directions and relationships (cash decreased, position appeared, heatmap color matches the sign of the P&L), never exact prices or values.

**Key Scenarios**:
- Fresh start: default watchlist appears, $10k balance shown, prices are streaming
- Add and remove a ticker from the watchlist
- Buy shares: cash decreases, position appears, portfolio updates
- Sell shares: cash increases, position updates or disappears
- Remove a held ticker from the watchlist: its position still shows a live price and can be sold
- Portfolio visualization: heatmap renders with correct colors, P&L chart has data points
- AI chat (mocked): send a message, receive a response, trade execution appears inline; a rejected trade shows its error
- SSE resilience: restart the test container and verify the status dot changes and the stream reconnects

---

## 13. Build Order

1. Repository setup
   - `.gitignore`: remove the `lib/` rule, which would silently exclude `frontend/lib/` and `frontend/src/lib/`; add `db/finally.db*`, `node_modules/`, `.next/` and `out/`
   - Add `.env.example` and `db/.gitkeep`
2. Required market data changes (section 6)
3. Database, then the portfolio and watchlist services, then REST routes
4. In parallel: the frontend against the contract in section 8, and chat, starting with mock mode
5. Docker packaging and scripts, then E2E tests
