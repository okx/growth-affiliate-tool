---
name: whale-deep-dive
description: |
  Use this skill for CPS affiliate analysis when the user wants everything known about a single invitee — lifetime totals, recent activity, KYC details, deposit/withdrawal history, and what to do next. Triggers: "pull up UID X", "give me everything on user Y", "deep dive on Z", "prep me to DM user A", "what's user B's history", "show me X's last 30 days". The user usually provides a UID inline. Do NOT use for multi-user lists (use `high-potential-invitees` or `churn-rescue` instead).
---

# Whale deep dive — single user history & state

> "Pull everything on UID 743072917935893796" / "prep me to DM this user"

A focused, conversational rundown of one invitee with enough context for the user to send
a credible outreach message.

## When to use this skill

- User provides a specific UID (or unambiguously points to one user from a prior list)
- User asks to "drill into" a user from a list output
- Before sending an outreach DM
- Investigating an anomaly (sudden volume spike or drop on a specific account)

## What the agent does

This workflow uses **CPS commission metrics**. Discover the available tools and use it
only for a CPS-compatible period; `50012` is a mode/period error, not zero performance.
For a TVB request, use its available volume/bonus tools and do not apply CPS commission
formulas. Check business code before reading data. Parse amounts as Decimal, keep hidden
`""` values unavailable and guard zero denominators. Do not classify missing rows as
inactivity. Preset windows and business-day aggregation use Asia/Shanghai;
last_7d/last_30d exclude today. CPS summary/list custom statistics extract UTC calendar
dates, inclusive of both dates, and do not support intraday intervals. Encode requested
date labels at UTC midnight through the UTC midnight after the last date minus one
millisecond; the underlying business-day aggregation remains unchanged.

### Step 1 — Lifetime detail

```json
{ "name": "okx-affiliate-invitee-detail", "arguments": { "uid": "<UID>" } }
```

Returns:
- `affiliateCode` — attributed channel display identity: name → ID → empty string
- `region`, `level`, `inviteeLevel`, `inviteeRebateRate`
- `joinTime`, `kycTime`, `firstTradeTime`
- `depAmt`, `wdAmt` — lifetime deposits and withdrawals
- `totalVol`, `totalCommission`, `accFee` — lifetime trading
- `volMonth` — current calendar-month volume
- `volPeriod` — volume in a chosen window, **only when you pass `periodType`** (see Step 2)

> Tip: add `"periodType": "last_30d"` to this same call to get `volPeriod` (30-day volume)
> in one shot — no second call needed for period volume.

If the call returns `51621`, stop reading its data and use the available CPS relation
tool to check current direct ownership. False does not distinguish invalid UID from
no direct relation. True does not guarantee metric visibility or data availability;
report any remaining detail-access failure without inventing lifetime values.

### Step 2 — Period slices

Pull the user's activity in `last_30d`, `last_7d`, and `today` to spot the current trend.

**Period volume** — call `invitee-detail` once per window with `periodType`; `volPeriod` is
that window's volume:

```json
{ "name": "okx-affiliate-invitee-detail", "arguments": { "uid": "<UID>", "periodType": "last_30d" } }
```

Repeat with `last_7d` and (if relevant) `today`. `custom` is not supported here — for a
custom date range use `invitee-list` with `begin`/`end` encoded as UTC date labels instead.
This provides daily statistics, not transaction-level or hourly filtering.

**Period rebate** — `invitee-detail` does not scope `totalCommission`, so for period rebate
query `invitee-list` and pin the row with the exact-match `uid` filter (one row, no paging):

```json
{
  "name": "okx-affiliate-invitee-list",
  "arguments": {
    "uid": "<UID>",
    "periodType": "last_30d",
    "orderBy": "rebate", "orderDir": "desc"
  }
}
```

If the row is absent, mark period activity unknown. Check current direct ownership
with relation when needed; only visible zero metrics support "no observed trading".

### Step 3 — Compute derived signals

