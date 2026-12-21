# Automation, Data and Systems

For people who want Muse to keep watch, keep things tidy, and report back — without handing over the keys. These prompts default to read-only, explain how to pause or undo, and stay silent when nothing has changed, so automation earns trust before it earns permissions.

### 091. Personal dashboard/briefing Space
**Outcome:** One living page that pulls your day together: calendar, tasks, weather, and what needs attention.
```text
Build me a personal dashboard Space I can open each morning. Include: today's calendar, top tasks, [weather for my area], unread important email, and [other sources, e.g. project status, habits, finances summary]. Use only accounts and data I have connected, show the source and last-updated time for each section, and mark anything stale or unavailable instead of filling gaps with guesses. Ask me which sections matter most before building, and start with a simple first version I can react to. Keep it read-only: links out to act, but no sending, booking, paying, or deleting from the dashboard. Tell me how to change sections and how to pause any automatic refresh.
```
**You get:** A morning briefing page with sourced, timestamped sections. **Boundary:** Read-only by default; actions happen only where you approve them.

### 092. Web-change watcher
**Outcome:** You hear about meaningful changes to a page — price, availability, policy, deadline — and nothing else.
```text
Watch [page URL] for changes to [specific element, e.g. price, stock status, application deadline, terms]. Check at [frequency] using normal public access only: respect the site's rules and rate limits, stop on any 429 or block, and never bypass logins, paywalls, or bot protection. Record a baseline snapshot with date and the exact values you saw. Alert me only when the watched element materially changes, showing before and after with the source link and check time; stay silent otherwise. Ignore cosmetic changes like ads or timestamps. Tell me how to pause or stop the watch, and ask before increasing frequency or adding pages.
```
**You get:** Baseline record plus before/after alerts for real changes only. **Boundary:** Public, rate-limited checks; silent when nothing material changes.

### 093. News/RSS digest tuned to your interests
**Outcome:** A short digest of news you actually care about, with sources you can verify in one click.
```text
Create a [daily/weekly] news digest tuned to my interests: [topics, regions, teams, industries], from [preferred sources or RSS feeds], excluding [topics to skip]. Prefer primary sources and reputable reporting; for each story give a two-sentence summary in your own words, why it matters to me, the source, and publication date, with a link. Merge duplicate coverage of the same story, flag developing or unverified claims, and never invent quotes, figures, or headlines. Keep it to [number] items, ranked by relevance, and ask me periodically what to tune up or down. Stay silent on days with nothing relevant, and tell me how to pause or change the digest.
```
**You get:** A ranked, source-linked digest with duplicates merged. **Boundary:** Summaries link to sources; no fabricated claims, and delivery is pausable anytime.

### 094. Data cleanup and deduplication
**Outcome:** A messy spreadsheet or export cleaned, deduplicated, and documented — with the original untouched.
```text
Clean this dataset: [file or pasted data], which contains [describe fields and known problems]. Work on a copy and keep the original untouched. First profile it: row count, missing values, inconsistent formats, and likely duplicates, then show me your proposed rules before changing anything — especially for merging near-duplicates, which needs my decision, not a guess. Standardise dates, names, and categories, flag rows you cannot resolve, and never invent missing values. Deliver the cleaned file plus a change log listing every rule applied and rows affected, so I can audit or undo. Treat personal data minimally: do not display full IDs, passwords, or secrets, and mask sensitive fields in previews.
```
**You get:** A cleaned copy, an audit-ready change log, and unresolved rows flagged. **Boundary:** Original preserved; merges and deletions need your approval first.

### 095. Personal CRM
**Outcome:** A light system for remembering people properly — context, last contact, and gentle follow-ups.
```text
Set up a personal CRM for my [professional/personal] relationships using only details I provide or that are in my connected contacts: [names, context, last interaction, follow-up dates]. Keep it minimal: who they are, how we met, topics that matter, and next step — no sensitive attributes, no scraped profiles, no dossiers. Never store or display passwords, full account numbers, government IDs, or other secrets; if I paste any, warn me and leave them out. Show me who I am overdue to contact and draft follow-up messages in my voice for my approval. Keep the list in a living document I control, and explain how to export or delete it. Do not message anyone automatically.
```
**You get:** A minimal relationship tracker with follow-up reminders and draft messages. **Boundary:** Only data you supply; secrets excluded and nothing sent without approval.

