# Coding and Open Source

For developers building, maintaining, or publishing software — solo tools through active open-source projects. Point Muse at a repo or paste the relevant code, expect evidence from real files and test runs, and keep every commit, push, merge, and release behind your explicit approval.

### 031. Novel tool gap check
**Outcome:** Test whether a tool idea already exists before you invest in building it.
```text
I have an idea for a developer tool: [describe the problem, target user, and what it would do]. Before I build anything, check what already exists: search package registries, GitHub, and the web for tools solving this problem, including adjacent ones that solve part of it. For the nearest alternatives, report what each does, its maintenance status, licence, and where it falls short of my idea, with links as evidence. Be honest that non-existence cannot be proven — distinguish "nothing found" from "nothing exists." Then give a verdict: build, contribute upstream, or drop it, with the smallest useful first version if building makes sense. Do not create a repo or write code until I confirm the direction.
```
**You get:** A market check with nearest alternatives and a build verdict. **Boundary:** Research only; no repo creation or code until you confirm alignment.

### 032. Repo health audit
**Outcome:** Get an evidence-based picture of a repository's health and top risks.
```text
Audit the health of this repository: [repo URL or local path]. Check the README and setup instructions by following them as a new user would, the test suite and whether it passes, CI status, open issues and pull requests by age, dependency freshness, licence, and recent commit activity. Run the tests rather than assuming they pass, and report actual results with command output summarised. Rank findings by impact — broken setup, failing tests, security-relevant dependencies, stale docs — and separate confirmed problems from suspicions. Suggest the [five] highest-value fixes in order. This is read-only: do not commit, push, open issues, or change settings; give me the report and let me choose what to act on.
```
**You get:** A ranked health report grounded in test runs and repo evidence. **Boundary:** Read-only audit; no commits, issues, or setting changes without explicit approval.

### 033. Issue triage and reproduction
**Outcome:** Sort incoming issues by severity and reproduce bugs before anyone fixes them.
```text
Triage the open issues in [repo] from the last [30 days], or start from this issue: [paste or link]. For each, classify it as bug, feature request, question, or duplicate (linking the original), and rate severity by user impact with a one-line justification. For reported bugs, attempt reproduction in a clean checkout using the reporter's steps and environment details; record exact commands, versions, and observed versus expected behaviour. If you cannot reproduce it, say what you tried and what extra information is needed — never claim a bug is confirmed or fixed without evidence. Draft labels, a triage summary, and reply text for reporters, but do not post comments, close issues, or apply labels until I approve them.
```
**You get:** A classified issue list with reproduction evidence and draft replies. **Boundary:** No comments, closures, or label changes without explicit approval.

### 034. Pull-request review assistant
**Outcome:** Review a pull request thoroughly, with findings tied to specific lines.
```text
Review this pull request: [link or diff], which aims to [stated purpose]. Read the full diff plus the surrounding code it touches, not just the changed lines. Check correctness against the stated purpose, edge cases, error handling, test coverage for the new behaviour, and any security or performance concerns. Run the relevant tests if you can and report real results. Organise findings as blocking, should-fix, and nitpicks, each citing the file and line and explaining the concrete failure it could cause. Acknowledge what the change does well. If intent is unclear, ask me or flag it as a question for the author instead of assuming. Draft the review for my approval; do not post comments, approve, request changes, or merge anything yourself.
```
**You get:** A structured draft review with line-level findings. **Boundary:** Draft only; no posting, approving, or merging without explicit approval.

### 035. Test failure detective
**Outcome:** Find why tests are failing, with a root cause proven rather than guessed.
```text
These tests are failing: [paste failure output, or point to the repo and test command]. Reproduce the failure first and confirm it is consistent, then narrow it down: check whether it fails on the previous commit, whether it is order-dependent or flaky by running it in isolation and repeatedly, and what changed recently in the code under test. Form a hypothesis, test it with the smallest possible experiment, and show me the evidence for the root cause — not just a plausible story. Then propose the minimal fix, or a test fix if the test is wrong, explaining which and why. Do not commit or push anything; show me the diff and the passing test output first. Never report tests as passing that you did not actually run.
```
**You get:** A proven root cause, minimal proposed fix, and real test output. **Boundary:** No commits or pushes; fix reviewed by you before it lands.

