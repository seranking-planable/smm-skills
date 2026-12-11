---
name: seo-ai-social-report
description: >
  Generate one unified performance report that brings together SEO rankings, AI-search visibility
  (SE Ranking) and social engagement (Planable) — delivered as a short text summary in chat plus a
  self-contained interactive HTML report when the client can save files. Use this skill when the user
  wants one report that spans both search (SE Ranking) and social (Planable), or says things like
  "give me a full report across SEO and social", "how did we do this month across search and social",
  "combined SEO + AI + social report for [client]", "build a cross-channel dashboard", or "one report
  that covers rankings, AI visibility and social". For a social-only report, monthly-performance-summary
  fits better.
---

# Unified SEO + AI + social report

Most reporting forces clients to read three tools separately. This produces one view: search rankings and AI-search visibility from SE Ranking, social engagement from Planable, with quick text conclusions for the inbox and an interactive HTML report for the detail.

## Prerequisites

- **SE Ranking connector** connected (a project gives the cleanest ranking trend; Data API history works without one).
- **Planable connector** connected, with the workspace and connected pages.
- The user provides: domain + brand, market/country (default `us`), the Planable workspace, the reporting period (default: previous calendar month), and optionally competitors for share-of-voice.

## Connector health check

Start by checking the SE Ranking subscription with `DATA_getSubscription`, so you can tell the user early if a feature isn't in their plan. Then check that Planable responds with `list_workspaces`.

- **SE Ranking:** if `DATA_getSubscription` fails or returns a sign-in error, stop and tell the user:
  > "The SE Ranking connector isn't responding. Please connect it from the Claude directory, or reconnect it, before we continue. In Claude Code, connect it on claude.ai, then start a new session."
- **Planable:** if `list_workspaces` fails or returns a sign-in error, stop and tell the user:
  > "The Planable connector isn't responding. Please connect the Planable connector from the Claude directory, or reconnect it, before we continue. In Claude Code, connect it on claude.ai, then start a new session."

Continue to the process steps below once both calls succeed.

## Process

### 1. Scope
Confirm domain, Planable workspace, period, and competitors. Resolve the period to explicit start/end dates.

### 2. Pull SEO (SE Ranking)
- **With a project:** `PROJECT_getSummary` and `PROJECT_getPositionHistory(site_id, type: avg_pos | visibility, date_from, date_to)` for the ranking trend; optionally reuse a finished audit (`PROJECT_listAudits` → `getAuditReport`) for a site-health number.
- **Without a project:** `DATA_getDomainOverviewWorldwide` for the snapshot.
- **Shortcut:** the AI overview call in step 3 (time-series view) already returns monthly `organic_traffic` / `overall_traffic` streams for the chosen country — you can reuse those for the organic-trend chart instead of a separate history call.

### 3. Pull AI search (SE Ranking)
- `DATA_getAiSearchOverview(target, source, brand?)` with the default time-series view — brand presence, link presence, AI opportunity traffic, average position, plus monthly trend streams (including organic/overall traffic). If `previous` is `null`, treat it as a baseline — don't render the `change_percent` of 100 as growth.
- `DATA_getAiSearchLeaderboard(primary, competitors[], source, engines[])` — share of voice vs competitors (only if competitors were provided). Query it narrowly (few engines/competitors per call) — it can time out on large requests.

### 4. Pull social (Planable)
- `list_pages(workspaceId)` → page IDs.
- `get_page_metrics_summary(workspaceId, pageIds, startDate, endDate)` — **account-level** audience/impressions/engagement-rate.
- `get_post_metrics_summary(workspaceId, pageIds, startDate, endDate)` — **published-post** totals in the window. (Different scope from page impressions — keep them separate.)
- `get_post_metrics(workspaceId, pageIds, ...)` — top posts: page through the period and rank the posts by engagement (it returns the newest posts first, so `limit: 5` alone gives the 5 newest, not the top 5).
- `list_posts(...)` — posts published in the period (volume/cadence).
- For a monthly social trend, call `get_page_metrics_summary` once per month bucket.

