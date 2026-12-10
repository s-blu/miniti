# miniti – Glossary

> The place to look up miniti's own words. Use these terms consistently in docs, code, UI and conversations.
> **Status:** *decided* = agreed, use it. *proposal* = suggested, not yet confirmed. *working name* = placeholder until decided.
> Details and reasoning live in [`vision/vision.md`](./vision/vision.md); this file only defines.
>
> **Naming principle:** prefer terms people already know. miniti must stay simple and intuitive, and unfamiliar words make it harder. The ticket-and-stamp image is used only where it fits naturally (the objects you work with: ticket, stamp, imprint); places and screens get plain names (overview, ticket page). Don't stretch the image further.

## Tickets

| Term | Status | Meaning | Avoid |
|---|---|---|---|
| **ticket** | decided | The core unit: at heart, a bullet point that can be checked off. Has a title, an optional description, a status and any number of imprints. | issue, task, item, card |
| **title** | decided | Required, one line: what the ticket is about. | summary, subject |
| **description** | decided | Optional space to flesh a ticket out; the shared place any team member can improve. Can be switched off in the settings. | body, text |
| **status** | decided | The one mandatory stamp. Every ticket has exactly one status value. *(proposal)* default values `open` and `done`. | state, workflow |
| **system fields** | decided | ID, creation and modification info etc. Exist, but stay invisible or feel natural to the user. | metadata |

## Stamps

A desk with a few rubber stamps: the *project* stamp, the *due date* stamp, the *status* stamp. Each prints a value onto a ticket.

| Term | Status | Meaning | Avoid |
|---|---|---|---|
| **stamp** | decided | A configured kind of information that can be put on tickets. Has a name, values, a kind and optionally a style. Example: the `project` stamp. | tagflag (old working name), tag, flag, label, category, field, property, attribute |
| **value** | decided | What a stamp prints onto a ticket. Each stamp has one list of values; a value typed in on a ticket is added to that list. Example: `Garden`. | option, entry |
| **open / fixed** | decided | An *open* stamp lets anyone add new values while stamping; a *fixed* stamp only accepts values already in its list. | closed, free / predefined, locked |
| **kind** | decided | What sort of values a stamp holds: **text** (default), **date** or **person**. Spoken of as a *text stamp*, *date stamp*, *person stamp*. | type, data type, choice, select, number |
| **imprint** | decided | One stamp with its value on one ticket, e.g. `project: Garden` on ticket 42. Used in docs and code; the UI says "stamped with". | tagging, assignment |
| **stamped with** | decided (for now) | UI wording for a ticket's imprints: "stamped with `project: Garden`". To be revisited once people use it. | tagged with |
| **style** | proposal | Light visual styling attached to a stamp or to a single value, e.g. a red border for `prio: high`. | theme, icon, colour code |

## Working with miniti

| Term | Status | Meaning | Avoid |
|---|---|---|---|
| **overview** | decided | The main page: all tickets of the team, at a glance, shown as rows. One of the two places of daily use. There are no spaces, boards or containers – structure comes from stamps. | list (fine in prose), pile, stack, desk, backlog, board, dashboard |
| **ticket page** | decided | The page with the details of one ticket. Its own page, not a side view; the other place of daily use. | detail view, side panel, modal |
| **quick filter** | decided | Narrows the overview by stamp values (e.g. `project: Garden`). Tickets fade in and out; there is no search page. | search page, query, saved view |
| **text search** | decided (mid term) | Search over titles and descriptions, next to the quick filters. | |
| **configuration pages** | decided | The pages outside daily use: instance administration, user management, stamps. Proper pages, not overlay dialogs. | settings dialog, admin panel |

## People and hosting

| Term | Status | Meaning | Avoid |
|---|---|---|---|
| **team** | decided | The registered users who share one set of tickets. Can be a single person. | organisation, workspace, tenant |
| **user** | decided | A registered person with an account. No anonymous use. Has one of two roles: member or admin. | reporter |
| **member** | decided | The default role: works with tickets and, unless an admin switches it off, configures stamps. | user (as a role), editor, contributor |
| **admin** | decided | The role that also manages users and the instance settings. The person who sets up the instance is the first admin; admins can promote others. | owner, administrator (fine in prose), superuser |
| **instance** | decided | One running, self-hosted miniti. One instance = one team = one authentication system = one data layer. | tenant, workspace, server |
| **miniti token** | decided | The JWT miniti issues after authentication. Everything except the one exchange point only knows this token. | session, provider token |
| **authentication system** | decided | How an instance verifies users: the built-in one, or one plugged in (e.g. *(proposal)* a generic OIDC adapter). One per instance. | login provider (fine in prose) |