### 036. Dependency upgrade planner
**Outcome:** Plan dependency upgrades by risk instead of discovering breakage mid-upgrade.
```text
Plan dependency upgrades for [repo / manifest file]. List current versions, the latest available, and how far behind each dependency is, checking release notes and changelogs for breaking changes between my version and the target. Group upgrades into safe patches, minor updates needing a test run, and major upgrades needing code changes, and flag anything with known security advisories, using only advisory data you can cite. Sequence the work so risky upgrades land separately from safe ones, with the test command to run after each step and a rollback note. Ask me which group to start with. Do not modify manifests, lockfiles, or code, and do not install anything, until I approve the plan; any secrets needed for private registries stay in environment variables and are never printed.
```
**You get:** A risk-grouped, sequenced upgrade plan with cited breaking changes. **Boundary:** Plan first; no installs or manifest changes without explicit approval, and secrets stay env-only.

### 037. Docs from a codebase
**Outcome:** Generate accurate documentation that matches what the code actually does.
```text
Write documentation for [repo or module], aimed at [new users / contributors / API consumers]. Read the actual code, entry points, configuration, and existing tests before writing — document behaviour you have verified in the source, and run examples or commands where possible to confirm they work as written. Cover: what it does, installation, a minimal working example, configuration options with defaults taken from the code, and common failure modes. Where code and existing docs disagree, flag the discrepancy and ask me which is intended rather than silently picking one. Mark anything you could not verify as untested. Draft the docs as files for my review; do not commit, push, or publish them to a docs site until I approve.
```
**You get:** Draft docs verified against source, with discrepancies flagged. **Boundary:** No committing or publishing without explicit approval.

### 038. Release notes and changelog
**Outcome:** Produce release notes users can trust, traced to real merged changes.
```text
Draft release notes for [project] version [x.y.z], covering changes since [previous tag/date]. Base them on merged pull requests, commits, and closed issues in that range — link or reference each item so I can trace it, and group them as features, fixes, breaking changes, and deprecations. Rewrite commit-speak into user-facing language: what changed for the user, and what action they need to take for breaking changes. Include only test or compatibility claims that are actually evidenced in CI or the repo; never invent metrics or guarantees. Flag anything ambiguous, such as a change with no linked issue, and ask me rather than guessing its intent. Show me the draft; do not tag, publish a release, or post announcements until I approve the final text.
```
**You get:** Traceable, user-facing release notes ready for review. **Boundary:** No tagging, releasing, or announcing without explicit approval.

### 039. API integration scout
**Outcome:** Evaluate an API for integration before committing to build on it.
```text
Evaluate integrating [API/service] into [my project] to achieve [goal]. Read the official documentation and check: authentication method, rate limits and pricing tiers, SDK or client library quality and maintenance, data model fit for my use case, webhook or polling options, and any terms that restrict my intended use. Where possible, verify claims against the docs directly and cite the pages; distinguish documented behaviour from blog posts or assumptions. Prototype the smallest possible call in a throwaway script if I provide credentials via environment variables — never hard-code, print, or commit secrets, and never use production data for the test. Report fit, risks, estimated effort, and a recommended integration approach. Do not sign up for accounts, accept terms, or spend money on my behalf.
```
**You get:** An evidence-based integration assessment with risks and effort. **Boundary:** No sign-ups, spending, or secret exposure; credentials env-only and never printed.

### 040. GitHub profile/project showcase
**Outcome:** Present your work on GitHub professionally, with proof over decoration.
```text
Improve how my work is presented on GitHub: [profile URL and repos to feature]. First review what is there now — profile README, pinned repos, descriptions, topics, and each featured repo's README — and benchmark against strong developer profiles, noting what makes them effective. Then propose a restrained, professional direction: a short positioning line based only on work I have actually shipped, which repos to pin and why, and description and topic fixes per repo. Use only real facts — actual projects, test counts, and outcomes you can verify in the repos; never invent stars, users, or metrics. Show me draft text and layout options to choose from before changing anything. Do not edit my profile, pin repos, or push changes until I approve the exact version.
```
**You get:** A benchmarked showcase plan with draft copy and options. **Boundary:** No profile edits or pushes without explicit approval of the exact version.
