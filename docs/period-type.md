# `periodType` quick reference

Business calendar windows use **Asia/Shanghai (UTC+08:00)**. `begin` and `end` are
Unix epoch milliseconds encoded as strings. Epoch encoding does not make a business
day a UTC calendar day. These endpoints aggregate by business date, not arbitrary
intraday precision.

| Value | Meaning |
| --- | --- |
| `last_7d` | Previous 7 complete business days, excluding today |
| `last_30d` | Previous 30 complete business days, excluding today |
| `this_month` | Current business calendar month to date |
| `last_month` | Previous complete business calendar month |
| `today` | Current business day to date |
| `this_week` | Current business calendar week to date |
| `total` | All-time; used when all window arguments are omitted |
| `custom` | Supplied begin/end range; both bounds required |

## Allowed combinations

These combinations apply to CPS performance-summary/invitee-list and TVB
performance-summary/tier-breakdown/invitee-list/link-list.

| Arguments | Result |
| --- | --- |
| No periodType, begin or end | `total` |
| A named period other than custom, without bounds | Named business window |
| `custom` + both bounds | Custom range |
| No periodType + both bounds | Custom range |
| A named period other than custom + any bounds | Parameter error |
| Unknown periodType, even with bounds | Parameter error (`51000`) |
| Only one bound, or custom without bounds | Missing-parameter error |

Do not automatically add `periodType: "total"` when passing begin/end. Both bounds
must be numeric and `begin <= end`.

TVB custom windows have **span ≤90 days** and **begin within the past 180 days**;
there is no minimum one-day span. These bounds also apply to the CPS invitee-list's
**joinTimeBegin/End relationship filter**, separately from its metrics window.
Do not impose the TVB custom-window bounds on every CPS metrics query.

## Construct yesterday's range

Use the business timezone explicitly, then convert to epoch milliseconds. This produces
a recent, complete window suitable for either CPS or TVB custom queries:

```python
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

zone = ZoneInfo("Asia/Shanghai")
today = datetime.now(zone).replace(hour=0, minute=0, second=0, microsecond=0)
begin = today - timedelta(days=1)
arguments = {
    "periodType": "custom",
    "begin": str(int(begin.timestamp() * 1000)),
    "end": str(int(today.timestamp() * 1000) - 1),
}
```

Use the next business day's start minus one millisecond for an inclusive end. Avoid
naive `datetime(...).timestamp()` or `Date.UTC(...)` for local business-day boundaries.
For historical queries, calculate the requested dates and check the applicable lookback
limit; a hard-coded date from an old example may no longer be allowed.

## Tool exceptions

- **CPS invitee-detail:** only the seven named periods other than custom. Supplying
  periodType adds `volPeriod`; all lifetime totals stay lifetime. Omit it to leave
  volPeriod absent. No begin/end inputs.
- **TVB invitee-detail:** only uid; lifetime metrics, no periodType/begin/end.
- **CPS link-list, co-inviter-list, sub-affiliate-list:** no periodType/begin/end.
- **CPS/TVB invitee-relation:** current direct relationship only; no historical window.

## Mode changes and historical windows

The mode-validated endpoints check the affiliate's CPS/TVB mode at the **query-window
end**. A mismatch or mode that cannot be determined returns `50012`. Historical
windows can require a different suite from today's mode. Keep the requested period
when explaining the error; do not silently change it or treat it as zero performance.

The relation tools query current relationships independently of historical rebate mode.
