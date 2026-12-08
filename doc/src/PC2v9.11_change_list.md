# Changes in PC<sup>2</sup> Release 9.11 since PC<sup>2</sup> Release 9.10
<a href="https://docs.google.com/spreadsheets/d/1eZ7TqtycI5DCrhMR8lHQ8DV9FIe_TI1EqNSxmt4u2tA/edit?gid=38793587#gid=38793587" target="_blank" rel="noopener noreferrer">Google Sheet containing all PR's since PC<sup>2</sup> Release 9.10</a>

* Support CLICS API 2023-06 Endpoint Compliance in both server and client (shadow) modes.
* Add **clarification** announcements sent from judges and administrators
* Add ability to create `results.csv`
* Allow server to select runs for judging
* Fix bug that caused shadow reconnects
* Allow shadowing if contest not started
* When shadowing, allow `entry\_point`'s with periods (for specifying packages).
* During contest load from CDP, preserve problem title if no TEX problem statement files.
* Fix `awards.json` compare and `results.tsv` generation
* Dynamically update shadow compare runs table.
* Provide way to only show mismatched runs in shadow compare.
* Generate `event-feed.ndjson` as part of *Results Export Report*
* Submit and show judges' solutions with with expected results.
* Fix sorting bug for `results.tsv` medalists.
* Fixes to *Finalize* tab for medal counts and WF vs. regional rankings
* Make sure validator stdout/stderr buffers are flushed.
* Update generated results file according to new WF honor rankings
* Allow setting to customize the minimum number of problems solved for honor's rankings.
* Clearer logging and reporting of judging results
* Scoreboard JSON no longer shows 0 for the time of a solved problem.
* Add configurable execute grace periods for sandbox runs
* Fix null date for Event Feed JSON Report generation
* Pressing F5 in WTI browser no longer causes logout.
* Add Contest Clock To WTI web page.
* Provide a way to filter WTI clarification announcements.
* Allow modification of **contestID** on the *Profiles* tab.
* Fix GUI on *Settings* tab so you can see *Scoring Properties*
* Implement CLICS countdown pause time
* Add ability to throttle the number of submissions a team makes per second
* Do not send extra submission notification on event feed when run is changed.
* Use supplied team\_id for submissions by admins via the CLICS API.
* Prompt for credentials for `pc2submit` if none found in .netrc
* Do not send **RUN CONFIRM** notification to proxy client submitters twice
* Added PC^2 custom `results` CLICS extension endpoint to return results as **tsv**, **csv** or **json**.
* Fix account type on CLICS event feed `accounts` endpoint and corresponding notifications.
* Control which notifications on the event feed can use *collections*.
* Include announcement text on CLICS `clarification` endpoint and notifications.
* Use *Finalize* tab settings for CLICS awards endpoint
* Fix **team\_id** property on CLICS accounts endpoint
* Implement CLICS commentary endpoint
* Add submission throttling to run submissions for CLICS API `pc2submit`'s.
* Deal with **kotlin** lower case source file names correctly.
* Update WTI scoreboard to better show problem details.
* On the WTI, the display order of **runs** and **clarifications** are changed to descending order.
* Allow teams to fetch their own submission source code using the CLICS API.
* Add point scoring contests (`scoreboard_type=score`)
* **JB HERE - at about line 66 in the sheet for PR1123**
* pass1 wti scoreboard problem details
* pass2 wti scoreboard details
* Provide better error messaging on pc2submit command line submit failure
* Fix missing state information in scoreboard JSON report
* Add options to not count CE/SV submissions
* CLICSValidator produces result string returned to user
* fix WTI package build for correct zip/gz file names
* fix public scoreboard xsl code
* format contest\_time correctly for long contests
* Create a catalog file during execution
* Implement CIs to make loading contests easier
* Remember scoreboard type in ContestInformation
* Remove html2text dependency in pc2submit
* Playback Throttling control
* Format clarification answers so spacing is preserved
* judgment text inconsistent
* WTI general clar category
* WTI color-code runs on scoreboard
* Limit source code submission size
* Be sure to send to team id in announcement
* Better heuristics for guessing problem name
* Do not generate Honors rules for groups
* handle zero-length WTI submission files
* create zip for submit + CI's
* update wti scoreboard problem letter pdf links
* Added unlimited stacksize ulimit to sandbox scripts
* Fix wrong argument when setting institution information
* Handle escapes in institution names
* f5 in wti fails with remote server
* final scoreboard wf rankings
* Source unavailable in some cases for submissions from API and a primary.
* Get correct name and formal name for contest
* Preserve autostop contest setting
* default rankings and configure medals
* Add pc2v9.ini config settings for throttle strategies
* Workaround ZipStreamer zero length file bug
* Handle ignore\_sample if no sample folder in root
* Improve sandbox scripts for better reporting CPU time accuracy
* fix scoreboard endpoint to comply with the intent of the Information Access Policy
* Add SSL support to WTI
* wti scoreboard groups
* Deliver run testcases as they happen to clients reading the event feed
* Validate user-entered freeze duration in ContestInformationPane
* enforce uncompressed source size for pc2submit zip submissions
* Fix max\_run\_time
* Add accounts when doing a GUI Load
* XSL file selection for HTML scoreboard generation
* Quick fix for wti scoreboard missing problem columns
* PR #1301 for I689 rebase on Regional2026-RC1
* Add missing XSL files

