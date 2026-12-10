# miniti – Vision

> Status: **v1.0** (2026-12-10). v0.x came from planning session 1 (2026-12-08); session 2 named the core terms (stamps, overview) and settled kinds, comments, change history and roles.
> Source notes: [`discussion-draft.md`](./discussion-draft.md) (session 1). Session 2 decisions are marked "decided in session 2" in place.
> Later decisions raise the minor version (v1.1, v1.2, …). Remaining questions are in §9; they are details within the vision, not its direction.
> Items marked *(proposal)* were derived or suggested during writing and are not yet confirmed.
> Intended to feed into an arc42 documentation later (mainly chapters 1 "Introduction and Goals" and 2 "Constraints").

---

## 1. In one sentence

**miniti is a minimalistic ticket system: a calm, friendly place where people – alone or in small teams – write things down, flesh them out, do them and check them off. Nothing more.**

The name says it: **mini**malistic **ti**cket system.

## 2. Why miniti exists

Keeping track of "things to do" is a universal need, but the tools for it fall into two camps:

- **Heavyweight trackers** (e.g. JIRA) offer hundreds of fields, ticket types, projects, releases and workflows. They are powerful, but they demand that you learn and adopt *their* way of working before you can note down a single thing.
- **Embedded trackers** (e.g. GitHub Issues) come close to "just tickets", but they live inside a larger platform built for something else (software development). They are cumbersome and hard to access for people outside that world.

What is missing is a ticket system that is **only** a ticket system – boiled down to its essence, pleasant to use, and open to anyone.

## 3. Who it is for

- **Small teams** who want to collaborate on a shared set of tickets – a household, a club, a hobby group, a small organisation, friends planning something.
- **Individuals** who want a single tidy place for their own things.
- Explicitly **not tailored to software developers.** miniti is general-purpose: a sorting box for crochet ideas is as valid a use case as tracking chores or organising an event.

Users are **registered**: everyone working with miniti has an account. Anonymous reporting is not a goal.

**One instance serves one team.** A team shares one set of tickets. Someone who is part of several teams (say, a household and a club) uses several miniti instances.

## 4. Guiding principles

1. **Simplicity above all.** miniti does one thing – tickets – and does it well. Every addition must justify itself against that core. When in doubt, leave it out.
2. **A tiny core, one mechanism for everything else.** Instead of many built-in features (projects, assignees, tags, priorities, due dates …), miniti offers **one** flexible mechanism – **stamps** – from which users build exactly what they need.
3. **Nothing beyond the core is mandatory.** miniti must not force a way of working on anyone. A ticket without a project, assignee or due date is a perfectly fine ticket.
4. **Configure anytime, lightly.** There is no big setup step and no admin page full of switches. You start immediately and adapt miniti whenever a need comes up – at the start or a year later.
5. **The machinery stays invisible.** IDs, timestamps, authentication plumbing: they exist, but users don't have to think about them. Where they surface (e.g. referring to a ticket), it should feel natural.
6. **Friendly, swift, clean.** The UI is lean, fast to operate and pleasant to look at. No deeply nested menus.
7. **Reliable for the long run.** Tickets hold long-living information. Data must be stored durably and safely.

*(proposal)* A quick test for new feature ideas:
- *Can it be expressed with stamps?* Then it is probably not a feature, but a configuration.
- *Would a newcomer have to understand it before creating their first ticket?* Then it is too much.

## 5. What miniti is not (non-goals)

- No kanban boards.
- No wiki pages.
- No software-development tooling (sprints, releases, code integration, …).
- No ticket types and no large set of built-in fields.
- No icons as a means of expression (styling is done through light visual cues instead, see 6.4).
- No complicated administration or upfront configuration.
- No anonymous/public ticket submission.
- No boards, alternative views or separate search pages – daily work is just the overview and the ticket (see 6.5).
- No multi-tenancy: one instance never holds several teams' data side by side.
- No comments – at least for now (see 6.6).

## 6. Core concepts

### 6.1 The ticket

At its very core, a ticket is **a bullet point that can be checked off**. From that starting point, miniti adds only what is needed for humans to structure information:

| Part | Required | Notes |
|---|---|---|
| **Title** | yes | What this is about. |
| **Description** | optional | Space to flesh the ticket out. Can be deactivated entirely in the settings for the bare form. |
| **Status** | yes | Itself a stamp (see 6.3). |
| **Stamps** | 0..n | Everything else. |
| **System fields** | automatic | ID, creation/modification info etc. Invisible or intuitive to the user. |

### 6.2 Stamps

> Decided in session 2 (2026-12-10): the mechanism is called **stamps**. The working name was "tagflag". "Tags" was rejected because the word already has a fixed meaning: a free-form `#this`, a single keyword, not a pair of "what kind of information" and "which value". "Property" was rejected as too general and a tainted coder word. Also on the shortlist: "flags", "marks", "labels" and "facets".

A stamp attaches a piece of structured information to a ticket. Think of a desk with a few rubber stamps: the *project* stamp, the *due date* stamp, the *status* stamp. Each one prints a **value** onto a ticket: the ticket is stamped `project: Garden`, `assignee: Sam`, `prio: high`.

