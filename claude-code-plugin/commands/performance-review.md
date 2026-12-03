---
description: "A cross-platform performance review: results, what changed and why, wasted spend and next steps."
argument-hint: "[platform] [account] [period]"
---

Use the tools of the Valkiria MCP server. Apply each explicit platform, account, and period in $ARGUMENTS independently to every step. This playbook supports google, meta, tiktok, linkedin, microsoft, amazon. Skip out-of-scope steps. If a tool cannot honor the requested scope, skip it and report the gap. If a requested platform or account is unsupported or ambiguous, ask for clarification before using account data.
When the platform is omitted, use the connected platforms supported by this playbook. When the account is omitted, use every connected account in scope. Enumerate accounts and pass each account ID explicitly for per-account tools so the saved default cannot narrow the review. When the period is omitted, use the one in the playbook below, if any.

Review performance of all connected platforms, every connected account for the last 30 days, compared with the period of the same length just before it.
1. cross_platform_report: spend, results and cost per result per platform, each in its own currency.
2. For each platform whose results moved more than 15%: google_ads_explain_change; meta_explain_change; tiktok_explain_change; linkedin_explain_change; microsoft_explain_change; amazon_explain_change; name the main cause and its money effect.
3. Wasted spend: google_ads_wasted_spend; meta_wasted_spend; tiktok_wasted_spend; linkedin_wasted_spend; microsoft_wasted_spend; amazon_wasted_spend.
4. budget_pacing: budgets over or under pace.
5. Answer with headline figures per platform, what changed and why, the waste found, and three next steps ranked by money at stake, each as a tool + arguments (proposals for any change).

Rules: read before you conclude; quote figures with their currency and period exactly as the tools return them, and never add amounts across currencies.
A null or missing metric means not measured, not zero. Zero conversions can be a tracking gap, so say so before calling spend wasted.
Changes only as proposals (the *_propose_* / pause / update tools): they wait for the owner's approval in Valkiria. Never claim a change was applied; give the approval link the proposal returns.
Each read answer starts with summary and ends with next_actions; next_actions are suggestions, follow them only when they serve the question.
