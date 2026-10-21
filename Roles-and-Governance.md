# Roles and Governance

Who may act, for how long, and in what domain. This page explains the model; the canonical rules are in [docs/23-governance-and-terms.md](https://github.com/L-OO-M/LOOM/blob/main/docs/23-governance-and-terms.md).

## The ladder

Roles are **upward-only** and **granted**, never self-selected. There is no role picker, and nobody edits their own role.

| Role | How it is reached | Scope |
|---|---|---|
| **Student** | Signup default | Your own learning, proof, and connections |
| **Core** | Request to your department; a head grants it | Read access to lead tools; no leadership authority |
| **Department Head / Co-Head** | An admin appoints, scoped to one department | That department and its people. Head and Co-Head are the same tier |
| **Vertical Lead** | An admin appoints, scoped to one vertical | Everything in that vertical: content, calendar, approvals |
| **Admin** | Setup claim for the first admin; later promotions are audited | The whole chapter |
| **Founder** | The locked seat created by the first setup claim | Permanence; cannot be reassigned through role changes |

`platform_admin` underlies the founder seat and is treated as admin authority. Mentorship is **not** a role: it is a capability granted by an approved application and the mentor bar.

## What each level does

- **Students** learn, build, prove, and connect. They own their card and their privacy choices.
- **Core members** are trusted helpers. They can read lead tooling and log their own contributions, but they do not approve or appoint.
- **Department heads** run one department: roster, workshops, department calendar, department reports. They cannot act in another department or another vertical.
- **Vertical leads** own a whole vertical. They publish society events, approve department requests, and manage their vertical's reports, finance, agreements, and directory entries. They cannot appoint, demote, or edit accounts.
- **Admins** operate the chapter: people, content, programs, verification, analytics, finance, handover, and settings.
- **Founders** hold the permanent seat that anchors the chapter. Founder rows are never deleted or demoted by application code.

## Terms and rotation

- Leadership is **term-bound**. The default term is one academic year.
- When a term ends, the title stays in history but authority falls back to **Core** until an admin reappoints or extends.
- Expiry is checked when a request is made, not by a UI hint and not by waiting for a background job.
- Appointment history is append-only: a term is closed, never rewritten.
- Handover is visible before it happens; admins can see terms ending in the near future and file handover items.
- Current leaders may be grandfathered with no end date until they are reappointed. New appointments always receive a term.

## Domain non-interference

Each leader acts only inside what they own:

- A department head is limited to the department they lead.
- A vertical lead is limited to their own vertical.
- Society-wide records are admin-level to create or edit.
- A missing scope is a denial, not a wildcard.

This keeps two departments, or two verticals, from silently editing each other's work.

## Community standards

Participation is governed by the [Code of Conduct](https://github.com/L-OO-M/LOOM/blob/main/CODE_OF_CONDUCT.md). Chapter admins moderate forums, the wiki, and flags. Safety reports follow the [security policy](https://github.com/L-OO-M/LOOM/blob/main/SECURITY.md) — never a public issue.

---

Canonical source: [docs/23-governance-and-terms.md](https://github.com/L-OO-M/LOOM/blob/main/docs/23-governance-and-terms.md). Behavioural details that must stay precise live in [docs/17-architecture.md](https://github.com/L-OO-M/LOOM/blob/main/docs/17-architecture.md).
