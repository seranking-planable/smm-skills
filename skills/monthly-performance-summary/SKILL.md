---
name: monthly-performance-summary
description: >
  Generate a clear, client-ready social media performance summary from Planable analytics
  or a user-uploaded CSV export. Use this skill when the user asks for a social media monthly
  report, performance recap, analytics summary, or results overview for a client, or says things
  like "summarize last month's performance", "give me a report for [client]", "how did we do this
  month", "pull the analytics for [workspace]", or uploads a CSV with social media data and asks
  for a summary. Works with or without a Planable account. To compare several clients, use
  cross-client-metrics-overview, and for one report that also covers SEO and AI search, use
  seo-ai-social-report.
---

# Monthly performance summary

Generate a plain-language performance summary from Planable analytics data or a CSV export.
Works in two modes: connected (pulls data live via Planable) or CSV (user uploads their own export).

---

## Step 0: Detect the input mode

**Mode A — Planable connector** (default)
The user has a Planable account connected and wants to pull live data.

**Mode B — CSV upload**
The user has uploaded (or will upload) a CSV export from Planable or any social media analytics tool.

**How to detect:**

- If the user uploads a file → Mode B
- If the user mentions "export", "CSV", "spreadsheet", or "file" → Mode B
- If the user mentions a workspace name, client, or Planable directly → Mode A
- If unclear, ask: "Do you have a CSV export to upload, or should I pull the data from your Planable workspace?"

---

## Mode A: Planable connector

If no Planable tools are available, or the first Planable call returns a sign-in error, stop and tell the user: "Planable isn't connected. Connect the Planable connector from the Claude directory, or reconnect it, then try again. In Claude Code, connect it on claude.ai, then start a new session." You can also offer Mode B with a CSV export.

### Step 1: Gather inputs

- **Workspace / client name** — which workspace to report on
- **Date range** — default to previous calendar month if not specified
- **Platforms to include** — all pages by default, or specific platforms if requested

### Step 2: Fetch data

```
list_workspaces → find workspaceId
list_pages(workspaceId) → get all pageIds
get_page_metrics(workspaceId, pageIds, startDate, endDate)
get_page_metrics_summary(workspaceId, pageIds, startDate, endDate)
get_post_metrics_summary(workspaceId, pageIds, startDate, endDate)
```

For top post highlights, page through `get_post_metrics(workspaceId, pageIds, startDate, endDate)` for the whole period, then rank the posts by engagement and take the top 5. It returns the newest posts first, not the best ones, so `limit: 5` alone would give the 5 newest posts. Check that the number of posts fetched matches `totalPosts` from `get_post_metrics_summary`; if it is lower, fetch page by page or over shorter date ranges, and mention any gap in the notes.

**Note on unsupported platforms:** `get_page_metrics` returns `unsupportedPages` for Google My Business and Threads — note these in the report as "data not available." `get_page_metrics_summary` leaves X out of its totals and lists X pages in `unsupportedPages`, so add the X rows from `get_page_metrics` to the headline numbers. Then compute the headline engagement rate again from the combined totals, engagement ÷ impressions × 100: the `engagementRate` of the summary leaves X out. Those X figures cover only the posts published through Planable — say so in the report. An X page still on the older X API version is in `unsupportedPages` of `get_page_metrics` too: call only that page "data not available".

**Analytics add-on:** if a metrics tool rejects because the analytics add-on is not active for the workspace, tell the user plainly and offer Mode B: they can upload a CSV export instead.

**Data freshness:** if `metricsFetchedAt` is old, offer `refresh_page_metrics` and `refresh_post_metrics`. They only queue a sync, so new data lands after a few minutes; offer to build the report with the stored numbers meanwhile. If `metricsFetchedAt` has not changed after a few minutes, the sync did not run: carry on with the stored numbers and say how old they are.

### Step 3: Structure the report → go to [Report Format](#report-format)

---

## Mode B: CSV upload

### Step 1: Accept the file

If no file is uploaded yet, ask: "Please upload your CSV export and I'll summarize it."

Supported sources: Planable Analytics export, Hootsuite, Sprout Social, Meta Business Suite, LinkedIn Analytics, or any tabular CSV with date, platform, and metric columns.

### Step 2: Parse the CSV

Read the uploaded file. Identify:

- **Date column** — look for `date`, `period`, `week`, `month`, or similar
- **Platform column** — look for `platform`, `channel`, `network`, `page`, `profile`
- **Metric columns** — impressions, reach, views, engagement, likes, comments, shares, followers, engagement rate

If the structure is unclear or columns are ambiguous, ask one clarifying question before proceeding.

**Flexible parsing rules:**

- Column names may vary by source — match by keyword, not exact name
- Aggregate by platform if data is at post level
- Handle blank rows and footer rows gracefully (skip non-numeric rows in metric columns)
- If a date range is not obvious from the data, ask the user to confirm what period the export covers

### Step 3: Structure the report → go to [Report Format](#report-format)

---

## Report Format

