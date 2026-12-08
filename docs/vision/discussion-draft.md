# miniti – Discussion Draft

> Status: **raw notes** from the first planning session (2026-12-08).
> Deliberately kept close to what was said; sorted, but not reworked.
> The fleshed-out version lives in [`vision.md`](./vision.md).

## Context

- miniti was started years ago (2019, restarted 2021) but never really got going.
- The current state of the repository does **not** reflect the vision. We start from the vision, not from the code.
- Plan: several planning sessions to pin down the core principles (what miniti is, its core strength, whom it serves). Rough and unsorted first, later move towards **arc42**.

## Name

- miniti = **mini**malistic **ti**cket system.

## Motivation

- Missing: a boiled-down ticket system that is *just* a ticket system.
- A way to note down things to do, flesh them out, do them, check them off.
- GitHub Issues was the best fit found so far, but:
  - it's embedded in a whole lot of other stuff,
  - it's not easily accessible for other people,
  - it's cumbersome.
- JIRA (used at work) is the opposite pole: hundreds of fields, ticket types, projects, releases, … Powerful, but the opposite of what miniti wants to achieve.

## What miniti is

- A ticket system / issue tracker. Nothing more.
- Lifecycle of a ticket: **note down → flesh out → do → check off**.
- Core principle: **SIMPLICITY**. Dead simple, straightforward.
- It should do that one thing well and not attempt anything else.

## What miniti is not

- **Not meant for software development.** (Explicitly emphasized.) Example use: a sorting box for crochet ideas.
- No super nested menus.
- No 300 extra features.
- No kanban boards.
- No wiki pages.
- No icons (e.g. JIRA-style priority icons).
- No complicated administration page where you check/uncheck 140 fields before you can start.

## UI / Feel

- Easy and swift to use.
- Clean, friendly, lean.
- "A simple, pleasingly usable ticket system."

## Users & Collaboration

- Should support collaboration: **small teams**.
- Users are **registered** (no anonymous use).
- Must also work for a single person ("if I use it alone, I never need assignees").

## Authentication

- Authentication overhead is a concern.
- Idea: provide only a **basic** auth system; invite enthusiastic people to plug and play their own auth systems.
- A **central place** (an API of some sort) receives the proof of identity and hands out a **JWT**. From then on only that JWT is used — nothing auth-provider specific anywhere else. Only that one place has to deal with the exchange.
- (Claude's remark: this is the token-exchange / auth-adapter pattern; a generic OIDC adapter could cover many providers at once. Not decided.)

## Hosting & Persistence

- A hosted service, runnable in a browser.
- Connected to a persistent system with some sort of database.
- Ticket systems hold long-living information, so it must be **reliable**.

## The Ticket

- Thought hard about what a ticket needs to be a "ticket": at its very core it's an **off-checkable bullet point**.
- Most minimal version: a **text (title)** and a **status**.
- Humans want to structure information, so one text is insufficient → **title + description**. That's the status quo everywhere and doesn't complicate things.
- Side mark: the description could be **deactivatable in the settings** for the "complete nude form".
- IDs and similar system things: yes, but they should feel **intuitive and/or invisible** to the user.
- Summary as stated: *a ticket is a status, a title, potentially a description, probably an ID, and a set of zero to n tagflags consisting of category and value.*

## Extras: the problem

- Typical ticket systems have tags, projects, assignees, due dates, customizable fields.
- Building those in feels cumbersome again and **forces people to work in a certain way**:
  - alone → never need assignees
  - crochet idea box → never need due dates
  - using it for exactly one thing → never need projects
  - buzzwords in titles → never need tags
- Want to be able to tweak the system **any time, easily**, at the start or later.

## Extras: the solution – "tagflags"

- Name undecided. "Tags" disliked, "flags" maybe, "tagflags" as working name. "Property" rejected (too general, a tainted coder word like "class" or "function").
- A tagflag has (at least) a **category** and a **value**.
- Projects → create a tagflag category `project`, predefine values, put them on tickets.
  - Tickets without a project tagflag are totally fine and can be moved around without issue.
- Assignees → the same: `assignee` category with predefined values.
- Due dates → more complicated: need a tagflag that holds dates and gives a date picker → **tagflags need data types**. Unsure whether that's fine or makes it complicated again.
  - (Claude's proposal: a tiny, closed set of types, default invisible: *choice* (default), *date*, maybe *person* (values = team members). Not decided.)

### Decisions on tagflags

1. **Multiple values per category on one ticket:** allowed by default; configurable per tagflag category (e.g. single-value).
2. **Free values:** yes, in addition to predefined values.
3. **Status is a tagflag** — the one mandatory tagflag, with configurable values. Loved: this is how statuses become customizable.
4. **Name:** open.

### Styling via tagflags

- No icons, but **light CSS styling** based on tagflags and/or tagflag values.
  - e.g. red border for `prio: high`
  - grey and half-transparent for `project: canceled`
- This is what "highly customizable" was meant to be: people tweak the look and how a certain state is expressed, to their own needs.
- Risk: complicates creation of tagflags → be careful. Believed to be solvable with clever UX design.

## Follow-up answers (same session)

### Spaces / finding tickets

- There is **one big pile** of tickets.
- **Quick filters** let you filter for a specific project, assignee or anything else that lives in tagflags.
- Most work will be done via quick filters.
- Mid term: a **text search** over titles and descriptions – but neatly integrated.
- Exactly **one screen**: tickets fade in and out depending on whether they match the search/filter. No search page or similar.

### Correction: screens and pages

- "One screen" was overstated. Separate pages **are** needed: admin, user management, a way to create tagflags.
- Not a fan of **overlay dialogs** for such things.
- But when *using* miniti: only gravitate **back and forth between the list of things and the details of a thing**.
- Side view vs. own page? Undecided:
  - side view: better for quick skimming, but bad on mobile/small screens and contradicts the lean, clean look a bit.
  - own page: cleaner, but way more clicks when going through a lot of tickets.
- Claude's recommendation: own page, and remove the click cost instead – previous/next through the filtered list, list keeps filters/scroll position, skimming happens in the list (rows show title + styled tagflags).
- → Accepted ("I like that").

### Comments

- Unsure. Comments are again something you only need in specific situations → reluctant.
- Claude's opinion: no comments for now; the description is the shared place to flesh things out. Adding comments later is easy, removing them is not. Two needs to cover instead: no silently lost edits when two people edit at once, and a quiet change history (who changed what, when).

### Hosting

- People **host it themselves**. It would be neat to find a way to make that easy.
- **One instance = one auth and one data layer.**
- No tenants to keep data apart – explicitly not wanted.
- (Consequence noted by Claude: one instance = one team = one pile; a person in two teams uses two instances.)

## Open points mentioned along the way

- Final name for tagflags.
- Data types for tagflags: how many, which.
- Questions raised by Claude, not yet answered:
  - ~~"One list or several?"~~ — answered: one pile, quick filters (see follow-up answers).
  - What exactly is the minimal status (two states open/done as default)?
