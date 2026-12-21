# Muse Use Cases

Practical, copy-paste prompts for getting real work done with
[Muse](https://muse.ai), Meta's personal AI agent.

Most prompt collections stop at "write me a poem." These prompts are
different: each one is designed to produce a maintained, verifiable
result — a tracker that stays up to date, a shipped open-source tool, a
decision brief with sources, a watch that only pings you when something
changes.

Start with the **9 featured prompts** below for the deep-dive versions,
or browse the **[100-use-case catalogue](USE-CASES.md)** — 10 categories
of 10, from daily life and travel to coding, money, health, and
automation — for the job in front of you.

> Unofficial community collection by
> [meaninglessAI](https://github.com/meaninglessAI-dev). Not affiliated
> with Meta.

## How to use a prompt

1. Open a prompt file below and copy the prompt block.
2. Replace every `[bracketed input]` with your own details.
3. Paste it into Muse.
4. Review the plan Muse replies with before approving any build,
   publish, send, or spend step.

## The pattern behind every prompt

Every prompt here follows the same structure, because it works:

- **Outcome** — what "done" looks like, not just a task.
- **Inputs** — your city, taste, budget, sources, and time window,
  with an instruction to ask instead of guess.
- **Plan first** — Muse proposes sources, coverage, limits, and the
  deliverable before building anything.
- **Approval boundary** — nothing is published, sent, booked, spent,
  or deleted without your explicit go-ahead.
- **Evidence** — claims trace back to a source you can open; verified
  facts are separated from what a source claimed; nothing is invented.
- **Living deliverable** — a tracker, dashboard, or scheduled refresh
  that stays useful, instead of a one-off list that goes stale.
- **Verification** — honest counts, a sample audit, and plain
  statements about what could not be accessed or checked.

## Featured prompts

| Prompt | Use it when you want to… | You get |
| --- | --- | --- |
| [Threads Interest Radar](prompts/01-threads-interest-radar.md) | Turn Threads posts about restaurants, spots, and topics into a shortlist | A ranked, source-linked tracker of places to try, refreshed weekly |
| [General Radar Template](prompts/02-general-radar-template.md) | Do the same for any source and topic — Reddit, YouTube, RSS, jobs, products, research | A maintained radar/dashboard for that topic |
| [Build and Ship](prompts/03-build-and-ship.md) | Create a useful open-source tool or small product with Muse | A researched gap, an approved plan, then a built, tested, published repo |
| [Research and Decide](prompts/04-research-and-decide.md) | Choose between options without reading fifty tabs | One decision brief: trade-offs, traps, evidence, recommendation |
| [Tracker or Dashboard](prompts/05-tracker-dashboard.md) | Keep track of decisions, projects, collections, or anything with state | A Space/dashboard you revisit, with your decisions preserved |
| [Watch and Remind](prompts/06-watch-and-remind.md) | Know when something changes — prices, repos, flights, restocks, deadlines | A scheduled check that stays silent until it matters |
| [Browser Task](prompts/07-browser-task.md) | Compare flights, hotels, restaurants, or products on real sites | Checked options with real totals, prepared up to your approval |
| [Personal Admin and Memory](prompts/08-personal-admin-and-memory.md) | Stop re-explaining yourself; get briefings and triage | Durable preferences, reminders, and a briefing that knows your context |
| [Create Media](prompts/09-create-media.md) | Make an image, short video, or podcast briefing | Media generated to a brief, with limits stated up front |

## 100 use cases

The full catalogue, with every title linked, is in
[USE-CASES.md](USE-CASES.md). Each entry has an outcome, a copy-paste
prompt, the deliverable, and its approval or safety boundary.

| Category | Use cases | Examples |
| --- | --- | --- |
| [Daily Life and Home](use-cases/01-daily-life-home.md) | 001–010 | Morning briefing, life-admin sweep, moving-house planner, gift radar |
| [Food, Places and Travel](use-cases/02-food-places-travel.md) | 011–020 | Saved-places shortlist, trip planner, grocery list, local events radar |
| [Work and Productivity](use-cases/03-work-productivity.md) | 021–030 | Meeting prep and follow-up, email triage, job applications, presentations |
| [Coding and Open Source](use-cases/04-coding-open-source.md) | 031–040 | Novel tool gap check, repo audit, PR review, release notes |
| [Research and Learning](use-cases/05-research-learning.md) | 041–050 | Decision brief, paper radar, 14-day learning plan, fact-checking |
| [Money and Shopping](use-cases/06-money-shopping.md) | 051–060 | Budget from real spending, subscription audit, price-drop watch |
| [Health and Fitness](use-cases/07-health-fitness.md) | 061–070 | Workout progression, sleep review, doctor-visit prep, habit tracker |
| [Creative and Media](use-cases/08-creative-media.md) | 071–080 | Image and video briefs, podcast, playlist curator, game prototype |
| [Social, Community and Content](use-cases/09-social-community-content.md) | 081–090 | Content calendar, social listening, newsletter, community events |
| [Automation, Data and Systems](use-cases/10-automation-data-systems.md) | 091–100 | Personal dashboard, web-change watcher, personal CRM, build a skill |

## Safety and limits, stated plainly

- **No prompt can scrape everything.** Social platforms enforce rate
  limits and access rules. These prompts ask for maximum useful
  coverage within legitimate connected access, explicit gaps, and an
  immediate stop on a rate limit — never a bypass.
- **Read-only by default.** Publishing, messaging, booking, spending,
  and deleting always need your explicit approval for that exact step.
- **No invented facts.** Addresses, hours, prices, and ratings must be
  verified or marked unverified.
- **Your decisions win.** Refreshes and automation must never overwrite
  a status, note, or call you recorded.
- **Health and money prompts organise and educate.** They are not
  diagnosis, treatment, dosage advice, or personalised financial or
  tax advice; they prepare you for the professional who provides that.

## Contributing

New prompts are welcome if they follow the pattern above:

1. For a featured prompt, add one file under `prompts/`, numbered and
   named by use case. For a catalogue entry, add it to the matching
   category file under `use-cases/` with the next number, and list it
   in [USE-CASES.md](USE-CASES.md).
2. Include: the outcome, inputs to fill, the copy-paste prompt, what
   you get, and its approval boundary and limits.
3. Test it in a real Muse conversation and note what actually
   happened, including anything that failed.
4. Keep it general: no hard-coded names, cities, or accounts that only
   work for you.

## Licence

[MIT](LICENSE) — copy, adapt, and share these prompts freely.
