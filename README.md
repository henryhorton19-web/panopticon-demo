# Panopticon

Panopticon is a job search product I'm building for students and graduates. At its core is a data pipeline. It collects openings, companies, people and events from 285 sources, merges the duplicates, builds a record for each company and scores every opening against the user's profile. On top of that data it does the work: it fills in application forms with a tailored CV and cover letter, and drafts outreach to people at companies that aren't advertising. Nothing goes out until the user approves it.

This repository is a demo, with screens from the working system and notes on how it's built. The code is private while I turn it into a product. It has run every day since late November 2026, and a small pilot group has started using it. The demo video shows the real system; in the screenshots below, every name is made up.

[![The first 30 seconds of the demo](media/demo-preview.gif)](media/demo.mp4)

*30 seconds of the demo, silent. [Download the full 90-second demo with sound](https://github.com/henryhorton19-web/panopticon-demo/raw/main/media/demo.mp4).*

![The morning email over the table of companies](media/hero.png)

## The data underneath

Panopticon checks its sources through the day: job boards, company careers pages, funding announcements, events listings, newsletters and job-alert emails. Each opening gets a stable key from the company, title and city, so a job seen on three sites is stored once. That turned 27,160 listings into 21,179 jobs.

Every company that posts a job or raises a round gets a record, filled from free sources such as its own website, public company registers and open knowledge bases. Each field keeps a note of where it came from. For companies with nothing advertised, Panopticon looks for the founders or the hiring manager and guesses their email address, with a confidence score and its source.

Then it ranks. Rules drop the jobs a user can't take, such as ones that are too senior, in the wrong country or starting too soon. A language model reads the rest against the user's profile and gives each a score out of 100, with a one-line reason.

Figures from the live system on 4 December 2026:

| | |
| --- | --- |
| Sources | 285 |
| Job listings collected | 27,160, merged into 21,179 jobs |
| Jobs read and scored by the model | 8,950 |
| Company records | 3,842, of which 93% have a description |
| People found at companies with no open role | 209, at 99 companies |
| Application systems the extension has filled live forms on | 10, including Greenhouse, Ashby and Lever |
| Automated tests | 808 on the job search, 91 on the LinkedIn service |

## The app

A student's search is spread across job boards, careers pages, funding news and newsletters, and many roles at small companies are never advertised. Applying and reaching out by hand takes hours a day. Panopticon turns its data into one short list each morning and keeps everything else in a web app.

These screens are from the live system, with every company, role, person and user name swapped for a made-up one. The structure, scores and statuses are real.

Companies come first, sorted by how well each one's best job fits. Each row shows where things stand and the next action: apply, continue a form that's half filled, or approach someone at the company.

![Companies](media/opportunities.jpg)

Actions work in bulk. Select up to 25 companies, and Panopticon fills the application forms for some and queues outreach for the rest, in one go.

![Acting on several companies at once](media/act-bulk.jpg)

Applications lists every job the user might apply for, with its fit score, where the form stands, and the cover letter and CV chosen for it. From here the user can open one form or send a batch to the extension.

![Applications](media/applications.jpg)

Templates holds the user's CVs, base cover letters and outreach templates, with the defaults Panopticon reaches for first. For each role, it picks the best-matching CV and drafts a cover letter from the base letter.

![Templates](media/templates.jpg)

Outreach runs as sequences, here three emails over ten days, with a preview of what one recipient will get. Each drafted message waits for the user's approval.

![Sequence steps](media/sequence-steps.jpg)

Events get a fit score too, with the companies going.

![Events](media/events.jpg)

The status page shows each scheduled job, when it last ran and the recent morning runs.

![Status page](media/runs.jpg)

The morning email puts the day's jobs to apply for, companies to contact and events in one list, best first, each with a button. Overnight, the user's corrections and the jobs they passed on feed back into the stored answers and the scores.

![The morning email](media/email.jpg)

## The extension

Apply opens the job's form in Chrome. The extension reads every field and asks Panopticon what goes in each. It picks a CV from the user's set by matching the role, and says why. It writes a cover letter for that company from the user's base letter and attaches the PDF. Anything it shouldn't decide, such as a consent box, stays on a short list for the user.

![The extension has filled a form: the CV it picked and why, the cover letter it wrote and attached, and the one thing left for the user](media/extension-fill.jpg)

The user can read, edit or rewrite the letter in the same box before submitting.

![The cover letter written for this company, open in the extension](media/extension-letter.jpg)

Apply to all opens up to 25 forms in background tabs and fills them at the same time. Each form shows its place in the batch, and Next ready brings up the next one to check. The extension never presses Submit.

![Apply to all: form 2 of 4, with its answers and cover letter still being written](media/extension-batch.jpg)

*The extension screens use a made-up user on test forms, against a test copy of the backend.*

## How it works

### A LinkedIn service of its own

Products that send LinkedIn messages usually pay a provider to act on the user's account through an API. Panopticon's outreach uses that style of API, with 17 kinds of request such as looking up a profile, sending an invitation and reading a chat. I wrote a local service that answers those requests itself, through the user's own signed-in session.

The user signs in to LinkedIn once, in a normal browser window. After that the service reuses the session and works without opening a browser. It sends at most 5 invitations a day and 25 a week, only in office hours, and waits at least 20 minutes between actions. After each action it checks that LinkedIn shows the result. If LinkedIn puts up a security check such as a CAPTCHA, the service stops until the user restarts it. Its 91 tests run against a simulated LinkedIn of made-up people.

![One sign-in by hand, then the service works without a browser](media/linkedin-flow.svg)

### Scoring 21,000 jobs on a budget

Model calls cost money and time, so the free checks run first. De-duplication and the rules on title, location and start date remove more than half the jobs before a model reads anything. The model takes the rest in the order the rules rank them, stops each day at a spending cap and carries the remainder to the next day. Each score stores the prompt version that produced it, so I can trace any shift in scores to a prompt change. A source that stops working is retried and listed on the status page.

### Forms that differ on every site

Every application system lays out its forms differently, and many embed them inside another page. The extension sends the fields, labels and options it finds to the backend, which plans each answer from the user's profile, stored answers and documents. When the user corrects an answer, the correction is stored. Once five corrections agree, a nightly job updates the stored answer.

### Nothing sent without approval

The extension can't press Submit. Emails and LinkedIn messages wait in a review queue, and the LinkedIn service checks each approval again before it acts. A separate test copy of the system has its own database and sends nothing, and a change reaches production only after its automated check passes and I approve the merge.

### How I built it

I built Panopticon by directing up to four Claude Code agents at once. Each task started as a written brief from me: the goal, the open questions with my suggested answers, and an automated check that defines done. The agents worked on separate copies of the code and separate parts of the system. Each one finished with a report and evidence, such as test output, screenshots or a replay on real data, and I decided what shipped. That came to 723 commits between 20 November and 4 December.

## Where it's going

Panopticon runs on a single machine today. Next is a hosted version, so a student can sign up without installing anything. The database is ready for it: each job is stored once and scores are kept per user, so a new user adds a set of scores and shares the job data.

Before other users get the LinkedIn service and the email-address guessing, they need a legal review against LinkedIn's terms and UK data protection law.

## More

- [docs/TECHNICAL.md](docs/TECHNICAL.md): how the parts fit together, for engineers.
- [docs/BUILD_LOG.md](docs/BUILD_LOG.md): every merged pull request.
- [media/panopticon-one-page.pdf](media/panopticon-one-page.pdf): the demo on one page.
