# FAQ

Common errors and questions, with the actual fix.

## Authentication

### Q: I authenticated but every tool call returns empty data.

Check the business `code` first. An error is not an empty successful result. On success,
empty data can reflect filters, region selection or data availability. Also confirm
that the OAuth account is the affiliate you intended to connect.

**If you connected the wrong account:**

1. Sign out / revoke the wrong account at OKX → *Settings → Connected apps*.
2. Re-run your client's MCP auth command (`/mcp` in Claude Code).
3. Sign in with the correct affiliate account on the OKX consent page.

### Q: My tool calls return 401 hours after install.

The OAuth `access_token` lifetime is approximately **1 hour**. Native-OAuth clients refresh
automatically — if you still see 401s after a retry, your client may have lost the
`refresh_token`.

**Fix:** Re-run your client's MCP auth command. You will breeze through the consent screen
without any prompts because OKX still has the grant on file.

### Q: I see `invalid_grant: resource does not match`.

Your MCP client is not adding the required `resource` parameter to OAuth requests
([RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707)).

**Fix:** Use a client that handles this natively (Claude Code, Codex are both known to
work). For Hermes Agent and OpenClaw, use the bundled skill workarounds
([hermes](install/hermes.md), [openclaw](install/openclaw.md)).

### Q: How do I revoke the OAuth grant?

OKX → *Settings → Connected apps* → find your MCP server entry → *Revoke*. The
`access_token` and `refresh_token` will both stop working immediately.

---

## Tool errors

### Q: What page size can I use?

CPS and TVB **invitee-list** default to **100** rows when `limit` is omitted and accept
up to **1000** rows per page. Use `"limit": "1000"` to request that size. Other list tools
accept up to **100** rows per page. The UID batch filter accepts at most **100 distinct
UIDs**, independently of page size.

Send `page` and `limit` as positive integer strings within the documented range. Check
the returned code and message for parameter errors before using the response data.

### Q: I get a 500 `system error` from `okx-affiliate-invitee-list`.

Retry with backoff. If a large page repeatedly fails, try a smaller page temporarily.
A `500` error does not by itself identify page size as the cause or change the documented
limits. If the issue persists, report the tool name, page size and error code without
including tokens, authorization URLs or account data.

### Q: The response doesn't have a `total` count. How do I paginate?

CPS invitee/link/co-inviter and TVB link return flat `data[]` plus a top-level string
`totalPage`. TVB invitee-list places rows in `data[0].invitees[]`; its outer data array
can contain a summary even when there are no invitee rows.

