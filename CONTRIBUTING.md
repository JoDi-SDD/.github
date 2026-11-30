# Contributing to JoDi-SDD

This is the default guide for repositories in the JoDi-SDD organization that don't have their own. A repository's own `CONTRIBUTING.md`, `README.md`, and `CLAUDE.md` come first. The kit has its own guide: [JoDi-SDD/CONTRIBUTING.md](https://github.com/JoDi-SDD/JoDi-SDD/blob/main/CONTRIBUTING.md).

Issues and pull requests are welcome. For anything bigger than a fix, open an issue first so we can agree on the shape.

## How work is organised

Most repositories here are built with the kit itself:

- Work starts as a spec in `specs/NNN-slug/`, written and run through the `/jsdd:*` skills.
- Requirements live in `docs/requirements.md`, decisions in `docs/decisions.md`, and open questions and later work in `BACKLOG.md`.
- `PLAN.md` holds the roadmap, and `jsdd status` shows the board.

## Pull requests

- Commit messages start with the spec and task they belong to (`[003] T2 Add the claims table`), or `[meta]` for work outside a spec.
- Note user-facing changes under `## Unreleased` in the repository's `CHANGELOG.md`.
- A change that spans repositories lands as one pull request per repository. The kit's pull request comes first and gets released. Then each dependent gets a pull request that bumps its pinned kit version and names that release.

## Building on the kit

Products in this organization use the kit only at a pinned release, through `bin/jsdd --json`, the shipped `skills/`, and the release files. They never read or copy the kit's internals.

If you need something the kit doesn't expose, don't work around it. [File a Kit request](https://github.com/JoDi-SDD/JoDi-SDD/issues/new?template=kit-request.yml) in the kit repository instead:

- Open one issue per need, and say what you need and why.
- Don't say which kit release it should go in. The kit decides grouping, order, and versioning.
- Link the issue from the plan item it blocks, and keep the details in the issue.
- Once the issue is closed and its release is published, bump your pin.

The full rules are in the kit's [Requests from dependents](https://github.com/JoDi-SDD/JoDi-SDD/blob/main/CONTRIBUTING.md#requests-from-dependents).

## Security

Report security issues privately through the repository's **Security** tab (Report a vulnerability), not as an issue.
