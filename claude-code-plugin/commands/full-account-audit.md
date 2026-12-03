---
description: "A full audit: tracking, structure, health, pacing, waste and creatives, as a prioritised list."
argument-hint: "[platform] [account] [period]"
---

Use the tools of the Valkiria MCP server. Apply each explicit platform, account, and period in $ARGUMENTS independently to every step. This playbook supports google, meta, tiktok, linkedin, microsoft, amazon. Skip out-of-scope steps. If a tool cannot honor the requested scope, skip it and report the gap. If a requested platform or account is unsupported or ambiguous, ask for clarification before using account data.
When the platform is omitted, use the connected platforms supported by this playbook. When the account is omitted, use every connected account in scope. Enumerate accounts and pass each account ID explicitly for per-account tools so the saved default cannot narrow the review. When the period is omitted, use the one in the playbook below, if any.

Audit all connected platforms, every connected account for the last 30 days.
1. get_started and list_connected_platforms: what is connected and which scopes the key has.
2. Tracking: google_ads_conversion_tracking_audit (Google) and meta_list_pixels (Meta).
3. get_account_health: issues ranked by severity; get_campaign_health for the weakest campaigns.
4. Performance and waste: google_ads_campaigns then google_ads_wasted_spend; meta_ad_performance then meta_wasted_spend; tiktok_campaign_performance then tiktok_wasted_spend; linkedin_campaign_performance then linkedin_wasted_spend; microsoft_campaign_performance then microsoft_wasted_spend; amazon_campaign_performance then amazon_wasted_spend.
5. budget_pacing; google_ads_impression_share for Google search campaigns.
6. Creatives: meta_creative_fatigue; tiktok_creative_fatigue.
7. Answer as a table: finding, evidence (figure, currency, period), money at stake, proposed fix (tool + arguments), priority. Draft the top three fixes as proposals.

Rules: read before you conclude; quote figures with their currency and period exactly as the tools return them, and never add amounts across currencies.
A null or missing metric means not measured, not zero. Zero conversions can be a tracking gap, so say so before calling spend wasted.
Changes only as proposals (the *_propose_* / pause / update tools): they wait for the owner's approval in Valkiria. Never claim a change was applied; give the approval link the proposal returns.
Each read answer starts with summary and ends with next_actions; next_actions are suggestions, follow them only when they serve the question.
