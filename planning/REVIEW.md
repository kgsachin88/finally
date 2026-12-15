# Review of PLAN.md

Reviewed 2026-12-14 against the working-tree version of `planning/PLAN.md` and the code in `backend/`.

**Verdict:** the spec is close to buildable. The single-user schema, tracked-ticker rule, single error format and honest "message precedes actions" model are sound, and the arithmetic in the section 8 examples is correct. Fix the four High items before agents start. Most Medium items are one-sentence additions.

**How claims were checked**

- **Ran:** small scripts against `app/market` using the versions pinned in `uv.lock` (massive 2.2.0, FastAPI 0.128.7, Starlette 0.52.1, uvicorn 0.40.0), on Python 3.13 rather than the planned 3.12. All 73 existing tests pass there.
- **Read:** the Massive, Next.js, OpenRouter, Lightweight Charts and EventSource documentation.
- **Not tested:** Docker builds, the live Massive and OpenRouter APIs, and anything in a browser. Findings that rest on inference say so.

## High

### H1. Massive timestamps are unspecified on the path most users will take (section 6, change 1 and 2)

**Problem.** Change 1 says to use `sip_timestamp`, which exists only on `last_trade`. The plan itself says last trade is missing on some plans, and then `snap.last_trade` is `None`. The fallback prices have different timestamps, and the plan names none of them:

