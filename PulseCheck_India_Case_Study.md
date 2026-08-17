# PulseCheck India: The Plain-English Layer Between Your Portfolio and the Market

### A Product Case Study — India Market Adaptation
**Prepared by:** [Your Name]
**Role framing:** Written from the perspective of a Product Leader with 35+ years spanning investment banking and product management
**Date:** August 2026

---

## Executive Summary

India now has roughly 13–14 crore unique equity investors and over 21–23 crore demat accounts, up from under 4 crore demat accounts in 2020 — one of the fastest retail-participation expansions of any major market in the world, still adding close to a lakh new accounts a day. But the tools available to this new investor base sit at two extremes: free, execution-focused broker apps (Zerodha, Groww, Upstox, Angel One) that show a number moving with no explanation, or SEBI-registered research/advisory platforms (Tickertape, INDmoney, Univest) that mostly issue buy/sell calls rather than helping someone understand *their own* holdings.

The gap is sharpest for a specific, large, and growing segment: India's high-hours knowledge workers — IT professionals, consultants, chartered accountants, bankers — many of whom hold individual stocks alongside SIPs and mutual funds, but have no real bandwidth to track them daily.

**PulseCheck India** is a plain-English "why did this move" layer for this segment — explaining what happened to a stock, why, whether the reaction is proportionate to the fundamentals, and whether it's stock-specific or just a bad market day — built strictly as an informational tool, deliberately outside SEBI's investment-advice perimeter.

---

## 1. The Problem, Localized

### 1.1 The story

A friend working as a senior consultant in Bengaluru — 60+ hour weeks, client calls till late — holds a modest basket of 8–10 stocks alongside his SIPs. One evening he noticed one of his holdings was down sharply. He had no idea why. He opened three different apps — his broker app, a business news app, and a finance YouTube channel — and still wasn't confident he understood what had actually happened, or whether it mattered. He didn't want fifteen alerts a day. He wanted one honest answer waiting for him whenever he next opened the app.

### 1.2 The structural gap in the Indian market specifically

- **Broking apps (Zerodha Kite, Groww, Upstox, Angel One):** excellent for execution and basic tracking, but their news/insight layers are thin — mostly headline aggregation, rarely causal explanation tied to the user's own holding.
- **Research and advisory platforms (Tickertape, INDmoney, Univest, StockEdge):** genuinely strong on screeners, ratios, and SEBI-registered research analyst calls — but they are built around *discovery and recommendation* ("what to buy"), not around *explaining what a user already owns did today and why*. Several also blend research with brokerage/trade execution, which is a different product logic than a neutral explainer.
- **Business news and social media (CNBC-TV18, Moneycontrol, WhatsApp/Telegram tip groups, finfluencers):** fast but unreliable, and SEBI has specifically cracked down on unregistered entities issuing recommendations through exactly these channels — a trust problem the market is still working through.
- **Generic AI chat tools:** technically capable of explaining a stock move if explicitly asked, but nobody is proactively packaging this into a daily habit tuned to a specific person's actual portfolio.

Nothing sits in the middle: a neutral, always-available explainer that respects both the user's time and India's specific regulatory line between "information" and "advice."

### 1.3 Why this matters more in India right now, not less

SEBI data shows that a large share of India's newest retail investors — increasingly from Tier 2 and Tier 3 cities — are relatively new to direct equity investing, arriving via SIPs and IPO excitement rather than deep market experience. At the same time, SEBI has published data showing that a very high proportion of retail participants in derivatives lose money, and has been actively tightening rules around unregistered advice and finfluencers. This is a market where financial literacy is growing quickly, but comprehension is lagging participation — precisely the gap a disciplined, non-advisory explainer product is built to close, without adding to the pile of unregistered "tips" the regulator is actively trying to clean up.

---

## 2. Market Opportunity — India

