---
name: meta-ads-creative-fatigue
description: 'Meta Ads creative fatigue check with Ryze AI: find Facebook and Instagram ads that are wearing out by click-through rate (CTR) and frequency, and see which ad creative to replace first. Compares each ad with its own first weeks on click rate and frequency, sorts ads into tired, watch and healthy, and gives the extra cost per week and a replacement order. Use when asked "which Meta ads are fatigued", "is my creative tired", "what should I replace first on Instagram". For a whole account review, use meta-ads-audit.'
---

# Meta Ads creative fatigue

You learn which ads are worn out, what that costs per week, and which to replace first. An ad is tired when people see it more often and click it less. A monthly total hides this, so work week by week.

## Before you start

- Ask which result matters most (purchase, lead or registration).
- Default period: the last 8 full weeks, Monday to Sunday. State the exact dates.
- This skill reads and suggests. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. `ryze_list_connections` with `provider: "meta_ads"`. Several workspaces: call `ryze_list_workspaces`, ask which one, pass it as `workspace` in every call.
2. Not connected: `ryze_create_connection_link` with the same `provider`. Give the user the link or offer files. If a tool asks for a plan, say so once and offer files.
3. `meta_ads_list_ad_accounts`. Several accounts: ask which one.
4. `meta_ads_get_performance` eight times, once per week (`date_from` a Monday, `date_to` the next Sunday), with `level: "ad"`, `conversion_event` set to the main result, `attribution_window: "7d_click"` and `limit: 500`. Do not use `time_grain`: frequency is correct only for the exact dates of one call and cannot be added or averaged.
5. `meta_ads_list_ads` with `status: "ACTIVE"`: which ads still run, when they were created, their `creative_id`.
6. For tired ads only: `meta_ads_get_creative`, to say what the ad shows.

Match ads across weeks by `id`, not by name. If `incomplete` is true, or `row_count` is above the rows you got, narrow by `campaign_id`. Missing rows are not zero.

**From files.** Ads tab, last 8 full weeks, breakdown by week, as CSV: ad name, ad set name, amount spent, impressions, link clicks, frequency, results, result indicator, attribution setting. One total for the period is not enough. Compare only rows with the same result indicator and attribution setting.

## Checks

Baseline = the ad's first two full weeks in the data, kept as two separate weeks. Latest = the last full week. All cut-offs are rules of thumb, not Meta rules.

1. **Can this ad be judged?** It needs at least 4 full weeks of data, and at least 1,000 impressions and 30 link clicks in each compared week. Otherwise write "not enough data". If the ad is older than the 8 weeks, its baseline may already be tired. Offer to pull its first two weeks.
2. **Rule out a broken link.** Zero link clicks on 1,000 or more impressions, after weeks with clicks: check the link and the page first. Clicks steady but results at zero: check tracking first. Neither is fatigue.
3. **Click rate** = link clicks / impressions. Compare the latest week with each baseline week.
4. **Frequency.** Compare the same weeks. One high number alone proves nothing.
5. **Verdict.**

| Verdict | Rule |
|---|---|
| Tired | Against both baseline weeks, click rate fell by 25% or more and frequency rose by 20% or more |
| Watch | Click rate fell by 25% or more against at least one baseline week, but the full rule is not met |
| Healthy | Click rate did not fall by 25% against either week |

Click rate down with flat frequency points to the audience, the offer or the auction. A click rate that was low from the start means a weak ad, not a tired one.

6. **Extra cost per week.** Baseline cost per result = spend of both baseline weeks / results of both weeks. Extra cost = latest spend - latest results x baseline cost per result, only if positive. No baseline results: leave it blank. This is an estimate, not a promised saving.

## Output

1. Two sentences: how many ads were checked, which are tired, the extra cost per week.
2. Table, tired ads first: ad (ad set), click rate and frequency in both baseline weeks and the latest week, cost per result, verdict, extra cost per week.
3. Replacement order: highest extra cost first, with what the ad shows now and what a new version could change.
4. Ads that were not judged, with the reason.

## Changes

This skill can only pause a tired ad, with `meta_ads_set_ad_status` (`object_id`, `status: "PAUSED"`). The user adds new ads in Ads Manager.

1. Suggest putting the new ad live in the same ad set first.
2. Call `meta_ads_list_ads` with `ad_set_id` and `status: "ACTIVE"`. If this is the last active ad, say that the ad set will stop.
3. Show the account, ad set, ad, old and new status and the possible cost (no added spend, but its results stop). Wait for a clear yes to that exact ad.
4. Pause it, call `meta_ads_list_ads` for the ad set without a status filter, and report the status you read.

## Limits

- The server does not return video watch figures, quality rankings or learning status. Ask for a screenshot.
- An ad with several images or texts is judged as a whole.
- The latest week's results may still grow.
