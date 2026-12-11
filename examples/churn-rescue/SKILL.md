---
name: churn-rescue
description: |
  Use this skill for CPS affiliate analysis when the user wants to find churning or sleeping users — whales who stopped trading, depositors whose activity dropped, or recently active users showing decline. Triggers: "find churning users", "who's slipping away", "流失预警", "鲸鱼跑了", "sleeping whales", "show me users with declining volume", "last seen", "when did user X stop trading". Do NOT use this for net-new acquisition analysis (use `acquisition-trends`) or for users who are still healthy (use `whale-deep-dive`).
---

# Churn rescue — find users slipping away

> "Which whales are leaking?" / "流失预警 / 找出停止交易的用户"

Identifies users whose activity has degraded materially, segments them by stage of decay,
and prioritizes by lifetime value at stake.

## When to use this skill

- User asks about churn, slipping, sleeping, rescue, 流失, 沉睡
- After a daily briefing flags a downward trend in active trader count
- Quarterly retention review
- Before a re-engagement campaign

## What the agent does

This workflow uses **CPS commission metrics**. Discover the available tools and use it
only for a CPS-compatible period; `50012` is a mode/period error, not zero performance.
For a TVB request, use its available volume/bonus tools and do not apply CPS commission
formulas. Check business code before reading data. Parse amounts as Decimal, keep hidden
`""` values unavailable and guard zero denominators. Do not classify missing rows as
inactivity. Preset windows and business-day aggregation use Asia/Shanghai;
last_7d/last_30d exclude today. CPS summary/list custom bounds extract **UTC dates**,
inclusive of both dates, not intraday intervals. Encode requested date labels in UTC;
this does not change the underlying business-day aggregation.

There is no `lastTradeTime` field exposed by the MCP, so the agent has to infer "last
active" by comparing lifetime totals to recent-window activity.

### Step 1 — Pull lifetime top contributors

```json
{
  "name": "okx-affiliate-invitee-list",
  "arguments": {
    "page": "1", "limit": "50",
    "orderBy": "rebate", "orderDir": "desc",
    "periodType": "total"
  }
}
```

This is the "all-time whales" baseline.

### Step 2 — Query recent activity for the same UIDs

Collect the lifetime candidate UIDs from Step 1, then query that exact cohort:

```json
{
  "name": "okx-affiliate-invitee-list",
  "arguments": {
    "uid": "<comma-separated lifetime candidate UIDs>",
    "page": "1", "limit": "100",
    "periodType": "last_30d"
  }
}
```

Batch at most 100 distinct UIDs. Follow totalPage if necessary, preserving the filter.
A user missing from an independently ranked recent top50 can still be active; ranking
absence is not evidence of zero activity. Missing/hidden results stay unknown. For
unclear ownership use `okx-affiliate-invitee-relation`, which checks current direct
relationships independently of trading data.

### Step 3 — Diff and classify

For each UID in the lifetime top set, compute:

- `decay_ratio = 1 - (last30_rebate / (lifetime_rebate / months_since_join))`

Only compute this for visible values and positive denominators. A commission decline
can reflect rate changes as well as activity; compare period volume before labeling churn.

Bucket users:

| Bucket               | Decay signal                                                        | Action priority |
| -------------------- | ------------------------------------------------------------------- | --------------- |
| Healthy              | last30 rebate ≥ 80% of expected monthly run-rate                    | none            |
| Slowing              | last30 rebate is 30–80% of run-rate                                 | watch           |
| Decaying             | last30 rebate is 5–30% of run-rate                                  | reach out       |
| Possible churn | Visible last30 rebate < 5% of a positive run-rate; confirm with volume and another comparable period | investigate |
| Unknown | Missing/hidden recent metrics, failed query or zero baseline | resolve data coverage |

### Step 4 — For each decayed/churned user, get withdrawal ratio

For the top 5 candidates, call:

```json
{ "name": "okx-affiliate-invitee-detail", "arguments": { "uid": "<UID>" } }
```

Compute `wdAmt / depAmt`. This separates two churn modes:

