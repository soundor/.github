# AGENTS.md

This file provides guidance to coding agents (Claude Code, claude.ai/code and
others) when working in this repository.

## What this repository is

`soundor/.github`, the Soundor organization's own repository. It holds the
public organization profile ([`profile/README.md`](profile/README.md)), the
engineering standards for every Soundor project ([`standards/`](standards)),
and README templates ([`templates/`](templates)). It builds and publishes
nothing: its only code is configuration, checked by Oxfmt and Oxlint.

## Commands

pnpm 12 and Node 24, a single private package.

```sh
corepack enable                 # pnpm at the version and hash in packageManager
pnpm install --frozen-lockfile
pnpm check                      # format + lint, what CI's Verify job runs
pnpm format:fix                 # oxfmt
pnpm lint:fix                   # oxlint --fix
```

Run `pnpm check` before finishing a change.

## Rules

- Follow the standards here: [documentation](standards/documentation.md),
  [tooling](standards/tooling.md), [CI](standards/ci.md),
  [security](standards/security.md). Link to them rather than repeating them.
- Reuse what the other Soundor repositories already do; `soundor/soundor` is
  the reference when they differ.
- Use pnpm only, provisioned by Corepack. Do not install pnpm globally or with
  npm, and do not add npm or Yarn lockfiles.
- Keep every pin: exact dependency versions, the `packageManager` hash, the
  Node version in `.nvmrc`, and full commit SHAs, with their version comment,
  for every action. Commit the updated `pnpm-lock.yaml` with any dependency
  change.
- Use Oxfmt and Oxlint; do not add Prettier, ESLint or Markdownlint. Add a
  dependency only when a change needs it.
- Keep documentation short and accurate. Check every link and every claim
  about a Soundor project against that project's repository; do not describe
  unreleased features as available.
- Do not modify the logo files in `profile/assets` or make new logos. They are
  copies from `soundor/soundor`'s `assets/brand`, under their own notice.
- When an organization-wide convention changes, update the standard and the
  templates that show it in the same change.
- Change only this repository. Adopting the standards in another Soundor
  repository is a change there, and organization or repository settings are
  changed by a maintainer, not by an agent.
