---
name: meta-ads-ab-test
description: 'Reads a Meta Ads test between two ads, ad sets or campaigns. Checks that the test was fair, tests whether the gap in cost per result is bigger than chance, and answers winner, no winner yet or not a clean test. Also plans the size of the next test. Use when asked "did my A/B test win", "which ad is better", "how long should I run this Facebook test". For ads that got worse over time, use meta-ads-creative-fatigue.'
---

# Meta Ads A/B test

You get one answer per test (winner, no winner yet, not a clean test) and how many more results are needed.

## Before you start

- Ask: which two variants, what was different, the test dates, which result decides, how long people take to buy after a click, and whether Meta's A/B test tool split the audience (the server does not show it).
- State the exact dates. Only planning a test? Go to check 5.
- This skill reads and suggests. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. `ryze_list_connections` with `provider: "meta_ads"`. Several workspaces: call `ryze_list_workspaces`, ask which one, pass it as `workspace` in every call.
2. Not connected: `ryze_create_connection_link` with the same `provider`. Give the user the link or offer files. If a tool asks for a plan, say so once and offer files.
3. `meta_ads_list_ad_accounts`. Several accounts: ask which one.
4. Find the variants with `meta_ads_list_campaigns`, `meta_ads_list_ad_sets` or `meta_ads_list_ads`. For ad sets, compare audience, goal, event and budget with `meta_ads_get_ad_set`.
5. `meta_ads_get_performance` for exactly the test dates with the matching `level` (`campaign`, `adset` or `ad`), `conversion_event` set to the deciding result, and `attribution_window: "7d_click"` for equal counting.
6. The same with `time_grain: "day"`: did both run every day?
7. `meta_ads_get_change_history` for the test dates: was anything edited?

**From files.** Ad sets or Ads tab for exactly the test dates, as CSV: name, amount spent, impressions, link clicks, results, result indicator, attribution setting. Optional: a screenshot of Meta's test result.

## Checks

1. **Was it a clean test?** All of these must hold:
   - a random split, as Meta's A/B test tool makes. Two ads in one ad set are not a test: Meta chose where to spend;
   - only one thing was different;
   - same result, same counting window, same dates, similar budget;
   - no edits on the way.

   If one fails or cannot be confirmed: "not a clean test", numbers as a hint only.
2. **Is the gap bigger than chance?** S is spend, R is results, for variants A and B.
   - R = R_A + R_B and p = S_A / (S_A + S_B)
   - z = (R_A - R x p) / square root of (R x p x (1 - p))
   - Cost ratio = (S_B / R_B) / (S_A / R_A)
   - 95% range of the ratio = exp( ln(ratio) ± 1.96 x square root of (1/R_A + 1/R_B) )

   Say it in words: "B costs between 5% and 60% more per result than A". Zero results in a variant: no ratio, no winner.
3. **Verdict.**

| Verdict | Rule |
|---|---|
| Winner | Clean test, at least 7 full days, at least 30 results per variant (rules of thumb), and z at 1.96 or above (A wins) or at -1.96 or below (B wins) |
| No winner yet | Clean test, but one of the other conditions is missing, or late results may still arrive |
| Not a clean test | Check 1 failed |

   Click rate and conversion rate explain why but never decide the winner. More than two variants: a hint only, then test the best two.
4. **Results still needed.** Total per variant = 2 x (2.80 / ln(ratio))², for 95% confidence and 80% power. Subtract what it has, divide by its results per day. If that takes months, suggest a bolder test.
5. **Plan the next test.** One change, equal budgets, at least 7 days, in Meta's A/B test tool. Use the formula from check 4 with the gap that matters. A 20% gap (ratio 1.2) needs about 470 results per variant, a 50% gap about 96. Budget per variant = results needed x cost per result of the last 28 days. Fix the end date in advance: stopping on the first good day invites a false winner.

## Output

1. The verdict and the range in words.
2. Fairness: split, counting, dates, length, edits.
3. Table: variant, spend, results, cost per result, click rate, conversion rate. Below it: z, ratio, 95% range.
4. Next step: pause the loser, run about N more days, or set up a clean test with a budget.

## Changes

Only after the verdict "winner": pause the losing variant with `meta_ads_set_ad_status`, `meta_ads_set_ad_set_status` or `meta_ads_set_campaign_status` (`object_id`, `status: "PAUSED"`). The user creates tests and ads in Ads Manager.

1. Show the account, the object, old and new status and possible cost: no added spend, but a shared budget moves to what still runs.
2. Wait for a clear yes to that exact object.
3. Pause it, read the status back with the matching list tool, and report.

## Limits

- Counts cover 7 days after a click, so they can differ from Ads Manager. If Meta's own test result disagrees, show both.
- For results other than purchases, leads and registrations, ask for an export.
