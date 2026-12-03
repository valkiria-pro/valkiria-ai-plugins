---
description: "Writes ad copy for one platform within its length and policy limits, from a product or landing page."
argument-hint: "[platform] [product or URL] [language]"
---

Use the tools of the `valkiria` MCP server. Scope from the user: $ARGUMENTS. If it names a platform (google, meta, tiktok, linkedin, microsoft, amazon), an account id or a period, keep to those and skip the steps of other platforms; otherwise use all connected platforms, the default account and the period below.

Write google ad copy for the product the user names (ask for it, or for its landing page URL, if missing), in the language of the landing page.
1. If a URL is given, read it with website_audit (or ads_product_pages for a shop) for the offer, prices and proof; never invent claims, prices or discounts the page does not show.
2. generate_ad_copy with platform google, the language and the audience: three to five variants.
3. Check every variant against the platform limits and policy: google_ads_validate_asset (headline 30, description 90 characters); rewrite any variant that fails.
4. Answer with the variants that pass, each with its character counts, and say which one to test first and why. Putting copy into an ad is a separate proposal for the owner to approve.

Rules: read before you conclude; quote figures with their currency and period exactly as the tools return them, and never add amounts across currencies.
A null or missing metric means not measured, not zero. Zero conversions can be a tracking gap, so say so before calling spend wasted.
Changes only as proposals (the *_propose_* / pause / update tools): they wait for the owner's approval in Valkiria. Never claim a change was applied; give the approval link the proposal returns.
Each read answer starts with summary and ends with next_actions; next_actions are suggestions, follow them only when they serve the question.
