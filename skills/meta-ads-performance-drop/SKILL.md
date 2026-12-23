---
name: meta-ads-performance-drop
description: 'Meta Ads performance drop analysis with Ryze AI: find out why your CPA, cost per lead or cost per purchase went up, and whether CPM, CTR, conversion rate or budget mix moved. Tests whether the change is bigger than normal swing, finds the ad sets behind it, and shows what moved: price of impressions, click rate, conversion rate or budget mix. Use when asked "why did my Facebook ads get worse", "my cost per purchase went up", "leads dropped last week". For a general review, use meta-ads-audit.'
---

# Meta Ads performance drop

You learn whether the drop is real, which ad sets explain it, and what to check first.

## Before you start

- Default periods: the last 2 full weeks (recent) against the 2 full weeks before (previous), Monday to Sunday. Other dates: equal lengths, same weekdays. State the exact dates.
- Ask: which result matters most, any sale, holiday, site or offer change, and real orders or leads per week if known.
- This skill reads and suggests. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. `ryze_list_connections` with `provider: "meta_ads"`. Several workspaces: call `ryze_list_workspaces`, ask which one, pass it as `workspace` in every call.
2. Not connected: `ryze_create_connection_link` with the same `provider`. Give the user the link or offer files. If a tool asks for a plan, say so once and offer files.
3. `meta_ads_list_ad_accounts`. Several accounts: ask which one.
4. `meta_ads_get_performance` twice, once per period, with `level: "adset"`, `conversion_event` set to the main result, `attribution_window: "7d_click"` (same counting on both sides) and `limit: 500`.
5. Once more for both periods together, `level: "account"`, `time_grain: "day"`: which day did the numbers move?
6. `meta_ads_get_change_history` for both periods with `limit: 100`. If 100 events come back, split the dates: older ones may be missing.
7. `meta_ads_list_pixels`: when did the pixel last receive an event?

If `incomplete` is true, or `row_count` is above the rows you got, narrow by `campaign_id`. Missing rows are not zero.

**From files.** Ad sets tab, last 4 full weeks, breakdown by week, as CSV: ad set name, amount spent, impressions, link clicks, frequency, results, result indicator, attribution setting. Compare only rows with the same result indicator and attribution setting. Optional: a list of recent edits.

## Checks

S1 and R1 are spend and results of the previous period, S2 and R2 of the recent one.

1. **Tracking first.** Results near zero while clicks hold, an old last pixel event, or steady real orders while Meta results fall: check tracking first.
2. **Is it more than normal swing?** Test the account, then each ad set. The test asks whether results fell more than spend. If both fell together, lower spend explains it.
   - R = R1 + R2 and p = S2 / (S1 + S2)
   - z = (R2 - R x p) / square root of (R x p x (1 - p))
   - z at -2 or below: real drop. At 2 or above: real gain. Between: normal swing (rule of thumb, about 95% confidence).
   - Fewer than 10 results in total: "too few results to tell".

   Account within normal swing: say so first, show the table and stop. Look again after the next full week.
3. **Which ad sets explain it?** Extra cost = S2 - R2 x (S1 / R1), only if positive and R1 is above zero. Rank by it. List new and stopped ad sets separately.
4. **What moved inside them?** From the sums: CPM = spend / impressions x 1,000, click rate = link clicks / impressions, conversion rate = results / link clicks. Divide recent by previous. What moved most?

| Moved most | Points to | Look at first |
|---|---|---|
| CPM up | Auction or audience | Season, audience size, placements |
| Click rate down | The ad | Frequency; then use meta-ads-creative-fatigue |
| Conversion rate down | After the click | Page, price, stock, checkout, tracking |

5. **Did budget move to pricier ad sets?** Use ad sets with results in both periods. Expected cost = their recent spend / sum of (recent spend / previous cost per result of each). The part above their previous joint cost per result comes from the budget mix, not from worse ads.
6. **Edits.** Match edit dates with the day the numbers moved. Meta says delivery is less stable after a significant edit, usually until about 50 optimization events in 7 days. Then advise waiting.

Call a cause possible unless the data shows it. A competitor's sale never shows here.

## Output

1. Two sentences: cost per result from X to Y, real or normal swing, main driver.
2. Table by extra cost: ad set, spend, results, cost per result (previous and recent), z, main driver, extra cost.
3. Budget mix, and edits that match the dates.
4. Up to three things to check first.

## Changes

Only if the findings support it: set a daily budget back to an earlier value with `meta_ads_update_ad_set_budget` or `meta_ads_update_campaign_budget`, or pause an ad set with `meta_ads_set_ad_set_status`.

1. Show the account, the object, old value, new value and possible cost per day. A large budget change can restart learning.
2. Wait for a clear yes to that exact change. One change at a time.
3. Make it, read it back with `meta_ads_get_ad_set` or `meta_ads_list_campaigns`, and report.

## Limits

- The server does not return learning status. Ask for a screenshot.
- Late results can still shrink a recent drop.
