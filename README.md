# PulseCheck India

**The plain-English layer between your portfolio and the market.**

PulseCheck explains *why* your Indian stock holdings moved today — in plain English,
with a market-noise filter, and an optional deep-dive layer with valuation and
results context. It never issues buy/sell/hold calls or target prices — it explains,
it does not advise. See [`docs/regulatory-notes.md`](docs/regulatory-notes.md) for why
that line matters under SEBI's Research Analyst / Investment Adviser regulations.

This repo is a working MVP/prototype implementation of the product described in the
accompanying case study — built to prove the core mechanic end-to-end, not a
production-grade, licensed-data trading platform.

---

## What it does

For each stock in your portfolio/watchlist, PulseCheck:

1. Pulls today's price move and the relevant index/sector move (NIFTY 50 / sector index)
2. Flags whether the move is **stock-specific** or **broad market/sector noise**
3. Pulls the most recent company news/results (from free, public sources)
4. Uses an LLM to generate a **plain-English causal explanation**, with a
   **confidence label** (high / medium / low)
5. If a peer set is configured, computes a **valuation-in-context** note: current
   P/E vs. historical average vs. peers — descriptive only, never a recommendation
6. Assembles everything into a **daily digest** (console output, JSON, or Markdown —
   email/WhatsApp delivery are stubbed as extension points, see `src/delivery.py`)

## Project structure

```
pulsecheck-india/
├── README.md
├── requirements.txt
├── .env.example
├── data/
│   ├── portfolio_sample.json      # sample holdings
│   ├── watchlist_sample.json      # sample watchlist
│   └── peers_sample.json          # hand-curated sector peer sets
├── docs/
│   └── regulatory-notes.md        # SEBI RA/RIA boundary notes — read before extending
├── src/
│   ├── config.py                  # env/config loading
│   ├── market_data.py             # price + index data (yfinance, NSE tickers)
│   ├── noise_filter.py            # stock move vs. index/sector move
│   ├── news_fetch.py              # public news/results headline fetch (stub + real path)
│   ├── valuation.py               # P/E vs. history vs. peers, descriptive only
│   ├── explain_engine.py          # LLM call -> plain-English explanation + confidence
│   ├── digest.py                  # assembles the daily digest
│   ├── delivery.py                # output/delivery adapters (console, JSON, md, stubs)
│   └── main.py                    # CLI entry point
└── tests/
    └── test_noise_filter.py       # example unit test
```

## Quickstart

```bash
git clone <this-repo>
cd pulsecheck-india
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
# add your ANTHROPIC_API_KEY to .env

python -m src.main --portfolio data/portfolio_sample.json --peers data/peers_sample.json
```

Sample output (console):

```
=== PulseCheck Daily Digest — 2026-08-17 ===

TCS.NS  -4.2%  [HIGH CONFIDENCE]
  Market context: NIFTY IT was down 1.1% today — this move is mostly stock-specific,
  not sector-wide.
  Why: Q1 FY27 results released this morning showed revenue growth of 3.2% YoY,
  below the 6-8% analysts had been pencilling in based on recent quarters, with
  management flagging cautious discretionary tech spend in North America.
  Valuation: Trading at 24.1x forward earnings vs. its 3-yr average of 27.4x and
  peer average (Infosys, HCLTech, Wipro) of 25.8x.

INFY.NS  -1.8%  [MEDIUM CONFIDENCE]
  Market context: Mostly explained by the broader IT sector move (-1.1%) plus some
  spillover sentiment from TCS's results this morning.
  Why: No company-specific news found for INFY today; move appears sector-linked.
```

## Design principles this code follows

- **Explain, never advise** — `explain_engine.py` and `valuation.py` are explicitly
  prompted/constrained to avoid buy/sell/target-price language. See
  `docs/regulatory-notes.md`.
- **Confidence over false certainty** — every explanation carries a confidence label
  based on whether a direct news/results match was found.
- **Free/public data first** — v1 intentionally uses `yfinance` and public NSE/BSE
  filings rather than licensed consensus-estimate feeds, which aren't cheaply
  available for Indian equities. This is a documented scoping decision, not an
  oversight — see the case study, Section 5.3.

## Extending this

- `src/delivery.py` has stub functions for email and WhatsApp Business API delivery —
  wire up a provider (e.g., SendGrid, Twilio/WhatsApp Cloud API) to make the digest
  land somewhere other than your terminal.
- `src/market_data.py` uses `yfinance` for prototyping. For production, replace with
  a licensed NSE/BSE data feed or a broker API (Kite Connect, Upstox API).
- `src/news_fetch.py` currently pulls from Yahoo Finance's public news endpoint via
  `yfinance` as a free stand-in. Swap in NSE/BSE corporate-announcement feeds for
  more reliable, results-linked explanations (see case study, Section 10).

## Disclaimer

This is a portfolio/prototype project, not a registered investment advisory product.
It does not provide investment advice, recommendations, or target prices. Nothing in
this repository's output should be construed as a solicitation to buy or sell any
security. See `docs/regulatory-notes.md`.

## License

MIT — see `LICENSE`.
