# Muse Use Cases

Practical, copy-paste prompts for getting real work done with
[Muse](https://muse.ai), Meta's personal AI agent.

Most prompt collections stop at "write me a poem." These prompts are
different: each one is designed to produce a maintained, verifiable
result — a tracker that stays up to date, a shipped open-source tool, a
decision brief with sources, a watch that only pings you when something
changes.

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

## The prompts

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

## Contributing

New prompts are welcome if they follow the pattern above:

1. Add one file under `prompts/`, numbered and named by use case.
2. Include: when to use it, what you get, inputs to fill, the
   copy-paste prompt, and its approval boundary and limits.
3. Test it in a real Muse conversation and note what actually
   happened, including anything that failed.
4. Keep it general: no hard-coded names, cities, or accounts that only
   work for you.

## Licence

[MIT](LICENSE) — copy, adapt, and share these prompts freely.