Example for a bounded CPS invitee scan (`call` is the client's tool-call adapter):

```python
page = 1
page_budget = 20
all_rows = []
while page <= page_budget:
    r = call("okx-affiliate-invitee-list", {"page": str(page), "limit": "100"})
    if str(r["code"]) != "0":
        raise RuntimeError(f"Affiliate query failed: {r['code']}")
    all_rows.extend(r["data"])
    if page >= int(r["totalPage"]):
        break
    page += 1
else:
    raise RuntimeError("Page budget reached; results are partial")
```

For TVB invitee-list, read `r["data"][0]["invitees"]` after checking code. Keep filters
and limit constant across pages. **CPS sub-affiliate-list has no totalPage**: scan to an
empty successful page with a request budget, and mark a budget-limited result as partial.

### Q: Why is `keyword` rejected by CPS invitee-list?

It is not a supported parameter. Use `uid` for exact filtering on up to 100 distinct
comma-separated public UIDs. TVB invitee-list instead supports `uids` for a batch and
`keyword` for one exact UID; if both are supplied, it takes their intersection.

### Q: I get `50012` or a "Wrong endpoint" message.

The requested period's end falls under a different CPS/TVB rebate mode, or that historical
mode cannot be determined. Use the suite appropriate for that period when available;
keep the requested time window. Do not reauthorize or treat this as zero performance.
The two relation tools query current relationships independently of historical mode.

### Q: A custom date range or an extra parameter returns 400.

Pass begin/end together as Unix-ms strings with `periodType: "custom"`, or omit periodType.
Other named periods cannot be combined with bounds; unknown period names return `51000`.
CPS detail has no custom/begin/end; TVB detail only accepts uid. Nine mode-validated
endpoints also reject unknown parameter names. See [period rules](period-type.md).

TVB custom windows are limited to 90 days and a 180-day lookback. Missing or malformed
parameters may produce different business codes; read the returned code and message.

### Q: I passed an invalid link filter and got all results.

CPS link/co-inviter queries may ignore invalid enum values. Use exact
lowercase `standard` / `co_inviter` and `normal` / `abnormal` where supported. Parameter
**name** validation and enum **value** validation are different; do not rely on fallback
behavior or assume TVB has the same normalization.

### Q: 429 Too Many Requests.

Pace requests and retry with exponential backoff, respecting retry guidance when present.
Limits may vary by tool; five concurrent requests is not the same as five
requests per second. Prefer monthly aggregates over hundreds of daily calls when that
answers the question. Do not promise a universal 5-RPS allowance.

### Q: Detail says "The user isn't your invitee", but I believe the relationship exists.

Check the current **direct** relationship with `okx-affiliate-invitee-relation` or
`affiliate_tvb_get_invitee_relation`, according to the available workflow. False can mean
an invalid/unresolvable UID or no direct relationship; lookup failures are errors, not
false. A true relation does not guarantee a row in a trading list, data freshness or
metric-view permission. Missing rows alone do not prove a broken relationship or churn.

---

## Scope and permissions

### Q: Should I grant Trade / Earn / Asset Transfer scopes?

**No.** This MCP is read-only. Granting write scopes is unnecessary and only widens the
blast radius if your token leaks. The recommended config is *Live Trading → Read-only* and
nothing else.

### Q: Can I use my Demo trading account?

The MCP server does not currently expose demo affiliate data. The OAuth flow lets you toggle
the *Demo trading* scope, but it does not enable this live affiliate workflow. Use a
live affiliate account.

---

## Data semantics

### Q: Are the timestamps UTC?

These fields are encoded as Unix epoch **milliseconds**, but distinguish three rules:

- CPS performance-summary/invitee-list extract **UTC calendar dates** from custom
  `begin`/`end`, discard time of day for statistics, and include both dates.
- TVB custom dates, preset windows and underlying business-day aggregation use
  **Asia/Shanghai (UTC+08:00)**. CPS UTC date extraction does not change that aggregation.
- CPS `joinTimeBegin`/`joinTimeEnd` filter relationship timestamps and retain the supplied
  time-of-day boundaries; they are not statistics dates.

Use the suite-specific examples in [period rules](period-type.md). In particular, do not
reuse Asia/Shanghai midnight timestamps as CPS custom statistics bounds.

### Q: Can I query one hour of CPS commission using begin/end?

No. Two valid bounds on the same UTC date select that date's daily statistics, not the
intraday interval. An `end` at the next UTC midnight includes the next date as well;
use one millisecond before that midnight to select only the preceding date.

### Q: Are the financial fields period-scoped or lifetime?

It depends on the tool:

- `okx-affiliate-performance-summary` — period-scoped (`periodType` chooses the window;
  `total` is lifetime).
- `okx-affiliate-invitee-list` — period-scoped per row (`depAmt`, `totalFee`,
  `totalCommission`, `totalVol` apply to the selected statistics window). For lifetime
  data, omit `periodType`, `begin` and `end`, or use `total` without bounds. Supplying
  both bounds without `periodType` selects a custom window, not lifetime data.
- `okx-affiliate-invitee-detail` — **lifetime totals** (`totalVol`, `totalCommission`,
  `accFee`, …), plus `volMonth` for the current calendar-month volume. It now also accepts a
  `periodType` parameter that adds one period-scoped field, `volPeriod` (volume in the chosen
  window); `volPeriod` is returned only when `periodType` is supplied. `custom` is not
  supported on this tool.
- `okx-affiliate-sub-affiliate-list` — **lifetime only** (new schema removed the period
  filter for sub-affiliates).

### Q: Why are some fields decimal strings, not numbers?

To preserve precision. Affiliate balances and trading volumes can have many significant
digits; converting to a JSON number can lose precision in some clients. Always parse as
`Decimal` / `BigDecimal` if you do arithmetic on them.

### Q: How fresh is the data?

Use `uTime` on responses that expose it; it may be empty and is not present on every
endpoint. TVB bonus accrues hourly, but that does not guarantee a maximum one-hour lag.
Report the returned snapshot time or say it is unavailable. Relation tools read current
relationships independently of the trading aggregates.

### Q: Where did `hasDeposit` / `hasTrade` / `countryCode` filters go?

Removed in the recent MCP overhaul. To find "deposited but never traded" cohorts, pull the
invitee list and filter client-side (`depAmt > 0 && totalVol === 0`). For country filtering,
filter the response by the `country` field.

### Q: Why does a TVB metric contain an empty string?

`""` means hidden or unavailable, not zero. Program eligibility and per-field permissions
can hide counts, volume, deposits, withdrawals, asset ranges and first-event times. Keep
these values out of arithmetic and report coverage. A visible `"0"` is a numeric zero.
Sorting by an invisible deposit/volume metric may also be denied.

### Q: My TVB UID/site filter changes the rows but not the summary. Is that a bug?

The summary covers the affiliate's selected period, tradeType and feeTier. The uids,
keyword and inviteeSiteDC filters affect only the invitee rows. It is not the selected users' or selected site's total. Even an empty
invitees array can accompany a nonzero summary. `totalPage` counts the filtered rows.

### Q: Does inviteeSiteDC = 0 query every site?

No. Omitted, `"0"` and `"2"` select EU; `"1"` selects HK; `"3"` selects US. This is a
TVB list data filter, not an instruction to change the MCP URL or OAuth resource. TVB
detail accepts only uid; no region parameter is needed.

### Q: Can I calculate a user's exact current assets or TVB bonus?

TVB exposes asset **range bounds**, not an exact balance, and does not expose per-invitee
bonus. Lifetime deposits minus withdrawals are net flows, not current assets. Bonus is
available at affiliate, fee-tier and link level; accrued bonus is not necessarily settled.

---

## Operational

### Q: Where is the token stored?

It depends on the client:

- **Claude Code** — encrypted in `~/.claude/state.json` (or platform keychain on macOS).
- **Codex** — see your client's docs; usually a per-app config dir.
- **Hermes Agent (via skill)** — `~/.hermes/data/okx-affiliate-mcp/token.json` in plain JSON,
  plus a managed `mcp_servers` block in `~/.hermes/config.yaml`.
- **OpenClaw (via skill)** — `~/.openclaw/data/okx-affiliate-mcp/token.json` in plain JSON.

### Q: Can I share the token with a teammate?

**No.** OAuth tokens are tied to a single OKX account. Each teammate completes their own
OAuth flow.

### Q: I changed the OKX password / 2FA. Do I need to re-auth?

OKX may invalidate active OAuth grants when you reset credentials. If you start seeing 401s
after a security change, re-run `/mcp` to mint new tokens.
