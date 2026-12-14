# Changelog

All notable changes to the `planable` plugin (named `planable-smm` before 2.0.0) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.9] - 2026-12-14

### Changed

- README: the manual setup uploads each skill in claude.ai settings, the plan note separates installing the plugin from uploading skills by hand, and the drafts note covers every skill that creates posts.
- `seo-gaps-to-social-campaign`, `ai-search-gaps-to-social-campaign`, `local-gmb-visibility`, `site-audit-to-social-distribution`: posts are drafts and go live only when the user asked for auto-publishing. Then the skill lists which posts publish and when, and says that approval may still be needed.
- `seo-gaps-to-social-campaign`, `site-audit-to-social-distribution`: no longer describe their posts as scheduled.

## [2.0.8] - 2026-12-11

### Removed

- The plugin no longer sets up its own Planable connection. The skills use the Planable connector from the Claude directory, as they already did for SE Ranking. If you installed an earlier version, connect Planable from the Claude directory.

### Added

- The six Planable skills tell the user to connect the Planable connector from the Claude directory when no Planable tools are available.
- `draft-post-batch` tells the user which file failed to upload and why, and attaches the files that succeeded.
- The six ecosystem skills check SE Ranking and Planable before stopping, and name every connector that isn't responding in one message.

### Changed

- The HTML reports of `monthly-performance-summary`, `content-pattern-intelligence` and `seo-ai-social-report` load nothing from the internet. They use the fonts already on the device, and `seo-ai-social-report` draws its charts in the page.
- `draft-post-batch` spells out how it uploads files from the user's computer when there is no upload card: only the files the user picked or attached in the conversation, only to the upload link that Planable returned for the post, and one file at a time. For a post created for several pages at once, it attaches the files to each post in the group.
- `site-audit-to-social-distribution` approves page copy only for the posts the user names, after they confirm.
- `pending-approvals-roundup` says a post was approved only when Planable shows it approved, and calls a post published without approval that. The Planable app's copy already did.
- The HTML reports escape post text, names and CSV values, so nothing in them can load from the internet.
- `local-gmb-visibility` no longer claims every request for Google Business Profile posts. It covers local SEO work that starts from SE Ranking data, and `draft-post-batch` drafts other posts, Google Business Profile posts included.
- Skill descriptions no longer say to always use them, and point to the skill that fits better where two overlap.
- The six ecosystem skills still start with the SE Ranking subscription check, worded as a first step instead of a rule, and tell the user to connect Planable from the Claude directory instead of linking to a setup guide.
- README: says how to connect Planable from the Claude directory (also in the update and upgrade steps, and that Claude Code needs a Claude account sign-in for it), that the plugin adds no tools of its own, what `draft-post-batch` uploads, and that the reports load nothing from the internet.
- `plugin.json` links its documentation to this README, and the plugin description says it needs the Planable connector.

## [2.0.7] - 2026-12-10

### Changed

- The icon is a plain content calendar picture instead of the Planable logo. The Claude directory's automatic check refused 2.0.6 because its icon showed the Planable logo.

## [2.0.6] - 2026-12-08

### Changed

- README: a new "What the tools can do" section says, in plain words, which Planable tools publish, send, delete or change access, and what the ecosystem skills change in SE Ranking.
- The README and the six ecosystem skills point to the SE Ranking connector in the Claude directory instead of SE Ranking's setup page.
- README: says how to connect Planable and SE Ranking in Claude Code and in claude.ai or Claude Desktop.
- The marketplace description no longer calls itself official.
- `seo-ai-social-report` builds the HTML report from scratch, with Planable green as the accent, instead of from a template file that the plugin does not include.

## [2.0.5] - 2026-12-08

### Changed

- `plugin.json` sets `documentationUrl` (a Planable help article), `supportUrl` and `termsOfServiceUrl` for the Claude directory listing.
- `homepage`, `repository` and the README install steps point at `seranking-planable/smm-skills`.

## [2.0.4] - 2026-12-08

