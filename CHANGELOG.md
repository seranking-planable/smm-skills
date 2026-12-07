# Changelog

All notable changes to the `planable-smm` plugin are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.0] - 2026-12-07

### Changed

- The six Planable skills now match the copies the Planable MCP connector serves.
- `pending-approvals-roundup`: a stuck post is one someone was asked to approve (`PARTIAL_APPROVED`, `PENDING_MY_APPROVAL`, or `NOT_APPROVED` with `pendingApprovers`), not every unapproved draft; "what I sent" uses `REQUESTED_BY_ME`; asks which workspaces instead of picking some; groups the roundup by who still has to approve.
- `content-calendar-audit`: calls `show_calendar` only when that tool is listed; counts failed and incompatible posts only inside the audited window; groups `list_posts` days in the workspace timezone from `get_posting_times`.
- `monthly-performance-summary`, `content-pattern-intelligence`: the chat report is the deliverable, and an HTML file is optional, written only when the client can save files; the footer reads "Generated with Planable", since the connector also serves these skills in ChatGPT and Cursor.
- `cross-client-metrics-overview`: says that page totals leave X out and that X post totals cover only posts published through Planable.

## [1.2.0] - 2026-11-13

### Changed

- `draft-post-batch`: drafts can now be edited with `update_post`; media goes in `mediaUrls` or `mediaIds`, and files from the user's computer through the upload card; `scheduledAt` stays a proposed date unless the user asks to schedule with `publishAtScheduledDate`; suggested dates from `get_posting_times`; `teamOnly` is left to the workspace default unless the user asks; times are converted from the workspace timezone, and the user is warned before posts are scheduled for publishing.
- `pending-approvals-roundup`: offers to approve (`approve_post`) after the user confirms, warning about auto-scheduling and grouped posts, or to send a post back with a `create_comment` reason; pages through all results.
- `content-calendar-audit`: uses the `show_calendar` calendar card for calendar weeks and months, counting only posts confirmed for publishing; separates posts that failed to publish (`PUBLISHED_WITH_ERRORS`) from posts with incompatible content (`WITH_ERRORS`); pages through `list_posts` results.
- `monthly-performance-summary`: ranks top posts over the whole period instead of taking the 5 newest, checking the count against `totalPosts`; notes the analytics add-on, X coverage and data refresh.
- `cross-client-metrics-overview`: reports workspaces without the analytics add-on as "No data".
- `seo-ai-social-report`, `client-onboarding-proposal`: rank top posts over the period instead of taking the 5 newest.
- README: `draft-post-batch` schedules posts for publishing only when asked.

### Added

- Listing details for the Claude directory: an icon, and support, privacy and terms links.
- `content-pattern-intelligence`: checks and refreshes post-level metrics (`get_post_metrics_summary`, `refresh_post_metrics`), treats refreshes as queued syncs that land after a few minutes, and checks fetched posts against `totalPosts`.

## [1.0.0] - 2026-05-28

### Added

- Initial release as a Claude Code plugin.
- Six skills: `draft-post-batch`, `pending-approvals-roundup`, `monthly-performance-summary`, `content-calendar-audit`, `cross-client-metrics-overview`, `content-pattern-intelligence`.
- Auto-registration of the Planable remote MCP server (`https://mcp.planable.io/mcp`) via `.mcp.json`.
- Single-plugin marketplace catalog at `.claude-plugin/marketplace.json`.
