# Security

How Soundor repositories reduce supply-chain and repository risk. Pinning,
cooldowns, and review lower the chance that a compromised or broken release
reaches a Soundor project, and make what is installed reproducible. They do
not make a dependency safe: a pinned version can be malicious or vulnerable
from the day it was published. Review is still required.

This document separates **policy**, which every repository follows in its
files, from **settings**, which a maintainer enables on GitHub. A setting
listed here is recommended; it is in force only where a maintainer has turned
it on.

## Dependencies

- **Exact versions.** Every direct dependency is pinned to an exact version,
  and `pnpm-lock.yaml` pins the rest, with integrity hashes. See
  [tooling](tooling.md#dependency-versions).
- **Frozen lockfiles.** CI installs with `--frozen-lockfile`, so it installs
  exactly what was reviewed.
- **Node.js security releases.** Prioritize updates to the approved LTS line
  across repositories after checking the official
  [Node.js security advisories](https://nodejs.org/en/blog/vulnerability).
- **Review.** A dependency update is a code change: read its changelog, look
  at the lockfile diff for packages that are new or have new install scripts,
  and let CI pass before merging. Nothing is merged automatically.

### Package manager

- **pnpm** is pinned with its integrity hash in `packageManager`, and
  **Corepack** checks the download against it. Corepack comes with the pinned
  Node.js; if it ever has to be installed separately, it is pinned to an exact
  version.
- Shared `pnpm-workspace.yaml` settings:

  | Setting                                                   | Why                                                                                                              |
  | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
  | `minimumReleaseAge: 2880`                                 | Installs only versions published at least two days ago.                                                          |
  | `minimumReleaseAgeExclude`                                | Names exact versions trusted earlier, such as Soundor's own releases.                                            |
  | `allowBuilds`                                             | Lists each package whose install script may run (`true`) or never runs (`false`); scripts not listed do not run. |
  | `engineStrict: true`                                      | Refuses a Node.js or pnpm outside `engines`.                                                                     |
  | `strictPeerDependencies: true`, `autoInstallPeers: false` | Peer dependencies are declared and resolved explicitly.                                                          |

- Add a package to `allowBuilds: true` only after reading what its install
  script does, and to `minimumReleaseAgeExclude` only by exact version.

## Dependabot

Every repository has `.github/dependabot.yml` with:

- the `npm` ecosystem (Dependabot's name for pnpm projects too) and the
  `github-actions` ecosystem, including `/.github/actions/*` where composite
  actions exist;
- a weekly schedule (Monday, 09:00 UTC);
- minor and patch updates grouped, major updates in a group of their own;
- `cooldown: default-days: 7`, so version updates wait a week after a
  release. Dependabot does not apply the cooldown to security updates.

Dependabot keeps exact versions exact and action pins as SHAs with their
version comment.

Maintainers update the Node.js pin in `.nvmrc` manually. GitHub's
[supported Dependabot ecosystems](https://docs.github.com/en/code-security/dependabot/ecosystems-supported-by-dependabot/supported-ecosystems-and-repositories)
do not document Node.js runtime pin updates; the npm updater can read
`.nvmrc` to select its runtime, but does not update the pin.

A security update can propose a version younger than `minimumReleaseAge`; its
install then fails until the version is two days old, or until a maintainer
adds that exact version to `minimumReleaseAgeExclude` after reviewing it.

## GitHub Actions

- Actions are pinned to full commit SHAs that were checked against their
  release tag. See [CI](ci.md#action-pinning).
- Workflows start from `permissions: {}`, and each job is granted only what it
  uses.
- Checkout does not persist credentials unless a step needs them.
- Prefer actions from GitHub (`actions/*`) and from projects the organization
  already uses. A new third-party action needs a reason: read its source at
  the pinned commit, and check what permissions and secrets it receives.
- Code from pull requests never runs with secrets or a write token. See
  [untrusted pull requests](ci.md#untrusted-pull-requests).

## Secrets

- Never commit secrets, tokens, or `.env` files. `.gitignore` excludes `.env`
  files.
- Store secrets in GitHub (organization, repository, or environment secrets),
  scoped to the workflows that need them; prefer an environment with required
  reviewers for release credentials.
- Prefer short-lived credentials (`GITHUB_TOKEN`, OpenID Connect trusted
  publishing) over long-lived tokens. A long-lived token has the narrowest
  scope that works and an expiry date.
- Rotate a secret as soon as it may have been exposed, then find out how.

## Recommended repository settings

| Setting                                                     | Where                                         |
| ----------------------------------------------------------- | --------------------------------------------- |
| Require a pull request before merging to `main`             | Branch ruleset on the default branch          |
| Require status checks to pass (the `Verify` or `Check` job) | Branch ruleset                                |
| Block force pushes                                          | Branch ruleset                                |
| Restrict deletion of the default branch                     | Branch ruleset                                |
| Dependabot alerts                                           | Settings → Advanced Security                  |
| Dependabot security updates                                 | Settings → Advanced Security                  |
| Secret scanning and push protection                         | Settings → Advanced Security, where available |
| Require actions to be pinned to a full-length commit SHA    | Settings → Actions → General, where available |
| Workflow permissions: read repository contents only         | Settings → Actions → General                  |

Organization-wide rulesets and security configurations can apply the same
settings to every repository. They are changed by an organization owner;
this document does not enforce them.

## Reporting a vulnerability

Report a vulnerability privately, through the repository's **Security** tab
where private vulnerability reporting is enabled, and not in a public issue.
