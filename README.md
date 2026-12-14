# Planable Skills

Production-ready Claude Agent Skills for social media managers, paired with the Planable connector from the Claude directory and — for the cross-channel skills — the SE Ranking connector from the Claude directory. Each skill is a packaged instruction set Claude loads automatically when relevant — turning Planable data (companies, pages, posts, approvals, comments, media, analytics) and SE Ranking data (keywords, competitors, audits, AI-search visibility, rank tracking) into finished SMM deliverables: post batches, approval roundups, performance reports, content calendar audits, cross-client overviews, content pattern analysis, and full SEO + AI + social workflows.

These skills follow [Anthropic's Agent Skills spec](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview): each `SKILL.md` has YAML frontmatter that tells Claude when to use it, and the body is loaded only when triggered (progressive disclosure).

## Skills

### Core Planable skills

| Skill | What it produces | Primary triggers |
|---|---|---|
| [draft-post-batch](skills/draft-post-batch/SKILL.md) | Platform-adapted draft posts created directly in Planable from a brief, with preview before commit, varied hooks, and validation flags | "draft posts", "write 5 LinkedIn posts", "create a post batch" |
| [pending-approvals-roundup](skills/pending-approvals-roundup/SKILL.md) | Roundup of the posts waiting on someone's approval in the workspaces you pick, grouped by who still has to approve, with 48h-deadline posts called out and publishing errors flagged separately | "what's pending approval", "approval queue", "what needs sign-off" |
| [monthly-performance-summary](skills/monthly-performance-summary/SKILL.md) | Client-ready report in chat from Planable analytics or any CSV export — headline numbers, per-platform breakdowns, top 5 posts, what worked / what to watch — plus an HTML version when the client can save files | "monthly report", "performance summary", "client report" |
| [content-calendar-audit](skills/content-calendar-audit/SKILL.md) | This-week schedule mapped by day with approval status, draft/missing-date callouts, gap detection, and an offer to draft fill-in content | "what's going out this week", "calendar audit", "weekly planning" |
| [cross-client-metrics-overview](skills/cross-client-metrics-overview/SKILL.md) | Comparative table across every client/workspace ranked by engagement rate, impressions, or volume — with top performer, most improved, and engagement-drop flags | "compare clients", "agency overview", "cross-workspace metrics" |
| [content-pattern-intelligence](skills/content-pattern-intelligence/SKILL.md) | 2–4 named recurring patterns per lens (engagement, impressions, engagement rate) with real post examples and specific hypotheses to test next | "what's working", "content patterns", "what should I test next" |

### Ecosystem skills (SE Ranking + Planable)

These bridge SE Ranking and Planable — turning search and AI-visibility insight into social content, coordinated rewrites, local visibility, client proposals, and cross-channel reporting. They need **both** connectors from the Claude directory: Planable and SE Ranking.

| Skill | What it produces | Primary triggers |
|---|---|---|
| [seo-gaps-to-social-campaign](skills/seo-gaps-to-social-campaign/SKILL.md) | Themed social campaign drafted (and optionally scheduled) in Planable from SE Ranking keyword gaps, competitor wins, question keywords, and ranking losses — every post traceable to a search-demand source | "turn our SEO data into posts", "competitor is ranking for X, make posts about it", "build a social campaign from search demand" |
| [ai-search-gaps-to-social-campaign](skills/ai-search-gaps-to-social-campaign/SKILL.md) | AI-visibility snapshot + owned/contested/missing prompt clusters across ChatGPT, Perplexity, Gemini, AI Overview & AI Mode, plus social drafts targeting the missing narratives and a before/after tracking plan | "improve our AI visibility with social", "where are competitors winning in AI answers", "AEO/GEO content plan" |
| [site-audit-to-social-distribution](skills/site-audit-to-social-distribution/SKILL.md) | Prioritised SEO fix list, the rewritten page copy drafted in a Planable Universal content page for comments + approval, and a coordinated social distribution batch | "audit the site and help us fix weak pages", "coordinate a content refresh", "rewrite these pages and get them approved" |
| [local-gmb-visibility](skills/local-gmb-visibility/SKILL.md) | City-level SE Ranking project setup (per-city geo-targeted engines + keywords), a city-by-city ranking snapshot with competitor context, and Google Business Profile + local social drafts in Planable | "track our rankings in [city]", "set up local rank tracking", "how are we ranking city by city and what should we post locally" |
| [client-onboarding-proposal](skills/client-onboarding-proposal/SKILL.md) | Data-backed onboarding proposal pairing an SE Ranking SEO + AI audit with the client's current Planable social baseline — executive summary, current state, opportunities, scope, first 90 days, measurement plan | "build an onboarding proposal for [client]", "scope a SEO + AI + social engagement", "where do they stand and what's our plan" |
| [seo-ai-social-report](skills/seo-ai-social-report/SKILL.md) | One cross-channel performance report — short text conclusions in chat plus, when the client can save files, a self-contained interactive HTML report with KPI cards, hoverable trend charts, share-of-voice, and top posts | "combined SEO + AI + social report", "cross-channel dashboard for last month", "one report covering rankings, AI visibility and social" |

Two skills work without a Planable account by accepting a CSV export from any analytics tool: `monthly-performance-summary` and `content-pattern-intelligence`.

## Install

This repo doubles as a [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces). Installing the `planable` plugin registers all twelve skills. The plugin contains only skills: it adds no connector of its own. Connect Planable, and SE Ranking for the ecosystem skills, from the Claude directory as described below.

### Claude Code (terminal)

```bash
/plugin marketplace add seranking-planable/smm-skills
/plugin install planable@planable
```

Skills appear under the `planable` namespace — e.g. `/planable:draft-post-batch`. Or just describe what you want (*"draft 5 LinkedIn posts for Acme"*, *"what's pending approval"*) and Claude picks the right skill automatically based on its frontmatter. Update later with `/plugin marketplace update planable`. From 2.0.8 the plugin no longer connects Planable by itself: after updating, connect the Planable connector from the Claude directory (see [Connect Planable](#connect-planable)).

### Claude Desktop

If you use Cowork in Claude Desktop, install via the UI:

1. Open **Customize** in the sidebar.
2. Click **Personal plugin** → **+ Create plugin**.
3. Click **Add marketplace** and enter `seranking-planable/smm-skills`.
4. Install `planable` once the marketplace loads.

### Upgrading from `planable-smm`

Before 2.0.0 the plugin was named `planable-smm`. If you installed it, switch to `planable` so the skills are not listed twice:

```bash
/plugin marketplace update planable
/plugin uninstall planable-smm@planable
/plugin install planable@planable
```

In Claude Desktop, uninstall `planable-smm` under **Customize**, then install `planable`. Then connect the Planable connector from the Claude directory (see [Connect Planable](#connect-planable)).

### Connect Planable

The skills use the Planable connector from the Claude directory:

- **Claude.ai and Claude Desktop:** open **Customize**, then **Connectors**, find Planable, connect it and sign in to Planable. On Team and Enterprise plans, an Owner adds it for the organization.
- **Claude Code:** connect it on claude.ai with the Claude account Claude Code is signed in to, then start a new session. Claude Code loads claude.ai connectors only when it is signed in with that Claude account. Signed in with an API key, Amazon Bedrock or Google Vertex AI, it has no Planable tools, so these skills can't reach Planable.

If you don't have a Planable account yet, [sign up](https://planable.io) — the Planable connector needs a Team plan or higher.

### Connect SE Ranking (ecosystem skills)

The plugin does not include SE Ranking. The six ecosystem skills use the SE Ranking connector from the Claude directory:

- **Claude.ai and Claude Desktop:** open **Customize**, then **Connectors**, find SE Ranking, connect it and sign in. On Team and Enterprise plans, an Owner adds it for the organization.
- **Claude Code:** connect it on claude.ai with the Claude account Claude Code is signed in to, then start a new session, as for Planable.

### Upload the skills to claude.ai by hand

If you would rather not install the plugin, zip each skill folder on its own and upload it in claude.ai settings, as [Anthropic's Agent Skills docs](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) describe. Then connect the Planable connector, and SE Ranking for the ecosystem skills, from the Claude directory.

## What the tools can do

The tools below belong to the Planable and SE Ranking connectors you add from the Claude directory. The plugin adds no tools of its own. Claude acts with your own Planable and SE Ranking accounts and permissions. Besides reading your workspaces, posts, comments, media, analytics and SEO data, the tools can change things, as listed below.

### Planable

The Planable connector's tools can:

- **Publish:** schedule posts to publish on your social networks, and approve posts. When the workspace auto-schedules approved posts, approving a post schedules it, and rejecting it cancels that schedule. Tools: `create_post`, `create_grouped_post`, `create_posts_from_template`, `update_post`, `approve_post`, `disapprove_post`.
- **Send:** reply publicly to comments on your social pages, and send direct messages as the page. Add comments on Planable posts, which your team and client reviewers can see and which notify the people mentioned. Creating, approving or rejecting posts notifies workspace members, as it does in the Planable app. Tools: `reply_social_inbox_comment`, `reply_social_inbox_message`, `create_comment`.
- **Delete:** permanently delete calendar notes, unused media, saved views and campaigns. Deleting a campaign keeps its posts, unless you ask to delete them too: then those posts, and the media used only by that campaign, are deleted for good. Stop tracking a competitor. Tools: `delete_note`, `delete_media`, `delete_custom_view`, `delete_campaign`, `remove_competitor`.
- **Change access:** create a public link to a saved view, or change who can open it. Anyone with the link can see the view's posts and, if you allow it, comment on them. Tools: `create_custom_view`, `update_custom_view`.
- **Create and edit:** drafts, labels, notes, campaigns, media, and suggested edits on posts. Track a competitor (`add_competitor`) and refresh post and page metrics from the social networks (`refresh_post_metrics`, `refresh_page_metrics`).

No Planable tool makes payments or changes billing, and none invites or removes members, changes roles or connects social pages.

The skills create drafts by default. They schedule posts for publishing only when you ask, and `pending-approvals-roundup` and `site-audit-to-social-distribution` approve only the posts you name, after you confirm. No skill deletes anything in Planable, replies on your social networks, or creates public links.

### SE Ranking

The six ecosystem skills also use the SE Ranking connector from the Claude directory. Depending on the task, they can create an SE Ranking project, add keywords, search engines, competitors and AI-tracking prompts to it, and start site audits and ranking checks. These, and the SE Ranking data lookups for keyword, competitor, search result and AI search data, can count against your SE Ranking plan's credits and limits. SE Ranking then runs the AI-tracking prompts on the AI search engines it tracks. `local-gmb-visibility` can delete the keywords and search engines it added, when you ask it to clean up a test setup. The skills do not send, publish, pay or change access in SE Ranking.

### Your files and the reports

- **Uploads:** `draft-post-batch` can upload image and video files from your computer to your Planable media library, to attach them to a draft. It uploads only the files you pick or attach in the conversation, and sends them only to the upload link that Planable's own tools return. In Claude chat you pick the files in Planable's upload card.
- **Reports:** `monthly-performance-summary`, `content-pattern-intelligence` and `seo-ai-social-report` can write an HTML report file when your Claude app can save files. Each report is self-contained: its styles, data and charts are inside the file, it uses the fonts already on your device, and it loads nothing from the internet.

## How these skills chain

A typical agency week:

1. `pending-approvals-roundup` Monday morning — clear the queue.
2. `content-calendar-audit` — see what's going out this week.
3. `draft-post-batch` — fill any gaps.
4. End-of-month: `monthly-performance-summary` per client + `cross-client-metrics-overview` for the agency view.
5. Quarterly: `content-pattern-intelligence` — set hypotheses for the next batch.

A typical SEO-driven engagement (ecosystem skills):

1. `client-onboarding-proposal` at kickoff — set the baseline and scope.
2. `site-audit-to-social-distribution` — fix the weak pages and announce them.
3. `seo-gaps-to-social-campaign` and/or `ai-search-gaps-to-social-campaign` — turn search and AI-visibility gaps into ongoing social content.
4. `local-gmb-visibility` — for multi-location or local-first clients.
5. End-of-month: `seo-ai-social-report` — one cross-channel report instead of three.

## Requirements

- **Claude plan**: plugins are available on every Claude plan. Uploading the skills by hand needs Pro, Max, Ultra, Team or Enterprise, with code execution turned on.
- **Planable plan**: the Planable connector needs a Team plan or higher. Analytics add-on required for the analytics columns in `cross-client-metrics-overview` and the Planable mode of `monthly-performance-summary` / `content-pattern-intelligence`.
- **SE Ranking plan** (ecosystem skills only): the SE Ranking connector needs a plan that includes the Data API. Projects are required for ranking-loss detection, ongoing AI Result Tracker, and city-level rank tracking; one-off audits and AI Search snapshots work without a project. To connect it, see [Connect SE Ranking](#connect-se-ranking-ecosystem-skills).
- **Permissions**: Skills inherit the connected user's Planable and SE Ranking permissions.
- **Drafts by default**: every skill that creates posts makes drafts, and schedules them for publishing only when you explicitly ask. Otherwise nothing publishes without explicit user action in Planable.

## Links

- Planable: https://planable.io
- Planable help: https://help.planable.io
- Anthropic Agent Skills spec: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview

## License

MIT. See `LICENSE.md`.

## Contributing

Bug reports and improvements welcome. Open an issue with the skill name, the input, and the unexpected output.