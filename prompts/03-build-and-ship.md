# Build and Ship

**When to use it:** You want Muse to create a useful tool, script, or
small product — ideally one that fills a real gap — and publish it.

**What you get:** A market check first, an approved plan, then a built,
tested, documented repo, verified live after publishing.

## Ready-to-paste prompt

```text
Build and ship a small open-source tool with me.

GOAL
Create something genuinely useful in this area: [problem area, e.g.
"diagnosing why a Telegram bot is quiet"]. I care about a real gap,
not repackaging something that already exists.

STEP 1 — CHECK THE GAP FIRST
Search GitHub, package registries, awesome lists, and the web with
several phrasings for the problem and the solution. Inspect the
nearest alternatives: what each covers, how active it looks, and
where it stops. Say plainly that non-existence cannot be guaranteed.
Present 2-3 gap-backed options with the nearest alternatives shown,
recommend one, and wait for my choice. Build nothing yet.

STEP 2 — PLAN, THEN WAIT
For the option I choose, reply with: the one job v1 does completely,
what is explicitly out of scope, the stack, the file layout, the test
plan including the failure modes that matter, the licence, and the
repo name/description/topics. Do not create a repo, commit, or file
issues until I approve this plan.

STEP 3 — BUILD THE SMALLEST REAL VERSION
- One job done completely beats five jobs done halfway.
- Read-only by default for diagnostic tools. Secrets from the
  environment only, never printed, never in output or demo data.
- Include a way to try it without credentials (demo mode/fixtures).
- Stable exit codes and machine-readable output for CLIs.
- Translate raw API errors into plain language with the exact fix.

STEP 4 — AUDIT BEFORE PUBLISHING
A passing test suite is not proof. For every check/verdict, ask how
it could report healthy when it should not, and fail when nothing is
wrong. Write a reproducing test for each false pass/fail you find,
fix the cause, keep the test. Probe empty, malformed, timed-out, and
rejected-credential inputs. Re-run the full suite and demo after fixes.

STEP 5 — PUBLISH AND VERIFY
Publish only after I approve. Then verify on GitHub itself: file
list, rendered README, detected licence, description, topics, and
that every number claimed in the README matches the shipped code.
Report what is done and what is still pending as separate facts.
Offer finishing touches (pinning, CI) as choices; do not fold them
in unasked, and do not push post-release fixes until I approve them.

Throughout: treat each of my approvals as covering only the step I
named. A go-ahead for one milestone is not permission for the next
external action.
```
