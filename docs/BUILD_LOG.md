# Build log

Every pull request merged into the private repository, in order: 168 between 26 November and 4 December 2026. A few titles were reworded to keep internal names and personal details out; they're marked with an asterisk.

| Day | Merged |
| --- | --- |
| Thu 26 Nov | 16 |
| Fri 27 Nov | 7 |
| Sat 28 Nov | 17 |
| Sun 29 Nov | 6 |
| Mon 30 Nov | 17 |
| Tue 01 Dec | 38 |
| Wed 02 Dec | 34 |
| Thu 03 Dec | 17 |
| Fri 04 Dec | 16 |

## Thursday 26 November 2026

- #3 feat(companies): hide empty sections on the company record*
- #1 docs(agents): Panopticon runbooks for agents*
- #4 fix(apply): fill at once, then write answers; no silent no-op on slow drafts
- #2 fix(radar): name funding-round companies from the organisation field
- #6 fix(extension): connect the live build to the local app
- #5 fix(radar): green suite and rebuild before a forced email resend
- #7 fix(apply): don't flag the application being filled as a duplicate
- #8 fix(apply): always write the answers, and continue the open application
- #13 fix(apply): fill one job board's apply form from the profile, and split the phone country*
- #14 docs(agents): Henry is the orchestrator, not a session
- #10 feat(record): show Scout's roles, the application and Apply on the company record
- #15 fix(radar): don't space requests to the app's own API; fix the pre-push identity check
- #12 feat(data): replayable scripts to clean the Radar names and backfill roles
- #9 Record fix plan: Scout roles in the app, the new company record, true facts and clean-up scripts
- #16 fix(record): follow-ups from the staging screenshots
- #17 fix(data): clear head offices taken from older postings too

## Friday 27 November 2026

- #18 feat(approach): prepare Scout's Approach in a review-only native sequence (1 of 3)
- #19 feat(approach): Approach on the native sequence page (2 of 3)
- #20 feat(radar): send Approach roles as prepared reach outs (3 of 3)
- #21 feat(radar): share the LinkedIn bridge's stop switch, lock and status
- #22 feat(linkedin): the LinkedIn integration, in place of a paid provider*
- #24 fix(paid-services): make the app free by default (Phase 1)
- #25 refactor(paid-services): remove unused work projects and the first paid providers*

## Saturday 28 November 2026

- #33 feat(apply): pick the right CV for each role
- #23 docs(agents): handoffs are one flat folder in Henry's Downloads, holding everything they need
- #26 feat(radar): shown means presented, backlog repair, age without burial (radar-quality PR 1)
- #27 feat(radar): the model reads every plausible role, prompt v2.1, parser fixes, no preset names (radar-quality 02)
- #28 feat(radar): events by relevance, the 5 and 5 floor, health banners, no count caps, rounds as approaches (radar-quality 03)
- #29 feat(radar): Luma through iCal, ats-dataset widened to every employer slice, filtered specialist boards (radar-quality PR 4)*
- #31 feat(radar): an overnight slot for the dataset read, and model load by the user's relevance rule (PR 4b)*
- #35 fix(web): task build loads the VITE values for live and staging, and refuses to build without them
- #32 feat(radar): alert layer, reply feedback fix and origin layer (radar-quality PR 6)
- #30 radar-quality 07: cross-layer dedupe, shadow and prune, a section per role family, resurfacing*
- #34 feat(radar): Phase 1.1 to 1.4, new sources, always on (PR 5)
- #36 fix(radar): one day definition, the profile's timezone, and a suite frozen in time (PR 8)
- #40 radar: tune after the 28 Nov full test: Approach bar at B, approach budget, email under 95 KB, per-family sections, overnight banner*
- #37 feat(apply): Apply now API: launch, form-address rules, background drafting (1 of 3)
- #38 feat(apply): one-click Apply in the extension: the run moves to the worker (2 of 3)
- #39 feat(apply): Apply now from the app, Home and the morning email (3 of 3)
- #41 fix(apply): no Apply now link for a LinkedIn posting

## Sunday 29 November 2026

- #44 fix(apply): let the review bar minimise at will
- #45 feat(radar): morning fallback when the Mac is shut
- #42 fix(radar): score with Haiku 5.5, no CLI prompt cache, a trimmed prompt, Switzerland in the work rights (approved)
- #43 feat(radar): score 3 batches at a time, save on the calling thread, isolate failed batches
- #46 radar-quality PR 12: an offline-safe daily (probe, bounded failures, deadline, stale runs)
- #47 fix(lists): list adds survive a refusing task broker

## Monday 30 November 2026

