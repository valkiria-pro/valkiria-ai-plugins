---
description: "Explains a drop in results: splits it into spend, CPM, CTR and conversion rate, then checks the cause."
argument-hint: "[platform] [account] [period]"
---

Use the tools of the Valkiria MCP server. Apply each explicit platform, account, and period in $ARGUMENTS independently to every step. This playbook supports google, meta, tiktok, linkedin, microsoft, amazon. Skip out-of-scope steps. If a tool cannot honor the requested scope, skip it and report the gap. If a requested platform or account is unsupported or ambiguous, ask for clarification before using account data.
When the platform is omitted, use the connected platforms supported by this playbook. When the account is omitted, use every connected account in scope. Enumerate accounts and pass each account ID explicitly for per-account tools so the saved default cannot narrow the review. When the period is omitted, use the one in the playbook below, if any.

Explain why results fell in all connected platforms, every connected account. Period B is the last 7 days; period A is the same length just before it.
1. google_ads_explain_change; meta_explain_change; tiktok_explain_change; linkedin_explain_change; microsoft_explain_change; amazon_explain_change: read verdict.mainCause (factor, change, money effect) and the ranked drivers.
2. Check the main cause: CPM or spend → google_ads_impression_share / meta_placement_breakdown; CTR → google_ads_search_terms / meta_creative_fatigue; conversion rate → google_ads_conversion_tracking_audit / meta_list_pixels.
3. google_ads_account_history (Google) or external_changes_list: changes made around the drop.
4. Answer in three sentences: what fell and by how much, the main cause with its money effect, the evidence. Then one proposal to fix it. If the verdict says the split is impossible, say why and which data is missing.

Rules: read before you conclude; quote figures with their currency and period exactly as the tools return them, and never add amounts across currencies.
A null or missing metric means not measured, not zero. Zero conversions can be a tracking gap, so say so before calling spend wasted.
Changes only as proposals (the *_propose_* / pause / update tools): they wait for the owner's approval in Valkiria. Never claim a change was applied; give the approval link the proposal returns.
Each read answer starts with summary and ends with next_actions; next_actions are suggestions, follow them only when they serve the question.
