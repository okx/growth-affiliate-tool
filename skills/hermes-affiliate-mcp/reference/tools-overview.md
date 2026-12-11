# OKX Affiliate MCP tools — quick reference

The full catalog has 7 CPS and 6 TVB tools. Availability depends on your region and
account permissions; discover available tools through `tools/list`.
CPS tools share the `okx-affiliate-` prefix (omitted below; Hermes names are
`mcp_okx_affiliate_okx_affiliate_<tool>`); TVB tools use the names in the footnote:

| Tool                              | What it returns                                                       |
| --------------------------------- | --------------------------------------------------------------------- |
| `performance-summary`             | Aggregate metrics — invitees, deposits, volume, commission, broken down by Spot / Derivatives / BSC over a chosen window |
| `invitee-list`                    | Paginated invitee list with deposits, trading, KYC status             |
| `invitee-detail`                  | Deep dive on a single invitee by external UID                          |
| `link-list`                       | Your invite links + commission rates + cumulative stats (incl. 24h)   |
| `sub-affiliate-list`              | Sub-affiliates in your MLRS network (lifetime data)                   |
| `co-inviter-list`                 | Channels where you are listed as a co-inviter                          |
| `affiliate_tvb_get_performance_summary` †  | TVB (Trading Volume Bonus) aggregate summary — accrued bonus, valid/eligible volume, valid invitee/trader counts, FTT/FTD, `multiplier`; settled in USDC |
| `affiliate_tvb_get_tier_breakdown` †       | TVB bonus by invitee fee tier (Regular + VIP1–VIP5) — per-tier valid/eligible volume, fixed bonus rate, accrued bonus |
| `affiliate_tvb_get_invitee_list` †         | Paginated TVB invitee list + affiliate aggregates; filter/sort by fee tier, trade type, UID (a UID may span multiple fee-tier rows) |
| `affiliate_tvb_get_invitee_detail` †       | Single TVB invitee by UID — identity, KYC, fee tier, trading/eligible volume, deposit (lifetime) |
| `affiliate_tvb_get_link_list` †            | Paginated TVB performance per invite link / channel — valid invitees & traders, eligible volume, accrued bonus |
| `invitee-relation` | Current direct invitation relationship; boolean isInvitedByMe |
| `affiliate_tvb_get_invitee_relation` † | TVB workflow current direct invitation relationship |

† Full canonical names (do **not** follow the `okx-affiliate-*` prefix convention); exposed by
Hermes as `mcp_okx_affiliate_affiliate_tvb_get_*` (e.g.
`mcp_okx_affiliate_affiliate_tvb_get_performance_summary`).

Full parameter and field reference: see the upstream docs at
<https://github.com/okx/growth-affiliate-tool/blob/master/docs/tools-reference.md>.

## Calling rules

- Choose CPS or TVB for the requested period. `50012` indicates a mode mismatch or
  indeterminate mode; it is not an OAuth failure. Relation checks are current and
  independent of historical mode.
- Preset windows and business-day aggregation use Asia/Shanghai. CPS summary/list custom
  bounds extract **UTC calendar dates**, inclusive of both dates, not intraday intervals.
  Encode requested date labels at UTC midnight through the day after the last date at
  UTC midnight minus one millisecond. TVB custom dates still use Asia/Shanghai.
  CPS join-time filters retain actual timestamp boundaries; do not reuse statistics bounds.
  Custom requires both begin/end; do not combine them with another named period.
  Omitted periodType with both bounds selects custom; omit all window arguments for total.
  Unknown parameters are rejected on the nine
  mode-validated endpoints.
- CPS invitee-list uses `uid`, not keyword. TVB uses `uids`, plus an optional exact-UID
  keyword and inviteeSiteDC (omitted/0/2=EU, 1=HK, 3=US).
- CPS/TVB invitee-list default to 100 rows; maximum page size is 1000. UID batch
  filters remain limited to 100 distinct UIDs.
- Use totalPage where provided; TVB rows are in data[0].invitees. TVB summary does
  not narrow with UID/site filters. Hidden empty strings are not zero.

## Natural-language prompts (examples)

- "What was my affiliate performance yesterday?"
- "Show me my top 20 invitees by 7-day commission."
- "List all invite links with their 24-hour commission."
- "Who in my network qualifies for VIP1 upgrade?"
- "Which whales in my top-50 LTV have gone inactive in the last 30 days?"

Hermes will route these to the right tool automatically.

- "Is this UID currently my direct invitee?"
- "Show these TVB UIDs in the EU region for the last 30 days."
