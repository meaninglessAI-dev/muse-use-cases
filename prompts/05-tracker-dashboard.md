# Tracker or Dashboard

**When to use it:** Something in your life has state that changes —
open decisions, projects, a collection, applications, a reading list —
and you keep losing track of it across chats and notes.

**What you get:** A Space/dashboard you revisit and edit, which Muse
updates as new information arrives, without overwriting your calls.

## Ready-to-paste prompt

```text
Make me a tracker for [what you are tracking, e.g. "my open project
decisions"].

WHAT IT TRACKS
- Each item has: [fields, e.g. title, project, context, options,
  status, date raised, my decision, notes]
- Statuses: [e.g. awaiting my call / decided / deferred / dismissed]
- Seed it with these items I already know about: [list them, or say
  "pull them from our recent conversations and show me the list
  before you build"]

HOW IT SHOULD WORK
- I can add, edit, defer, dismiss, and decide any row myself.
- Filter and search by [project/status/date]; longest-waiting or
  most-urgent first by default.
- Each item shows its context and options as tappable choices where
  a decision is mine to make.
- When a later conversation brings information this tracker shows,
  update it in the same turn — but never overwrite a decision,
  status, or note I recorded. If new information conflicts with my
  recorded call, flag it and ask.
- If a daily/weekly refresh makes sense, propose what it re-checks,
  how it avoids duplicating or overwriting my entries, and wait for
  my approval before scheduling it.

DESIGN
Professional and restrained: one palette, clean type, proof over
decoration, works in light and dark, readable at phone width.
No generic stats filler.

VERIFY BEFORE DELIVERING
Open the finished tracker and test: adding an item, changing a
status, filtering, and that a refresh preserves my decisions.
Deliver it with a working link in the same message that says it is
ready, and list what is seeded, what is empty, and what still needs
my input.
```
