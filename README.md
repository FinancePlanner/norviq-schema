# Finance Planner Schema (Bruno Collection)

This repository contains the **Bruno** collection that documents and exercises the HTTP API for the **Finance Planner** backend (collection name: **StockPlanBackend**).

Think of this repo as the project’s “schema”/contract for the backend API:
- Endpoint paths, methods, and grouping by domain
- Example request/response payloads
- Auth flows (JWT access token + refresh token)
- Environments (e.g., local `docker-compose`)

## What’s inside

- `Auth/` – registration, login, refresh, password reset, current user
- `Brokers/` – broker connections, holdings, imports (CSV), IBKR sync trigger
- `Health/` – basic uptime checks
- `MarketData/` – quotes, FX rates, symbol search, price history
- `News/` – CRUD for saved news items
- `Portfolio/` – summary, performance, PnL, lots, transactions
- `Research/` – CRUD for research notes
- `Statistics/` – overview, market, portfolio, watchlist, and stock analytics endpoints
- `Stocks/` – CRUD for stock holdings
- `Targets/` – CRUD for targets
- `Watchlist/` – CRUD for watchlist items

## Getting started

1. Install Bruno and open this folder as a collection.
2. Select an environment in Bruno:
   - `environments/Local (docker-compose).bru` → `baseUrl = http://localhost:8080`
   - `environments/Relative base URL.bru` → set `baseUrl` to whatever host you’re targeting
3. Run `Auth/Login and receive tokens` to populate `{{token}}` (used by most authenticated requests).

> Note: The login request includes a post-response script that stores the returned access token into a runtime variable named `token` (and may also persist tokens into the selected environment).

## Endpoint catalog

All URLs are written relative to `{{baseUrl}}`.