- **Investor base:** ~13.6 crore unique investors and 21–23 crore demat accounts as of late 2025/2026, growing from roughly 4 crore demat accounts in 2020 — a nearly six-fold increase in five years, with continued daily additions even as the pace has moderated slightly through 2026.
- **Geographic spread:** NSDL now has a presence in over 99% of India's pin codes, and Tier 2/3 cities are driving a growing share of new accounts — meaning the addressable market is no longer concentrated in Mumbai, Delhi, and Bengaluru alone.
- **Behavioral shift:** monthly SIP inflows have reached roughly ₹29,000+ crore, and market commentary consistently points to 2026 as a year where the focus shifts from *account growth* to *deeper, more informed participation* — a trend this product is built to ride.
- **Target segment size:** India's IT/ITES, consulting, and financial-services workforce — the core of the "time-starved but financially literate" persona — numbers in the tens of millions, heavily overlapping with demat account holders in metro and Tier 2 hubs.
- **Category context:** India's wealthtech and investment-app space (Groww, Zerodha, Upstox, INDmoney, Tickertape, smallcase) has produced several large, well-funded players, indicating strong investor and consumer appetite for better tooling in this exact space — the opportunity here is a focused wedge alongside them, not a head-on rebuild of any one of them.

---

## 3. Target Persona and Wedge — India

### 3.1 Primary persona: "The Time-Starved Indian Professional Investor"

- Works in a demanding, often metro or Tier-2-hub-based career: IT/tech, management consulting, banking/finance, medicine, chartered accountancy, or founder/operator roles
- Holds direct equity (8–20 stocks) via Zerodha, Groww, Upstox, or similar, typically alongside SIPs in mutual funds
- Comfortable with financial concepts but does not actively track markets daily — investing is a serious but secondary activity relative to their career
- Increasingly likely to be based outside the traditional metro core, reflecting the genuine Tier 2/3 growth in India's investor base
- Wants clarity and control without the time cost of following business news channels or research reports daily

### 3.2 Why this wedge fits India particularly well

India's retail base has grown faster than its financial-literacy infrastructure. A wedge aimed at financially literate but time-poor professionals avoids two harder problems at once: it doesn't require teaching people what a P/E ratio is (unlike a beginner-focused product), and it doesn't require competing directly with SEBI-registered advisory platforms on recommendation quality (a heavily regulated, trust-intensive category). It occupies the calmer, defensible middle: explain, don't recommend.

### 3.3 Secondary use case: watchlist, including sector and thematic curiosity

Indian investors frequently track stocks outside their own portfolio — a competitor to something they hold, an IPO getting buzz, a sector in the news (defence, EVs, PSU banks have all seen retail enthusiasm cycles). Extending the same explanatory engine to a watchlist, with event-triggered rather than daily updates, captures this naturally.

---

## 4. Product Strategy

### 4.1 Positioning statement

*PulseCheck India is the plain-English layer between your portfolio and the market — for people who track their SIPs, hold a few stocks on the side, and simply don't have time to be their own analyst.*

### 4.2 Product principles

1. **Explain, never advise.** No buy/sell/hold calls, no target prices, no entry/exit levels — a deliberate design choice that keeps the product outside SEBI's Research Analyst and Investment Adviser regulatory perimeter (see Section 7), which most competing "tip" products do not respect.
2. **Signal over noise, in an Indian market context.** Every explanation separates a broad Nifty/Sensex/sector move from a stock-specific one — especially important in a market prone to sharp sentiment-driven, FII-flow-driven swings that have little to do with any individual company's fundamentals.
3. **Depth on demand.** Plain-English by default; an expandable layer shows valuation context (P/E vs. sector peers, vs. historical average) for anyone who wants it.
4. **Respect the user's time and attention**, deliberately not mimicking the high-frequency alert style of trading-app push notifications.

---

## 5. Differentiated Features

### 5.1 Causal attribution with confidence labeling
Plain-English explanation for each notable move — quarterly results, a block deal, a sector-wide regulatory announcement, an FII outflow day, a promoter stake change — labeled with a confidence level rather than presented as certain.

### 5.2 Nifty/Sensex and sector-noise filter
Before anything stock-specific, the user learns whether today's move was mostly about the broader index or sector (a very common pattern in Indian markets, where FII/DII flow days can move large baskets of stocks together) or genuinely about the company.

