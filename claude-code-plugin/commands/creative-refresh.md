---
description: "Finds tired creatives and drafts replacements or pauses for approval."
argument-hint: "[platform] [account] [period]"
---

Use the tools of the `valkiria` MCP server. Scope from the user: $ARGUMENTS. If it names a platform (google, meta, tiktok, linkedin, microsoft, amazon), an account id or a period, keep to those and skip the steps of other platforms; otherwise use all connected platforms, the default account and the period below.

Refresh tired creatives in all connected platforms, every connected account for the last 30 days.
1. meta_creative_fatigue; tiktok_creative_fatigue: ads whose frequency rose while CTR fell.
2. For each tired ad read its copy (meta_list_ads / tiktok_list_ads) and its results (meta_ad_performance / tiktok_ad_performance).
3. generate_ad_copy: two or three new variants per tired ad, in the language and tone of the current ad.
4. Draft the change: meta_update_ad_copy for Meta, or a pause proposal plus a new ad (tiktok_add_ad) for TikTok.
5. Answer with the tired ads, the evidence (CTR and frequency change), the new variants and the approval links.

Rules: read before you conclude; quote figures with their currency and period exactly as the tools return them, and never add amounts across currencies.
A null or missing metric means not measured, not zero. Zero conversions can be a tracking gap, so say so before calling spend wasted.
Changes only as proposals (the *_propose_* / pause / update tools): they wait for the owner's approval in Valkiria. Never claim a change was applied; give the approval link the proposal returns.
Each read answer starts with summary and ends with next_actions; next_actions are suggestions, follow them only when they serve the question.