Terms (decided; canonical definitions in the [glossary](../glossary.md)):

| Term | Meaning | Example |
|---|---|---|
| **stamp** | A configured kind of information. Has a name, values, a kind and optionally a style. | the `project` stamp, the `due` stamp |
| **value** | What a stamp prints onto a ticket. | `Garden`, `2027-03-01`, `done` |
| **kind** | What sort of values a stamp holds (see below). | a *date* stamp, a *person* stamp |
| **imprint** | One stamp with its value on one ticket. Used in docs and code; the UI says "stamped with". | `project: Garden` on ticket 42 |

With this single mechanism, users build the extras they need – and only those:

| Wanted feature | Built as |
|---|---|
| Projects | a `project` stamp with values like `Garden`, `Kitchen` |
| Assignees | an `assignee` stamp with team members as values |
| Tags / keywords | e.g. an open `topic` stamp – anyone can add values |
| Priority | a `prio` stamp with `low`, `medium`, `high` |
| Due dates | a `due` stamp of kind *date* |
| Statuses | the built-in `status` stamp (see 6.3) |

Properties of stamps (decided):

- **One list of values per stamp.** There is no difference between values set up in advance and values typed in later: a new value entered on a ticket is simply added to the stamp's list.
- **Open or fixed:** an *open* stamp lets anyone add new values while stamping (e.g. `project`, `topic`); a *fixed* stamp only accepts values already in its list (e.g. `prio`). Like a real rubber stamp with a fixed set of faces versus one you set the letters in yourself – except that miniti keeps every face that was ever set, in the stamp's list. In the UI this is a single switch, e.g. *"Allow new values while stamping"*.
- **Values stay manageable.** Free-form tags tend to get messy when several people maintain them, each a bit differently. Because every value lives in the stamp's list, the stamp's configuration page is the place to tidy up. *(proposal)* Tools for that:
  - **suggestions while typing**, ignoring upper/lower case (typing `garden` offers `Garden`)
  - **rename** a value – every imprint follows
  - **merge** values (`Gardening` into `Garden`) – every imprint follows
  - **retire** a value – no longer suggested, but kept on existing tickets
- **Multiple imprints** of the same stamp on one ticket are allowed by default; a stamp can be configured to allow only one value per ticket.
- **Optional:** a ticket may carry any number of imprints, including none. Moving a ticket between "projects" is just changing a value.

Kinds (decided in session 2, 2026-12-10):

- Some stamps need more than text – a due date needs a date picker. So every stamp has a **kind**.
- The set of kinds is **tiny** and cannot be extended by users, and the default is invisible: creating a stamp means "give it a name and some values"; picking another kind is a single optional choice.
  - **text** (default) – a *text stamp*: values are short texts, open or fixed (see above)
  - **date** – a *date stamp*: values are picked with a date picker
  - **person** – a *person stamp*: values are people of the team
- **Test for new kinds:** a kind exists to help people **enter** values (a date picker, a list of team members), not to help machines filter them. People only need text; filtering works on the values (see quick filters, §9).
- **No number kind.** A text stamp already accepts `4`. A number kind would only add input validation, and it would lock a stamp in: as soon as someone needs `none` or `varies`, the stamp would have to be rebuilt. Numeric filtering is handled by the quick filters instead.

Person stamps:

- **Who can be picked:** all team members (default, kept in sync automatically) or a selected set of people.
- **`everybody`** can be switched on as an extra value. It means the whole team, including people who join later.
- **No `nobody` value.** A ticket without an imprint of the stamp already means "unassigned"; quick filters can find it (see §9).
- **Former members** stay on existing imprints, marked with a hint, e.g. `Sam (former member)`, so the history stays correct.

### 6.3 Status is a stamp

Status is not a special feature but **the one mandatory stamp**. Every ticket has exactly one status value.

- The values are configurable, which makes custom workflows possible without any workflow engine.
- *(proposal)* Default values: `open` and `done` – the checkbox in its purest form.
- Status can be styled like any other stamp (e.g. `done` tickets greyed out).

### 6.4 Styling through stamps

This is what "highly customizable" means for miniti: not more features, but **control over how things look**.

- Users can attach **light visual styling** to a stamp or to a specific value, e.g.:
  - a red border for `prio: high`
  - grey and half-transparent for `project: canceled`
- This replaces icons and colour-coded built-in fields.
- Risk: it can make creating stamps complicated. Styling must therefore be optional and approachable – *(proposal)* e.g. a small set of ready-made styles to pick from, rather than raw CSS by default.

### 6.5 The overview and the ticket

All tickets of a team live **in one place**. There are no separate spaces, boards or views; structure comes from stamps, not from containers.

**Using miniti** means moving back and forth between exactly two places:

1. **The overview** – all tickets of the team, at a glance.
2. **The ticket** – the details of one ticket.

On the overview:

