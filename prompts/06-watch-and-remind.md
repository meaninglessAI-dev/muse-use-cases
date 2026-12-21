# Watch and Remind

**When to use it:** You want to know when something changes — a repo
gets its first external issue, a price drops, a flight moves, an item
restocks — without checking it yourself.

**What you get:** A scheduled check with a clear baseline, which stays
silent when nothing changes and messages you only when it matters.

## Ready-to-paste prompt

```text
Watch this for me: [what to watch, e.g. "my public GitHub repos"].

BASELINE
Check the current state now and record it as the baseline:
[e.g. stars, forks, open issues per repo]. Show me the baseline so
we agree on what "changed" means.

WHAT COUNTS AS NEWS
Message me only when: [e.g. "a first external issue, PR, fork, or
star; any new issue or PR after that"]. Stay silent on no-change
runs. Do not send routine "still nothing" reports unless I ask.

SCHEDULE AND LIMITS
- Check [daily at a sensible local time / every N hours], in my
  timezone: [timezone].
- Read-only: no writes, posts, purchases, or messages to anyone else
  as part of this watch.
- Respect rate limits: fetch only what the check needs, reuse the
  baseline, stop and tell me on a rate limit instead of retrying
  around it.
- Stop condition: [e.g. "until I say stop" / "until the event passes"
  / "for the next 30 days, then ask me"].

BEFORE YOU ARM IT
Tell me exactly: what you will check, how often, what will trigger a
message, what the baseline is, and how I pause or cancel it. Wait for
my approval, then set it up and confirm it is actually scheduled —
a plan to watch is not a watch.

WHEN SOMETHING CHANGES
Lead with what changed and why it matters, link to the source, and
offer the natural next step as a choice. Do not take that next step
until I approve it.
```
