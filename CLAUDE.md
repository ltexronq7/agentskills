# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is the home of **Agent Skills**, an open format (developed by Anthropic) for teaching AI agents specialized workflows through `SKILL.md` files. The repo contains three largely independent pieces:

| Path | What it is | See also |
|------|-----------|----------|
| `docs/` | The [agentskills.io](https://agentskills.io) documentation site, built with [Mintlify](https://mintlify.com) | `docs/CLAUDE.md` |
| `skills-ref/` | `skills-ref`, a Python reference/demo library for parsing, validating, and prompting with skills | `skills-ref/CLAUDE.md` |
| Root (`README.md`, `CONTRIBUTING.md`, `LICENSE`) | Project overview and contribution policy | — |

A "skill" itself is just a directory with a `SKILL.md` file (YAML frontmatter + Markdown instructions), optionally alongside `scripts/`, `references/`, and `assets/`. The full format rules live in `docs/specification.mdx` — read that file (not this one) for the authoritative spec details (field constraints, naming rules, progressive disclosure model, etc.).

This repo does **not** contain a directory of community skills — it only contains the spec, its docs, and the reference library.

## Repo-wide conventions

- **This is a spec repo, not an application.** Changes here affect how every Agent-Skills-compatible client interprets the format. Treat `docs/specification.mdx` changes as high-stakes: the project maintains "a high bar for additions to the spec... When in doubt, leave it out" (see `CONTRIBUTING.md`).
- **`skills-ref/` is not currently accepting code contributions** — it's still being iterated on internally. Bug reports/feedback are welcome via Issues/Discussions, but don't expect PRs touching `skills-ref/src` to be merged easily.
- **AI-assisted contributions must be disclosed** in the PR/issue body (see `CONTRIBUTING.md` § AI Contributions). Trivial typo/spacing fixes are exempt.
- **Licensing is split**: code (including the spec `.mdx` and `skills-ref/`) is Apache-2.0; documentation prose is CC-BY-4.0. Keep this in mind if adding new files — check the nearest `LICENSE` file.
- No root-level linter/test config — linting and tests are scoped per-subproject (Mintlify has none; `skills-ref` uses `ruff` + `pytest`, see `skills-ref/CLAUDE.md`).

## Quick start

```bash
# Docs site dev server (from repo root)
npm run dev
# equivalent to: cd docs && npx mint dev
# Local preview at http://localhost:3000

# skills-ref: install, lint, test (from skills-ref/)
cd skills-ref
uv sync
uv run ruff format . && uv run ruff check --fix .
uv run pytest
```

## Where to make a change

- Editing a docs page, adding a client to the showcase, tweaking navigation → work in `docs/`, consult `docs/CLAUDE.md`.
- Editing the spec itself → `docs/specification.mdx`. This is the source of truth for skill format rules; `skills-ref`'s validator (`skills-ref/src/skills_ref/validator.py`) should stay in sync with it.
- Editing the reference CLI/library (`validate`, `read-properties`, `to-prompt`) → `skills-ref/`, consult `skills-ref/CLAUDE.md`.
- Adding a client logo/showcase entry → add logo assets under `docs/images/logos/<name>/` (light + dark SVG variants) and an entry in `docs/snippets/clients.jsx`, per `CONTRIBUTING.md`.
