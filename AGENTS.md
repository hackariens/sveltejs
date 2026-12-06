# AGENTS.md

Template repo `@hackariens/sveltejs`: scaffolds a SvelteKit app into
`apps/` (gitignored). The repo itself holds tooling, e2e, and docker
compose; no app source is committed.

## Setup

- Clone with submodules: `git clone --recursive ...`
  (taskfiles is a git submodule).
- Env: `cp .env.example .env` (or `task env:init`).
  Vars: `STACK`, `FOLDERPHAR`, `SERVERNAME`, `DOCKERCOMPOSEFILE`.
- Node: `.nvmrc` pins 24, but the docker image is `node:26.8`.
  Don't assume one version.
- Requires Docker Swarm + external `proxylampy` network +
  the `lampy` repo at `./lampy` (CI uses ref `6.1.1`).

## Commands

- Create app: `task create:apps` runs `sv create apps`, then patches
  `apps/vite.config.js` `allowedHosts` with `SERVERNAME`.
- Launch full stack: `task exec` (pull images, create apps, deploy
  swarm, wait, list).
- Shell in container: `task shell`.
- Lint all: `task lint:all` (yml, md ignoring `taskfiles,apps`,
  action, docker). Individual: `task lint:yml|md|action|docker`.
- Cypress e2e: `npx cypress run` (config loads `.env` into
  `config.env`; tests hit `https://$SERVERNAME`).
- Release: `npm run release` (release-it; branch must be `main`;
  hook runs `task lint:all` before init).

## Structure

- `apps/` - gitignored, generated at runtime; never commit.
- `taskfiles/` - git submodule (`koromerzhin/taskfiles`); edit
  upstream, not here.
- `cypress/` - e2e tests.
- `docker-compose-lampy.yml` - only committed compose file; other
  `docker-compose-*.yml` are gitignored.

## Githooks

- Hooks live in `.githooks/` (`pre-commit` runs `task lint:all`,
  `commit-msg` enforces conventional commits, `pre-push` runs
  cypress).
- Activated via `npm install` (`prepare` sets `core.hooksPath`) or
  manually `git config core.hooksPath .githooks`.

## Quirks

- `apps/vite.config.js` must include `SERVERNAME` in `allowedHosts`
  or Vite rejects the host; `update:allowedHosts` does this via sed.
- CI (`.github/workflows/ci.yml`) runs on `ubuntu-26.04`, sets up
  Node from `.nvmrc`, checks out lampy at `6.1.1` and runs
  `cd lampy && task exec`.
- `.env` is gitignored; `.env.example` is the source of truth.
