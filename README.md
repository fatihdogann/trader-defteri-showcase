# Trader Defteri, Defter Bot & Defter Terminal

**English** · [Türkçe](README.tr.md)

**Log your trades, get alerts in Telegram and follow the market in one account.**

Trader Defteri is a trading journal with risk and discipline tracking, on web, Android and iOS.
Defter Bot is a Telegram assistant connected to the same account: it forwards TradingView
alerts, sends goal summaries and saves trades you confirm. Defter Terminal brings charts,
watchlists, the economic calendar, a Backtest Lab and a Portfolio Lab into one customizable
market workspace. The journal works independently of the terminal.

| Link | Access |
| --- | --- |
| [Trader Defteri — live app](https://app.mehmetfatihdogan.com.tr/) | Web journal; account required |
| [Defter Terminal — live app](https://terminal.mehmetfatihdogan.com.tr/) | Market workspace; authorized account required |
| [Product website](https://defter.mehmetfatihdogan.com.tr/) | Features, screenshots and FAQs |
| [Defter Bot](https://defter.mehmetfatihdogan.com.tr/telegram-botu.html) | Screens, setup steps and privacy details |
| [Terminal screenshots](https://defter.mehmetfatihdogan.com.tr/defter-terminal.html) | Desktop, mobile, Backtest Lab and Portfolio Lab screens with sample data |

## Trader Defteri

![Trader Defteri: performance overview, open positions and monthly goal on desktop and iPhone](assets/trader-defteri.webp)

- **Trade journal:** entry, exit, direction, quantity, fees and notes; pick a day from the calendar; open and closed positions.
- **Bulk import:** bring in Excel, CSV or PDF statements, fix records in a preview and undo the last import.
- **Performance analysis:** win rate, profit factor, drawdown, period filters and charts by direction, month and weekday.
- **Discipline:** trading rules with off-plan marking, daily notes with a discipline score and weekly reviews.
- **Goals and risk:** monthly goals in USD, TL or gold grams; position size and risk/reward calculator.
- **Wallet and payments:** cash, bank, savings, debts and receivables, income and expense breakdown, a payment calendar.
- **Reports and backup:** A4 performance report and a single-file backup of your records.
- **Account security:** two-step verification, in-app account deletion, light and dark themes.
- **Web and mobile:** browser interface and Flutter clients for Android/iOS, synchronized through the same account.

## Defter Bot

<p>
  <img src="assets/bot-alarm.webp" alt="Defter Bot: a TradingView alert with symbol, interval and price" width="260">
  <img src="assets/bot-ozet.webp" alt="Defter Bot: goal and weekly trade summary" width="260">
  <img src="assets/bot-yapay-zeka.webp" alt="Defter Bot: a chart comment based on your own notes" width="260">
</p>

- **TradingView alerts:** alerts arrive in Telegram through your personal webhook address, with symbol, interval and price; you can mute a symbol temporarily.
- **Goal and trade summaries:** ask for the monthly goal, the weekly or monthly result, and get weekend position and session-open reminders; quiet hours are configurable.
- **Confirmed entries:** write a trade in one message, review the draft in the chat and it is saved to your journal, phone and web only after you confirm.
- **Notes-aware comments:** send a chart photo and ask for a comment based on your own notes; the AI part uses your own OpenRouter account.
- **Reminders:** `/hatirlat 18:30 check the stop` style reminders and a list of pending ones.
- **Privacy:** the bot reads only the linked account's records, chat context is kept for 24 hours, alerts for 30 days and chart photos are processed in memory without being stored.

The bot is part of the Trader Defteri account; the product does not place orders and does not give buy or sell advice.

## Defter Terminal

![Defter Terminal: watchlist, chart, journal positions, trade performance, news and economic calendar on desktop, with the alert feed on iPhone](assets/defter-terminal.webp)

- **Customizable layout:** movable cards and saved workspace layouts; orange and blue themes.
- **Market monitoring:** TradingView charts, symbol watchlists, news and the economic calendar.
- **Alert feed:** TradingView alerts land in the feed, and the result of a trade opened from an alert is shown next to it.
- **Journal panels:** performance, open positions and discipline information, read-only.
- **Mobile web layout:** tabs for chart, alerts and journal panels on small screens.
- **Backtest Lab:** test a strategy written in Pine or built in the visual editor on historical bars, with commission and slippage settings; replay trades candle by candle, search for the best setting and check it on a period the strategy has not seen, and compare the equity curve and drawdown with buy-and-hold. Research runs on the server, strategy code is not sent to an external service, and it needs separate access. Past results do not guarantee future returns.
- **Portfolio Lab:** allocate virtual capital to assets by hand and compare scenarios under price shocks; real wallet records stay unchanged.

![Defter Terminal Backtest Lab: strategy result, equity curve compared with buy-and-hold and period metrics (Turkish interface)](assets/backtest-lab.webp)
![Defter Terminal Portfolio Lab: scenario, asset allocation and distribution map (Turkish interface)](assets/portfoy-lab.webp)

Screenshots show the products' interfaces with fictitious demo data; the interface language is Turkish.

## Technology

| Layer | Technology and purpose |
| --- | --- |
| Journal web client | HTML, CSS, JavaScript; Chart.js for performance charts |
| Journal API | Node.js, Express; accounts, trade records and sync endpoints |
| Persistent data | PostgreSQL; user and trade records |
| Mobile | Flutter, Dart; local SQLite and API synchronization |
| Telegram bot | Telegram webhook on the journal API; TradingView alert webhooks; optional AI through the user's own OpenRouter account |
| Terminal | Next.js, React, TypeScript; configurable cards, React Flow visual strategy editor, server-side data bridges; sign-in handoff from the journal |
| Backtest worker | Separate isolated container with no network access, fed through a job queue and local datasets |
| Market view | TradingView, price providers and news/report feeds |
| Deployment | Docker, reverse proxy and HTTPS; separate application services |

## Architecture

```mermaid
flowchart LR
    Web[Trader Defteri web] --> API[Node.js / Express API]
    Mobile[Flutter mobile] --> Local[(Local SQLite)]
    Mobile --> API
    API --> DB[(PostgreSQL)]
    TV[TradingView alerts] -->|Webhook| API
    API <--> Bot[Telegram chat]
    API -.->|User's own key| AI[OpenRouter]
    Terminal[Defter Terminal / Next.js] -->|Sign-in handoff, read-only summary and alerts| API
    Terminal --> Market[Market prices and chart sources]
    Terminal --> Reports[News and report sources]
    Terminal --> Queue[(Job queue and datasets)]
    Queue --> Worker[Isolated backtest worker]
```

The journal, bot and terminal share one account but run as separate services: the bot
and the TradingView webhook live on the journal API, and the bot writes a trade or note
only after you confirm it. The terminal signs you in through the journal, reads journal
summaries and alerts without modifying journal records, and keeps its layouts and
backtest data on its own side. Backtests run in a separate worker container that has no
network access, so strategy code stays on the server. Market data is kept separate from
personal trade records. The mobile journal does not depend on the terminal.

## Developer

**Mehmet Fatih Doğan** — product design, web/mobile development, API and data modeling,
Telegram and TradingView integrations, backtesting engine, automated checks and deployment.

[Portfolio & contact](https://mehmetfatihdogan.com.tr/en/) · [GitHub](https://github.com/fatihdogann)

This repository contains the product showcase, screenshots and architecture overview.
Privacy policies and terms are available on the live applications and product website.
