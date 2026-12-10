# Changes in PC^2 Release 9.11 since PC^2 Release 9.10 (Categorized)

## CLICS API & Event Feed
* **API Compliance & Endpoints:** Added 2023-06 endpoint support for both server and shadow modes, implemented the commentary endpoint, and introduced a custom results extension supporting TSV, CSV, and JSON formats.
* **Event Feed & Notifications:** Switched run test cases to stream live on the event feed by default instead of batching, added countdown pause timers, prevented duplicate submission notices on run edits, and enabled collection filtering.
* **Data & Access Fixes:** Fixed account type reporting, `team_id` properties, contest naming from `contest.yaml`, thaw time updates via PATCH, long contest time formatting, and `max_run_time` accuracy. Teams can now also retrieve their own submitted source code through the API.

## Web Team Interface (WTI)
* **Scoreboard Enhancements:** Added SSL support, group filtering, problem letter PDF links, color-coded runs, and detailed submission/time breakdowns per problem. Admins can also hide zero-submission teams, restrict views to only the logged-in team, or disable the scoreboard menu entirely.
* **Clarifications & Navigation:** Added a live contest clock, a general clarification category, announcement filtering, and descending sort orders for runs and clarifications. Pressing F5 in the browser also no longer logs users out.

## Judging, Sandboxing & Submissions
* **Command-Line & Throttling:** Replaced the thick client with a new Python-based `pc2submit` CLI tool (with `.netrc` credential prompts) and added per-second submission rate limits alongside max file size restrictions.
* **Sandbox & Execution:** Removed the 8MiB stack size limit in sandbox scripts, improved CPU time tracking, added configurable execution grace periods, and ensured validator output buffers flush properly.
* **Submission Handling:** Added support for point-scoring contests, lowercase Kotlin filenames, catalog JSON generation (`src_catalog.json`) in the execute folder, options to ignore CE/SV penalties, and judge solution previews with expected outcomes.

## Scoring, Rankings & Reports
* **Rankings & Medals:** Changed default non-World Finals medal allocations to 1 gold, 2 silver, and 3 bronze; updated World Finals honors formatting; allowed custom minimum solved-problem thresholds for honors; and fixed post-unfreeze scoreboard displays.
* **Exports & Formats:** Added `results.csv` generation, fixed medal sorting in `results.tsv`, included `event-feed.ndjson` in export reports, resolved null dates in JSON reports, and handled escaped characters in `institutions.tsv`.

## Administration & Shadow Mode
* **Shadowing Improvements:** Allowed shadowing before a contest starts, fixed reconnect bugs, added live updates and mismatch-only filtering to the shadow compare table, and supported dotted package names in entry points.
* **Admin Controls:** Added broadcast clarification announcements from judges/admins, a new **Scoreboard XSL** tab for custom HTML layouts, team-range permissions in `system.pc2.yaml`, automatic account creation when importing files, and UI fixes on the Settings and Profiles tabs.