- `wdAmt / depAmt > 0.7` — **Type A: cashed out**, hard to win back
- `wdAmt / depAmt < 0.1` and `volMonth ≈ 0` — **Type B: low withdrawals & quiet**,
  a reactivation candidate; this does not establish current assets
- Otherwise — **Type C: gradual disengagement**

### Step 5 — Optional: probe when they last traded

The new MCP does not expose `lastTradeTime`. To approximate, run `invitee-list` with a
1-month custom date range moving backward:

```json
{
  "name": "okx-affiliate-invitee-list",
  "arguments": {
    "uid": "<candidate UID>",
    "page": "1", "limit": "100",
    "begin": "<first requested date at 00:00 UTC in Unix ms>",
    "end": "<day after the last requested date at 00:00 UTC in Unix ms minus 1>"
  }
}
```

Require begin <= end. Choose the requested business-date labels using Asia/Shanghai,
then encode those labels in UTC as above. Do not reuse Asia/Shanghai midnight timestamps:
the server would extract the previous UTC date. Look for visible nonzero totalVol;
missing rows do not establish a quiet month. Probe only a bounded number of
windows for the top 5 candidates, and report the last observed active window, not an
exact lastTradeTime. Mode-incompatible or unavailable windows remain unknown.

## Insights to extract

- **Total LTV at risk** — sum lifetime rebate across decaying + churned users
- **Largest single whale at risk** — flag if any one user's lifetime rebate exceeds 5% of
  the node's total
- **Type A vs Type B ratio** — if mostly Type B (low withdrawal ratios), consider a reactivation
  campaign after checking recent activity; if mostly Type A, the channel may have a quality problem
- **Decay timing pattern** — if multiple users decayed in the same calendar month, look for
  an event (market crash, OKX policy change, competitor campaign)

## Sample output format

```
⚠️ Churn watchlist — <YYYY-MM-DD>

📊 At-a-glance
• Lifetime top 50 users: 50
• Of those, observed active in the same UID cohort over last 30d: X
• Possible churn: Y | Unknown recent activity: Z
• Combined LTV at risk: $X,XXX,XXX

🔴 Type A — cashed out (urgent, but hard to win back)
| UID | Lifetime rebate | Withdrawal ratio | Last seen |
| ...XXXXXX | $XXX,XXX | 95% | YYYY-MM |

🟡 Type B — low withdrawals & quiet (reactivation candidates)
| UID | Lifetime rebate | Net lifetime flows (not assets) | Last active window |
| ...XXXXXX | $XX,XXX | $X,XXX,XXX | YYYY-MM |

🟠 Type C — gradual disengagement (intervene now)
| UID | Lifetime rebate | Recent trend |
| ...XXXXXX | $XX,XXX | declining MoM for N months |

🎯 Action plan
P0: <UIDs> — Type B reactivation candidates, prepare outreach based on observed activity
P1: <UIDs> — Type C users still active, send market analysis to nudge them
P2: <UIDs> — Type A users, send exit survey to learn why they left
```

## Recommended follow-ups

- *"Generate outreach scripts for each bucket"*
- *"What did we do differently in <peak month>?"* — switch to `acquisition-trends` and
  compare peak month behavior
- *"Pull full history on the largest at-risk user"* → `whale-deep-dive`

## Gotchas

- **No `lastTradeTime` field exists.** Inferring it from period queries is slow and
  approximate. Don't burn API budget probing > 5 users.
- **Withdrawal ratio is lifetime, not period-scoped.** A user with `wdAmt / depAmt = 0.7`
  may have withdrawn the bulk months ago and recently re-deposited. Cross-check with
  `volMonth` for current activity.
- **Be conservative on "churned" labels.** Volume can be lumpy — a single quiet month does
  not equal churn. Require ≥ 2 quiet months in a row, or a clear withdrawal pattern.
- **Sub-affiliate cohorts:** use supported subAffiliateUid on CPS invitee-list, with
  the same window on both comparisons. Check errors instead of assuming a historical
  filter failure. Default limit is 100; maximum page size is 1000, while uid batches
  remain limited to 100 distinct UIDs.
