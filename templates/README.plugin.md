<!--
  Soundor README template: audio plugin.
  Follows https://github.com/soundor/.github/blob/main/standards/documentation.md

  Replace every {{PLACEHOLDER}}; a placeholder with a colon describes the
  text to write. Delete every HTML comment, this one included, and remove a
  section only where the standard allows it.

  {{PRODUCT_NAME}}         Official name, for example "Soundor Orbit"
  {{REPOSITORY}}           Repository under github.com/soundor, for example "orbit"
  {{LOGO_SLUG}}            Logo file prefix in assets/brand, for example "soundor-orbit"
  {{WEBSITE_URL}}          The product's website, for example https://orbit.soundor.dev
  {{DOCS_URL}}, {{DOCS_HOST}}  Documentation URL and its display text
  {{WEB_DEMO_URL}}, {{WEB_DEMO_HOST}}  The browser version, if there is one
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

{{ONE_OR_TWO_SENTENCES: what the plugin does to sound, for example "A three-voice stereo delay."}}
Built with [Soundor](https://soundor.dev).

[Website]({{WEBSITE_URL}}) · [Try it in the browser]({{WEB_DEMO_URL}}) · [Download](https://github.com/soundor/{{REPOSITORY}}/releases/latest)

<!-- Delete "Try it in the browser" if there is no web demo. -->

<!-- Optional, at most three: CI, package version, license. Delete if unused. -->

[![Verify](https://github.com/soundor/{{REPOSITORY}}/actions/workflows/verify.yml/badge.svg)](https://github.com/soundor/{{REPOSITORY}}/actions/workflows/verify.yml)

![{{PRODUCT_NAME}}'s interface]({{SCREENSHOT_PATH, for example ./preview.png}})

## Features

<!-- The audio processing and the controls, as a user sees them. Four to eight
     items; nothing that is not in the latest release. -->

- **{{PROCESSING_FEATURE}}.** {{ONE_SENTENCE}}
- **{{PROCESSING_FEATURE}}.** {{ONE_SENTENCE}}
- **{{INTERFACE_FEATURE}}.** {{ONE_SENTENCE}}

## Getting Started

### Formats and platforms

<!-- Only what the latest release contains. Name planned platforms as not
     released yet, or leave them out. Add the macOS folder below once macOS
     builds are released. -->

| Format | Platforms                                              |
| ------ | ------------------------------------------------------ |
| VST3   | {{PLATFORMS, for example "Linux x86-64, Windows x64"}} |
| Web    | {{BROWSERS: the browsers the web build is tested in}}  |

### Install

Download the zip for your platform from
[the latest release](https://github.com/soundor/{{REPOSITORY}}/releases/latest),
and unzip `{{PRODUCT_NAME}}.vst3` into your VST3 folder: `~/.vst3` on Linux,
`C:\Program Files\Common Files\VST3` on Windows. Then rescan plugins in your
DAW.

{{VERIFICATION: how to check the download, for example SHA256SUMS and gh attestation verify. Delete if the release has neither.}}

### Try it in the browser

Open [{{WEB_DEMO_HOST}}]({{WEB_DEMO_URL}}) and {{FIRST_STEP, for example "press Play"}}.

<!-- Delete this subsection if there is no web demo. -->

## Documentation

The user guide, controls, and keyboard shortcuts are at
[{{DOCS_HOST}}]({{DOCS_URL}}).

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
