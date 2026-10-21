# Contributor Guide

How to propose, build, and land work on L.O.O.M. This page sets expectations; the binding rules are in the repository.

## Read first

- **[AGENTS.md](https://github.com/L-OO-M/LOOM/blob/main/AGENTS.md)** — the binding playbook for anyone touching the codebase. It wins on conflicts.
- **[CONTRIBUTING.md](https://github.com/L-OO-M/LOOM/blob/main/CONTRIBUTING.md)** — the short contributor path, setup steps, and exact commands.
- **[Code of Conduct](https://github.com/L-OO-M/LOOM/blob/main/CODE_OF_CONDUCT.md)** — enforcement applies to issues, pull requests, and discussions.

## Ways to contribute

- **Feature requests** — use the in-app Ideas page (`/student/feature-requests`) for product changes.
- **Bugs and docs** — open an issue with the page, what you expected, what happened, and the smallest reproduction.
- **Code** — fork or branch, keep the change to one concern, and open a pull request.
- **Chapter operations** — leads and admins improve content, calendars, and rosters through the app, not by editing the database.

## Pull request expectations

- Message style is `Area: what changed`.
- **One concern per pull request.** A restyle is not a bug fix; a bug fix is not a dependency upgrade.
- No drive-by reformatting, renames, or dependency bumps inside an unrelated change.
- Never commit secrets, environment files, logs, or screenshots containing member data.
- Schema changes are append-only migrations; never edit an applied migration or alter a database by hand.
- New UI copy and empty states must be honest. No mock data, no invented numbers, no placeholder people.

## Quality gates

A change is not done because it compiles. Before a pull request is reviewable, all gates must pass, in order:

1. A clean working tree containing only the intended files.
2. Lint with zero errors.
3. Unit tests.
4. A production build.
5. The full end-to-end suite.

If a gate fails, fix the cause and re-run that gate **and every gate after it**. Never adjust a test to match broken behaviour. Environment failures (a busy port, a stale build) are resolved, not excused.

The exact commands and the current test counts live in `CONTRIBUTING.md` and `AGENTS.md`; they change, so they are not copied here.

## Evidence

- Pull requests include the gate output, not a claim that it passed.
- UI changes are checked at desktop and mobile widths, in both themes.
- Security, tenancy, and role boundaries include a test that proves the denial, not only the happy path.

## Working with the docs

Product and architecture documents define contracts before implementation expands them. If a change alters behaviour, update the matching document in `docs/` and any wiki page this repository links to. The docs are the canonical source; this wiki is the orientation layer.

---

Canonical sources: [CONTRIBUTING.md](https://github.com/L-OO-M/LOOM/blob/main/CONTRIBUTING.md), [AGENTS.md](https://github.com/L-OO-M/LOOM/blob/main/AGENTS.md), [docs/17-architecture.md](https://github.com/L-OO-M/LOOM/blob/main/docs/17-architecture.md).
