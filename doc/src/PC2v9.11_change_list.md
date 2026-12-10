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
* Add new Python based `pc2submit` command line utility that uses the CLICS API to replace thick client version.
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
* Update WTI scoreboard to show problem details for the team (#submissions/time).
* On the WTI, the display order of **runs** and **clarifications** are changed to descending order.
* Allow teams to fetch their own submission source code using the CLICS API.
* Add point scoring contests (`scoreboard_type=score`)
* Add missing state information in scoreboard JSON report
* Add options to not count CE/SV submissions.
* Change CLICSValidator to produce WF result string (WA) as opposed to the specific reason.
* Format contest\_time correctly for long contests on CLICS API endpoints.
* Create a JSON catalog file (`src_catalog.json`) in the **execute** folder giving details about the submission source code.
* Allow *team range* specification in the `system.pc2.yaml` file for permissions.
* Format clarification answers so spacing is preserved.
* Only use judgments specified in the `reject.ini` file.
* Add a **general** clarification category to the WTI.
* Color-code WTI runs on scoreboard.
* Add configuration parameter to limit source code submission size.
* **JB HERE - at about line 66 in the sheet for PR1123**
* Allow setting of thaw time in the CLICS API PATCH for the `ContestService`.
* Add problem letter PDF links to the WTI scoreboard.
* Added unlimited stacksize *ulimit* (overriding the default 8MiB stacksize limit) to sandbox scripts.
* Handle escapes in institution names in `institutions.tsv`.
* Fix final (post-unfrozen) scoreboard WF honors rankings so they display properly.
* Add configuration parameters for a client's `pc2v9.ini` file to set scoring contest score format.
* Get correct CLICS name and formal name for contest from `contest.yaml`.
* Change the default rankings for non-World Finals type events.
* Change default medal counts to be 1 gold, 2 silver and 3 bronze instead of the World Finals default of 4 of each.
* For scoring contests, Handle ignore\_sample if no sample folder in root.
* Improve sandbox scripts for better reporting CPU time accuracy.
* Fix scoreboard endpoint to comply with the intent of the ICPC Information Access Policy.
* Add SSL support to the WTI.
* Add support to select different groups' on the WTI scoreboard.
* By default, deliver run testcases on the CLICS event feed as they happen (previously they were delivered in a batch after all were run.)
* Fix max\_run\_time on the CLICS API to (correctly) be the longest execution time of all the test cases.
* When loading accounts from a file on the administrator *Accounts* tab, add accounts if they don't exist already.
* Add new administrator tab **Scoreboard XSL** to allow XSL file selection for HTML scoreboard generation.
* Add an option to the WTI to allow suppressing teams that have zero submissions.
* Add an option to the WTI to allow only showing the logged in client's team on the scoreboard (for online-judge type events).
* Add an option to the WTI to completely suppress the scoreboard menu item so no scoreboard can be shown.
* Various bug fixes.
