---
name: acquisition-trends
description: |
  Use this skill for CPS affiliate analysis when the user wants to analyze acquisition or performance trends over multiple months — new invitees per month, conversion rate trajectory, monthly commission, daily-active-trader trends. Triggers: "拉新趋势", "近 N 个月的拉新", "monthly trend", "show me the last 6 months", "DAT history", "when was my peak", "analyze acquisition over time", "what's the YoY". Do NOT use for single-day briefings (use `daily-briefing`) or single-user history (use `whale-deep-dive`).
---

# Acquisition trends — multi-month performance analysis

> "分析下我过去 6 个月的拉新情况" / "show me the last 12 months"

Time-series view of the affiliate node: new invitees, activation rates, deposits, volume,
commission, and active-trader counts. Surfaces inflection points and the events behind
them.

## When to use this skill

- User asks for trends, history, MoM, QoQ, YoY analysis
- Quarterly review / pitch deck preparation
- Investigating a sudden change ("why is commission down 30% this month?")
- Replicating a past success ("what did we do in August?")

## What the agent does

This workflow uses **CPS commission metrics**. Discover the available tools and use it
only for a CPS-compatible period; `50012` is a mode/period error, not zero performance.
For a TVB request, use its available volume/bonus tools and do not apply CPS commission
formulas. Check business code before reading data. Parse amounts as Decimal, keep hidden
`""` values unavailable and guard zero denominators. Do not classify missing rows as
inactivity. Preset windows and business-day aggregation use Asia/Shanghai;
last_7d/last_30d exclude today. CPS summary/list custom bounds extract **UTC dates**,
inclusive of both dates, not intraday intervals. This does not change business-day
aggregation; encode requested date labels in UTC rather than converting local midnight.

### Step 1 — Choose the window

Default to 12 months if user says "trend" / "history" without a number. For specific
requests like "last 6 months" or "Q1 2026" honor that exactly.

### Step 2 — One call per calendar month

Loop over each month in the window:

```json
{
  "name": "okx-affiliate-performance-summary",
  "arguments": {
    "begin": "<requested month's first date at 00:00 UTC in Unix ms>",
    "end":   "<next month's first date at 00:00 UTC in Unix ms minus 1>"
  }
}
```

Pace requests according to the endpoint limits and back off on 429/50011. A concurrency
cap does not enforce an RPS limit. Keep failed or mode-incompatible months marked as
unavailable; do not fill them with zero or combine CPS commission with TVB bonus.

### Step 3 — For finer-grained trends, pull daily data

If the user asks for daily-active-trader (DAT) history or wants to identify peak days, loop
day-by-day over the window:

```json
{
  "name": "okx-affiliate-performance-summary",
  "arguments": {
    "begin": "<requested date at 00:00 UTC in Unix ms>",
    "end":   "<following date at 00:00 UTC in Unix ms minus 1>"
  }
}
```

90 days = 90 calls. Prefer serial requests with pacing and retry backoff. For long
histories, use monthly granularity unless daily resolution is needed. This is a query
budget choice, not the TVB 180-day custom-window constraint applied to CPS.

### Step 4 — Cache aggregates

Save results as CSV (one row per period) for follow-up analysis without re-pulling:

```
date,invitees,firstTimeTrader,traderCnt,depAmt,vol,commission
```

Use details[] to sum commission and volume across products with Decimal arithmetic.
Trader/first-trader counts can overlap across categories; keep them by category unless
a distinct overall count is actually provided. Do not manufacture a deduplicated count.

## Insights to extract

- **Direction of travel** — first 30 days vs middle 30 vs last 30. Quote the deltas.
- **Peak month and peak day** — the highest value of each metric and the date
- **Acquisition velocity vs commission lag** — new invitees in month M often produce most
  of their commission in months M+1 to M+3; surface this lag if it's pronounced
- **Activation rate trend** — `firstTimeTrader / invitees` per month. Healthy nodes hold
  this ratio above 40%; below 30% signals quality erosion
- **Volume-per-trader trend** — total `vol` / `traderCnt`. Falling per-trader volume with
  steady trader count = users trading smaller (market conditions or product-mix shift)
- **Spot vs derivatives mix drift** — if derivatives share is climbing, the user base is
  getting more risk-tolerant; useful for product recommendations
- **Concentration risk** — % of monthly commission from the top 3 users. If > 50% the node
  is fragile

## Sample output format

```
📊 Acquisition trend — <START> to <END> (<N> months)

📈 Monthly snapshot
| Month   | New inv | First-time | Activation | Deposit | Volume | Commission |
| 2025-06 |     338 |        135 |        40% |  $2.13M | $756M  | $61,970    |
| ...

📊 Quarterly view
• Q2 (M–M): X new / Y first / $Z commission — strongest acquisition quarter
• Q3 (M–M): ...
• ...

🏔️ Peaks
• Peak monthly new invitees: <N> in <YYYY-MM>
• Peak monthly commission: $X in <YYYY-MM>
• Peak DAT day: <N> traders on <YYYY-MM-DD>

🔍 Key insights
1. <inflection point with date and likely cause>
2. <activation rate trend>
3. <commission concentration>
4. <volume-per-trader drift>

📌 Suggested action
<one paragraph: what to replicate from the best period, what to watch in the current
period, where to focus the next 30 days>

📁 Raw data
CSV with daily/monthly rows saved at <path>. Useful for replay against BTC price,
campaign timestamps, etc.
```

## Recommended follow-ups

- *"Why did <month> spike?"* — inspect the period's invitee data. CPS link-list has only
  lifetime/24h metrics, so it cannot establish channel commission for a past month
- *"Cross-reference with BTC price"* — pull a price chart from blockbeats and overlay
- *"Who were the top users in <peak month>?"* — re-run `high-potential-invitees` with
  the peak month's date range and see if they're still active

## Gotchas

- **CPS custom bounds encode requested date labels in UTC**. Choose business dates
  using Asia/Shanghai, then construct each bound with `timezone.utc` before converting
  to epoch milliseconds. Do not convert Asia/Shanghai midnight into CPS statistics
  bounds: it falls on the previous UTC date. End at one millisecond before the UTC
  midnight after the last requested date; midnight itself includes that following date.
- **Daily is the finest statistics granularity.** Do not split a day into hourly calls
  and add the results: each same-UTC-date interval selects that date's daily statistics.
- **Months have different lengths** — when comparing MoM, normalize daily averages or be
  explicit about absolute vs. per-day numbers.
- **Respect the endpoint's rate limit.** Retry 429/50011 with exponential backoff;
  do not assume a universal 5-RPS allowance.
- **Sub-affiliate-list is lifetime-only.** For time-windowed sub-affiliate analysis,
  use invitee-list with `subAffiliateUid` and the requested window; check the response
  code rather than applying a historical "broken filter" workaround.
- **For long backfills**, consider chunked monthly calls (12–24 calls) rather than daily
  (300+ calls). The user usually wants the shape, not every day.