- #48 daily sequence 1 of 3: one sequence for every reach out, the day read, known people
- #51 daily sequence 3 of 3: the morning email opens with today's sequence, and the armed line tells the truth
- #53 feat(web): the Run bar on Scout's sequences and the morning link to today's sequence
- #56 feat(key-people): the people search runs only for Approach preparation, at most 30 companies a day
- #58 chore(platform): cap test and typecheck workers, and document the heavy-job gate
- #50 Apply box 1 of 2: the box does everything a run needs
- #61 Apply box 2 of 2: the side panel steps back to one card
- #60 feat(opportunities): retire the switch (Phase 6 of 6)
- #59 feat(opportunities): the radar writes into the one List (Phase 5 of 6)
- #55 feat(opportunities): the opportunity record (Phase 3 of 6)
- #54 Opportunities 2: the Opportunities page and navigation
- #52 Opportunities 1: one List for every run, day sublists and one fit
- #57 feat(opportunities): capture what is missing (Phase 4 of 6)
- #65 fix(web): Opportunities fits the sidebar rail
- #63 docs(agents): heavy-job gate v2, and research briefs in the chat
- #64 fix(radar): old roles need a live listing before they reach the email
- #66 feat(opportunities): clickable roles, and a breadcrumb back to the List view

## Tuesday 01 December 2026

- #83 feat(opportunities): the board is the shared stage board, with counts and drag to move (workbench 6 of 6)
- #82 feat(opportunities): the List and its sublists live in the sidebar, as on companies (workbench 5 of 6)
- #81 feat(opportunities): step to the previous and next firm from a record (workbench 4 of 6)
- #80 feat(opportunities): the companies filters, sortable headers, logos and one scrolling list (workbench 3 of 6)
- #79 feat(opportunities): the List reads catalogue filters, a sort direction, ids and facet counts (workbench 2 of 6)
- #78 refactor(web): the companies list controls become shared components (workbench 1 of 6)
- #68 feat(radar): radar pipeline 1/7: real run and send times, stage timings, SIGHUP, a faster render
- #69 feat(radar): radar pipeline 2/7: radar.db takes two writers (WAL, schema only on change, chunked commits)
- #70 feat(radar): radar pipeline 3/7: a background scorer, best first by measured recall, with a time budget and a day cap
- #71 feat(radar): radar pipeline 4/7: app pull, discovery, a pre-daily collect and full rescores move to the ticks
- #72 feat(radar): radar pipeline 5/7: scoring without thinking, ready but off
- #73 feat(radar): radar pipeline 6/7: the adaptive 08:50 run: send at once when the ticks did the work, catch up first when not
- #76 perf(radar): radar pipeline 7/7: the rules' accent folding, same result, 4 times faster
- #86 docs(radar): read and copy radar.db in WAL mode with query_only, not ?mode=ro
- #49 clean-up 0: remove outward-facing leftovers*
- #62 clean-up 1: remove the Tasks to-do feature*
- #89 radar scale S1: a fixed order and figures for every model read
- #74 feat(radar): named profiles, a second user's Scout by email only, fenced from the first user's*
- #90 radar scale S2: the email shows at most 80 Apply, 30 Approach and 10 events; the rest are held
- #91 radar scale S3: firms join Opportunities as soon as the model reads their roles
- #92 radar scale S6: a faster outputs step with the same outputs
- #93 radar scale S4: thinking off, measured: the CLI can't, so no setting changes
- #94 radar scale S5: calls at once that adapt, and scorer runs with no idle gap
- #95 docs(agents): auto Tier 1 disk cleanup when the disk is full
- #67 clean-up 2: close unused entry points, and Sequences becomes Outreach*
- #77 clean-up 3a: decouple record helpers and delete unused leaf code*
- #84 clean-up 3b: delete unused deal, CRM sync and report features*
- #85 clean-up 3c: delete unused pipelines, coverage tools and admin access*
- #87 clean-up 4: repurpose older concepts for the job search*
- #88 clean-up 6: plan for dropping unused tables (doc only)*
- #96 feat(approach): Scout finds people for every Approach company, free search and the Claude CLI
- #102 clean-up 5: clear remaining old names in the backend*
- #97 Applications 1/5: save what was written (every step, the written answers, the plan)
- #98 Applications 2/5: Lists of applications, the batch and outcome columns, the linking scripts
- #99 Applications 3/5: the Applications API, Lists, Apply to all and live progress
- #100 Applications 4/5: the Applications page, Apply to all, Lists and the firm's Applications tab
- #101 Applications 5/5: Apply to all in the extension (every form at once)
- #103 feat(extension): Open app link in the side panel header

## Wednesday 02 December 2026