### 5.3 Valuation-in-context layer
An expandable section showing the stock's current P/E or EV/EBITDA versus its own historical range and versus listed sector peers (e.g., comparing an IT services stock against its immediate large-cap peer set) — the layer that brings real analytical depth, framed descriptively rather than as a recommendation. This is where the product borrows most directly from equity research methodology, and it's built in three parts:

**a) Results breakdown, not just a headline.** Rather than "Infosys results were weak," the product breaks the quarter down the way a research note would: revenue growth (YoY and QoQ), margin movement (EBIT/EBITDA margin, and specifically whether the move was volume-driven or margin-driven), and management's forward commentary (guidance raised, maintained, or cut). Sourced directly from the company's exchange filing and press release on NSE/BSE — both public, structured, and free, which sidesteps the licensed-consensus-data problem entirely for v1.

**b) "Was the reaction proportionate" note.** The core analytical judgment call: did the stock move roughly in line with the change in fundamentals, or did it overshoot? E.g., "Revenue grew in line with the last four quarters and margins held steady, but the stock fell 6% — more than the results alone would suggest, which points to either a broader IT-sector selloff or a reaction to management's cautious commentary on discretionary spend." This is the single feature that most requires real financial-statement fluency to design well, and it's the hardest one for a generic AI news wrapper to do credibly, because it requires knowing what "in line with fundamentals" actually looks like for a given sector.

**c) Peer and historical multiple context.** Current P/E/EV-EBITDA vs. the stock's own 3–5 year average and vs. 2–3 direct listed peers, kept strictly descriptive (no "cheap/expensive" verdicts, no recommendation language — see Section 7).

**On consensus estimates specifically:** unlike the US, India doesn't have a widely accessible free Street-consensus feed comparable to what covers US large-caps. Rather than fake this with a low-quality proxy, v1 deliberately benchmarks each result against the company's own historical trend (YoY, QoQ, and prior-quarter guidance) instead of against Street consensus. A licensed consensus-estimate feed (e.g., from a data vendor covering NSE/BSE analyst estimates) is an explicit, costed v2 decision once the mechanic is validated — this is a scoping choice made for a specific data-availability reason, not an oversight.

### 5.4 Results-season mode
Indian quarterly results season (driven by a compressed reporting window) creates a short period where a large share of a user's portfolio reports in the same few weeks. A dedicated mode consolidates explanations across all of a user's holdings reporting that week, rather than treating each in isolation — a distinctly India-relevant feature that doesn't map directly onto more staggered US reporting cycles.

### 5.5 Portfolio-weighted relevance ranking
Movers ranked by actual rupee impact on the user's specific portfolio, not raw percentage change.

### 5.6 Watchlist with event-triggered alerts
For stocks, sectors, or IPOs the user is tracking but doesn't hold, event-triggered rather than daily.

---

## 6. MVP Scope

**Building for v1:**
- Manual portfolio and watchlist entry (NSE/BSE ticker + quantity)
- Daily digest for portfolio holdings, event-triggered for watchlist, delivered via app/email/WhatsApp Business API (WhatsApp delivery is worth strong consideration in the Indian context given how deeply embedded WhatsApp already is in how Indian users receive financial updates)
- Plain-English explanations with confidence labeling
- Nifty/Sensex/sector-noise separation
- Expandable valuation-in-context layer using a hand-curated peer set per sector
- Results-season consolidated view

**Explicitly not building in v1:**
- Broker account integration (Kite Connect, Upstox API, etc.) — validate the core mechanic manually before taking on this integration and its data-sharing/consent overhead
- Any buy/sell/target-price language, anywhere in the product — this is a hard line, not a phased feature
- Derivatives/F&O coverage — SEBI data shows this is where retail losses concentrate most heavily; starting there would be both a harder analytical problem and a poor trust signal to lead with
- Real-time intraday alerts

---

## 7. Regulatory Boundaries — SEBI-Specific

This is the section that most determines whether this product is fundable and launchable in India, and I would treat it as a design constraint from day one, not a legal review to bolt on later.

