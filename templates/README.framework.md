<!--
  Soundor README template: framework.
  Follows https://github.com/soundor/.github/blob/main/standards/documentation.md

  Replace every {{PLACEHOLDER}}; a placeholder with a colon describes the
  text to write. Delete every HTML comment, this one included, and remove a
  section only where the standard allows it.

  {{PRODUCT_NAME}}         Official name, for example "Soundor Orbit"
  {{REPOSITORY}}           Repository under github.com/soundor, for example "orbit"
  {{LOGO_SLUG}}            Logo file prefix in assets/brand, for example "soundor-orbit"
  {{WEBSITE_URL}}          The product's website, for example https://orbit.soundor.dev
  {{DOCS_URL}}, {{DOCS_HOST}}  Documentation URL and its display text
  {{OTHER_REQUIREMENTS}}   Other toolchains, for example "Install Rust stable with the
                           wasm32-unknown-unknown target." Delete the line if none.
  {{WHAT_CHECK_RUNS}}      What pnpm check runs, for example "format, lint, types, and tests"
  {{OTHER_COMMANDS}}       Further commands, one per line with a comment. Delete if none.
  {{CONTRIBUTING_LINK}}    ", and read [CONTRIBUTING.md](CONTRIBUTING.md)" if that file
                           exists; otherwise delete the placeholder.
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/{{LOGO_SLUG}}-logo-on-dark.svg">
  <img alt="{{PRODUCT_NAME}}" src="assets/brand/{{LOGO_SLUG}}-logo.svg" height="64">
</picture>

{{ONE_OR_TWO_SENTENCES: what the framework lets developers build, and with which technologies.}}

{{OPTIONAL_PARAGRAPH: how it works, in two or three sentences.}}

[Website]({{WEBSITE_URL}}) · [Documentation]({{DOCS_URL}}) · [Getting started]({{DOCS_URL}}/getting-started)

<!-- Optional, at most three: CI, package version, license. Delete if unused. -->

[![Verify](https://github.com/soundor/{{REPOSITORY}}/actions/workflows/verify.yml/badge.svg)](https://github.com/soundor/{{REPOSITORY}}/actions/workflows/verify.yml)

```tsx
{{SHORT_EXAMPLE: about 30 lines of real, current API that shows what a project looks like.}}
```

## Features

<!-- What the framework can do today. Four to eight items; no unreleased features. -->

- **{{CAPABILITY}}.** {{ONE_SENTENCE}}
- **{{CAPABILITY}}.** {{ONE_SENTENCE}}
- **{{CAPABILITY}}.** {{ONE_SENTENCE}}

### Supported technologies

<!-- Languages, runtimes, and platforms, with what each is used for. -->

| Area                       | Technology                                         |
| -------------------------- | -------------------------------------------------- |
| {{AREA, for example "UI"}} | {{TECHNOLOGY, for example "TypeScript and React"}} |
| {{AREA}}                   | {{TECHNOLOGY}}                                     |

## Getting Started

{{REQUIREMENTS: what must be installed, by major version.}}

```sh
{{CREATE_COMMAND, for example: pnpm create soundor-app my-plugin}}
cd {{PROJECT_DIRECTORY}}
{{FIRST_RUN_COMMAND, for example: pnpm dev}}
```

{{ONE_SENTENCE: what the user now has, and a link to the full getting started guide.}}

## Documentation

All guides and references are at [{{DOCS_HOST}}]({{DOCS_URL}}). Start with:

- [{{GUIDE_TITLE}}]({{DOCS_URL}}/{{PATH}}): {{WHAT_IT_COVERS}}
- [{{GUIDE_TITLE}}]({{DOCS_URL}}/{{PATH}}): {{WHAT_IT_COVERS}}

## Development

<!-- How to work on {{PRODUCT_NAME}} itself. Requirements by major version,
     linking to the files that pin them. Longer instructions go in
     CONTRIBUTING.md; releasing goes in RELEASING.md. -->

Use Node.js 24 (exact version in [`.nvmrc`](.nvmrc)) with Corepack, which
provides the pnpm version pinned in [`package.json`](package.json).
{{OTHER_REQUIREMENTS}}

```sh
corepack enable
pnpm install --frozen-lockfile
pnpm check          # {{WHAT_CHECK_RUNS}}
{{OTHER_COMMANDS}}
```

## Contributing

Contributions, bug reports, and ideas are welcome. Open an
[issue](https://github.com/soundor/{{REPOSITORY}}/issues) to discuss a change
before a large pull request{{CONTRIBUTING_LINK}}.

## Ecosystem

<!-- Keep this table identical in every Soundor README. Show the current
     project in bold instead of linking it: | **Soundor Orbit** | … | -->

| Project                                                     | Description                                                              |
| ----------------------------------------------------------- | ------------------------------------------------------------------------ |
| [Soundor](https://github.com/soundor/soundor)               | A framework for building audio plugins with React, TypeScript, and Rust. |
| [Soundor Components](https://github.com/soundor/components) | A UI component library designed for audio applications.                  |
| [Soundor Icons](https://github.com/soundor/icons)           | Open-source icon collections for Soundor applications.                   |
| [Soundor Orbit](https://github.com/soundor/orbit)           | A three-voice stereo delay.                                              |
| [Soundor Prism](https://github.com/soundor/prism)           | A parametric equalizer with real-time spectrum analysis.                 |

## License & Branding

<!-- Use the license in this repository's LICENSE file, and only that one:
     MIT for most developer tools, GNU AGPL v3 for the audio plugins. Keep the
     sentence that matches and delete the other. -->

{{PRODUCT_NAME}} is [MIT licensed](LICENSE).

{{PRODUCT_NAME}} is licensed under the [GNU Affero General Public License v3](LICENSE).

<!-- Keep every notice this project already has here: third-party
     attribution, font or icon licenses, earlier license grants. Delete this
     comment only if there are none. -->

The Soundor name and the {{PRODUCT_NAME}} logos are not part of the software
license: the logo files in [`assets/brand`](assets/brand) have their own
[notice](assets/brand/LICENSE.md). See [BRANDING.md](BRANDING.md) and the
[Soundor Brand Guidelines](https://soundor.dev/brand).
