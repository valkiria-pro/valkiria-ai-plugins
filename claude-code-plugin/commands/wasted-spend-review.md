---
description: "Finds spend without conversions, checks tracking first and drafts exclusions or pauses."
argument-hint: "[platform] [account] [period]"
---

Use the tools of the Valkiria MCP server. Apply each explicit platform, account, and period in $ARGUMENTS independently to every step. This playbook supports google, meta, tiktok, linkedin, microsoft, amazon. Skip out-of-scope steps. If a tool cannot honor the requested scope, skip it and report the gap. If a requested platform or account is unsupported or ambiguous, ask for clarification before using account data.
When the platform is omitted, use the connected platforms supported by this playbook. When the account is omitted, use every connected account in scope. Enumerate accounts and pass each account ID explicitly for per-account tools so the saved default cannot narrow the review. When the period is omitted, use the one in the playbook below, if any.

Find wasted spend in all connected platforms, every connected account for the last 30 days.
1. google_ads_wasted_spend; meta_wasted_spend; tiktok_wasted_spend; linkedin_wasted_spend; microsoft_wasted_spend; amazon_wasted_spend.
2. Before calling it waste, check tracking: google_ads_conversion_tracking_audit for Google, meta_list_pixels for Meta; if tracking is broken, report that as the finding instead.
3. Group the waste: search terms to exclude (Google, Microsoft, Amazon), ads or campaigns to pause (Meta, TikTok, LinkedIn).
4. Draft the changes with the proposal tools named in next_actions (for example google_ads_propose_add_negative_keywords with the terms found), at most ten items per proposal.
5. Answer with the total at stake per currency, the list of proposals and their approval links.

Rules: read before you conclude; quote figures with their currency and period exactly as the tools return them, and never add amounts across currencies.
A null or missing metric means not measured, not zero. Zero conversions can be a tracking gap, so say so before calling spend wasted.
Changes only as proposals (the *_propose_* / pause / update tools): they wait for the owner's approval in Valkiria. Never claim a change was applied; give the approval link the proposal returns.
Each read answer starts with summary and ends with next_actions; next_actions are suggestions, follow them only when they serve the question.
