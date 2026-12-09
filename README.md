# 📈 StockMate: AI Investing Companion

An AI chatbot that remembers you, tracks your watchlist, reminds you about earnings and price targets, and explains when buying a stock may or may not make sense.

> **Disclaimer:** StockMate provides educational analysis only. It is not licensed financial advice and cannot guarantee market results. Consider your own situation and consult a licensed advisor before investing.

## Features

| Feature | What it does |
|---|---|
| **AI chat** | Ask about any company, timing, or strategy. Answers cover the bull case, bear case, valuation and timing factors, conditions favoring a buy, and red flags favoring waiting. |
| **Memory** | All chats are saved. The AI also keeps a running summary of lasting facts about you (goals, holdings, decisions) and uses past chats for context. |
| **Effort control** | Low (fast, brief), Medium (balanced), High (deepest reasoning). A Stop button cancels a reply in progress. |
| **Watchlist** | Track tickers with price history charts, earnings dates, and your own buy-below and sell-above targets. |
| **Reminders** | Alerts for earnings within 7 days, price targets hit, prices older than 3 days, and due or overdue tasks. |
| **Tasks** | A to-do list for your research, with optional due dates. |
| **Profile** | Set your goal, risk tolerance, time horizon, monthly budget, and notes so guidance is personalized. |
| **Design** | Gradient theme, summary stats, chat bubbles, and light and dark mode. |

## How to use

1. **Set up your profile:** Open the **Profile** tab and fill in your goal, risk level, horizon, and monthly amount.
2. **Build a watchlist:** In **Watchlist**, add a ticker, an optional earnings date, and optional buy-below and sell-above prices.
3. **Enter prices:** Type each stock's current price from your brokerage and press **Update**. The app logs each entry by date to build a price history.
4. **Chat:** In **Chat**, pick an effort level and ask questions such as "Should I buy AAPL now?" or "Review my watchlist". The **Ask AI** button on a watchlist card pre-fills a question using your figures.
5. **Track tasks:** Add research to-dos and due dates in **Tasks**. Alerts appear at the top of every tab.

## How it works

- **Single-file web app:** HTML, CSS, and JavaScript in one page, published as a Claude artifact.
- **AI replies:** Uses the artifact `sample` capability to ask Claude, with your profile, watchlist, tasks, memory, and recent chats included as context.
- **Saving:** Uses the `db` and `user` capabilities to store everything privately per user. If those are unavailable, it falls back to browser `localStorage`.
- **Memory:** After each reply, a short low-effort call updates a summary of durable facts (up to about 1,000 characters). You can view or clear it in **Profile**.
- **Limits:** Saves the 25 most recent chats (last 40 messages each) and the last 60 price entries per ticker.

## Known limitations

- **No live prices:** Published pages can't reach market-data sites, so prices are entered manually.
- **No push notifications:** Reminders show only when the app is open.
- **AI needs claude.ai:** Chat replies work only when the page is opened inside claude.ai.
- **Knowledge may be dated:** The AI has no live market data and says so. Paste current figures for better answers.
- **Effort is a request:** The effort level is passed to the platform, which may ignore it for some models.

## Ideas for next steps

- Portfolio tracker with holdings and gain/loss
- Theme toggle (light and dark)
- Export chats, tasks, and watchlist
- Price refresh through a connected market-data tool

## File

- `stockmate-v2.html`: the complete app (published artifact)
