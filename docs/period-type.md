# `periodType` quick reference

Business-day aggregation and preset calendar windows use **Asia/Shanghai (UTC+08:00)**.
`begin` and `end` are Unix epoch milliseconds encoded as strings, but custom-date
extraction differs by suite: **CPS performance-summary/invitee-list extract UTC dates**;
**TVB custom statistics extract Asia/Shanghai dates**. These endpoints select daily
statistics, not arbitrary intraday trading or commission intervals.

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

## CPS custom statistics use UTC dates

For `okx-affiliate-performance-summary` and `okx-affiliate-invitee-list`, the server
extracts the UTC calendar date from each bound and discards the time of day for the
statistics query. Both dates are included. An `end` at the following UTC midnight
includes that following date; it is not an exclusive upper bound.

| UTC timestamps supplied | Dates selected for CPS statistics |
| --- | --- |
| `1796256000000` (`2026-12-03T00:00:00Z`) to `1796342399999` (`2026-12-03T23:59:59.999Z`) | December 3 only |
| `1796292000000` (`2026-12-03T10:00:00Z`) to `1796295600000` (`2026-12-03T11:00:00Z`) | December 3 only, not one hour |
| `1796256000000` (`2026-12-03T00:00:00Z`) to `1796342400000` (`2026-12-04T00:00:00Z`) | December 3 and December 4 |

UTC date extraction does **not** redefine the underlying business-day statistics as
UTC-day statistics. Preset windows and business-day aggregation remain UTC+8. Do not
convert Asia/Shanghai midnight directly to epoch milliseconds for CPS statistics:
that instant falls on the previous UTC date and can select an unintended extra day.

## Construct yesterday's range

First choose yesterday's **date label** in the business timezone. Then encode that
label according to the suite. Do not reuse CPS custom bounds for TVB or vice versa.

### CPS performance-summary and invitee-list

Encode the requested date at UTC midnight, ending one millisecond before the next
UTC midnight:

```python
from datetime import datetime, time, timedelta, timezone
from zoneinfo import ZoneInfo

business_today = datetime.now(ZoneInfo("Asia/Shanghai")).date()
requested_date = business_today - timedelta(days=1)
begin = datetime.combine(requested_date, time.min, tzinfo=timezone.utc)
next_date = begin + timedelta(days=1)
arguments = {
    "periodType": "custom",
    "begin": str(int(begin.timestamp() * 1000)),
    "end": str(int(next_date.timestamp() * 1000) - 1),
}
```

For a month, use its first date at UTC midnight through the next month's first date
at UTC midnight minus one millisecond. This selects the month's business-date labels;
it does not provide transaction-level UTC filtering.

### TVB custom statistics

Keep Asia/Shanghai midnight boundaries for TVB:

```python
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo

zone = ZoneInfo("Asia/Shanghai")
today = datetime.now(zone).replace(hour=0, minute=0, second=0, microsecond=0)
begin = today - timedelta(days=1)
tvb_arguments = {
    "periodType": "custom",
    "begin": str(int(begin.timestamp() * 1000)),
    "end": str(int(today.timestamp() * 1000) - 1),
}
```

For TVB, use the next business day's start minus one millisecond for an inclusive end.
Avoid naive `datetime(...).timestamp()` in either suite. UTC midnight is appropriate
for CPS date labels, but not a replacement for TVB business-day boundaries.
For historical queries, calculate the requested dates and check the applicable lookback
limit; a hard-coded date from an old example may no longer be allowed.

### CPS join-time filters are timestamp filters

`joinTimeBegin` and `joinTimeEnd` preserve the supplied time-of-day boundaries, including
both endpoints. They select relationships, not statistics dates. To select invitees
who joined during yesterday's Asia/Shanghai business day, use the following alongside
the CPS `arguments` above (which defines `requested_date`):

```python
cohort_begin = datetime.combine(requested_date, time.min, tzinfo=ZoneInfo("Asia/Shanghai"))
cohort_end = cohort_begin + timedelta(days=1)
join_filters = {
    "joinTimeBegin": str(int(cohort_begin.timestamp() * 1000)),
    "joinTimeEnd": str(int(cohort_end.timestamp() * 1000) - 1),
}
```

Merge `join_filters` into the CPS invitee-list arguments only, not performance-summary.
For the same date label, these join-time bounds are eight hours earlier than the CPS
statistics bounds. Do not copy `begin`/`end` into `joinTimeBegin`/`joinTimeEnd`.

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
