---
name: daily-briefing
description: |
  Use this skill for CPS affiliate analysis when the user wants yesterday's (or today-so-far) affiliate node performance — commission, deposits, new invitees, top traders, top depositors, and action items for the day. Triggers: "yesterday's data", "morning report", "daily briefing", "节点日报", "看下昨日表现", "今天节奏怎么样", "EOD report", "where am I at today". Do NOT use for multi-week or quarterly trends (use `acquisition-trends` instead). Do NOT use for a single user deep dive (use `whale-deep-dive`).
---

# Daily briefing — yesterday's affiliate node performance

> "Show me yesterday's data" / "看下昨日节点数据"

A concise EOD-style report that combines aggregate performance with a tight list of action
items the user can execute in the next 24 hours.

## When to use this skill

- User explicitly asks for "yesterday", "today so far", "morning briefing", "EOD", "日报"
- Daily 1:1 cadence with the affiliate operator
- Right before a community post / push notification window
- After a market event when the user wants to size up the impact

## What the agent does

This workflow uses **CPS commission metrics**. Discover the available tools and use it
only for a CPS-compatible period; `50012` is a mode/period error, not zero performance.
For a TVB request, use its available volume/bonus tools and do not apply CPS commission
formulas. Check business code before reading data. Parse amounts as Decimal, keep hidden
`""` values unavailable and guard zero denominators. Do not classify missing rows as
inactivity. Preset windows and business-day aggregation use Asia/Shanghai;
last_7d/last_30d exclude today. CPS summary/list custom bounds select **UTC dates**,
inclusive of both dates, not intraday intervals. UTC date extraction does not change
the underlying business-day aggregation. Join-time filters retain actual timestamps.

Pace these reads according to the endpoint limits and back off on 429/50011.
Concurrency is not a requests-per-second limit.

### 1. Yesterday's headline numbers

Let `D` be yesterday's date in Asia/Shanghai. Encode that date label in UTC for CPS
statistics; do not convert Asia/Shanghai midnight directly to the statistics bounds:

```json
{
  "name": "okx-affiliate-performance-summary",
  "arguments": {
    "begin": "<D at 00:00 UTC in Unix ms>",
    "end":   "<D+1 at 00:00 UTC in Unix ms minus 1>"
  }
}
```

### 2. Today-so-far (for live-pace comparison)

```json
{ "name": "okx-affiliate-performance-summary", "arguments": { "periodType": "today" } }
```

### 3. Last 7 days (context window)

```json
{ "name": "okx-affiliate-performance-summary", "arguments": { "periodType": "last_7d" } }
```

### 4. Yesterday's top commission contributors

```json
{
  "name": "okx-affiliate-invitee-list",
  "arguments": {
    "page": "1", "limit": "10",
    "orderBy": "rebate", "orderDir": "desc",
    "begin": "<same CPS begin as Step 1>", "end": "<same CPS end as Step 1>"
  }
}
```

### 5. Yesterday's top depositors

```json
{
  "name": "okx-affiliate-invitee-list",
  "arguments": {
    "page": "1", "limit": "10",
    "orderBy": "depAmt", "orderDir": "desc",
    "begin": "<same CPS begin as Step 1>", "end": "<same CPS end as Step 1>"
  }
}
```

### 6. Newest invitees (to spot which ones joined yesterday)

```json
{
  "name": "okx-affiliate-invitee-list",
  "arguments": {
    "page": "1", "limit": "100",
    "orderBy": "cTime", "orderDir": "desc",
    "begin": "<same CPS begin as Step 1>", "end": "<same CPS end as Step 1>",
    "joinTimeBegin": "<D at 00:00 Asia/Shanghai in Unix ms>",
    "joinTimeEnd": "<D+1 at 00:00 Asia/Shanghai in Unix ms minus 1>"
  }
}
```

The join-time bounds select yesterday's new invitees by actual business-day timestamps;
begin/end select the same date label for daily statistics. These pairs differ by eight
hours and must not be copied from one another. Follow totalPage before reporting a
cohort-wide count or conversion rate. Label partial scans explicitly.

## Insights to extract

For each top depositor, distinguish **no observed trading** (`depAmt > 0` and
`totalVol == 0`) from **low turnover** (`0 < totalVol < depAmt * 5`). Use only visible
values; a top-depositor sample does not establish the whole cohort's behavior.

For each top trader on Regular tier, **flag VIP1 upgrade candidates** (`feeTierRank == "0"`
+ `totalVol > $100K` in the day). They're paying you full commission rates while doing
whale-tier volume — give them the discount.

For new invitees, compute **same-day deposit rate** and **same-day activation rate** —
useful health metrics for the acquisition channel.

Compare yesterday's commission to the 7-day daily average to call out under/over-performance
in plain language.

## Sample output format

```
📊 Daily briefing — <YYYY-MM-DD>

📍 Yesterday at a glance
• Commission: $XXX.XX (Spot $X / Derivative $X / BSC $X)
• Volume: $X.XXM (XX% derivatives)
• Deposits: $X,XXX
• Active traders: XX (Der X / Spot X)
• New invitees: X | First-time traders: X

📅 Vs context
• 7-day daily avg: $XXX → yesterday was +/- XX%
• Today so far (X hours in): $XX → on track for ~$XXX EOD

🐋 Yesterday's top 5 by rebate
| UID | Tier | Rebate | Volume |
| ... | ...  | ...    | ...    |

💵 Yesterday's depositors
✅ Same-day activated: <list with vol>
⚠️ Bag-sitters (deposited, didn't trade): <list>

🆕 New invitees
<count> joined, of which <X> deposited and <Y> traded same-day

🎯 Action items
1. Rescue bag-sitters within 24h: <UIDs>
2. VIP1 upgrade candidates: <UIDs>
3. <Anything anomalous: 0 new invitees N days in a row, sudden spike, etc.>
```

## Recommended follow-ups

After the briefing, offer one of:

- *"Drill into top contributor UID …XXXXXX"* → switch to `whale-deep-dive`
- *"Why did commission drop / spike vs avg?"* → switch to `acquisition-trends` or pull
  per-link `commission24h` from `okx-affiliate-link-list`
- *"List me all bag-sitters from the last 7 days, not just yesterday"* → switch to
  `high-potential-invitees` with the bag-sitter filter

## Gotchas

- **Custom-range timestamps are Unix milliseconds**, not `YYYY-MM-DD`. Year matters —
  `1743465600000` is **2025-04-01**, not 2026.
- **Build CPS statistics bounds from date labels in UTC**: first choose yesterday's
  date in Asia/Shanghai, then encode it at UTC midnight through the next UTC midnight
  minus one millisecond. An end at the next UTC midnight includes the next date.
  Keep actual Asia/Shanghai boundaries only for join-time filters. Do not add
  periodType=total to custom bounds.
- **Data can arrive late.** Report uTime where supplied; it is not on every response
  and does not imply a guaranteed refresh delay.
- **Use totalPage** for invitee-list. Default page size is 100; use
  an explicit limit to request up to 1000 rows per page. Top-N lists are samples, not cohort totals.
- **Counts across product categories may overlap.** Do not sum traderCnt or
  firstTraderCnt into a distinct-user count.
