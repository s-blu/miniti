# miniti – Next Steps

> Last updated: 2026-12-08, end of planning session 1.
> Start here when picking the work back up.

## Where we are

- Session 1 produced the vision: [`vision/vision.md`](./vision/vision.md) (v0.2), with raw notes in [`vision/discussion-draft.md`](./vision/discussion-draft.md).
- Nothing about code or tech stack has been decided for the revival yet. The existing code (Angular scaffold, 2021) predates the vision and is **not** a constraint.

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
  glossary.md             terms (ticket, stamp, status, instance, …) – important so agents use words consistently
```

## Next session – agreed agenda

### 1. Finish the vision

Settle the remaining proposals/open questions in `vision.md` §9 that block later work:

- Comments: confirm "no comments for now".
- ~~Name for tagflags~~ → **stamp** (decided 2026-12-10).
- ~~Stamp kinds~~ → **text / date / person**, no number kind; open/fixed stamps; person options (decided 2026-12-10, see vision §6.2).
- Roles: everyone equal, or admins?
- Then: remove "draft", bump `vision.md` to v1.0.

### 2. Triage the old GitHub issues

Go through all 31 issues against the vision and decide per issue: **keep** (to be carried over into the fresh start) or **discard**. A first sorting:

- fits as-is: #8 list, #9 ticket as separate page, #16 edit ticket, #17 user accounts, #15 filter (→ quick filters)
- becomes a stamp: #13 states, #14 tags, #18 assignees, #23 projects, #20 priority with visual effect (→ styling)
- matches proposals: #24 change history, #22 comments (→ proposal: no)
- still open in vision: #21 archive, #19 linking tickets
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

- Define 2–4 proto personas (assumption-based personas, validated later) covering the target users from `vision.md` §3, e.g. the solo organiser, the small-team member, the instance admin who hosts miniti.
- Each persona: name, context, goals, frustrations, what miniti must do for them, what would scare them away.
- Use them to challenge the vision once more, and later every feature ("would X need this?").

**3b. Documentation setup (arc42 lite + ADRs)**

- **Start with a short explanation of arc42** (requested – the user wants the rundown again at this point).
- Create the structure above, incl. the agent entry point and the glossary.
- Pick the arc42 chapters worth having (suggestion: 1 goals & quality goals, 2 constraints, 3 context, 5 building blocks, 8 cross-cutting concepts, 9 decisions → ADRs, 10 quality requirements, 12 glossary).
- Agree on an ADR template (e.g. Michael Nygard's or MADR).

### 4. GitHub: fresh start

- Apply the triage from step 2: close discarded issues, rewrite kept ones against the vision (or re-create them cleanly).
- Update the README to the new vision.
- Review `.github/` (Node CI workflow from 2019), issue templates, labels.

## Later

### Tech stack decision

Re-decide the stack against the new requirements – self-hosted and **easy to host**, reliable persistent storage, pluggable auth via a single token-exchange point, browser UI, mobile friendly. Each decision becomes an ADR. The old decisions (table above) are input, not constraints.

### Dogfooding: plan miniti with miniti ASAP

- Define the **smallest miniti that can hold its own planning**: overview, ticket page, title/description/status – probably before stamps are complete.
- As soon as it runs, move planning there. The repo keeps copies of all decisions and docs (the docs stay the source of truth for agents).
- Until then, track work in GitHub issues or this file.