Deliver the full report in chat, with the sections below. That chat report is the deliverable. If this client can save a file on its own, you may also write the same report as one self-contained HTML file and share it the way this client shares files. Do not call `present_files`. Do not write to `/mnt/user-data`.

---

### Visual HTML report

When you write the optional HTML file, design it — not a raw data dump. Follow these design principles:

**Aesthetic direction:** Clean, modern agency report. Light background, bold accent color (use Planable green `#3BBA7B` as primary accent). Card-based layout. Generous whitespace. Clear hierarchy.

**Required sections and visual treatment:**

#### 1. Header

- Client name (large)
- Month + year
- Tagline: "Social Media Performance Report"
- Subtle gradient bar or divider in Planable green

#### 2. 📊 Headline numbers — KPI cards

4 metric cards in a row (or 2×2 on narrow):

- 👥 **Total audience** (followers across all platforms)
- 👀 **Total impressions**
- 💬 **Total engagement**
- 📅 **Posts published**

Each card: big bold number, label, and trend arrow + % change vs. prior period (if available). Use color: green for up ↑, red for down ↓, gray for flat.

#### 3. 📱 Platform breakdown

One card per platform. Each card shows:

- Platform emoji + name (use: 📘 Facebook, 📸 Instagram, 💼 LinkedIn, 🐦 X/Twitter, 🎵 TikTok, ▶️ YouTube, 📌 Pinterest)
- Audience / followers
- Impressions
- Engagement rate (shown as a mini visual bar, CSS only — width = engagement rate %, max 100%)
- Posts published
- One-line notable (italic, lighter text)

#### 4. 🏆 Top posts

Up to 5 posts in a ranked list. Each entry:

- Rank badge (1st, 2nd, 3rd...)
- Platform emoji
- Post text preview (truncated to ~120 chars, in quotes)
- Key metric pill (e.g. "847 engagements" or "12K impressions") — styled as a badge

#### 5. ✅ What worked / ⚠️ What to watch

Two columns side by side:

- Left: "✅ What worked" — 2–3 bullet points in green
- Right: "⚠️ What to watch" — 1–2 bullet points in amber/yellow

Keep bullets short and specific. No generic advice.

#### 6. 📝 Notes

Small, muted section at the bottom. Flag data gaps, unsupported platforms, report freshness.

#### 7. Footer

"Generated with Planable · [date]"

---

### HTML/CSS requirements

- Single self-contained `.html` file that loads nothing from the internet — no external fonts, stylesheets, scripts or images
- HTML-escape every post text, name and CSV value you put in the page, so none of it can load anything.
- Use a system font stack for body and headings: `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`. Give headings their character with weight (700–800), size and tight letter-spacing
- CSS variables for all colors — define at `:root`
- Responsive: works at 900px+ desktop width; cards wrap gracefully on smaller screens
- No JS required — pure HTML/CSS
- Print-friendly: `@media print` block that hides nothing essential
- Use real data from the report — no placeholder copy

**Color palette:**

```css
:root {
  --green: #3bba7b;
  --green-light: #eaf7f0;
  --amber: #f59e0b;
  --red: #ef4444;
  --text: #1a1a2e;
  --text-muted: #6b7280;
  --bg: #f8fafc;
  --card: #ffffff;
  --border: #e5e7eb;
}
```

---

### Chat report

Write the full report in chat, with the same sections. Do not cut it to about 15 lines. Use emojis for scannability:

```
📅 [Client] — [Month Year]

📊 Key numbers
👥 Audience: [X] [↑/↓ X% vs last month]
👀 Impressions: [X]
💬 Engagement: [X] ([X]% rate)
📅 Posts: [X]

📱 By platform
[emoji] [Platform]: [X] impressions · [X]% eng rate · [X] posts
...

🏆 Top posts
1. [emoji] "[preview]" — [X] engagements
...up to 5

✅ What worked
• [2–3 specific bullets]
⚠️ What to watch
• [1–2 specific bullets]

📝 Notes
• [data gaps, unsupported platforms, X coverage, how fresh the numbers are]

Generated with Planable · [date]
```

The chat report includes every section. An HTML file, when this client can save one, repeats that report. It does not replace it.

---

## Tone guidelines

- Write for a human reader, not a dashboard
- Use plain language — avoid jargon like "CTR optimization" or "algorithmic reach"
- Be specific with numbers; round where appropriate (e.g., "~12K" not "12,341")
- Don't pad with filler or repeat the same numbers in multiple sections
- If data is thin or the period was quiet, say so — don't oversell a slow month
- Emojis are used for navigation and scannability, not decoration — every emoji should label something

---

## Edge cases

- **Multi-workspace report**: If the user wants a report across multiple clients, run Mode A per workspace and combine into a single summary with one section per client.
- **Partial month**: If the date range is mid-month, note this in the report header and caveat the numbers accordingly.
- **No data / empty results**: Say so clearly. Don't fabricate trends.
- **CSV with multiple sheets**: Ask the user which sheet to use, or process all sheets and note the sources.
- **Competitor data in CSV**: If the CSV contains competitor benchmarks, include a brief comparison section.
