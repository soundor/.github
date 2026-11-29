# Engineering standards

The conventions every Soundor repository follows. They are the reference for
new repositories and for changes that touch more than one project.

| Standard                          | Covers                                                                   |
| --------------------------------- | ------------------------------------------------------------------------ |
| [Documentation](documentation.md) | README structure, logos, naming, links, badges                           |
| [Tooling](tooling.md)             | Node.js, Corepack, pnpm, pinning, lockfiles, Oxfmt, Oxlint, script names |
| [CI](ci.md)                       | GitHub Actions workflows: triggers, runners, permissions, pins, timeouts |
| [Security](security.md)           | Supply-chain controls, Dependabot, secrets, and repository settings      |

The README templates in [`templates/`](../templates) put the documentation
standard into practice.

## How they apply

- **Must** and **must not** mark requirements. **Should** marks a
  recommendation: depart from it when the repository has a reason, and say why
  in a comment or its own documentation.
- A repository's own documentation (its `AGENTS.md`, `CONTRIBUTING.md`, or
  configuration comments) can add rules for what only it has, such as native
  builds or releases. Where it contradicts a standard, change one of the two.
- These standards are new. Existing repositories do not all follow them yet;
  each adopts them in its own change.

When a convention changes for the whole organization, change it here first,
together with the templates that show it.
