# Finance Planner Schema (Bruno Collection)

This repository contains the **Bruno** collection for the **StockPlanBackend** HTTP API.

Use it as the API contract companion for:
- Request paths and methods
- Example request and response payloads
- Auth flows with bearer and refresh tokens
- Direct Finnhub reference requests with API-key auth
- Local and custom Bruno environments

## What’s inside

- `Auth/` - registration, login, refresh, password reset, current user
- `Brokers/` - broker connections, holdings, CSV import, IBKR sync
- `Dashboard/` - aggregated home dashboard payload
- `FMP/` - direct FMP reference requests for cash flow, balance sheet, ratios, growth, grades, and sector performance
- `Finnhub/` - direct Finnhub reference requests for quote, search, company news, basic financials, candles, profile, FX rates, and the backend news webhook
- `Health/` - `/health`, `/v1`, and `/v1/hello`
- `MarketData/` - quotes, batch quotes, FX, symbol search, detail/history/news lookups
- `News/` - saved news CRUD, tracked-symbol feed, provider sync
- `Portfolio/` - summary, performance, PnL, lots, transactions
- `Research/` - research note CRUD
- `Statistics/` - overview, market, watchlist, looklist, and stock analytics
- `Stocks/` - stock CRUD, bulk create, valuation CRUD
- `Targets/` - target CRUD
- `UserProfile/` - authenticated profile CRUD and id-based profile routes
- `Watchlist/` - watchlist CRUD, CSV import, and status updates

## Getting started

1. Install Bruno and open this folder as a collection.
2. Select an environment:
   - `environments/Local (docker-compose).bru` -> `baseUrl = http://localhost:8080`
   - `environments/Relative base URL.bru` -> set `baseUrl` to the target host
3. Set `{{FINNHUB_API_KEY}}` in the selected Bruno environment if you want to run the direct Finnhub requests.
4. Set `{{FMP_API_KEY}}` in the selected Bruno environment if you want to run the direct FMP requests.
5. Set `FINNHUB_API_KEY` on the backend if you want `POST {{baseUrl}}/v1/news/sync` to use Finnhub as the configured provider.
6. Set `FMP_API_KEY` on the backend if you want to run the FMP-backed market routes such as cash flow, balance sheet, ratios, grades, growth, and sector performance.
7. If you are wiring Finnhub webhooks through the backend, also set `{{FINNHUB_WEBHOOK_URL}}` and `{{FINNHUB_WEBHOOK_SECRET}}`.
8. Run `Auth/Login and receive tokens` to populate `{{token}}` for authenticated backend requests.

Most backend routes are mounted under `{{baseUrl}}/v1`. The health check lives at `{{baseUrl}}/health`.

## Authentication

Backend requests in this collection use bearer auth with `{{token}}`.

All direct Finnhub GET requests require either:
- `token={{FINNHUB_API_KEY}}` in the query string
- `X-Finnhub-Token: {{FINNHUB_API_KEY}}` as a header

You can find the API key in the Finnhub Dashboard.

The Finnhub request files in this collection default to the query-parameter form so they work immediately once `{{FINNHUB_API_KEY}}` is set.

The Finnhub webhook request uses:
- `POST {{FINNHUB_WEBHOOK_URL}}`
- `X-Finnhub-Secret: {{FINNHUB_WEBHOOK_SECRET}}`

`POST {{baseUrl}}/v1/news/sync` is different from the direct Finnhub requests:
- it authenticates with backend bearer auth
- it uses the backend's configured provider
- when Finnhub is the provider, the backend must have `FINNHUB_API_KEY` configured

## Endpoint catalog

