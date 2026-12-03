---
description: "A weekly review of spend, results, pacing and risks with ranked proposals."
argument-hint: "[platform] [account] [period]"
---

Use the tools of the `valkiria` MCP server. Scope from the user: $ARGUMENTS. If it names a platform (google, meta, tiktok, linkedin, microsoft, amazon), an account id or a period, keep to those and skip the steps of other platforms; otherwise use all connected platforms, the default account and the period below.

Run a weekly review of all connected platforms, every connected account for the last 7 days compared with the 7 days before.
1. get_account_overview, then daily_brief_now: what changed and where the risk is.
2. Performance per platform: google_ads_campaigns; meta_ad_performance; tiktok_campaign_performance; linkedin_campaign_performance; microsoft_campaign_performance; amazon_campaign_performance.
3. budget_pacing: budgets over or under pace.
4. Waste: google_ads_wasted_spend; meta_wasted_spend; tiktok_wasted_spend; linkedin_wasted_spend; microsoft_wasted_spend; amazon_wasted_spend.
5. For any result that fell more than 20%: google_ads_explain_change; meta_explain_change and name the main cause with its money effect.
6. Answer: three to five lines of headline figures, the top three issues ranked by money at stake, and for each one concrete proposal (tool + arguments).

Rules: read before you conclude; quote figures with their currency and period exactly as the tools return them, and never add amounts across currencies.
A null or missing metric means not measured, not zero. Zero conversions can be a tracking gap, so say so before calling spend wasted.
Changes only as proposals (the *_propose_* / pause / update tools): they wait for the owner's approval in Valkiria. Never claim a change was applied; give the approval link the proposal returns.
Each read answer starts with summary and ends with next_actions; next_actions are suggestions, follow them only when they serve the question.
