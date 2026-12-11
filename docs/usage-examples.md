# Usage examples

Discover available tools with `tools/list`, then select CPS or TVB for the requested
period. The catalog covers seven CPS and six TVB tools; availability depends on your
region and account permissions. If a required tool is absent, explain that limitation.
Do not guess another endpoint or change OAuth resource to match a region filter.

Preset business windows use **Asia/Shanghai**; `last_7d` and `last_30d` exclude today.
CPS summary/list custom statistics extract **UTC dates**, whereas TVB custom dates use
Asia/Shanghai. Neither is an arbitrary intraday statistics query. CPS join-time filters
retain actual timestamp boundaries and must be constructed separately from CPS statistics.
For custom queries pass begin/end together, with `custom` or no periodType. Do not mix
bounds with another named period. See [period rules](period-type.md).

## Performance and summaries

> "Show my CPS commission and volume for the previous 30 complete days."

```json
{
  "name": "okx-affiliate-performance-summary",
  "arguments": {"periodType": "last_30d"}
}
```

Sum commission/volume across `details[]` using decimal arithmetic. Trader counts may
include the same person in more than one product category; do not sum them into a
distinct-user count. A `50012` response requires resolving the period's rebate mode,
not substituting zero or silently switching the date range.

> "What TVB bonus have I accrued this month? Break it down by fee tier."

Use `affiliate_tvb_get_performance_summary`, then `affiliate_tvb_get_tier_breakdown`,
both with `periodType: "this_month"`. Amounts use USDC. Accrued bonus does not mean
already settled funds. Keep any hidden `""` metrics unavailable instead of treating
them as zero. TVB custom queries have a 90-day maximum span and 180-day lookback.

## Current invitation relationship

> "Is this UID currently my direct invitee?"

```json
{
  "name": "okx-affiliate-invitee-relation",
  "arguments": {"uid": "<external UID>"}
}
```

For an available TVB workflow use `affiliate_tvb_get_invitee_relation` with the same
arguments. Read boolean `data[0].isInvitedByMe` after checking `code == "0"`. This is
current direct ownership, independent of the historical trading window. It does not
assert that trading data has arrived or that every metric is visible. A lookup error
is not a false relationship; a false result does not reveal whether the UID exists.

## CPS invitee cohorts

> "Show invitees who joined yesterday, and their trading yesterday."

Let `D` be yesterday's calendar date in Asia/Shanghai. Encode `D` in UTC for CPS
statistics, but use actual Asia/Shanghai day boundaries for the join-time filter:

```json
{
  "name": "okx-affiliate-invitee-list",
  "arguments": {
    "periodType": "custom",
    "begin": "<D at 00:00 UTC in Unix ms>",
    "end": "<D+1 at 00:00 UTC in Unix ms minus 1>",
    "joinTimeBegin": "<D at 00:00 Asia/Shanghai in Unix ms>",
    "joinTimeEnd": "<D+1 at 00:00 Asia/Shanghai in Unix ms minus 1>",
    "page": "1",
    "limit": "100",
    "orderBy": "cTime",
    "orderDir": "desc"
  }
}
```

The join-time filter selects the cohort; begin/end select the metric dates. These are
different timestamp values, not interchangeable bounds. See the executable examples in
[period rules](period-type.md#construct-yesterdays-range). Join-time
bounds must be paired, span at most 90 days and begin within 180 days. Use `uid` for
exact batch UID filtering (up to 100 distinct); CPS does not accept keyword. To find
country or deposited-but-not-traded cohorts, filter visible returned values client-side:
there are no countryCode, hasDeposit or hasTrade inputs.

CPS/TVB invitee-list default to 100 rows and accept up to 1000 per page
(`limit: "1000"`); other list tools keep a 100-row maximum. Follow `totalPage` and label
any top-N or budget-limited sample as partial.

## TVB batch and region queries

> "Show these two TVB users in the EU region for the last 30 days."

```json
{
  "name": "affiliate_tvb_get_invitee_list",
  "arguments": {
    "uids": "<external UID 1>,<external UID 2>",
    "inviteeSiteDC": "2",
    "periodType": "last_30d",
    "tradeType": "ALL",
    "feeTier": ["0", "10"],
    "page": "1",
    "limit": "100"
  }
}
```

The feeTier filter above selects Regular and VIP1; omit it for all tiers. Use numeric
codes as strings. `uids` accepts at most 100 distinct UIDs without spaces or empty
items. An optional keyword is one exact UID and intersects with uids. Site omitted/0/2
means EU, 1 means HK, 3 means US; 0 does not mean all sites.

Rows are in `data[0].invitees`; `totalPage` is at the envelope level. One UID can occupy
multiple fee-tier rows. `feeTierLevel` identifies the segment; do not discard repeated
UIDs. Identity/account-level fields can repeat across rows, so do not sum asset ranges.

The summary in data[0] is **not narrowed by uids, keyword or inviteeSiteDC**. Report
selected rows separately from that affiliate summary. When a row is missing, relation
can help check current ownership; missing rows alone do not prove inactivity.

## Single user detail

> "What are this user's lifetime CPS totals and recent volume?"

Call `okx-affiliate-invitee-detail` with uid and `periodType: "last_30d"`.
`volPeriod` is recent volume; `totalVol`, `totalCommission` and the other cumulative
metrics remain lifetime. Without periodType, volPeriod is absent. Custom/begin/end are
not supported on detail; use the list with uid for a custom window or period commission.

> "Show this TVB user's withdrawals, assets and channel."

Call `affiliate_tvb_get_invitee_detail` with **only uid**. Use `wdAmt`,
`assetRangeLower/Upper`, `firstDepositTime`, `level`/`feeTierLevel` and `channelNote`.
Asset bounds are an interval, not an exact balance. `note` is the invitee remark;
channelNote is the attributed channel's note. Hidden values stay unavailable. There
is no per-invitee bonus, no period filter and no region parameter for detail queries.

## Links and sub-affiliates

> "Which CPS link generated the most commission in the last 24 hours?"

Use `okx-affiliate-link-list`, paginate via totalPage and sort commission24h client-side.
It has no orderBy or period inputs. For channels where you are the co-inviter use
`okx-affiliate-co-inviter-list`.

> "Which links generated TVB bonus this week?"

Use `affiliate_tvb_get_link_list` with `periodType: "this_week"`; optional filters are
linkType=standard/co_inviter and linkStatus=normal/abnormal. Rank returned link metrics
client-side, respecting hidden values.

> "Show sub-affiliate lifetime performance and this month's invitee performance."

Use `okx-affiliate-sub-affiliate-list` for lifetime data (no totalPage; bounded paging
to an empty successful page). For period metrics, use CPS invitee-list with
subAffiliateUid plus periodType. Do not pass a period to sub-affiliate-list.

## Comparing recent activity with lifetime leaders

Choose the lifetime top users first, then pass **those same UIDs** to CPS invitee-list's
uid filter for last_30d. A user outside the recent top50 can still be active. Require
visible period metrics before labeling inactivity; distinguish missing/hidden data from
numeric zero. For TVB, use its uids filter and volume metrics, not CPS commission ranks.

## Reading results

Check both transport status and business code. Use Decimal/BigDecimal for amounts,
retain booleans, report `""` as unavailable, guard zero denominators and keep CPS
commission separate from TVB bonus. Pace requests and back off on 429/50011; do not
assume a universal RPS value. Read uTime only where it is exposed.
