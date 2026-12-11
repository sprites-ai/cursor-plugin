---
name: sprites-marketing
description: Use the Sprites MCP tools for anything about the user's own ad accounts, SEO or marketing content - performance questions, audits, keyword and competitor research, ad copy, campaign launches, budget or targeting edits, blog posts and scheduled reports.
---

# Working with Sprites

Sprites works on the channels the user has connected in their Sprites account, one business at a time. Sign-in is OAuth; the first tool call opens it.

Pick the tool by intent and pass the user's request as `goal`, written to stand on its own (name the campaign, channel and period):

- How are my ads / campaigns / SEO doing, spend, conversions, a drop → `analyze`
- Audit, what to fix, wasted spend, move budget → `optimize`
- Competitors, keywords, AI visibility → `research`
- Ad copy, headlines, creative ideas, video ads → `create_creative`
- New campaign, ad group, audience, A/B test → `launch`
- One specific edit (budget, pause, negative keyword) → `change`
- Blog post or landing page for the user's site → `write_seo_blog_post` / `create_seo_page`
- Every Monday / weekly / monthly → `schedule_task`
- Connections, plan → `account_status`

Anything that would change an ad account, website or CMS comes back as a proposal; nothing is applied until the user approves it. Longer tasks run in the background: check them with `task_status`.
