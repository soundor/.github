# Tooling

The JavaScript toolchain every Soundor repository shares. Exact versions live
in each repository's configuration files, not in this document; this
repository's own are the reference: [`.nvmrc`](../.nvmrc),
[`package.json`](../package.json), and [`pnpm-workspace.yaml`](../pnpm-workspace.yaml).

## Universal requirements

These apply to every repository with a `package.json`.

### Node.js

- Pin the same approved Node.js LTS version in the root `.nvmrc` of every
  Node.js repository. The [organization's `.nvmrc`](../.nvmrc) is the
  reference. Use `major.minor.patch` without a `v` prefix.
- Use that pin for development, CI, and release builds. Do not use floating
  versions such as `24`, `24.x`, `lts/*`, or `latest`, or duplicate the pin in
  CI configuration. See [CI toolchain setup](ci.md#toolchain-setup).
- Declare the major of that version in the development root's `engines.node`
  (`">=N <N+1"`), and set `engineStrict: true` in `pnpm-workspace.yaml` so pnpm
  enforces it. Published packages declare their supported Node.js ranges
  independently of the development pin.
- Move to a new Node.js major in one change: `.nvmrc`, `engines.node`, and
  `@types/node` where it is used.

### Corepack and pnpm

- pnpm is the only package manager. Commit `pnpm-lock.yaml` and no other
  lockfile.
- Pin pnpm in `package.json` `packageManager`, with its integrity hash:
  `pnpm@<version>+sha512.<hash>`. Corepack refuses a download that does not
  match it.
- Provision pnpm with Corepack (`corepack enable`, then `corepack install` in
  CI). Use the Corepack that ships with the pinned Node.js; if a Node.js
  version without Corepack is adopted, install Corepack at an exact version,
  never `@latest`. Never install pnpm with `npm install -g`.
- Declare the supported pnpm major in `engines.pnpm`.
- pnpm settings go in `pnpm-workspace.yaml`, also for a single package. The
  shared settings are in [security](security.md#package-manager).

### Dependency versions

- Pin every direct dependency to an exact version (`"1.2.3"`, not `^1.2.3`
  or `latest`). A repository that uses pnpm catalogs pins the exact version in
  the catalog.
- Peer dependency ranges of published packages are the exception: they state
  compatibility, not what is installed.
- Add a dependency only when the change needs it, and prefer one the
  organization already uses.

### Lockfile

- Commit `pnpm-lock.yaml` with every change to dependencies, and only the
  changes pnpm made to it.
- CI installs with `pnpm install --frozen-lockfile`, which fails if the
  lockfile and `package.json` disagree.
- Regenerate it with the pinned pnpm only; resolve conflicts by running
  `pnpm install`, not by hand.

### Oxfmt

- Oxfmt formats everything it supports: JavaScript, TypeScript, JSON, YAML,
  Markdown, and more. Do not add Prettier.
- Shared options: `printWidth: 80`, `semi: true`, `singleQuote: true`,
  `sortImports: true`, `sortPackageJson: true`.
- Configure it in `.oxfmtrc.json`, or `oxfmt.config.ts` when the repository
  already runs TypeScript and needs comments in the configuration.
- Ignore only what must stay byte for byte: generated files, files written by
  release tools (changelogs, release manifests), vendored third-party files,
  license texts, and brand assets. Say why next to the pattern where the
  format allows comments.

### Oxlint

- Oxlint lints JavaScript and TypeScript. Do not add ESLint.
- Run it with `--deny-warnings`, so a warning fails CI.
- Configure it in `.oxlintrc.json` or `oxlint.config.ts`, with the plugins
  the code needs (`typescript`, `import`, `react`, `vitest`).
- A repository with no JavaScript yet passes `--no-error-on-unmatched-pattern`,
  so the check succeeds until there is code to lint.
- Ignore generated code and deliberate fixtures only, and say why.

### Package scripts

| Script       | Does                                                                    |
| ------------ | ----------------------------------------------------------------------- |
| `format`     | Checks formatting (`oxfmt --check`), changes nothing.                   |
| `format:fix` | Formats in place (`oxfmt`).                                             |
| `lint`       | Lints (`oxlint --deny-warnings .`).                                     |
| `lint:fix`   | Lints and applies safe fixes.                                           |
| `check`      | Everything CI runs that can run locally, starting with format and lint. |

Add `build`, `test`, `typecheck`, `dev` and their `:native`, `:rust`, or
`:watch` variants where the repository has them, with the same meaning
everywhere: a check script never writes to the source tree.

### Configuration files

- Keep tool configuration in its own file at the repository root, not in
  `package.json`, except `packageManager`, `engines`, and `lint-staged`.
- Prefer one file per tool, and none for a tool the repository does not use.
- Comment non-obvious settings with why, where the format allows comments.

## Repository-specific requirements

These depend on what a repository builds and ships.

| Tooling                                                        | Where it belongs                                                        |
| -------------------------------------------------------------- | ----------------------------------------------------------------------- |
| pnpm workspaces, catalogs, Turborepo                           | Repositories with more than one package.                                |
| Changesets                                                     | Repositories that publish npm packages.                                 |
| Release Please                                                 | Repositories that release applications (audio plugins) by version tag.  |
| Husky, lint-staged, commitlint                                 | Optional; where maintainers want checks before each commit.             |
| TypeScript                                                     | Where there is TypeScript to check.                                     |
| Rust (`rustfmt`, `clippy`), C++ (`clang-format`, `clang-tidy`) | Repositories with Rust or native code, in addition to Oxfmt and Oxlint. |

### Publishing packages

- Only a repository that publishes has a release workflow; everything else is
  `"private": true`.
- Publish from CI, never from a workstation, with provenance or attestations
  where the registry supports them.
- Keep the release workflow separate from the verification workflow, as
  [CI](ci.md#release-workflows) describes.