### 096. Files and downloads organizer
**Outcome:** A filing system you can actually maintain, applied to your messiest folder first as a pilot.
```text
Help me organise [folder, e.g. Downloads or Documents], which contains [rough contents and size]. Start read-only: inventory file types, ages, duplicates, and naming patterns, then propose a folder structure and naming rules based on how I actually search for things — ask me rather than assuming. Pilot the system on [one subfolder or 50 files] and show me a before/after list before touching the rest. Never delete, overwrite, or move anything outside the agreed scope without my explicit approval, and keep a log so every move can be undone. Flag large, duplicate, or sensitive files separately instead of acting on them. Finish with simple rules to keep it tidy.
```
**You get:** A proposed structure, a piloted tidy-up, and an undoable move log. **Boundary:** Read-only inventory first; no deletion or moves beyond the approved pilot.

### 097. Backup and account-security checklist
**Outcome:** A prioritised checklist that closes your biggest backup and account-security gaps first.
```text
Build me a backup and account-security checklist for [devices, cloud storage, key accounts]. Ask what I already have in place instead of assuming, and never ask me to paste passwords, recovery codes, or full account numbers — I will enter secrets only on the provider's own pages. Cover: tested backups with restore steps, unique passwords via a password manager, two-factor authentication, recovery options, device updates, and shared-account risks. Order items by risk reduced per effort, give exact steps and official source links for each, and mark what only I can do versus what you can verify. Keep it as a living checklist with review dates. Do not change settings, reset passwords, or contact providers on my behalf.
```
**You get:** A risk-ordered, living checklist with official steps and review dates. **Boundary:** Guidance only — secrets stay with you and no settings are changed for you.

### 098. Smart-home routine planner
**Outcome:** Routines that fit your actual day, tested one at a time before they run on their own.
```text
Plan smart-home routines for my [devices/platforms] around [wake time, work pattern, evenings, travel]. First inventory what I own and what each device can reliably do, asking about constraints like housemates, pets, and quiet hours instead of assuming. Propose routines for [morning, leaving home, bedtime, away mode] with triggers, actions, and manual overrides, favouring simple rules over clever ones. Pilot one routine at a time with me present, confirm it behaved as expected, and only then suggest automating it. Flag anything safety-related — locks, alarms, heating, cameras — for extra care and my explicit approval. Explain how to pause or disable every routine, and never change device settings without my go-ahead.
```
**You get:** A routine plan with triggers, overrides, and a one-at-a-time pilot order. **Boundary:** No device changes without approval; safety devices need explicit sign-off.

### 099. Recurring report generator
**Outcome:** The same report, produced on schedule from fresh data, with changes from last time highlighted.
```text
Generate a recurring [weekly/monthly] report on [topic, e.g. project status, spending, sales, training] from [data sources I connect or provide]. Agree the template with me first: sections, metrics, and what counts as a noteworthy change. Each run, pull fresh figures, verify totals against the source, show the period and data-as-of time, and compare with the previous report, highlighting deltas and anything missing or stale rather than estimating it. Keep past reports so trends are auditable, and note any definition changes that break comparability. Deliver it as [document/page] for my review; do not email, publish, or share it until I approve. Tell me how to pause, reschedule, or change the template.
```
**You get:** A scheduled, comparable report with deltas and data provenance. **Boundary:** Draft for your review each run; no distribution without approval.

### 100. Build your own Muse skill/workflow
**Outcome:** A reusable skill or workflow that captures how you like a recurring task done, so you stop re-explaining it.
```text
Help me turn this recurring task into a reusable Muse skill or workflow: [describe task, inputs, desired output, examples of good results]. First interview me on the steps, decision rules, quality checks, and approval boundaries — where Muse must stop and ask rather than act. Draft the skill with a clear trigger, required inputs, step-by-step method, output format, and verification step, keeping it portable: no hard-coded names, accounts, or secrets, using bracketed inputs instead. Test it on [one real example] and show me the result before saving anything permanent. Include how to edit, disable, or delete it, and version it so improvements are tracked. Do not publish or share it without my approval.
```
**You get:** A tested, portable skill draft with triggers, checks, and approval stops. **Boundary:** Nothing saved permanently or shared until you approve the tested version.