| Group | Request | Method | URL | File |
|---|---|---:|---|---|
| Auth | Get current user | GET | `{{baseUrl}}/v1/auth/me` | `Auth/Get current user.bru` |
| Auth | Issue a password reset code | POST | `{{baseUrl}}/v1/auth/forgot-password` | `Auth/Issue a password reset code.bru` |
| Auth | Login and receive tokens | POST | `{{baseUrl}}/v1/auth/login` | `Auth/Login and receive tokens.bru` |
| Auth | Refresh tokens using a refresh token | POST | `{{baseUrl}}/v1/auth/refresh` | `Auth/Refresh tokens using a refresh token.bru` |
| Auth | Register a new user | POST | `{{baseUrl}}/v1/auth/register` | `Auth/Register a new user.bru` |
| Auth | Resend a password reset code | POST | `{{baseUrl}}/v1/auth/resend-reset` | `Auth/Resend a password reset code.bru` |
| Auth | Reset password using a reset code | POST | `{{baseUrl}}/v1/auth/reset-password` | `Auth/Reset password using a reset code.bru` |
| Brokers | Get a broker connection | GET | `{{baseUrl}}/v1/brokers/:provider` | `Brokers/Get a broker connection.bru` |
| Brokers | List broker connections | GET | `{{baseUrl}}/v1/brokers` | `Brokers/List broker connections.bru` |
| Brokers | List broker holdings | GET | `{{baseUrl}}/v1/brokers/holdings` | `Brokers/List broker holdings.bru` |
| Brokers | Trigger an IBKR sync run | POST | `{{baseUrl}}/v1/brokers/ibkr/sync` | `Brokers/Trigger an IBKR sync run.bru` |
| Brokers | Upload a CSV and preview parsed rows | POST | `{{baseUrl}}/v1/brokers/import/csv` | `Brokers/Upload a CSV and preview parsed rows.bru` |
| Brokers | Upload a CSV and upsert stocks | POST | `{{baseUrl}}/v1/brokers/import/csv/commit` | `Brokers/Upload a CSV and upsert stocks.bru` |
| Dashboard | Get aggregated home dashboard data | GET | `{{baseUrl}}/v1/dashboard` | `Dashboard/Get aggregated home dashboard data.bru` |
| FMP | Get cash flow statement | GET | `{{FMP_BASE_URL}}/stable/cash-flow-statement?symbol=AAPL&limit=5&period=FY&apikey={{FMP_API_KEY}}` | `FMP/Get cash flow statement.bru` |
| Finnhub | Get company profile 2 | GET | `{{FINNHUB_BASE_URL}}/stock/profile2?symbol=AAPL&token={{FINNHUB_API_KEY}}` | `Finnhub/Get company profile 2.bru` |
| Finnhub | Get company news | GET | `{{FINNHUB_BASE_URL}}/company-news?symbol=AAPL&from=2026-03-01&to=2026-03-30&token={{FINNHUB_API_KEY}}` | `Finnhub/Get company news.bru` |
| Finnhub | Get basic financials | GET | `{{FINNHUB_BASE_URL}}/stock/metric?symbol=AAPL&metric=all&token={{FINNHUB_API_KEY}}` | `Finnhub/Get basic financials.bru` |
| Finnhub | Get forex rates | GET | `{{FINNHUB_BASE_URL}}/forex/rates?base=USD&token={{FINNHUB_API_KEY}}` | `Finnhub/Get forex rates.bru` |
| Finnhub | Get quote | GET | `{{FINNHUB_BASE_URL}}/quote?symbol=AAPL&token={{FINNHUB_API_KEY}}` | `Finnhub/Get quote.bru` |
| Finnhub | Get stock candles | GET | `{{FINNHUB_BASE_URL}}/stock/candle?symbol=AAPL&resolution=D&from=1735976651&to=1738741451&token={{FINNHUB_API_KEY}}` | `Finnhub/Get stock candles.bru` |
| Finnhub | Search symbols-companies | GET | `{{FINNHUB_BASE_URL}}/search?q=apple&token={{FINNHUB_API_KEY}}` | `Finnhub/Search symbols-companies.bru` |
| Finnhub | Send news webhook | POST | `{{FINNHUB_WEBHOOK_URL}}` | `Finnhub/Send news webhook.bru` |
| Health | API root | GET | `{{baseUrl}}/v1` | `Health/API root.bru` |
| Health | Health check root | GET | `{{baseUrl}}/health` | `Health/Health check root.bru` |
| Health | Hello world | GET | `{{baseUrl}}/v1/hello` | `Health/Hello world.bru` |
| MarketData | Get a quote for a symbol | GET | `{{baseUrl}}/v1/quote/:symbol` | `MarketData/Get a quote for a symbol.bru` |
| MarketData | Get cash flow statement for a symbol | GET | `{{baseUrl}}/v1/market/cash-flow-statement/:symbol` | `MarketData/Get cash flow statement for a symbol.bru` |
| MarketData | Get basic financials for a symbol | GET | `{{baseUrl}}/v1/basic-financials/:symbol` | `MarketData/Get basic financials for a symbol.bru` |
| MarketData | Get an FX rate | GET | `{{baseUrl}}/v1/fx` | `MarketData/Get an FX rate.bru` |
| MarketData | Get price history for a symbol | GET | `{{baseUrl}}/v1/history/:symbol` | `MarketData/Get price history for a symbol.bru` |
| MarketData | Get quotes for multiple symbols | GET | `{{baseUrl}}/v1/quote/batch` | `MarketData/Get quotes for multiple symbols.bru` |
| MarketData | Get recent stock news by symbol | GET | `{{baseUrl}}/v1/market/news` | `MarketData/Get recent stock news by symbol.bru` |
| MarketData | Get stock detail summary by symbol | GET | `{{baseUrl}}/v1/market/details` | `MarketData/Get stock detail summary by symbol.bru` |
| MarketData | Get stock price history by symbol | GET | `{{baseUrl}}/v1/market/history` | `MarketData/Get stock price history by symbol.bru` |
| MarketData | Search symbols/companies | GET | `{{baseUrl}}/v1/search` | `MarketData/Search symbols-companies.bru` |
| News | Delete a news item | DELETE | `{{baseUrl}}/v1/news/:newsId` | `News/Delete a news item.bru` |
| News | Get a news item by id | GET | `{{baseUrl}}/v1/news/:newsId` | `News/Get a news item by id.bru` |
| News | List feed news for tracked symbols | GET | `{{baseUrl}}/v1/news/feed` | `News/List feed news for tracked symbols.bru` |
| News | List saved news items | GET | `{{baseUrl}}/v1/news` | `News/List saved news items.bru` |
| News | Save a news item | POST | `{{baseUrl}}/v1/news` | `News/Save a news item.bru` |
| News | Sync news items from configured provider | POST | `{{baseUrl}}/v1/news/sync` | `News/Sync news items from configured provider.bru` |
| News | Update a news item | PUT | `{{baseUrl}}/v1/news/:newsId` | `News/Update a news item.bru` |
| Portfolio | List lots | GET | `{{baseUrl}}/v1/lots` | `Portfolio/List lots.bru` |
| Portfolio | List transactions | GET | `{{baseUrl}}/v1/transactions` | `Portfolio/List transactions.bru` |
| Portfolio | Portfolio performance points | GET | `{{baseUrl}}/v1/portfolio/performance` | `Portfolio/Portfolio performance points.bru` |
| Portfolio | Portfolio summary | GET | `{{baseUrl}}/v1/portfolio/summary` | `Portfolio/Portfolio summary.bru` |
| Portfolio | Profit and loss by symbol | GET | `{{baseUrl}}/v1/pnl` | `Portfolio/Profit and loss by symbol.bru` |
| Research | Create a research note | POST | `{{baseUrl}}/v1/research` | `Research/Create a research note.bru` |
| Research | Delete a research note | DELETE | `{{baseUrl}}/v1/research/:researchId` | `Research/Delete a research note.bru` |
| Research | Get a research note by id | GET | `{{baseUrl}}/v1/research/:researchId` | `Research/Get a research note by id.bru` |
| Research | List research notes | GET | `{{baseUrl}}/v1/research` | `Research/List research notes.bru` |
| Research | Update a research note | PUT | `{{baseUrl}}/v1/research/:researchId` | `Research/Update a research note.bru` |
| Statistics | Calendar performance statistics | GET | `{{baseUrl}}/v1/statistics/stocks/calendar-performance` | `Statistics/Calendar performance statistics.bru` |
| Statistics | Contribution analysis statistics | GET | `{{baseUrl}}/v1/statistics/stocks/contribution-analysis` | `Statistics/Contribution analysis statistics.bru` |
| Statistics | Currency split statistics | GET | `{{baseUrl}}/v1/statistics/stocks/currency-split` | `Statistics/Currency split statistics.bru` |
| Statistics | Market statistics for tracked symbols | GET | `{{baseUrl}}/v1/statistics/market` | `Statistics/Market statistics for tracked symbols.bru` |
| Statistics | Notes quality metrics | GET | `{{baseUrl}}/v1/statistics/stocks/notes-quality` | `Statistics/Notes quality metrics.bru` |
| Statistics | Overview statistics for the authenticated user | GET | `{{baseUrl}}/v1/statistics/overview` | `Statistics/Overview statistics for the authenticated user.bru` |
| Statistics | Scenario tracking statistics | GET | `{{baseUrl}}/v1/statistics/stocks/scenario-tracking` | `Statistics/Scenario tracking statistics.bru` |
| Statistics | Sector allocation statistics | GET | `{{baseUrl}}/v1/statistics/stocks/sector-allocation` | `Statistics/Sector allocation statistics.bru` |
| Statistics | Statistics for imported stocks | GET | `{{baseUrl}}/v1/statistics/imported-stocks` | `Statistics/Statistics for imported stocks.bru` |
| Statistics | Statistics for looklist ideas | GET | `{{baseUrl}}/v1/statistics/looklist` | `Statistics/Statistics for looklist ideas.bru` |
| Statistics | Statistics for watchlist symbols | GET | `{{baseUrl}}/v1/statistics/watchlist` | `Statistics/Statistics for watchlist symbols.bru` |
| Statistics | Stock allocation statistics | GET | `{{baseUrl}}/v1/statistics/stocks/allocation` | `Statistics/Stock allocation statistics.bru` |
| Statistics | Stock-level scorecard statistics | GET | `{{baseUrl}}/v1/statistics/stocks/scorecard` | `Statistics/Stock-level scorecard statistics.bru` |
| Statistics | Volatility snapshot statistics | GET | `{{baseUrl}}/v1/statistics/stocks/volatility-snapshot` | `Statistics/Volatility snapshot statistics.bru` |
| Statistics | Winners vs losers statistics | GET | `{{baseUrl}}/v1/statistics/stocks/winners-losers` | `Statistics/Winners vs losers statistics.bru` |
| Stocks | Create a stock holding | POST | `{{baseUrl}}/v1/stocks` | `Stocks/Create a stock holding.bru` |
| Stocks | Create a stock valuation by symbol | POST | `{{baseUrl}}/v1/stocks/symbol/:symbol/valuation` | `Stocks/Create a stock valuation by symbol.bru` |
| Stocks | Create multiple stock holdings | POST | `{{baseUrl}}/v1/stocks/bulk` | `Stocks/Create multiple stock holdings.bru` |
| Stocks | Delete a stock holding | DELETE | `{{baseUrl}}/v1/stocks/:stockId` | `Stocks/Delete a stock holding.bru` |
| Stocks | Get a stock holding by id | GET | `{{baseUrl}}/v1/stocks/:stockId` | `Stocks/Get a stock holding by id.bru` |
| Stocks | Get a stock valuation by symbol | GET | `{{baseUrl}}/v1/stocks/symbol/:symbol/valuation` | `Stocks/Get a stock valuation by symbol.bru` |
| Stocks | List stocks | GET | `{{baseUrl}}/v1/stocks` | `Stocks/List stocks.bru` |
| Stocks | Update a stock holding | PUT | `{{baseUrl}}/v1/stocks/:stockId` | `Stocks/Update a stock holding.bru` |
| Stocks | Update a stock valuation by symbol | PUT | `{{baseUrl}}/v1/stocks/symbol/:symbol/valuation` | `Stocks/Update a stock valuation by symbol.bru` |
| Targets | Create a target | POST | `{{baseUrl}}/v1/targets` | `Targets/Create a target.bru` |
| Targets | Delete a target | DELETE | `{{baseUrl}}/v1/targets/:targetId` | `Targets/Delete a target.bru` |
| Targets | List targets | GET | `{{baseUrl}}/v1/targets` | `Targets/List targets.bru` |
| Targets | Update a target | PUT | `{{baseUrl}}/v1/targets/:targetId` | `Targets/Update a target.bru` |
| UserProfile | Delete a user account by id | DELETE | `{{baseUrl}}/v1/users/:id` | `UserProfile/Delete a user account by id.bru` |
| UserProfile | Delete the authenticated user account | DELETE | `{{baseUrl}}/v1/users` | `UserProfile/Delete the authenticated user account.bru` |
| UserProfile | Get a user profile by id | GET | `{{baseUrl}}/v1/users/:id` | `UserProfile/Get a user profile by id.bru` |
| UserProfile | Get the authenticated user profile | GET | `{{baseUrl}}/v1/users` | `UserProfile/Get the authenticated user profile.bru` |
| UserProfile | Update a user profile by id | PUT | `{{baseUrl}}/v1/users/:id` | `UserProfile/Update a user profile by id.bru` |
| UserProfile | Update the authenticated user profile | PUT | `{{baseUrl}}/v1/users` | `UserProfile/Update the authenticated user profile.bru` |
| Watchlist | Add a symbol to the watchlist | POST | `{{baseUrl}}/v1/watchlist` | `Watchlist/Add a symbol to the watchlist.bru` |
| Watchlist | Commit watchlist CSV import | POST | `{{baseUrl}}/v1/watchlist/import/csv/commit` | `Watchlist/Commit watchlist CSV import.bru` |
| Watchlist | Delete a watchlist item | DELETE | `{{baseUrl}}/v1/watchlist/:watchlistId` | `Watchlist/Delete a watchlist item.bru` |
| Watchlist | List watchlist items | GET | `{{baseUrl}}/v1/watchlist` | `Watchlist/List watchlist items.bru` |
| Watchlist | Preview watchlist CSV import | POST | `{{baseUrl}}/v1/watchlist/import/csv/preview` | `Watchlist/Preview watchlist CSV import.bru` |
| Watchlist | Update a watchlist item | PATCH | `{{baseUrl}}/v1/watchlist/:watchlistId` | `Watchlist/Update a watchlist item.bru` |
