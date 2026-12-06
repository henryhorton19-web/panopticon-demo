# How Panopticon works

Figures are from 4 December 2026.

![How the parts connect](../media/architecture.svg)

## The pieces

Panopticon runs on one MacBook. macOS's service manager (launchd) keeps these running and restarts them if they stop:
- a React web app;
- a FastAPI backend;
- a scheduler for recurring jobs;
- a small server that lets AI agents read the data;
- the LinkedIn service.

Postgres runs in Docker. No service accepts connections from outside the laptop.

The job search runs as scheduled jobs:

| When | What runs |
| --- | --- |
| Every 5 minutes | Check the sources, then score anything new |
| 08:50 | Build the day's list and send the email |
| In the background | Score the backlog, best first, up to a daily spending limit |
| Overnight | A slower check of the sources |
| 23:15 and 23:30 | Learn from the jobs the user passed on and the answers they corrected |
| 02:00 | Review what the AI agents did that day and suggest edits to their instruction files |

## Finding and scoring jobs

The sources are job boards and aggregators, companies' own hiring pages, funding news, events listings, newsletters and job-alert emails. 285 of them return data.

Each job gets a stable key built from the company, title and city, so the same job seen on three sites is stored once with three sightings. That turned 27,160 sightings into 21,179 jobs.

Rules run before the model because they're free and exact. They drop jobs that are too senior, in the wrong place, or starting before the user is available, and record which rule dropped each one. About half of all jobs go at this step.

A language model reads each remaining job against the user's profile and returns a score out of 100, a grade and a one-line reason. Each score stores the prompt version, so any shift in scores can be tied to a prompt change. The model reads jobs in order of their rules score, highest first, under a daily spending limit, and unread jobs carry over to the next day. If one model service fails, the job falls back to another and logs the switch.

A source that fails is retried with a delay and listed on the status page until it works again. The only source that gets switched off automatically is one that has run for 30 days without finding a job graded A or B, the two top grades.

## Company and people data

Every company that posts a job or raises a round gets a record, filled from free sources: the company's website, public company registers and open knowledge bases. Each field stores where it came from. Of 3,842 companies, 93% have a description, 38% a logo, 30% an industry and 23% a confirmed web domain. 235 records picked up a job board as their website by mistake, which is the next thing to fix.

People are looked up only for companies with no open job, where the next step is to contact someone. A model reads web search results to find the founders, the hiring manager or the head of the relevant team. So far it has found 209 people at 99 companies. Each guessed email address carries a confidence score and a note of where it came from.

## The LinkedIn service

Panopticon's outreach talks to LinkedIn through the kind of API that paid LinkedIn providers offer: 17 calls for profiles, invitations, messages and chats, plus webhooks for new connections and replies. A local service answers those calls itself.

![The LinkedIn service](../media/linkedin-flow.svg)

The user logs in once in a visible browser window, and the service saves the session in a file only their account on the computer can read. From then on it calls LinkedIn's own web API with that session, without opening a browser. A small SQLite file holds its state and a log of every action it took, without the message text.

Its rules:

| Rule | How |
| --- | --- |
| Only approved messages go | Before sending, it reads the approval from the app's database |
| Limits | 5 invites a day and 25 a week, 10 messages a day, 30 profile lookups a day |
| Pace | Weekday office hours, at least 20 minutes between invites or messages |
| Ceilings | Limits live in a config file, but the code refuses to start if a limit is set above a hard maximum |
| Stop on trouble | A challenge, login wall, restriction or any page it doesn't recognise stops it until the user restarts it. It doesn't retry |
| Confirm | An invite counts as sent only when it shows as pending on the person's profile |

It has 91 tests. They run against a simulated LinkedIn of made-up people, which is also what the test copy of the app uses.

## The application extension

The Chrome extension reads an application form's fields, labels and options, then asks the API for a fill plan. The plan picks a stored answer for each question, the CV for that type of role, and the cover letter written for that application. The extension fills the form but can't press Submit, and it doesn't tick consent boxes.

The Apply to all button takes up to 25 applications. The extension opens each in a background tab and fills them at once. A box on each page shows its place in the batch, and finishing one brings the next ready form to the front. Each filled step is saved as it goes. When the user changes an answer, the change is stored with the question and the kind of correction. Once five corrections agree, a nightly task updates the stored answers.

## Email and sequences

The 08:50 email lists the day's jobs, companies to contact and events, best first, up to 80, 30 and 10 of each. A slow day is topped up from jobs already found. The email contains only the actions; the reasons and diagnostics stay in the app.

Outreach to a person goes into a sequence of three emails over ten days, from the user's own mailbox, so replies arrive in their inbox. LinkedIn steps can sit alongside the emails. Each step lands in a review queue with a short brief on the company, and the user approves, edits or skips it.

## Data

One Postgres database holds everything. Jobs are stored once. Scores sit in their own table, keyed by user, so a second user adds score rows and shares the job rows. The job search used to keep its own SQLite file and copy results into the app. It moved into Postgres after a check that both stores gave identical results, with a written plan for switching back. Database changes only add columns and tables, so the running code keeps working while a change rolls out.

## Releases and safety

The test copy is a second checkout with its own database. It sends nothing; its email and LinkedIn are simulated. Work happens there or in a separate copy of the code. A change reaches the real system only when a check script written for that task passes and I approve the merge. After a merge, the services restart and the web app is rebuilt, so live runs the merged code. The database is backed up before any change to the live schema.

## Building it with agents

Each piece of work started as a short brief: the goal, the questions I hadn't decided yet with my suggested answers, and a check script. Up to four Claude Code agents worked at once. Each had its own copy of the code and its own area, so no two edited the same files. Every agent ended with a report and evidence (test output, screenshots or a replay on my real data). I decided whether the work went live. I sent some of it back and dropped some.

Two tools came out of running agents on an 8 GB laptop:
- A job queue for heavy commands (type checks, builds, test runs). Two small jobs can share the machine; big jobs run alone and wait for free memory and disk. A hook in Claude Code routes those commands through the queue.
- A wrapper for the Python package manager that stops one copy of the code installing into another copy's environment.

The job search has 808 tests and the LinkedIn service 91. Before a change to shared behaviour, a snapshot of real data runs through the old and new code, and the results have to match. The redesigned morning run picked exactly the same 131 jobs as the old one on the same data.

## How the figures were measured

Every count comes from a read-only query on the live database on 4 December 2026, or from the repository history (723 commits from 20 November to 4 December, and 168 merged pull requests from 26 November). Test counts are the test functions in each package.