- **SEBI (Research Analyst) Regulations, 2014** require anyone issuing stock recommendations — buy/sell/hold calls, target prices, model portfolios — to be a SEBI-registered Research Analyst, typically with a named, qualified individual accountable for each call.
- **SEBI (Investment Advisers) Regulations, 2013** govern anyone providing personalized investment advice for a fee, with fiduciary obligations.
- **SEBI has explicitly acted against unregistered "finfluencers"** and platforms issuing informal tips, and has directed regulated entities not to associate with unregistered advice-givers — a clear regulatory signal that the "tip provider" model is under increasing scrutiny.
- **As of 2026, SEBI has not issued specific rules for AI-generated investment advice**, but is understood to be consulting on the topic, and the prevailing interpretation under existing RA/RIA regulations is that any recommendation-bearing output must ultimately be attributable to a registered, accountable human — an AI system cannot itself be registered or held accountable.

**What this means for PulseCheck India, concretely:**
- No buy/sell/hold language, no target prices, no "undervalued/overvalued" verdicts — only descriptive statements ("trading below its 3-year average multiple and below peer average" is fine; "this is a buying opportunity" is not)
- No personalized portfolio allocation guidance
- Clear, persistent in-app disclosure that the product is an informational tool, not SEBI-registered research or advice
- If a future version of the product wants to layer in registered research calls, that would require a structurally separate, SEBI-registered Research Analyst function — a deliberate, later decision, not something to blur into the core explainer product

Being able to articulate this distinction precisely — and explain why the product is designed to stay on the safe side of it — is exactly the kind of regulatory fluency that separates a credible fintech pitch from a naive one in the Indian market specifically, where the finfluencer crackdown is recent and top of mind for both regulators and serious investors.

---

## 8. Competitive Landscape — India

| | What they do well | What they miss |
|---|---|---|
| Zerodha Kite / Groww / Upstox / Angel One | Execution, basic portfolio tracking, huge distribution | Thin causal explanation layer; news is generic, not tied to why *your* holding moved |
| Tickertape / smallcase | Strong screeners, ratios, Market Mood Index, thematic portfolios | Built around discovery and thematic investing, not daily "why did my holding move" explanation |
| INDmoney | Strong all-in-one net-worth and portfolio tracking, including US stocks | Broad platform, not focused on causal, per-holding explanation with valuation context |
| Univest / StockEdge / SEBI-registered RA platforms | Credible, SEBI-registered recommendations with accountability | Explicitly prescriptive (buy/sell calls) — different product logic and regulatory category from a neutral explainer |
| WhatsApp/Telegram tip groups, finfluencers | Fast, free, high reach | Unregistered, actively targeted by SEBI enforcement, unreliable |

PulseCheck India's position: the neutral, non-prescriptive explainer that sits between execution-first broker apps and prescriptive, registered advisory platforms — a category gap that also happens to be the safest regulatory lane in the current Indian environment.

---

## 9. Go-to-Market Considerations for India

- **Initial channel:** direct outreach in professional communities most likely to fit the persona — IT/consulting employee forums, CA/finance professional groups, LinkedIn communities — rather than broad consumer advertising
- **Distribution insight:** WhatsApp is not just a delivery channel option in India, it may be the primary one — building the daily digest experience around WhatsApp Business API from early on could meaningfully lower the adoption barrier compared to asking users to open yet another app
- **Trust positioning:** given the recent finfluencer crackdown and general retail wariness of unregistered tips, leading marketing messaging explicitly with "we don't give buy/sell calls" may function as a trust differentiator rather than a limitation
- **Regional consideration:** as Tier 2/3 participation grows, regional-language support (Hindi at minimum, with other major languages as a roadmap item) is a real differentiator most competitors in this specific niche have not prioritized

---

## 10. Data and Infrastructure Needs — India-Specific

- **Market data:** NSE/BSE data feeds, or a licensed aggregator; alternatives like Kite Connect (Zerodha) or Upstox API offer developer-friendly access for prototyping, though production use requires proper licensing review
- **Fundamentals/comps:** Screener.in-style structured fundamental data, or a licensed data vendor, for the valuation-in-context layer
- **News/results data:** exchange filings (NSE/BSE corporate announcements) are a clean, structured, and authoritative source for earnings/results-linked explanations — arguably a stronger starting point than scraping general news
- **Storage:** lightweight database for portfolios, watchlists, and generated explanations

