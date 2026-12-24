# firecrawl wiki

## Protocol

Every AI working in this repo follows these steps before any task.

1. Read this whole wiki first.
2. Verify it against `git log` and the open PRs (`gh pr list --repo mdipresreyes-lab/firecrawl`). Fix every disagreement before you start. The repo wins over the wiki.
3. Update this wiki before ending any session that changed code, config or state.
4. Sign and date-stamp every entry with agent name, machine, date and why. Format: `[2026-12-24, Claude Code on M5] Changed X because Y`. For a recorded fact, the why is its source.
5. Keep this file under 200 lines. Shorten old Session log entries first.
6. Never delete a locked decision or a dead end without Manny's word. Mark it SUPERSEDED, sign the mark, and leave the entry in place.
7. Mark anything you could not verify UNVERIFIED. Never put secrets, tokens, passwords or personal data in this file.

This repo is public. Write only what may be public here.

## What this is

[2026-12-24, Claude Code on M5] Section written from `README.md`, `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, `SELF_HOST.md`, `docker-compose.yaml`, `.github/workflows/` and the last 30 commits at 9892f018, because this wiki is new.

- **Purpose:** Firecrawl, a web data API that searches, scrapes and crawls websites and returns clean text for AI tools.
- **Fork of:** `firecrawl/firecrawl` (AGPL-3.0, with the SDKs under MIT). `main` has no changes of its own besides this wiki.
- **Runs at:** nowhere permanent from this repo. The hosted service at https://firecrawl.dev belongs to the original project.
- **Deployed by:** nothing. The workflow files publish the original project's images and SDKs. GitHub Actions has never run in this fork.
- **Depends on:** Docker Compose with the API and workers, Playwright, Redis, RabbitMQ and PostgreSQL (`docker-compose.yaml`). Development needs Node 22 and pnpm.
- **Depended on by:** private automation of this account checks out `main` of this fork and starts it with Docker Compose (checked 2026-12-24). Keep `docker-compose.yaml` on `main` working.
- **Check before committing:** from `apps/api`, `pnpm harness` with only the tests you need. Fix every `knip` failure.
- **Read next:** `CLAUDE.md` for the development steps, `SELF_HOST.md` for running it, `CONTRIBUTING.md` for tests.

## Locked decisions

- [2026-12-24, Claude Code on M5] Write end-to-end tests first, with one working case and at least one failing case. Source: `CLAUDE.md`, step 1.
- [2026-12-24, Claude Code on M5] Start the test server with `pnpm harness`, never with `pnpm start` by hand. Source: `CLAUDE.md`, step 3.
- [2026-12-24, Claude Code on M5] Never bypass a `knip` failure. Fix the unused export or file, even an old one. Source: `CLAUDE.md`.
- [2026-12-24, Claude Code on M5] Self-hosting starts with `USE_DB_AUTHENTICATION=false`, the PostgreSQL queue and the bundled Playwright. Source: `SELF_HOST.md`.

## Current state

- [2026-12-24, Claude Code on M5] `main` was the original's 9892f018 (2026-09-30) before this wiki, 739 commits behind the original on 2026-12-24.
- [2026-12-24, Claude Code on M5] Issues are turned off in this fork, and no pull requests are open.

## Dead ends

- [2026-12-24, Claude Code on M5] None recorded in the docs or commit messages.

## Gotchas

- [2026-12-24, Claude Code on M5] The self-hosted API has no login. Keep it on a trusted network. Source: `SELF_HOST.md`, Before production.
- [2026-12-24, Claude Code on M5] `main` and the `latest` container images change separately, so a checkout of this fork can meet newer images. Use an exact release tag when results must repeat. Source: `SELF_HOST.md`, Keep the first run simple.
- [2026-12-24, Claude Code on M5] The root `.env` and `apps/api/.env` are for different setups. Never copy one into the other. Source: `CONTRIBUTING.md`.
- [2026-12-24, Claude Code on M5] Do not turn on GitHub Actions in this fork without a reason. Several workflows publish packages and images when `main` changes. Source: `.github/workflows/`.
- [2026-12-24, Claude Code on M5] `main` now carries this wiki on top of the original. When you sync with the original, merge. Never choose "Discard commits", because that deletes the wiki. If `CLAUDE.md` or `AGENTS.md` conflicts, keep the original's text and the wiki rule.
- [2026-12-24, Claude Code on M5] `gh pr create` in a fork can target the original project. Always pass `--repo mdipresreyes-lab/firecrawl`.

## Session log

- [2026-12-24, Claude Code on M5] Created this wiki, and added the wiki rule to `CLAUDE.md` and `AGENTS.md`, because every AI working here needs the same context. No code changed.
