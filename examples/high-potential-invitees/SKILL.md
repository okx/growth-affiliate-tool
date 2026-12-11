---
name: high-potential-invitees
description: |
  Use this skill for CPS affiliate analysis when the user wants a curated list of invitees worth nurturing — fresh deposits without trading, mid-tier traders showing momentum, KYC-verified users who haven't deposited, recently activated whales. Triggers: "find high potential users", "who should I reach out to", "潜力用户", "give me a list of users to nurture", "rescue list", "high LTV candidates". Also use when the user asks for a multi-tier prioritization (P0/P1/P2). Do NOT use for a single user deep dive (use `whale-deep-dive`) or for a generic daily briefing (use `daily-briefing`).
---

# High-potential invitees — multi-tier prioritization

> "Who should I reach out to today?" / "潜力用户清单"

Builds a tiered list of invitees worth contacting in the next 24–72 hours, sorted by
expected return on outreach effort.

## When to use this skill

- User wants an actionable outreach list, not raw data
- User mentions "potential", "nurture", "rescue", "activation", "潜力"
- User wants P0/P1/P2 prioritization
- Right after a daily briefing flags concerns the user wants to act on

## What the agent does

This workflow uses **CPS commission metrics**. Discover the available tools and use it
only for a CPS-compatible period; `50012` is a mode/period error, not zero performance.
For a TVB request, use its available volume/bonus tools and do not apply CPS commission
formulas. Check business code before reading data. Parse amounts as Decimal, keep hidden
`""` values unavailable and guard zero denominators. Do not classify missing rows as
inactivity. Preset windows and business-day aggregation use Asia/Shanghai;
last_7d/last_30d exclude today. For CPS summary/list custom statistics, encode requested
date labels from UTC midnight through the day after the last date at UTC midnight
minus one millisecond. Both UTC dates are included; intraday statistics are unsupported.
Join-time filters instead retain actual timestamps, so keep their Asia/Shanghai
business-day boundaries separate from the custom statistics bounds.

The MCP has no built-in "high potential" filter, so the agent pulls several lenses and
intersects them client-side.

### Lens A — recent depositors with no trading (P0 rescue)

```json
{
  "name": "okx-affiliate-invitee-list",
  "arguments": {
    "page": "1", "limit": "50",
    "orderBy": "depAmt", "orderDir": "desc",
    "periodType": "last_7d"
  }
}
```

Separate visible `depAmt > 0 && totalVol == 0` from low-turnover users whose
`0 < totalVol < depAmt * 5`; do not call the second group "never traded". Report this
as a top-depositor sample unless the full cohort has been paged.

### Lens B — top traders with growing volume (P1 VIP-upgrade candidates)

```json
{
  "name": "okx-affiliate-invitee-list",
  "arguments": {
    "page": "1", "limit": "30",
    "orderBy": "rebate", "orderDir": "desc",
    "periodType": "last_30d"
  }
}
```

Filter rows where `feeTierRank == "0"` (Regular) AND `totalVol > 100000`. They're paying
full commission while doing whale-tier volume — give them VIP1 and they'll trade more.

### Lens C — newly joined and producing (P0 star activators)

Select invitees who joined during the previous 7 complete business days and rank
their performance in that same window:

```json
{
  "name": "okx-affiliate-invitee-list",
  "arguments": {
    "page": "1", "limit": "30",
    "orderBy": "rebate", "orderDir": "desc",
    "periodType": "last_7d",
    "joinTimeBegin": "<7 business days ago at 00:00 Asia/Shanghai in ms>",
    "joinTimeEnd": "<today 00:00 Asia/Shanghai in ms minus 1>"
  }
}
```

The top 3–5 with visible, nonzero first-week volume are candidate "star activators".
The join-time bounds select users independently of the period metrics and retain time
of day. Do not change these Asia/Shanghai bounds to UTC date-label bounds when switching
the statistics window from a preset to custom.

### Lens D — KYC-verified, never deposited (P3 soft-conversion)

```json
{
  "name": "okx-affiliate-invitee-list",
  "arguments": {
    "page": "1", "limit": "50",
    "kycStatus": "verified",
    "orderBy": "cTime", "orderDir": "desc",
    "periodType": "total"
  }
}
```

Filter rows where `depAmt == "0"`. These users passed compliance but never funded — usually
the cheapest cohort to convert with a first-deposit bonus.

## Insights to extract

- **Combined size of P0 + P1** (rescue + tier-upgrade) — this is the realistic
  outreach workload for the day
- **Star activators concentration** — if 1–2 new joiners are producing > 50% of weekly
  rebate, the channel is producing high-quality leads; ask the user what changed in
  acquisition
- **P3 size vs total invitees** — high P3 share (>15%) means the funnel is leaking at
  first-deposit; suggest a deposit-bonus campaign

## Sample output format

```
🎯 High-potential invitees — <YYYY-MM-DD>

🔥 P0 — Rescue (deposited last 7d, didn't trade)
| UID         | Joined     | Deposit | Volume | Observed window |
| ...XXXXXX   | YYYY-MM-DD | $X,XXX  | $0     | Previous 7 complete days |

Action: 24–48h DM with first-trade rebate or Flash Earn pitch.

🐋 P1 — VIP1 upgrade candidates (Regular tier, >$100K 30d volume)
| UID         | 30d rebate | 30d volume |
| ...XXXXXX   | $XX        | $XXXK      |

Action: personal outreach with VIP fee tier offer.

⭐ P0 — Star activators (joined ≤7d, already producing)
| UID         | Joined     | 7d rebate | 7d volume |
| ...XXXXXX   | YYYY-MM-DD | $XX       | $XXXK     |

Action: VIP1 fast-track + direct line for trading questions. Lock them in before
competitors find them.

🆕 P3 — KYC done, no deposit yet (top 10 most recent)
| UID         | KYC date   | Days since KYC |
| ...XXXXXX   | YYYY-MM-DD | N              |

Action: drip campaign with first-deposit bonus.

📊 Scoreboard
| Cohort                | Users | Recommended response time |
| P0 rescue             | X     | 24h                       |
| P1 VIP1 candidates    | X     | This week                 |
| P0 star activators    | X     | Today                     |
| P3 soft conversion    | X     | Drip / weekly digest      |
```

## Recommended follow-ups

- *"Pull the full lifetime history on UID …XXXXXX"* → switch to `whale-deep-dive`
- *"Generate outreach scripts for each tier"* → write per-tier DM templates
- *"How is this week's P0 list trending vs last week?"* → re-run the skill with last week's
  custom date range and diff

## Gotchas

- **`hasDeposit` / `hasTrade` filters were removed in the new MCP** — you must filter
  client-side after pulling the list.
- **CPS keyword is unsupported and rejected.** Use uid for exact filtering on up to
  100 distinct comma-separated public UIDs.
- **Star activator window**: use 7 days, not 24 hours — same-day volume on a fresh account
  is too small to rank meaningfully.
- **Page through totalPage when complete coverage is needed.** Default size is 100;
  use an explicit limit to request up to 1000 rows per page. Label top-N/budget-limited results
  as partial; a cohort percentage needs a complete, comparable denominator.
- **No lastTradeTime is exposed.** Report "no observed trading in the selected window"
  instead of inventing an exact number of idle days.