---

## 11. Success Metrics and Guardrails

**Engagement:**
- Digest open rate (app/email/WhatsApp)
- % of flagged movers with a high-confidence explanation
- Depth-layer (valuation/comps) engagement rate
- Results-season mode usage during quarterly reporting windows

**Guardrails:**
- No increase in compulsive checking behavior over time
- Zero instances of the product output drifting into recommendation-like language — this should be an actively monitored content-safety metric, not just a design intention
- Low false-negative rate on genuinely material disclosures (regulatory action, promoter pledge changes, auditor resignations — all real, India-relevant red-flag events)

---

## 12. Risks and Open Questions

- **Regulatory evolution:** SEBI's stance on AI-generated financial content is actively developing; this plan should be revisited against current guidance before any real launch, not treated as settled
- **Data licensing cost and access:** production-grade NSE/BSE data licensing is a real cost center that needs its own model beyond a prototype
- **WhatsApp Business API dependency:** if this becomes a primary channel, message-template approval and per-message costs need early cost modeling
- **Depth-layer adoption:** untested whether the target persona meaningfully engages with the valuation/comps layer versus treating the plain-English summary as sufficient — worth testing directly with real users before over-investing here
- **Trust-building in a post-finfluencer-crackdown market:** the product benefits from being non-prescriptive, but must clearly and repeatedly communicate this distinction so users don't mistake it for just another tip source

---

## 12.5 How This Demonstrates IB-Relevant Skill (Interview Talking Points)

Since this product doubles as a portfolio piece for finance/IB-adjacent interviews, it's worth being explicit about which decisions actually required real analytical fluency, so you can speak to them directly rather than let the product speak for itself:

- **Reading a results release like an analyst, not a headline writer.** Designing the results-breakdown feature (5.3a) required deciding what actually matters in a quarter — separating volume-driven growth from margin-driven growth, and treating management guidance as a distinct data point from the reported numbers. That's the same decomposition used in building a quarterly model update or an earnings note.
- **Judging proportionality, not just reporting facts.** The "was the reaction proportionate" feature (5.3b) is a judgment call, not a data pull — it requires knowing what a "normal" reaction range looks like for a sector before you can flag an abnormal one. This is the same instinct used in flagging a stock as worth a second look during a coverage update.
- **Choosing peer sets deliberately.** Comps only mean something if the peer set is right — same business mix, similar size, comparable accounting treatment where possible. Explaining *why* you picked a given 2–3 stock peer set for a sector (and where you'd adjust it, e.g., for a diversified conglomerate vs. a pure-play) is a strong, specific answer to "walk me through how you'd build a comp set," a question IB interviewers ask directly.
- **Making a defensible build-vs-scope decision on data.** Explicitly not faking consensus-estimate data with a poor substitute, and instead benchmarking against historical trend as a stated interim design choice (5.3, final paragraph), mirrors the kind of "what data do we actually have, and what's honest to build with it" judgment expected of an analyst scoping a model with imperfect inputs.
- **Respecting the regulatory line around advice.** Section 7 shows you understand the RA/RIA distinction well enough to design a product that stays out of it deliberately — a specific, well-known compliance boundary in Indian capital markets that most product ideas from non-finance candidates don't even know exists.

If asked "what was the hardest part of designing this," the honest, strongest answer is the proportionality-judgment feature (5.3b) — it's the one place the product has to make a real analytical call rather than just present data, and it's worth having a concrete example ready (a real Indian stock's results reaction you've actually analyzed this way) before walking into the room.

## 13. Closing Note

India's retail investing story over the last five years has been about access — more people, more accounts, more first-time investors than almost any market has added in this short a window. The next five years, if SEBI's own commentary is any indication, will be about comprehension: helping that same investor base actually understand what they hold. PulseCheck India isn't trying to tell anyone what to buy. It's trying to make sure that when someone's actual portfolio moves, the story behind it fits into the two minutes they have between meetings — honestly, and squarely on the right side of the line between information and advice.
