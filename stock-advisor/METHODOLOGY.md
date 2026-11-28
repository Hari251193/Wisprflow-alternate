# Daily Report Methodology (followed on every run)

## Data sources
- Fundamentals: Screener.in company pages (fetch with curl: https://www.screener.in/company/<SYMBOL>/consolidated/ — search API: https://www.screener.in/api/company/search/?q=<name>). Parse top ratios, quarterly results, P&L, balance sheet (borrowings), cash flow (CFO), shareholding.
- Prices/news: WebSearch (Business Standard, Moneycontrol, ET, Business Today, Kotak Neo, Trendlyne, NSE/BSE filings).
- YouTube: Shankar Nath channel https://www.youtube.com/@shankarnath/videos (titles + descriptions/chapters list the stocks discussed).

## 1. Market context (today)
Nifty 50, Sensex, Nifty Midcap, Nifty Smallcap; India VIX; FII/DII flows; macro (RBI, CPI, crude, USD/INR, US); sector leaders/laggards → stance (Deploy / Stagger / Wait).

## 2. Screening filters by tier
All tiers — governance: promoter holding stable/rising (flag drops >3pp in a year), pledge <5%, no SEBI/auditor/IBC red flags.

| Filter | Large/Mid | Small | Micro/SME |
|---|---|---|---|
| ROE or ROCE | >15% | >15% | >18% |
| Sales/profit growth (3y or TTM) | >12% | >20% | >25% |
| Debt/Equity | <0.5 | <0.7 | <0.7 |
| 3-yr cumulative CFO / PAT | >0.8 | >0.7 | >0.7 (else "speculative") |
| Valuation | P/E vs 5y median; PEG <2 | PEG <1.5 | PEG <1.2 |
| Promoter holding | — | >40% | >50% |
| Liquidity | — | avg daily traded value >₹2 cr | >₹50 lakh; SME lot size flagged |

Cash-flow test is critical for small/micro: profits not converting to cash (rising receivables/inventory, rising debt) = the most common way small-cap stories blow up.

## 3. Output per pick
Name, symbol, tier, CMP, buy range, "don't chase above", conviction (High/Medium/Speculative), 3–5 bullet thesis, key metrics (mcap, P/E, ROE/ROCE, growth, D/E, CFO/PAT, promoter %, FII/DII trend), risks, exit trigger, sources.

## 4. Daily sections
1. Market context + stance
2. New picks (0–3), at least one small/micro idea screened each day (pick or reject with reasons)
3. Shankar Nath tracker: any new video since last report → list stocks covered → quick pass/fail screen of each
4. Watchlist changes
5. Portfolio guidance (tier split above)
6. Scorecard (all picks vs Nifty; small/micro also vs Nifty Smallcap 250 where possible)
7. Fridays: MF & Bond corner

## Rules
- Never fabricate numbers; mark unverifiable as "unverified".
- 0–3 new picks per day; "no new buy" is valid.
- Micro/SME picks are always labelled SPECULATIVE with max 4% position size.
- Disclaimer on every report.