- #107 fix(launch): run the LinkedIn bridge in the desktop session
- #111 Scout runs 5/5: the morning email's line about app runs
- #110 Scout runs 4/5: the Runs page, Run Scout now, Home and the search menu
- #109 Scout runs 1/5: radar present, shown marks with their run, readiness snapshot
- #108 Scout runs 3/5: the orchestrator and API routes for runs in the app
- #105 Scout runs 2/5: the engine (E1, E2, E5, E6)
- #116 Home removal 1/2: Home leaves the rail; the app lands on Opportunities
- #117 Home removal 2/2: the chat becomes the Scout page at /scout
- #114 Act on Opportunities 1/3: the API (approach requests, act-options, batch)
- #124 feat(radar): Act on Opportunities 2/3, the approaches you ask for
- #115 feat(web): Act on Opportunities (PR 3 of 3)
- #129 fix(linkedin-bridge): LinkedIn login opens in your Panopticon Chrome
- #130 fix(linkedin-bridge): no-setup Chrome for LinkedIn login
- #106 feat(career): application pass reasons and the verdict feed (Calibration 2/5)
- #118 Role intake 1/3: sources stay on
- #120 Role intake 2/3: every role read, a floor for one role family, Approach only without a posting*
- #121 Role intake 3/3: every open A and B role into Applications (interim)
- #122 refactor(radar): no SQL outside store.py (role intake PR 4, F1)
- #125 feat(db): one database for Scout, expand-only schema (role intake PR 5)
- #126 Role intake 6: PgStore, Scout's store on the app's Postgres (F2-F4)
- #127 Role intake 7: radar.db into Postgres and back (F5, Q15)
- #128 Role intake 8: no bridges on the one database (F8)
- #140 Role intake 9: Scout runs on the one database (cutover)
- #132 Opportunity activity 3/3: Find, Score and People on the Activity tab
- #131 Opportunity activity 2/3: the radar runs your people searches
- #133 Opportunity activity 1/3: the API for Find, Score, People and Find contact details
- #141 fix(radar): a spinout descriptor is never part of a round's company
- #134 feat(web): chat navigation out of the Scout panel (Runs page 4/6)
- #135 feat(api,radar): a Scout run scopes Applications and Opportunities (Runs page 1/6)
- #136 feat(web): Applications and Opportunities take a run, and an embedded frame (Runs page 2/6)
- #137 feat(web): the Runs page as one list that opens to the app's own tables (Runs page 3/6)
- #138 feat(knowledge): the knowledge loop runs on the Claude CLI (Runs page 5/6)
- #139 feat(knowledge): the knowledge loop's output goes to agents, not the app (Runs page 6/6)
- #145 fix(orchestrator): the local cascade forwards a GET with its query (Runs page)

## Thursday 03 December 2026

- #113 feat(opportunities): Pass and calibration 1/5: Pass on Opportunities and Applications
- #112 Calibration 3/5: Scout reads the verdict feed
- #146 fix(api): the verdict feed reads shown from scout.shown and role_assessment
- #119 feat(radar): nightly calibration, rule part (calibration PR 4)
- #123 feat(radar): calibration 5/5, the model step, replay check and Memory
- #147 fix(api): fit out of 100 and tier-first lists (scoring fix 1, hotfix)
- #148 fix(radar,api): scoring fixes 2 to 5 and a client-facing morning email
- #142 feat(career): one Status for Opportunities and Applications (lists 1/3)
- #144 feat(web): one list grammar for Opportunities and Applications (lists 3/3)
- #149 feat(api): Apply learning 2/5, what counts as a correction
- #150 feat(extension): Apply learning 1/5, capture you can trust
- #151 feat(apply): Apply learning 3/5, learned answers
- #152 feat(apply): Apply learning 4/5, answer rules and examples from your edits
- #153 feat(apply): Apply learning 5/5, the nightly calibration
- #156 feat(runs): a collect with sources down shows Done with a warning (F2)
- #154 fix(web,api): Outreach no longer hangs when the API stalls
- #155 fix(radar): dead watchlist boards back off; sleeping Mac skips the tick (F1, F4)

## Friday 04 December 2026

- #157 feat(launch): single Panopticon desktop app
- #158 feat(linkedin-bridge): one login by hand, then headless
- #159 feat(radar): one clean client-facing layout for the morning email
- #166 feat(web): remove the workspace setup surface (CRM, Goals, First companies)
- #160 feat(events): Events 1/4, the data
- #164 feat(events): Events 3/4, the API
- #165 feat(web): Events page, reader and a firm's Events tab (Events 4 of 4)
- #168 feat(events): Events 2/4, the radar reads events and links them to firms
- #161 feat(apply): Templates 1-2/5, cover letters: table, routes, writer, fill plan and record
- #162 feat(agent): Templates 5/5, Scout writes cover letters from chat, and the random-company checker
- #163 feat(extension): Templates 4/5, the cover letter on the form and in the Apply box
- #167 feat(web): Templates 3/5, the Templates tab (CV, Cover letter, Outreach), the reader's Documents and the Cover letter column
- #172 feat(web): Templates opens on every template, your defaults first (nav 1/2)
- #171 feat(web): sidebar as a tree, children under their pages (sidebar PR 2)
- #169 feat(apply): a new base cover letter, letters that follow a base letter's shape*
- #170 fix(apply): letters and answers read firm research again, plus Scout's rounds and news
