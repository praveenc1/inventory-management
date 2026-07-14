# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System Demo with GitHub integration - Full-stack application with Vue 3 frontend, Python FastAPI backend, and in-memory mock data (no database).

> ⚠️ **This repository and any fork you create are PUBLIC.** Do not commit credentials, internal hostnames, or private registry URLs. `client/.npmrc` pins the public npm registry and `client/package-lock.json` is gitignored to prevent locally-configured registries from leaking into commits — leave both in place.

## Critical Tool Usage Rules

### Subagents
Use the Task tool with these specialized subagents for appropriate tasks:

- **vue-expert**: Use for Vue 3 frontend features, UI components, styling, and client-side functionality
  - Examples: Creating components, fixing reactivity issues, performance optimization, complex state management
  - **MANDATORY RULE: ANY time you need to create or significantly modify a .vue file, you MUST delegate to vue-expert**
- **code-reviewer**: Use after writing significant code to review quality and best practices
- **security-auditor**: Use for fast security review of critical vulnerabilities in changed files
- **Explore**: Use for understanding codebase structure, searching for patterns, or answering questions about how components work
- **general-purpose**: Use for complex multi-step tasks or when other agents don't fit

### Skills
- **backend-api-test** skill: Use when writing or modifying tests in `tests/backend` directory with pytest and FastAPI TestClient

### MCP Tools
- **ALWAYS use GitHub MCP tools** (`mcp__github__*`) for ALL GitHub operations
  - Exception: Local branches only - use `git checkout -b` instead of `mcp__github__create_branch`
- **ALWAYS use Playwright MCP tools** (`mcp__playwright__*`) for browser testing
  - Test against: `http://localhost:3000` (frontend), `http://localhost:8001` (API)

## Stack
- **Frontend**: Vue 3 + Composition API + Vite (port 3000)
- **Backend**: Python FastAPI (port 8001)
- **Data**: JSON files in `server/data/` loaded via `server/mock_data.py`

## Commands

**Start both servers (preferred):** use the `/start` slash command, or `./scripts/start.sh` (macOS/Linux only — kills anything on 3000/8001 first). Stop with `/stop` or `./scripts/stop.sh`.

**Manual backend:**
```bash
cd server
uv sync              # installs deps from pyproject.toml into .venv
uv run python main.py
# http://localhost:8001, docs at /docs
```

**Manual frontend:**
```bash
cd client
npm install
npm run dev
# http://localhost:3000
```

**Production build:** `cd client && npm run build` → output in `client/dist/`

**Backend tests** (pytest, run from `tests/`, not `server/`):
```bash
cd tests
uv run pytest -v                                              # all tests
uv run pytest backend/test_inventory.py -v                    # one file
uv run pytest backend/test_inventory.py::TestInventoryEndpoints::test_get_all_inventory -v  # one test
uv run pytest --cov=../server --cov-report=html               # with coverage
```
There is no frontend test suite (no vitest/jest configured in `client/package.json`).

## Architecture

### Nested CLAUDE.md files
`server/CLAUDE.md` and `client/CLAUDE.md` hold stack-specific implementation conventions (Pydantic model patterns, FastAPI filter/error-handling idioms, Vue Composition API structure, chart/number-formatting helpers). Read this root file for cross-cutting concerns; consult the nested file when working deeply within one stack.

### Filter system and data flow
Four filters — Time Period, Warehouse, Category, Order Status — apply across almost every view:
- Filter state lives in `client/src/composables/useFilters.js` as **module-level singleton refs** (not per-component state), so every view shares one filter selection without prop drilling or a store library.
- `getCurrentFilters()` maps UI state to API query params, including renaming `selectedPeriod` → `month`.
- `client/src/api.js` is the single point of contact with the backend — every view goes through it rather than calling axios directly.
- On the backend, `server/main.py` applies two shared helpers before Pydantic validation: `apply_filters()` (warehouse/category/status) and `filter_by_month()` (accepts either a literal month like `2025-01` or a quarter like `Q1-2025`, resolved via `QUARTER_MAP`).
- Inventory has no time dimension — `/api/inventory` never applies `filter_by_month` because inventory items carry no `order_date`.
- Raw data lives in refs (`allOrders`, `inventoryItems`); everything derived (totals, filtered subsets, chart data) must be a computed property, not recomputed imperatively.

### Mock data lifecycle
`server/mock_data.py` loads every `server/data/*.json` file once at import time into module-level lists (`inventory_items`, `orders`, etc.) — this is the entire "database." Any writes made through the API do not persist; restarting the server reloads straight from JSON. When a JSON file's shape changes, the matching Pydantic model in `server/main.py` must be updated too, or `response_model` validation fails as an opaque 500.

### Known frontend/backend gap
`client/src/api.js` exposes `getTasks`/`createTask`/`deleteTask`/`toggleTask` and `createPurchaseOrder`/`getPurchaseOrderByBacklogItem`, targeting `/api/tasks` and `/api/purchase-orders` — but `server/main.py` implements neither route (it only reads the `purchase_orders` JSON to compute a `has_purchase_order` flag on backlog items). No component currently calls these `api.js` methods, so this is dead code rather than a live bug — but don't assume they work if you wire a component up to them; the backend routes need to be built first.

### i18n and mock auth
- `client/src/composables/useI18n.js` + `client/src/locales/{en,ja}.js` drive all translated UI strings.
- `client/src/composables/useAuth.js` has no real authentication — `isAuthenticated` is hardcoded `true`, `logout()` just shows an alert, and there is no login flow or backend auth endpoint. The mock current user (name, job title, task list) is itself locale-aware and re-derives from `currentLocale`.

## API Endpoints
- `GET /api/inventory` - Filters: warehouse, category
- `GET /api/inventory/{id}` - Single item, 404 if missing
- `GET /api/orders` - Filters: warehouse, category, status, month (accepts `YYYY-MM` or `Q1-2025`..`Q4-2025`)
- `GET /api/orders/{id}` - Single order, 404 if missing
- `GET /api/dashboard/summary` - All filters
- `GET /api/demand`, `/api/backlog` - No filters
- `GET /api/spending/summary|monthly|categories|transactions`
- `GET /api/reports/quarterly`, `/api/reports/monthly-trends`

Valid filter values: warehouses (San Francisco, London, Tokyo), categories (Circuit Boards, Sensors, Power Supplies, Connectors, Mechanical Components), statuses (Delivered, Shipped, Processing, Backordered).

## Common Issues
1. Use unique keys in v-for (not `index`) - use `sku`, `month`, etc.
2. Validate dates before `.getMonth()` calls
3. Update Pydantic models when changing JSON data structure
4. Inventory filters don't support month (no time dimension)
5. Revenue goals: $800K/month single, $9.6M YTD all months
6. `uv sync` in `server/` prints a deprecation warning for `tool.uv.dev-dependencies` in `pyproject.toml` — harmless, ignore unless doing a dependency-management cleanup

## File Locations
- Views: `client/src/views/*.vue`
- Components: `client/src/components/*.vue`
- Composables: `client/src/composables/*.js`
- API Client: `client/src/api.js`
- Backend: `server/main.py`, `server/mock_data.py`
- Data: `server/data/*.json`
- Backend tests: `tests/backend/*.py` (run from `tests/`, config in `tests/pytest.ini`)
- Styles: `client/src/App.vue`

## Design System
- Colors: Slate/gray (#0f172a, #64748b, #e2e8f0)
- Status: green/blue/yellow/red
- Charts: Custom SVG, CSS Grid for layouts
- No emojis in UI