### 5. Write the quick conclusions in chat
A ~10–15 line plain-text summary: the headline move in each of the three areas (SEO, AI search, social), then 2–3 specific callouts ("what moved", "what to watch"). This is the part most people actually read — make it sharp and number-led, no filler.

### 6. Build the interactive HTML report
Build one self-contained HTML file that loads nothing from the internet: a light background with Planable green `#3BBA7B` as the primary accent, a card-based layout, and a system font stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`). Draw every chart yourself from the data you pulled, as inline SVG, including a **dual-axis** trend chart. Use no chart library and no external scripts, fonts, stylesheets or images. Populate it with the **real data** you pulled:

- **KPI cards:** organic traffic, AI presence / share of voice, social impressions, engagement rate, posts — each with a real period-over-period change where you have one. Leave the delta blank otherwise, and never invent it.
- **Trend charts (interactive):** ranking/organic trend, AI presence trend, social impressions & engagement. **When two series have very different scales** (e.g. organic traffic in the thousands vs AI opportunity traffic in the hundreds, or impressions vs engagement), plot them on a **dual axis** or in separate charts — don't squash them onto one axis or the smaller line flatlines.
- **Share of voice:** a bar chart of brand vs competitors (omit if no competitors).
- **Top posts** and **What moved / What to watch** — same callouts as the text summary.

How to draw the charts:

- **Trend lines:** one SVG `polyline` per series, with the periods spaced evenly along the x axis and each value scaled between the axis minimum and maximum. Put a small circle on every data point. Label the axis ticks and the period names with real values.
- **Dual axis:** scale each series against its own axis, with one axis on the left and one on the right, and colour each axis label like its series. Add a small legend.
- **Bar charts:** SVG `rect` elements or CSS bars, each sized as a share of the largest value, with the number printed beside the bar.
- **Hover:** give every data point and bar its period and exact value, so hovering shows the number. For an SVG shape, add a `title` child element. For a CSS bar, set the HTML `title` attribute on the bar.

Write the data straight into the SVG and the HTML (no external data files, no `localStorage`). Write it only when this client can save a file on its own: name it `{client}-{period}-cross-channel-report.html` and share it the way this client shares files. Do not call `present_files`. Do not write to `/mnt/user-data`. Before sharing it, check that each chart's numbers match the data you pulled and that each axis scale fits its series.

## Output

1. **Quick conclusions** — short text summary in chat (the numbers + 2–3 callouts).
2. **Interactive HTML report**, when this client can save a file — self-contained, with KPI cards, hoverable trend charts, share-of-voice, and top posts.

## Tips

- Keep the chat summary tight when there is an HTML file; it is the detailed artefact. When this client cannot save a file, write every section of the report in chat instead.
- Label data sources in the report footer (SE Ranking for search/AI, Planable for social) and stamp the generation date and exact date range.
- Round for readability (48K, 4.2%); never fabricate a trend. If a series has one data point, show the point and skip the trend line.
- Mark partial periods (e.g. a month-to-date bucket) clearly so a short bar isn't read as a drop.

## Edge cases & limits

- **No GA4 / no Looker Studio.** This report covers what the two connectors return — search/AI visibility and social engagement, not cross-channel conversion attribution. State this in the footer.
- **Limited page-level social analytics:** Threads and Google Business Profile don't return metrics — they appear in `unsupportedPages`; base totals on supported channels and note them as "data not available". Pinterest is supported. `get_page_metrics_summary` leaves X out of its totals and lists X pages in `unsupportedPages`: read them with `get_page_metrics`, and say their figures cover only the posts published through Planable. An X page still on the older X API version stays in `unsupportedPages` there too.
- **Thin periods:** if little was published or rankings barely moved, say so plainly rather than dramatising noise.
- **No competitors provided:** skip the share-of-voice section instead of leaving an empty chart.