### Changed

- `pending-approvals-roundup`: rewords the note on paging through results, which the Claude directory's check misread.

## [2.0.3] - 2026-12-08

### Changed

- `plugin.json` sets `icon` and `privacyPolicyUrl` again, and the icon file is back: the Claude directory warns when either is missing, and it takes the listing icon only once, when the plugin is first saved or submitted. `supportUrl` and `termsOfServiceUrl` stay out.

## [2.0.2] - 2026-12-08

### Removed

- The directory listing fields in `plugin.json` (`icon`, `supportUrl`, `privacyPolicyUrl`, `termsOfServiceUrl`) and the unused icon file.

## [2.0.1] - 2026-12-08

### Removed

- The unused schema key in `plugin.json`.

## [2.0.0] - 2026-12-08

### Changed

- The plugin is now named `planable` instead of `planable-smm`, so it can be listed in the Claude directory next to the Planable connector. Install it with `/plugin install planable@planable`; skills run as `/planable:<skill>`. If you installed `planable-smm`, uninstall it and install `planable`.

## [1.3.0] - 2026-12-07

### Changed

- The six Planable skills now match the Planable app's copies.
- The plugin shows as "Planable" in the slash menu instead of "Planable SMM".
- `pending-approvals-roundup`: a stuck post is an unpublished `NOT_APPROVED` post with `pendingApprovers`, so posts waiting on a client in a single-level approval workflow show up, and drafts nobody was asked to approve do not; skips workspaces without an approval workflow and reads the queue without post text, fetching text only for the posts it shows; "what I sent" uses `REQUESTED_BY_ME`; asks which workspaces instead of picking some; puts the roundup in groups by who still has to approve, with names from `list_workspace_members`; tells the user that a comment leaves the post waiting.
- `content-calendar-audit`: calls `show_calendar` only when that tool is listed; counts failed and incompatible posts only inside the audited window; shows the posts dated in the window that are waiting on approval, and leaves out dated drafts nobody was asked to approve; sorts `list_posts` days into the workspace timezone from `get_posting_times`.
- `monthly-performance-summary`, `content-pattern-intelligence`: the chat report is the deliverable, and an HTML file is optional, written only when the client can save files.
- `monthly-performance-summary`: the chat template carries every section, notes included; X pages from `get_page_metrics` join the headline numbers, and the engagement rate is computed again with them.
- `content-pattern-intelligence`: chunk sizes come from `totalPosts`, the count `get_post_metrics` returns; drops the unused `get_page_metrics` call.
- `cross-client-metrics-overview`: adds X pages from `get_page_metrics` to each workspace and computes every engagement rate the same way; marks rows with X figures in a note under the table and does not flag a mostly-X client as low activity; retries a rate-limited call instead of reporting "No data"; confirms before fetching more than 15 workspaces.
- `seo-ai-social-report`: writes the HTML report only when the client can save files, and no longer calls `present_files`.
- `seo-ai-social-report`, `client-onboarding-proposal`: Pinterest has page metrics; X pages are read with `get_page_metrics`.
- README: the approvals, monthly report and cross-channel report rows describe what the skills now do.

## [1.2.1] - 2026-11-20

### Changed

- `monthly-performance-summary`, `content-pattern-intelligence`: the report footer reads "Generated with Planable", since they are also used outside Claude.

## [1.2.0] - 2026-11-13

### Changed

- `draft-post-batch`: drafts can now be edited with `update_post`; media goes in `mediaUrls` or `mediaIds`, and files from the user's computer through the upload card; `scheduledAt` stays a proposed date unless the user asks to schedule with `publishAtScheduledDate`; suggested dates from `get_posting_times`; `teamOnly` is left to the workspace default unless the user asks; post times are converted from the workspace timezone, and the user is warned before posts are scheduled for publishing.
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
- Automatic setup of the Planable connection (removed in 2.0.8).
- Single-plugin marketplace catalog at `.claude-plugin/marketplace.json`.
