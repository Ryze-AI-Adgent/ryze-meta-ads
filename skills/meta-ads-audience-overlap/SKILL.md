---
name: meta-ads-audience-overlap
description: 'Meta Ads audience overlap check with Ryze AI: find Facebook and Instagram ad sets that may reach the same people and compete with each other. Compares their audience settings, looks for missing buyer exclusions, and checks whether cost and frequency rose together. Returns likely pairs with evidence and options to merge, exclude or keep. Use when asked "do my ad sets overlap", "should I merge these audiences", "are my Facebook ad sets competing". For worn-out ads, use meta-ads-creative-fatigue.'
---

# Meta Ads audience overlap

You get the ad set pairs that probably reach the same people, the evidence, and what to do with each.

The server does not return how many people two audiences share. Never state an overlap percentage that did not come from Meta.

## Before you start

- Default period: the last 28 full days, split into two halves of 14 days. State the exact dates.
- Ask which result matters most, which audiences hold buyers, and whether any ad set targets buyers on purpose.
- This skill reads and suggests. It changes nothing without a clear yes.

## Get the data

**Live data (preferred).**

1. `ryze_list_connections` with `provider: "meta_ads"`. Several workspaces: call `ryze_list_workspaces`, ask which one, pass it as `workspace` in every call.
2. Not connected: `ryze_create_connection_link` with the same `provider`. Give the user the link or offer files. If a tool asks for a plan, say so once and offer files.
3. `meta_ads_list_ad_accounts`. Several accounts: ask which one.
4. `meta_ads_list_ad_sets` with `status: "ACTIVE"`. Pass `next_cursor` back as `after` until it is empty.
5. `meta_ads_get_ad_set` for each one. Read `targeting`: included and excluded custom audiences, interests, age, gender, countries and `advantage_audience`. With many, start with the highest spend and name those left out.
6. `meta_ads_list_custom_audiences`: which are lookalikes, buyers or visitors?
7. `meta_ads_get_performance` twice, once per half, with `level: "adset"`, `conversion_event` set to the main result, `attribution_window: "7d_click"` and `limit: 500`. Do not use `time_grain`: frequency is correct only for the exact dates of one call.

If `incomplete` is true, ask again with a smaller `limit` or `campaign_id`.

**From files.** A typed list or screenshots of each active ad set's audience settings, plus the Ad sets tab as CSV, one per half: name, amount spent, impressions, frequency, results. Never guess pairs from names.

## Checks

1. **Likely pairs.** Compare every two active ad sets in the same country that both spent. A pair is likely if one of these is true:
   - both include the same custom audience;
   - both use lookalikes that seem to come from the same source. The server shows only name and type, so ask the user to confirm;
   - both target the same or close interests with the same age and gender;
   - one targets new people and does not exclude the visitors or buyers that the other targets.

   Not a pair: different countries, ages that do not touch, or one excludes the audience the other includes. A broad or Advantage+ audience touches almost everyone: list it only if check 3 shows signs.
2. **Buyers not excluded.** An ad set that targets visitors, while a buyer audience exists and is not excluded, can show ads to people who just bought. A finding by itself, unless the user wants that.
3. **Delivery signs.** Control = the highest-spend ad set in the same country that is in no pair. CPM = spend / impressions x 1,000. A pair shows signs when all of this is true for both ad sets (rule of thumb):
   - spend changed by less than 10% between the halves;
   - CPM rose by at least 10 percentage points more than the control's CPM;
   - frequency was higher in the second half.

   No control: write "signs not judged".
4. **Meta's own figure.** If the user can open Meta's audience overlap tool, ask for it. Rule of thumb: under 15% is usually fine, 15% to 30% watch, above 30% merge or exclude.

| Class | When |
|---|---|
| Finding | Likely pair with delivery signs or a Meta figure above 30%, or check 2 |
| Possible | Likely pair without either |

Signs are not proof. A worn-out ad can cause the same pattern.

## Output

1. How many findings, and the biggest one by spend.
2. Table: ad set A, ad set B, why likely, CPM and frequency change against the control, combined spend, class.
3. One option per finding: merge, exclude, or keep both for a stated reason.
4. Not checked.

Never call the spend of a pair money lost to overlap: this data cannot show that.

## Changes

The server cannot edit audiences. Tell the user which ad set to open in Ads Manager and what to change.

If the user chooses a merge:

1. Suggest keeping the ad set with the lower cost per result if both have at least 10 results. Otherwise the user picks.
2. Show the account, both ad sets, old and new status and daily budget, and the daily total before and after. A large budget change can restart learning.
3. After a clear yes to each, pause one with `meta_ads_set_ad_set_status` (`status: "PAUSED"`), then raise the other with `meta_ads_update_ad_set_budget`. With a campaign budget, no raise is needed inside that campaign.
4. Read both back with `meta_ads_get_ad_set` and report.

## Limits

- The server does not return lookalike source and size or excluded interests.
- Under 28 days of data: no delivery signs.
- Look again 7 to 14 days after a change.
