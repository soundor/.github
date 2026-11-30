# CI

How Soundor repositories use GitHub Actions. **Required** conventions apply to
every workflow; **recommended** ones apply unless the repository has a reason
not to. This repository's [`verify.yml`](../.github/workflows/verify.yml) is
the smallest complete example.

## Workflows

**Required**

- Verification runs in `.github/workflows/verify.yml`, named `Verify`, on pull
  requests and on pushes to the default branch:

  ```yaml
  on:
    push:
      branches: [main]
    pull_request:
      branches: [main]
  ```

- Every job has a `name` that reads well as a status check ("Check",
  "VST3 (linux-x86_64)").
- Branch protection requires one check per repository. With one job that is
  the job; with several, add a final `Verify` job that `needs` all of them,
  runs `if: always()`, and fails unless every result is `success`.

**Recommended**

- Other workflows get a file each, named for what they do: `release.yml`,
  `website.yml`, `cleanup.yml`. Reusable steps go in a composite action under
  `.github/actions/`, such as `setup`.
- Add `workflow_dispatch` where rerunning a workflow by hand is useful.
- Run expensive jobs (native builds, browser tests) only when their inputs
  changed, decided by a job at the start of the workflow.

## Runners

**Required**: name the image version (`ubuntu-24.04`, `windows-2025`,
`macos-15`), never `*-latest`. Change it on purpose, in its own change.

## Action pinning

**Required**

- Pin every action outside the repository to a full 40-character commit SHA,
  with the release it is, as a comment:

  ```yaml
  - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
  ```

- Before adding or changing a pin, check that the SHA is the commit the tag
  points to (`gh api repos/<owner>/<action>/git/ref/tags/<tag>`, following an
  annotated tag to its commit). Reuse a pin another Soundor repository already
  verified.
- Update pins through Dependabot, which keeps the SHA form and the comment.
  Composite actions under `.github/actions/` pin their actions too and are
  listed in Dependabot's `directories`.

## Permissions

**Required**

- Set `permissions: {}` at the workflow level and grant each job only what it
  needs, starting from `contents: read`.
- Grant write permissions (`contents: write`, `pull-requests: write`,
  `id-token: write`, `pages: write`) only to the release or deploy job that
  uses them.

## Checkout

**Required**: pass `persist-credentials: false` to `actions/checkout` unless a
later step pushes or calls the API with git's credentials. A job that needs
the token passes it to that step as `env: GITHUB_TOKEN: ${{ github.token }}`.

## Concurrency

**Required**: a verification workflow cancels its superseded runs:

```yaml
concurrency:
  group: verify-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true
```

Release and deploy workflows use a fixed group with
`cancel-in-progress: false`, so a run is never stopped halfway.

## Timeouts

**Required**: every job sets `timeout-minutes`, a little above its usual
duration: 10 minutes for format and lint, longer for native builds.

## Toolchain setup

**Required**

- In CI and release jobs, configure `actions/setup-node` with
  `node-version-file: .nvmrc` and `check-latest: false`. Keep intentional
  compatibility test matrices separate from this default.
- Provision pnpm through Corepack (`corepack enable`, `corepack install`).
  Set `package-manager-cache: false`, so caching stays explicit.
- Install with `pnpm install --frozen-lockfile`.

**Recommended**

- Cache the pnpm store with `actions/cache`, keyed on `pnpm-lock.yaml`, once
  installs take long enough to matter. A repository with a few
  development dependencies does not need it.
- Native toolchains (Rust, Emscripten, C++ compilers, JUCE or the VST3 SDK)
  are set up only in repositories and jobs that build native code, pinned as
  exactly as Node.js: a toolchain file, a version in the workflow, or a
  composite action. Documentation-only repositories need none of them.

## Checks

**Required**: CI runs at least formatting (`pnpm format`) and linting
(`pnpm lint`). A repository with tests, type checks, or builds runs those too,
usually through `pnpm check`, so a contributor can run the same checks
locally.

**Recommended**: platform-specific builds run in a matrix with
`fail-fast: false`, so one platform's failure does not hide another's.

## Release workflows

**Required**

- Releasing, publishing, and deploying happen in their own workflows, never in
  `verify.yml`, triggered by a tag, a release pull request, or a manual
  dispatch on the default branch.
- Secrets are used only by those workflows, in a protected
  [environment](https://docs.github.com/actions/deployment/targeting-different-environments/managing-environments-for-deployment)
  where the repository has one.
- A repository that does not release has no release workflow.

## Untrusted pull requests

**Required**

- Pull requests from forks run with the `pull_request` trigger, which has no
  secrets and a read-only token.
- Do not use `pull_request_target` or `workflow_run` to check out or run code
  from a pull request.
- Do not interpolate pull request text (`github.event.pull_request.title`,
  branch names, comments) into `run:` scripts; pass it through `env:` and quote
  it.
- Ordinary CI needs no repository secrets.
