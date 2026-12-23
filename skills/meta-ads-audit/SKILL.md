---
name: meta-ads-audit
description: 'Reviews a Meta Ads account (Facebook and Instagram) and ranks the problems by the money they touch: tracking, wrong goals, spend without results, ad sets too small to learn, weak placements and room to grow. Use when asked "audit my Meta ads", "where do I waste money on Facebook ads", "which ad sets should I pause". For one sudden change in cost or results, use meta-ads-performance-drop.'
---

# Meta Ads audit

You get a short verdict, a ranked list of what costs money, and up to three next steps.

## Before you start

- Ask once: which result matters most (purchase, lead or registration), what one result may cost, and how many orders or leads the business really had. Without answers, continue and say which verdicts are weaker.
- Default period: the last 28 full days, ending yesterday (account time zone). State the exact dates. If people often buy days after the click, end it earlier.
- It reads and suggests. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. `ryze_list_connections` with `provider: "meta_ads"`. Several workspaces: call `ryze_list_workspaces`, ask which one, pass it as `workspace` in every call.
2. Not connected: `ryze_create_connection_link` with the same `provider`. Give the user the link or offer files. If a tool asks for a plan, say so once and offer files.
3. `meta_ads_list_ad_accounts`. Several accounts: ask which one.
4. `meta_ads_get_account_summary` for the period: status, currency, time zone.
5. `meta_ads_list_pixels`, then `meta_ads_list_campaigns` and `meta_ads_list_ad_sets` with `status: "ACTIVE"`: last event time, goals, budgets.
6. `meta_ads_get_performance` with `level: "adset"`, then `level: "ad"`. Set `conversion_event` to the main result, or all event types are added together. Set `attribution_window: "7d_click"` to count every ad set the same way (can be lower than Ads Manager).
7. `meta_ads_get_ad_set` for the ad sets with the most spend: `custom_event_type` is the event it optimizes for.
8. `meta_ads_get_performance_breakdown` with `breakdown: "placement"` and `level: "account"`.

If `incomplete` is true, or `row_count` is above the rows you got, narrow by `campaign_id` or raise `limit` (up to 500). Missing rows are not zero.

**From files.** CSV exports of the Ad sets and Ads tabs for the same dates: name, delivery, attribution setting, result indicator, results, amount spent, impressions, link clicks. Optional: a placement breakdown. Compare only rows with the same result indicator and attribution setting.

## Checks

Target = the cost per result the user gave. Without one: total spend / total results of ad sets that optimize for the main result. Say so. The cut-offs in checks 3, 4 and 7 are rules of thumb.

1. **Can the results be trusted?** Look at the pixel's last event time. Zero results while clicks continue means check tracking first. More results in Meta than in the business: likely double counting. Far fewer: likely missing events. Until this is clear, call all amounts provisional and suggest no pause.
2. **Right goal?** An ad set that optimizes for clicks, page views, reach or engagement while the business needs sales or leads: ask if that is on purpose.
3. **Spend with no results.** Expected results = spend / target. Below 1: too little data. From 1 to under 3: watch. 3 or more, with zero results and at least 1,000 impressions: pause candidate, all its spend is at stake.
4. **High cost.** Judge only rows with at least 10 results. From 1.5 times the target: trim. From 2 times: cut or rebuild. Money at stake = spend - results x target.
5. **Too small to learn.** Meta says an ad set usually needs about 50 optimization events in the 7 days after its last significant edit to leave the learning phase. Several ad sets in one campaign with the same goal, each far below that per week: suggest fewer ad sets.
6. **Placements.** Use checks 3 and 4. Exclude a placement only if it is large and clearly worse.
7. **Room to grow.** At least 10 results, cost at or below 0.8 times the target, and daily spend at 90% or more of the daily budget on most days. Use `time_grain: "day"` for this, and `meta_ads_get_change_history` for past budget changes. First step: at most 10% more.

Count the money of each ad set once.

## Output

1. Account health, the biggest problem and the money at stake, in two sentences.
2. Table: object, finding, spend, results, cost per result, call (pause, trim, watch, keep, raise).
3. Up to three next steps with amounts.
4. "Not checked", with what would fill each gap.

## Changes

Turn on or off: `meta_ads_set_campaign_status`, `meta_ads_set_ad_set_status`, `meta_ads_set_ad_status`. Daily budget: `meta_ads_update_campaign_budget`, `meta_ads_update_ad_set_budget`. Lifetime budgets: only in Ads Manager.

1. Show the account, the object, old value, new value and possible cost. Turning something on starts spending. A raise costs the difference every day.
2. Wait for a clear yes to that exact change. One change at a time.
3. Make it, read it back with the matching list or get tool, and report.

Recommend pausing, never removing. Archiving and deleting are permanent: only if the user asks for removal in their own words and confirms the exact object.

## Limits

The server does not return learning status, quality rankings, each ad set's attribution setting, single pixel events or custom conversions. Ask for a screenshot (the Delivery column shows learning status) or write "not checked". Under about 10 results a week in the whole account, most checks lack data: say so.
