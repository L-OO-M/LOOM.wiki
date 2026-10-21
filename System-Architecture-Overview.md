# System Architecture Overview

A conceptual map of how L.O.O.M. works. No code, endpoints, schemas, or environment details appear here; those live in the canonical docs linked at the bottom.

## The loop

**Identity → Learn → Build → Prove → Verify**

- **Identity** — one sign-in creates a member profile attached to exactly one chapter. Chapter and role are resolved server-side on every request and are never accepted from the browser.
- **Learn** — chapters publish roadmaps, resources, and a shared calendar. Progress is recorded per member.
- **Build** — members ship projects and link repositories. GitHub activity arrives only through signed webhook deliveries, so it cannot be manufactured by the member.
- **Prove** — verified work produces badges, credentials, and certificates. Credentials are signed and publicly verifiable.
- **Verify** — an external reader can confirm a credential or certificate without an account. Private records remain access-controlled.

Two rails run alongside the loop:

- **Chapter isolation** — every record belongs to one chapter. Queries are scoped on the server; a member never sees another chapter's private data.
- **Leadership authority** — roles are granted upward and expire. Authority is evaluated per request, with a department or vertical scope attached.

## Core invariants

1. **One chapter per member, derived server-side.** Tenant identity never comes from client input, a query parameter, or a request body.
2. **Authority is explicit.** A scoped action carries its department or vertical. Missing scope is a denial.
3. **Only external attestation scores.** A point exists only if a signed GitHub delivery or a named human/system rule vouches for it. Self-declared work waits.
4. **Mutations are accountable.** Every state change is attributed and audited, and the humans who wait on it are notified.
5. **Proof travels.** Credentials and certificates are signed; verification pages are public; source records are not.
6. **Terms expire.** Leadership authority falls back when a term ends, without deleting history.

## Domain boundaries

| Domain | What it owns |
|---|---|
| **Identity and organisation** | Members, chapters, roles, departments, memberships, leadership terms |
| **Learning** | Roadmaps, nodes, resources, progress, the collective planner |
| **Building** | Projects, linked repositories, GitHub-attributed activity, open-source claims |
| **Proof and credentials** | Achievements, badges, signed credentials, certificates, verification |
| **Community** | Forums, wiki, snippets, votes, flags, mentorship, peer help, events |
| **Operations** | Roster, workshops, reports, finance, assets, agreements, event operations, handover |

Each domain owns its data and exposes behaviour to the others through explicit boundaries. Nothing reaches across a chapter boundary implicitly.

## What lives elsewhere

This page intentionally omits request lifecycle details, endpoint contracts, table definitions, environment variables, and deployment procedures. Read those in the repository:

- [Architecture](https://github.com/L-OO-M/LOOM/blob/main/docs/17-architecture.md)
- [API reference](https://github.com/L-OO-M/LOOM/blob/main/docs/13-api-reference.md)
- [Database reference](https://github.com/L-OO-M/LOOM/blob/main/docs/14-database-reference.md)
- [Verified ranking](https://github.com/L-OO-M/LOOM/blob/main/docs/20-verified-ranking.md)
- [GitHub integration](https://github.com/L-OO-M/LOOM/blob/main/docs/16-github-integration.md)
- [Deploy and operations](https://github.com/L-OO-M/LOOM/blob/main/docs/15-deploy-and-operations.md)
