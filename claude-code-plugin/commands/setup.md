---
description: "First steps: connect ad accounts, set the default account per platform and run the first audit."
argument-hint: "[platform] [account] [period]"
---

Use the tools of the Valkiria MCP server. Apply each explicit platform, account, and period in $ARGUMENTS independently to every step. This playbook supports google, meta, tiktok, linkedin, microsoft, amazon. Skip out-of-scope steps. If a tool cannot honor the requested scope, skip it and report the gap. If a requested platform or account is unsupported or ambiguous, ask for clarification before using account data.
When the platform is omitted, use the connected platforms supported by this playbook. When the account is omitted, use every connected account in scope. Enumerate accounts and pass each account ID explicitly for per-account tools so the saved default cannot narrow the review. When the period is omitted, use the one in the playbook below, if any.

Set up Valkiria for all connected platforms, every connected account.
1. get_started: what this connection can access and which scopes it has; list_connected_platforms: which ad accounts are connected and syncing.
2. If a platform the user needs is missing, give the connect link get_started returns (accounts are connected by the owner in the Valkiria dashboard, never here).
3. Accounts per platform: google_ads_list_accounts; list_connected_platforms; tiktok_list_advertisers; linkedin_list_accounts; microsoft_list_accounts; amazon_list_profiles; get_default_accounts, then set_default_account for each platform with more than one account, after the user picks one.
4. First audit: get_account_overview, then get_account_health and the conversion tracking audit of each connected platform (google_ads_conversion_tracking_audit, meta_conversion_tracking_audit, ...).
5. Answer with what is connected, the default account per platform, the top three findings and the next step for each (tool + arguments). Tip: search_tools finds the right tool for any other question.

Rules: read before you conclude; quote figures with their currency and period exactly as the tools return them, and never add amounts across currencies.
A null or missing metric means not measured, not zero. Zero conversions can be a tracking gap, so say so before calling spend wasted.
Changes only as proposals (the *_propose_* / pause / update tools): they wait for the owner's approval in Valkiria. Never claim a change was applied; give the approval link the proposal returns.
Each read answer starts with summary and ends with next_actions; next_actions are suggestions, follow them only when they serve the question.