| Group | Request | Method | URL | File |
|---|---|---:|---|---|
| Auth | Get current user | GET | `{{baseUrl}}/auth/me` | `Auth/Get current user.bru` |
| Auth | Issue a password reset code | POST | `{{baseUrl}}/auth/forgot-password` | `Auth/Issue a password reset code.bru` |
| Auth | Login and receive tokens | POST | `{{baseUrl}}/auth/login` | `Auth/Login and receive tokens.bru` |
| Auth | Refresh tokens using a refresh token | POST | `{{baseUrl}}/auth/refresh` | `Auth/Refresh tokens using a refresh token.bru` |
| Auth | Register a new user | POST | `{{baseUrl}}/auth/register` | `Auth/Register a new user.bru` |
| Auth | Resend a password reset code | POST | `{{baseUrl}}/auth/resend-reset` | `Auth/Resend a password reset code.bru` |
| Auth | Reset password using a reset code | POST | `{{baseUrl}}/auth/reset-password` | `Auth/Reset password using a reset code.bru` |
| Brokers | List broker connections | GET | `{{baseUrl}}/brokers` | `Brokers/List broker connections.bru` |
| Brokers | Get a broker connection | GET | `{{baseUrl}}/brokers/:provider` | `Brokers/Get a broker connection.bru` |
| Brokers | List broker holdings | GET | `{{baseUrl}}/brokers/holdings` | `Brokers/List broker holdings.bru` |
| Brokers | Trigger an IBKR sync run | POST | `{{baseUrl}}/brokers/ibkr/sync` | `Brokers/Trigger an IBKR sync run.bru` |
| Brokers | Upload a CSV and preview parsed rows | POST | `{{baseUrl}}/brokers/import/csv` | `Brokers/Upload a CSV and preview parsed rows.bru` |
| Brokers | Upload a CSV and upsert stocks | POST | `{{baseUrl}}/brokers/import/csv/commit` | `Brokers/Upload a CSV and upsert stocks.bru` |
| Health | Health check root | GET | `{{baseUrl}}/` | `Health/Health check root.bru` |
| Health | Hello world | GET | `{{baseUrl}}/hello` | `Health/Hello world.bru` |
| MarketData | Get a quote for a symbol | GET | `{{baseUrl}}/quote/:symbol` | `MarketData/Get a quote for a symbol.bru` |
| MarketData | Get an FX rate | GET | `{{baseUrl}}/fx` | `MarketData/Get an FX rate.bru` |
| MarketData | Get price history for a symbol | GET | `{{baseUrl}}/history/:symbol` | `MarketData/Get price history for a symbol.bru` |
| MarketData | Search symbols/companies | GET | `{{baseUrl}}/search` | `MarketData/Search symbols-companies.bru` |
| News | List saved news items | GET | `{{baseUrl}}/news` | `News/List saved news items.bru` |
| News | Save a news item | POST | `{{baseUrl}}/news` | `News/Save a news item.bru` |
| News | Get a news item by id | GET | `{{baseUrl}}/news/:newsId` | `News/Get a news item by id.bru` |
| News | Update a news item | PUT | `{{baseUrl}}/news/:newsId` | `News/Update a news item.bru` |
| News | Delete a news item | DELETE | `{{baseUrl}}/news/:newsId` | `News/Delete a news item.bru` |
| Portfolio | List lots | GET | `{{baseUrl}}/lots` | `Portfolio/List lots.bru` |
| Portfolio | List transactions | GET | `{{baseUrl}}/transactions` | `Portfolio/List transactions.bru` |
| Portfolio | Portfolio performance points | GET | `{{baseUrl}}/portfolio/performance` | `Portfolio/Portfolio performance points.bru` |
| Portfolio | Portfolio summary | GET | `{{baseUrl}}/portfolio/summary` | `Portfolio/Portfolio summary.bru` |
| Portfolio | Profit and loss by symbol | GET | `{{baseUrl}}/pnl` | `Portfolio/Profit and loss by symbol.bru` |
| Research | Create a research note | POST | `{{baseUrl}}/research` | `Research/Create a research note.bru` |
| Research | Delete a research note | DELETE | `{{baseUrl}}/research/:researchId` | `Research/Delete a research note.bru` |
| Research | Get a research note by id | GET | `{{baseUrl}}/research/:researchId` | `Research/Get a research note by id.bru` |
| Research | List research notes | GET | `{{baseUrl}}/research` | `Research/List research notes.bru` |
| Research | Update a research note | PUT | `{{baseUrl}}/research/:researchId` | `Research/Update a research note.bru` |
| Statistics | Calendar performance statistics | GET | `{{baseUrl}}/statistics/stocks/calendar-performance` | `Statistics/Calendar performance statistics.bru` |
| Statistics | Contribution analysis statistics | GET | `{{baseUrl}}/statistics/stocks/contribution-analysis` | `Statistics/Contribution analysis statistics.bru` |
| Statistics | Currency split statistics | GET | `{{baseUrl}}/statistics/stocks/currency-split` | `Statistics/Currency split statistics.bru` |
| Statistics | Market statistics for tracked symbols | GET | `{{baseUrl}}/statistics/market` | `Statistics/Market statistics for tracked symbols.bru` |
| Statistics | Notes quality metrics | GET | `{{baseUrl}}/statistics/stocks/notes-quality` | `Statistics/Notes quality metrics.bru` |
| Statistics | Overview statistics for the authenticated user | GET | `{{baseUrl}}/statistics/overview` | `Statistics/Overview statistics for the authenticated user.bru` |
| Statistics | Scenario tracking statistics | GET | `{{baseUrl}}/statistics/stocks/scenario-tracking` | `Statistics/Scenario tracking statistics.bru` |
| Statistics | Sector allocation statistics | GET | `{{baseUrl}}/statistics/stocks/sector-allocation` | `Statistics/Sector allocation statistics.bru` |
| Statistics | Statistics for imported stocks | GET | `{{baseUrl}}/statistics/imported-stocks` | `Statistics/Statistics for imported stocks.bru` |
| Statistics | Statistics for looklist ideas | GET | `{{baseUrl}}/statistics/looklist` | `Statistics/Statistics for looklist ideas.bru` |
| Statistics | Statistics for watchlist symbols | GET | `{{baseUrl}}/statistics/watchlist` | `Statistics/Statistics for watchlist symbols.bru` |
| Statistics | Stock allocation statistics | GET | `{{baseUrl}}/statistics/stocks/allocation` | `Statistics/Stock allocation statistics.bru` |
| Statistics | Stock-level scorecard statistics | GET | `{{baseUrl}}/statistics/stocks/scorecard` | `Statistics/Stock-level scorecard statistics.bru` |
| Statistics | Volatility snapshot statistics | GET | `{{baseUrl}}/statistics/stocks/volatility-snapshot` | `Statistics/Volatility snapshot statistics.bru` |
| Statistics | Winners vs losers statistics | GET | `{{baseUrl}}/statistics/stocks/winners-losers` | `Statistics/Winners vs losers statistics.bru` |
| Stocks | Create a stock holding | POST | `{{baseUrl}}/stocks` | `Stocks/Create a stock holding.bru` |
| Stocks | Delete a stock holding | DELETE | `{{baseUrl}}/stocks/:stockId` | `Stocks/Delete a stock holding.bru` |
| Stocks | Get a stock holding by id | GET | `{{baseUrl}}/stocks/:stockId` | `Stocks/Get a stock holding by id.bru` |
| Stocks | List stocks | GET | `{{baseUrl}}/stocks` | `Stocks/List stocks.bru` |
| Stocks | Update a stock holding | PUT | `{{baseUrl}}/stocks/:stockId` | `Stocks/Update a stock holding.bru` |
| Targets | Create a target | POST | `{{baseUrl}}/targets` | `Targets/Create a target.bru` |
| Targets | Delete a target | DELETE | `{{baseUrl}}/targets/:targetId` | `Targets/Delete a target.bru` |
| Targets | List targets | GET | `{{baseUrl}}/targets` | `Targets/List targets.bru` |
| Targets | Update a target | PUT | `{{baseUrl}}/targets/:targetId` | `Targets/Update a target.bru` |
| Watchlist | Add a symbol to the watchlist | POST | `{{baseUrl}}/watchlist` | `Watchlist/Add a symbol to the watchlist.bru` |
| Watchlist | Delete a watchlist item | DELETE | `{{baseUrl}}/watchlist/:watchlistId` | `Watchlist/Delete a watchlist item.bru` |
| Watchlist | List watchlist items | GET | `{{baseUrl}}/watchlist` | `Watchlist/List watchlist items.bru` |