| Price source | Timestamp available |
|---|---|
| `last_trade.price` | `last_trade.sip_timestamp`, nanoseconds |
| `min.close` | `min.timestamp`, milliseconds (per the documentation's sample values) |
| `day.close`, `prev_day.close` | no documented time of last update; the snapshot has `updated`, nanoseconds |

Mixing them can also move a ticker's time backwards when the source changes between polls. Lightweight Charts requires each `update()` time to be equal to or later than the last one.

**Fix.** Simplest: define `timestamp` as the time the backend recorded the price (`time.time()`) in both modes. That removes all unit conversion and is monotonic in practice. Mention in the UI or README that Starter and Developer prices are 15 minutes delayed. If exchange time is wanted, specify the table above plus a "never go backwards" rule.

### H2. A removed ticker can come back from an in-flight Massive poll (section 6, missing from the change list)

**Problem.** `_poll_once()` fetches in a thread, then writes every returned snapshot to the cache. If `remove_ticker()` runs during the fetch, the poll writes the ticker back. Reproduced: after removal, tracked tickers were `['AAPL']` but the cache held `['AAPL', 'TSLA']`. Nothing removes that entry later. It is streamed indefinitely with a frozen price, and a trade check that only looks for a cached price would fill on it.

**Fix.** Add change 6: skip snapshots whose ticker is no longer tracked when writing results, with a test. State in Trade Rules that "tracked" is checked against the watchlist and positions, not the cache.

### H3. "Add and buy in one message" always fails in Massive mode (sections 6, 8 and 9)

**Problem.** The fixed action order and the system prompt ("add a ticker in the same response when trading one that is not tracked") exist to make this work. In the simulator it does, because `add_ticker()` seeds the cache. In Massive mode the ticker has no price until the next poll, up to 15 seconds later, so the trade fails with `price_unavailable`. The error message then suggests adding a ticker that was just added.

**Fix.** Have Massive `add_ticker()` fetch that ticker immediately, and await it with a short timeout. Cost is one extra API call per addition. Update the `interface.py` docstring and the "until the next poll" sentence. Otherwise, document the limitation and use separate messages for "not tracked" and "awaiting price".

### H4. No `.dockerignore`, and the bind address is not stated (sections 4, 11 and 13)

**Problem.**

- `.dockerignore` does not exist and is not in the directory tree or build order. `Copy backend/` would bring in a host `.venv` (Windows or macOS binaries), and `Copy frontend/` would bring in `node_modules` and `.next`. The build context would also include `.env`.
- "CMD: uvicorn serving FastAPI app" omits the host. Uvicorn defaults to `127.0.0.1`, which is unreachable through Docker's published port. The section's emphasis on localhost publishing makes this mistake more likely.

**Fix.** Add `.dockerignore` to sections 4 and 13, covering `.env`, `.git`, `**/.venv`, `**/node_modules`, `**/.next`, `**/out`, `db/` and `test/`. Spell out `--host 0.0.0.0 --port 8000`, and say that only the `-p 127.0.0.1:` mapping restricts access.

## Medium

### M1. The development proxy advice is incomplete (section 10)

**Problem.** Next.js documents rewrites as unsupported with `output: 'export'` and says using them in `next dev` causes an error. Making only the rewrite development-only is therefore not enough. Community reports also describe Next.js compression buffering SSE; this was not confirmed for rewrites.

**Fix.** Specify that `output: 'export'` is set only for the production build and `rewrites` only in development. Have the frontend agent check early that prices stream through the proxy. If they arrive in bursts, set `compress: false` in development and add `no-transform` to the stream's `Cache-Control`.

### M2. "Client handles reconnection automatically" is only partly true (sections 6, 10 and 12)

**Problem.** The browser retries after network errors. On a non-200 response or wrong content type it moves to `CLOSED` and never retries. A proxy returning 500 while the backend restarts would leave the app red until a page refresh. `readyState` also has no change event, so "follows `readyState`" does not say when to read it.

**Fix.** State: update status in `onopen` and `onerror`; if `readyState` is `CLOSED`, create a new `EventSource` after a few seconds.

### M3. Placeholder key and authentication errors are not covered (sections 5, 9 and 11)

**Problem.** The start script copies `.env.example`, whose key is `your-openrouter-api-key-here`. That is non-empty, so the "not configured" branch never runs on the default first launch. The call fails with an authentication error, which is absent from the Failure Handling list (missing key, timeout, rate limit, invalid JSON).

**Fix.** Leave `OPENROUTER_API_KEY=` empty in `.env.example` and section 5. Change Failure Handling to "any LLM error". State that `LLM_MOCK=true` takes precedence over a missing key. Also note that `.env` values must be unquoted, because Docker's `--env-file` keeps quotes while `python-dotenv` strips them.

### M4. The P&L chart has no refresh rule (section 10)

**Problem.** The plan says to refetch after trades and chat actions, but only in the context of the portfolio. Nothing says when `/api/portfolio/history` is refetched, so the 30-second snapshots may not appear until the page reloads. The watchlist after a chat action is also unspecified.

**Fix.** Add: refetch history every 30 seconds and after each trade; refetch portfolio, history and watchlist after any chat response with actions.

### M5. The flash trigger is ambiguous (sections 2, 8 and 10)

**Problem.** Each event contains all tickers and is sent when *any* ticker changes. A ticker that did not change is resent with its old `direction: "up"` and `change`. This happens when a ticker is added between ticks, for example. Flashing on `direction` or "on receiving a new price" would flash unchanged rows. The server also samples a 500ms producer every 500ms, so it can skip an update, and `previous_price` is then not the price the client last saw.

**Fix.** Specify that the browser compares each price with the last one it received for that ticker, and flashes only on a difference. Once it does, the stream's `change`, `change_percent` and `direction` have no stated consumer, so consider dropping them from the contract.

### M6. Very small trades lose money or misbehave (section 8, Trade Rules)

**Problem.**

- Any quantity above 0 is accepted, but a remaining quantity below `1e-6` deletes the row. Buying `0.0000005` shares takes cash and leaves no position.
- "Sells need enough shares" has no tolerance. After fractional buys, floating-point error or a rounded quantity shown in the UI can make "sell all" fail or leave dust.

**Fix.** Require `quantity >= 1e-6`, allow a sell to exceed the holding by up to `1e-6` (treated as selling everything), and have the UI show up to 6 decimals.

### M7. Concurrent trades are not addressed (sections 7 and 8)

**Problem.** Trades can arrive from REST and chat at once. FastAPI runs plain `def` endpoints in a thread pool, so two handlers can both pass the cash check before either writes. "In one transaction" covers the writes but does not mention the checks. Deciding whether to stop tracking has the same problem, because it spans the database and the market data source.

**Fix.** State that the checks are inside the transaction, and that one process-wide `asyncio.Lock` covers each trade or watchlist change, including its tracking update. Do not hold it during the LLM call. This works because there is one worker.

### M8. The stream router is a module-level singleton (section 6, missing from the change list)

**Problem.** `create_stream_router()` adds its route to a shared module-level `router`. Calling it twice returned the same object with two `/prices` routes, and the first one, bound to the first cache, wins. Any API test suite that builds an app per test would stream from a stale cache. `stream.py` has no tests today.

**Fix.** Add to the change list: create the `APIRouter` inside the function, and test the payload and keep-alive.

### M9. Static files: path, missing directory and API 404s (sections 8 and 11)

**Problem.**

- `StaticFiles` raises `RuntimeError` when its directory is missing, so the backend will not start in local development or tests before a frontend build.
- The path relative to the package is not given, and `html=True` is needed for `/` to serve `index.html`.
- With the mount at `/`, unknown API paths return `{"detail": "Not Found"}` and wrong methods `{"detail": "Method Not Allowed"}`. Neither matches the error format; the plan converts only validation errors.

**Fix.** Give the path, mount with `html=True` only if the directory exists, and register the error handler for Starlette's `HTTPException` as well. Add `internal_error` (500) and `method_not_allowed` (405) to the table.

### M10. Structured output details will cause divergence (section 9)

**Problem.**

- `provider.order` in the skill is a preference. OpenRouter falls back to other providers by default, and providers that do not support a parameter may ignore it. Structured output and the 30-second budget are then not assured.
- `trades` and `watchlist_changes` are optional, while strict JSON schema modes commonly require every field.
- If quantity or ticker rules are put in the Pydantic model, one bad trade makes the whole response "invalid JSON". That contradicts "each action succeeds or fails on its own".

**Fix.** Add `require_parameters: true`, and decide explicitly whether fallback is allowed. Ask the LLM for all three fields with empty arrays, but default missing ones when parsing. Keep the model loose and leave validation to the shared services.

### M11. Chat persistence gaps (sections 8 and 9)

**Problem.**

- The user message is stored in step 7, after the trades in step 6. A crash between them leaves trades with no chat record, and a refresh during the call loses the message.
- Failure replies have to be stored, because the response is "the stored assistant message". They then occupy the 20-message LLM context as noise.
- No maximum message length is given for a paid API call.

**Fix.** Store the user message before the LLM call, after loading history. Say whether failure replies are stored; if so, leave them out of the prompt. Limit messages to, for example, 4,000 characters.

## Low

### L1. Documentation agents will read is stale (section 13)

`README.md` still shows `-p 8000:8000` (published on all interfaces), marks the OpenRouter key as required, and describes lazy database initialization. `MARKET_DATA_SUMMARY.md` says "all issues resolved", and the root `CLAUDE.md` calls the component completed, both contradicting section 6. `backend/CLAUDE.md` will need the new `PriceUpdate` fields. **Fix:** add a documentation step to section 13.

### L2. Dependencies are described as present but are not (sections 5 and 9)

`python-dotenv` "is a direct dependency", but it is absent from `backend/pyproject.toml` and only arrives transitively. `litellm` and `pydantic` are not listed there either. `massive>=1.0.0` is too loose for a fix tied to 2.2.0 field names. **Fix:** list these in section 13.

### L3. Shell scripts will break if checked out with CRLF (sections 11 and 13)

This repository has `core.autocrlf=true` and no `.gitattributes`. A `start_mac.sh` with CRLF endings fails on its first line under WSL or Linux. **Fix:** add `*.sh text eol=lf`, and commit the scripts with the executable bit.

### L4. Start scripts can run stale images (section 11)

Scripts build only if no image exists, so after pulling new code the old app runs silently. They also do not say what happens when a container is already running. **Fix:** always run `docker build`, which is fast when cached, and drop the `--build` flag. Use a fixed container name and replace any existing container. Resolve paths from the script's location.

### L5. Held but unwatched tickers cannot be charted (sections 6 and 10)

Only a watchlist click selects a chart, although the plan deliberately allows held tickers off the watchlist. **Fix:** let a click on a positions row or heatmap tile select it too. Buffer prices for all streamed tickers from page load, with a limit such as 3,600 points each. Without one, a ticker gains about 7,200 points an hour.

### L6. Permanently unpriced positions stop all snapshots (section 7)

The portfolio endpoint values an unpriced position at `avg_cost`, but snapshots are skipped. After a restart, one delisted holding in Massive mode would freeze the P&L chart indefinitely. **Fix:** skip for at most the first minute or so after startup, then use `avg_cost` as the endpoint does.

### L7. Mock mode cannot test the hard cases and can misfire (section 9)

It returns at most one action, so action ordering and partial failure cannot be exercised end to end. "Remove the ticker" also matches `remove <ticker>` with ticker `THE`. **Fix:** collect all matches instead of the first, and either require the ticker to be uppercase in the message or define the regex exactly. Keep ordering tests as unit tests with a stubbed LLM if one action is preferred.

### L8. Small contract gaps (section 8)

- `DELETE /api/watchlist/{ticker}` with a malformed ticker: 422 or 404? Suggest 422, as for other bad tickers.
- `reference_price` and `day_change_percent` when Massive returns no previous close: say they can be `null` while `price` is set.
- The size of the watchlist is unlimited, and the LLM is told to manage it "proactively". Suggest a limit of 50, matching the `n < 50` assumption in `simulator.py`, and wording such as "when the user asks or agrees".
- `cache.remove()` does not bump `version`, so a removal does not trigger an event. Harmless if the UI follows section 6, but change detection should not rely on it.

### L9. Minor wording and setup

- Section 3 says "no docker-compose for production", while section 11 says there is none at all. Use the latter.
- Section 13's `.gitignore` list should include Playwright's `test-results/` and `playwright-report/`.
- The first Massive poll is awaited in `start()`. The library uses 10-second timeouts and 3 retries, so an unreachable API could delay startup by tens of seconds. Consider running it in the background.

## Earlier decisions, reassessed

| Decision | View |
|---|---|
| Single-user schema, no `user_id` | Keep. Nothing in scope used it |
| No docker-compose | Keep. Two scripts and one container do not need it |
| Unix timestamps throughout | Keep, with the meaning of `timestamp` fixed (H1) |
| Tracked = watchlist plus positions | Keep. Needs H2 and M7 to be reliable |
| Additions, then trades, then removals | Keep. Only works in Massive mode with H3. Tell the LLM to list sells before the buys they fund |
| Contract in section 8 | Keep. The most valuable part of the revision |

## Suggested simplifications

1. Use backend time for all price timestamps (H1).
2. Drop `change`, `change_percent` and `direction` from the stream contract if nothing reads them (M5).
3. Always build in the start scripts instead of supporting `--build` (L4).
