<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile/assets/soundor-logo-on-dark.svg">
  <img alt="Soundor" src="profile/assets/soundor-logo.svg" height="64">
</picture>

The Soundor organization's own repository: its GitHub profile, the engineering
standards every Soundor project follows, and the templates for their README
files.

[Organization profile](https://github.com/soundor) ·
[Standards](standards/README.md) · [Templates](templates)

## Contents

- [`profile/README.md`](profile/README.md): the page shown on
  [github.com/soundor](https://github.com/soundor).
- [`standards/`](standards/README.md): conventions for
  [documentation](standards/documentation.md),
  [tooling](standards/tooling.md), [CI](standards/ci.md), and
  [security](standards/security.md).
- [`templates/`](templates): README templates for a
  [framework](templates/README.framework.md), a
  [library](templates/README.library.md), and an
  [audio plugin](templates/README.plugin.md).

The standards describe where Soundor projects are heading. Existing
repositories adopt them separately; a repository's own documentation can add
to them where it needs to.

## Development

Use Node.js 24 (the exact version is in [`.nvmrc`](.nvmrc)) and Corepack,
which provides the pnpm version pinned in [`package.json`](package.json).

```sh
corepack enable
pnpm install --frozen-lockfile
pnpm check        # format and lint, what CI runs
pnpm format:fix   # format every file with Oxfmt
```

See [AGENTS.md](AGENTS.md) for the rules a change follows.

## License & Branding

The documentation, templates, and configuration in this repository are
[MIT licensed](LICENSE).

The Soundor name and logos are not part of that license: the logo files in
[`profile/assets`](profile/assets) have their own
[notice](profile/assets/LICENSE.md). See [BRANDING.md](BRANDING.md) and the
[Soundor Brand Guidelines](https://soundor.dev/brand/).