- **Quick filters** narrow the overview down to a project, an assignee, a status – anything that lives in stamps. They are the main way of working with tickets.
- *(mid term)* A **text search** over titles and descriptions sits right next to the quick filters.
- Filtering and searching never take you elsewhere: tickets **fade in and out** of the overview depending on whether they match. There is no search page.

The ticket is **its own page** (not a side view): it works the same on phones and large screens, keeps the look clean, and gives every ticket a shareable link. The extra clicks are taken away instead:

- **Previous / next** on the ticket page steps through the *currently filtered* overview (keyboard shortcuts on desktop, swipe on mobile).
- **The overview keeps its state**: going back restores filters, search and scroll position. You never lose your place.
- **Skimming happens in the overview**: rows show title and (styled) stamps, so a ticket only needs to be opened to read or edit it.

**Configuring miniti** happens on its own pages, outside the daily flow:

- administration of the instance
- user management
- creating and editing stamps (incl. values, kind, styling)

These are proper pages, **not overlay dialogs**. They are there when needed and out of the way otherwise.

### 6.6 Fleshing out together

- The **description is the shared place** where a ticket is fleshed out; any team member can improve it.
- **No comments**, at least for now (decided in session 2, 2026-12-10). Reasons:
  - People using miniti on their own don't need comments at all.
  - Commenting is a rather specific way of collaborating. Many teams never comment and instead add blocks to the description.
  - Comments pull in threads, mentions, notifications and moderation. Adding them later is easy, removing them is not.
- What is needed instead, in the spirit of reliability:
  - **Change history** (decided in session 2, 2026-12-10): every change is recorded **from the very first version** – title, description, imprints, status, deletion, and changes to stamps themselves (e.g. renaming or merging values, recorded once on the stamp, not once per ticket). Recorded: who changed what, and when. "Last updated" is derived from it. A history view, "who wrote this?" and undo can be built on top later; the data is already there.
  - **No silently lost edits** (decided in session 2, 2026-12-10): when two people edit the same ticket at once, miniti never silently overwrites the other person's change. How exactly is decided later; *(proposal)* the simplest way: notice it on save ("Sam changed this ticket in the meantime") and show both versions. The change history provides what is needed to detect it.

## 7. Collaboration and authentication

- miniti supports **small teams** of registered users working on shared tickets.
- Each instance uses **one authentication system**.
- miniti ships with **one basic, built-in authentication**.
- Other authentication systems can be **plugged in**, ideally contributed by the community.
- There is exactly **one place** where external authentication happens: it accepts the external proof of identity and exchanges it for a **miniti token (JWT)**. Everything else in the system only knows this token and never deals with provider-specific details.
- *(proposal)* A generic OIDC adapter could cover many providers (Keycloak, Google, GitHub, …) at once.

### 7.1 Roles

Decided in session 2 (2026-12-10): **two roles, nothing more.**

| | Member | Admin |
|---|---|---|
| Create, edit and stamp tickets | ✓ | ✓ |
| Configure stamps (create, rename, merge, open/fixed, …) | ✓ by default – see below | ✓ |
| Manage users (invite, remove, promote to admin) | | ✓ |
| Instance settings (authentication system, description on/off, …) | | ✓ |

- The person who sets up the instance is its first admin. Admins can **promote other users to admin**, so an instance can have two or three of them. *(proposal)* An instance always keeps at least one admin.
- **Stamp configuration for members:** admins decide whether members may configure stamps. It is **on by default**, because that fits "configure anytime, lightly"; the change history makes mistakes visible and fixable. *To be discussed again later* (see §9).
- Someone using miniti alone is both admin and member and never notices the difference.

## 8. Platform and reliability

- miniti is **self-hosted**: people run their own instance and use it in the **browser**.
- Hosting should be **easy** – setting up an instance must not be a project of its own.
- **One instance = one team = one authentication system = one data layer.** No tenants.
- Data is stored in a **persistent database**.
- Because tickets are long-living information, **reliability and durability** are core requirements, not nice-to-haves.

## 9. Open questions

To be answered in upcoming sessions:

- **Styling** – who defines it (team-wide vs. personal), and how much freedom (presets vs. CSS)?
- **Quick filters** – how are they combined (e.g. `project: Garden` *and* `status: open`)? Sorting? Can filters be remembered?
  - Must: filter for tickets **without** an imprint of a stamp ("no assignee"), for every stamp.
  - *(proposal)* Numeric comparisons (`cooking time < 60`) on values that look like numbers; other values (`none`, `varies`) simply don't match. Offered only when a stamp has such values. Start strict (plain numbers only), then see what people type (`1,5`, `60 min`, …).
  - *(proposal)* Sorting: numbers as numbers, text alphabetically.
- **Stamp configuration by members** – on by default, admins can switch it off (7.1). Revisit: is that the right default, and is the switch needed at all?
- **Easy hosting** – what does "easy" mean concretely (single container, single binary, …)?
- **Description format** – plain text or lightweight formatting (e.g. Markdown)?
- **Ticket end of life** – are done tickets archived, deleted, or simply kept with their status?
- **Data ownership** – export/import, so long-living information is never locked in.
- **Notifications** – needed at all, and if so, how minimal?
