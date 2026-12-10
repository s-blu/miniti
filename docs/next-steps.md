# miniti – Next Steps

> Last updated: 2026-12-10, end of planning session 2.
> Start here when picking the work back up.

## Where we are

- Session 1 (2026-12-08) produced the vision, with raw notes in [`vision/discussion-draft.md`](./vision/discussion-draft.md).
- Session 2 (2026-12-10) finished it: [`vision/vision.md`](./vision/vision.md) is now **v1.0**, and the core terms are in [`glossary.md`](./glossary.md).
- Nothing about code or tech stack has been decided for the revival yet. The existing code (Angular scaffold, 2021) predates the vision and is **not** a constraint.

### Decided in session 2

Details and reasoning are in the vision (marked "decided in session 2"); definitions are in the glossary.

- **Stamps** (was "tagflags"): a stamp prints a **value** onto a ticket; one stamp with its value on one ticket is an **imprint**; the UI says "stamped with". "Category" is gone – the stamp *is* the category. (vision §6.2)
- **Kinds:** text (default) / date / person. No number kind – numeric filtering is a job for the quick filters. Test for new kinds: a kind helps people *enter* values, not machines filter them. (§6.2)
- **One value list per stamp;** values typed on a ticket join the list. Stamps are **open** (new values allowed while stamping) or **fixed**. *(proposal)* tidy-up tools: suggestions, rename, merge, retire. (§6.2)
- **Person stamps:** all members or a selected set; optional `everybody`; no `nobody` (a missing imprint means unassigned); former members stay with a hint. (§6.2)
- **Overview** (was "list" / "pile") and **ticket page** are the two places of daily use. (§6.5)
- **No comments** for now. (§6.6)
- **Change history** recorded from the very first version; **no silently lost edits**. (§6.6)
- **Roles:** member and admin; several admins possible; members may configure stamps by default, admins can switch it off (to be revisited). (§7.1)

### Conventions agreed in session 2

- **Naming principle:** prefer terms people already know. The ticket-and-stamp image only where it fits naturally (objects you work with); places and screens get plain names. See the top of [`glossary.md`](./glossary.md).
- New or changed terms go into the glossary, including what to *avoid* saying.
- Decisions are marked in place ("decided in session N, date"); open points stay *(proposal)* or go to vision §9. Further decisions raise the vision's minor version (v1.1, …).
- The vision says *what*; implementation ideas (*how*) are collected under "Tech stack decision" below and become ADRs later.

## Goal for the documentation

Write things down so that **agents (and humans) can work with them well**: small, focused, linkable files with stable names, clear status (decided / proposal / open), and one entry point that tells an agent where to look.

Proposed structure (to be confirmed in step 3):

```
CLAUDE.md / AGENTS.md     entry point for agents: what miniti is, where the docs are, rules of work
docs/
  next-steps.md           this file
  vision/                 vision + raw session notes
  personas/               proto personas, one file each
  architecture/           arc42 "lite": only the chapters we actually need
  adr/                    architecture decision records, one file per decision, numbered
  glossary.md             terms – exists since session 2
```

## Next session – agenda

Step 1 (finish the vision) was completed in session 2. Continue with step 2.

### 2. Triage the old GitHub issues

Go through all 31 issues against vision v1.0 and decide per issue: **keep** (to be carried over into the fresh start) or **discard**. First sorting, updated with the session 2 decisions:

- fits as-is: #8 list (→ overview), #9 ticket as separate page, #16 edit ticket, #17 user accounts, #15 filter (→ quick filters)
- becomes a stamp: #13 states (→ status stamp), #14 tags (→ open text stamp), #18 assignees (→ person stamp), #23 projects, #20 priority with visual effect (→ stamp + styling; styling still open, vision §9)
- decided in session 2: #24 change history (→ **keep**, vision §6.6), #22 comments (→ **discard**, no comments for now)
- still open in vision: #21 archive (→ §9 "ticket end of life"), #19 linking tickets
- **contradicts the vision**: #12 "plan and document code changes" (miniti is not for software development)
- outdated (old process/stack): #10, #11, #25, #27, #28, #31
- closed decisions (#1–#7, #26, #30): reference only, see table below. Worth keeping: mascot TinyTi, PR rule.

Old decisions from 2019–2021, for reference only (not binding):

| Topic | Old decision | Issue |
|---|---|---|
| Frontend | Angular | #1 |
| UI library | PrimeNG | #5 |
| Backend | Node.js + GraphQL (Apollo Server v2) | #3 |
| Database | CouchDB (NoSQL) | #4 |
| Testing | Jest + Cypress (replaced Karma/Jasmine/Protractor) | #2 |
| Style guide | Angular style guide + codelyzer/tslint | #30 |
| Dev principles | mobile first, TDD | #6 |
| PR rule | always branch + PR from `development` | #26 |
| Mascot | snow rabbit "TinyTi" 🐇 | #7 |

### 3. Proto personas, then documentation setup

Done together, **personas first**: they are content (who is miniti for?), while the doc setup is structure. With personas in hand, the docs have something real to hold, and arc42's first chapter (goals & stakeholders) is half written.

**3a. Proto personas**

- Define 2–4 proto personas (assumption-based personas, validated later) covering the target users from `vision.md` §3, e.g. the solo organiser, the small-team member, the admin who hosts miniti.
- Each persona: name, context, goals, frustrations, what miniti must do for them, what would scare them away.
- Use them to challenge the vision once more, and later every feature ("would X need this?").

**3b. Documentation setup (arc42 lite + ADRs)**

- **Start with a short explanation of arc42** (requested – the user wants the rundown again at this point).
- Create the structure above, incl. the agent entry point. The glossary already exists; link it from the entry point.
- Pick the arc42 chapters worth having (suggestion: 1 goals & quality goals, 2 constraints, 3 context, 5 building blocks, 8 cross-cutting concepts, 9 decisions → ADRs, 10 quality requirements, 12 glossary → `glossary.md`).
- Agree on an ADR template (e.g. Michael Nygard's or MADR).

### 4. GitHub: fresh start

- Apply the triage from step 2: close discarded issues, rewrite kept ones against the vision (or re-create them cleanly).
- Update the README to the new vision.
- Review `.github/` (Node CI workflow from 2019), issue templates, labels.

## Later

### Remaining vision questions (vision §9)

Not blocking; settle when they come up: styling, quick filters (combining, sorting, remembering; plus the "not stamped" must and numeric comparisons), stamp configuration by members (revisit), easy hosting, description format, ticket end of life, data ownership, notifications.

### Tech stack decision

Re-decide the stack against the new requirements – self-hosted and **easy to host**, reliable persistent storage, pluggable auth via a single token-exchange point, browser UI, mobile friendly. Each decision becomes an ADR. The old decisions (table above) are input, not constraints.

Input already collected:

- **Change history (idea from session 2):** a data table holding the current state, and a changes table that records every field change (title, description, imprints, deletion, …) with who and when – an append-only change log. "Last updated" is read from the youngest change; a history view can be built later. Details noted so far: bulk changes on a stamp (rename/merge of values) are one change on the stamp, not one per ticket; the description is stored as full text per change rather than as a diff.

### Dogfooding: plan miniti with miniti ASAP

- Define the **smallest miniti that can hold its own planning**: overview, ticket page, title/description/status – probably before stamps are complete.
- As soon as it runs, move planning there. The repo keeps copies of all decisions and docs (the docs stay the source of truth for agents).
- Until then, track work in GitHub issues or this file.