| Signal                          | Formula                                                    | Why it matters                            |
| ------------------------------- | ---------------------------------------------------------- | ----------------------------------------- |
| Months since join               | `(now - joinTime) / 30 days`                                | Sets the baseline run-rate                 |
| Avg monthly rebate (lifetime)   | `totalCommission / months_since_join`                       | Run-rate to compare current to            |
| Activity trend                  | `last_7d_rebate / last_30d_rebate * 4.3`                    | >1 = accelerating; <1 = slowing           |
| Withdrawal ratio                | `wdAmt / depAmt`                                            | >0.7 = exiting; <0.1 = parked              |
| Current-month engagement        | `volMonth / (totalVol / months_since_join)`                  | <0.1 = effectively idle this month         |

### Step 4 — Find their invite link / channel context

Cross-reference the attributed channel display identity with link-list's channelName
or channelId, accounting for name ambiguity. This provides lifetime/24h context only;
it cannot establish historical channel performance for an arbitrary period.

## Insights to extract

- **Whale status** — lifetime rebate ≥ $5K → whale; $1K–5K → mid-tier; < $1K → retail
- **Health** — accelerating / steady / slowing / dormant
- **Capital intent** — actively depositing more / parked / cashing out
- **Outreach hook** — concrete reason this user matters to the operator (recent
  fee tier upgrade? big deposit? hit a milestone like first $1M volume?)

## Sample output format

```
🐋 User profile — UID …XXXXXX

📋 Identity
• Region: <country>
• Joined: <YYYY-MM-DD> (<N> months ago)
• Channel: <affiliateCode>
• VIP tier: <level> (rebate rate <X>%)
• KYC verified: <YYYY-MM-DD>
• First trade: <YYYY-MM-DD> — activated <N> days after join

💰 Lifetime totals
• Deposited: $X,XXX,XXX
• Withdrawn: $X,XXX,XXX (X%)
• Net lifetime deposits minus withdrawals: $XXX,XXX (not current assets)
• Trading volume: $X.XXM
• Commission to you: $X,XXX (lifetime), avg $XXX/month

📈 Recent activity
• Last 30 days: $X rebate / $XK volume
• Last 7 days:  $X rebate / $XK volume
• This month so far: $X volume (volMonth)
• Trend: <accelerating / steady / slowing / dormant>

🎯 Outreach prep
• Hook: "<specific concrete reason this user matters>"
• Risk: "<bag-sitter? VIP1-ready Regular? possible churn? cash-out signal?>"
• Suggested message angle: <one line>
```

## Recommended follow-ups

- *"Draft a DM to this user"* — based on outreach prep
- *"Pull other users from the same channel"* — filter returned invitee-list channelName
  values client-side, with pagination/coverage noted; there is no affiliateCode input
- *"Compare this user to my top 3 whales"* — call the skill again for each whale and
  produce a side-by-side
- *"When did they last trade?"* — see `churn-rescue` step 5 (probe backward in 30-day
  windows; expensive)

## Gotchas

- **`invitee-detail` now takes `periodType`** for a period-scoped `volPeriod` (volume only);
  all its other totals stay lifetime. For period *rebate*, use `invitee-list` filtered by the
  exact-match `uid` parameter (a single row — no client-side pagination needed). The old
  `keyword` parameter is unsupported and rejected — use `uid` instead.
- **Current-month volume can be low at the start of a business month.** Business
  windows use Asia/Shanghai; do not conclude churn from a short partial month.
- **Withdrawal ratio is lifetime.** A user can have a 70% withdrawal ratio because of one
  big cash-out a year ago, then re-deposit and stay active. Cross-check with `volMonth`
  before concluding.
- **`accFee` (lifetime fees paid by user) is roughly 3× `totalCommission`** at default
  rebate rates. If the ratio is off, the user is on a non-standard rebate split — pull
  `inviteeRebateRate` to see.

- **Deposits minus withdrawals are net flows, not current assets.** For a TVB-specific
  request use available TVB detail and report its asset interval; never infer per-user
  TVB bonus or reuse CPS commission ratios.
