# Documentation

How a Soundor README is written. A README is for someone discovering the
project: what it is, how to start, and where to read more. Instructions for
maintainers (releasing, deploying, internals) belong in their own files.

Start from a template in [`templates/`](../templates): framework, library, or
audio plugin.

## README structure

Sections come in this order. Leave out a section that has nothing to say,
except **Ecosystem** and **License & Branding**, which every README has.

| #   | Part                        | Heading                 |
| --- | --------------------------- | ----------------------- |
| 1   | Official product logo       | none                    |
| 2   | Concise product description | none                    |
| 3   | Primary links               | none                    |
| 4   | Essential badges, if useful | none                    |
| 5   | Screenshot or preview       | none                    |
| 6   | Features                    | `## Features`           |
| 7   | Getting Started             | `## Getting Started`    |
| 8   | Documentation               | `## Documentation`      |
| 9   | Development                 | `## Development`        |
| 10  | Contributing                | `## Contributing`       |
| 11  | Ecosystem                   | `## Ecosystem`          |
| 12  | License & Branding          | `## License & Branding` |

Parts 1 to 5 form the header, before the first heading. Project-specific
sections (a table of runtimes, an icon collection list) go between
**Features** and **Getting Started**, or as `###` subsections.

## Logo

- Use the project's official logo from its `assets/brand` directory, unmodified.
  Never redraw, recolour, or crop it.
- Provide both themes with `<picture>`: the `-on-dark` lockup for dark mode,
  the default lockup otherwise.
- Set `height="64"` and no width; every Soundor lockup has the same viewBox
  height, so they appear at the same scale.
- Left-align it and put no heading after it: the logo's `alt` text, the product
  name, is the title. Leave one blank line after `</picture>`.

```html
<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="assets/brand/soundor-orbit-logo-on-dark.svg"
  />
  <img
    alt="Soundor Orbit"
    src="assets/brand/soundor-orbit-logo.svg"
    height="64"
  />
</picture>
```

## Description and primary links

- One or two sentences, in plain language, that say what the product does and
  for whom. Then, if needed, one short paragraph on how it works.
- Primary links follow on one line, separated by `·`: the website first, then
  the documentation, demo, or download. Three links at most.

## Naming and terminology

- Products are named **Soundor**, **Soundor Components**, **Soundor Icons**,
  **Soundor Orbit**, **Soundor Prism**. After the first mention, a product can
  be shortened to its own name ("Orbit"); the framework is always "Soundor".
- Use package names (`@soundor/components`) in code formatting, only where the
  package itself is meant.
- Write **VST3**, **WebAssembly**, **React**, **TypeScript**, **Rust**,
  **Node.js**, **pnpm**, and **GitHub** as their projects do.
- Say "audio plugin" for what users install and "plugin UI" for its
  interface. A runtime is the "VST3 runtime" or "web runtime".
- Name third-party projects only for compatibility or attribution, never as if
  they endorsed Soundor.

## Headings

- Use `##` for sections and `###` for subsections. A README has no `#` heading
  after the logo.
- The standard section names above are used exactly, in Title Case.
  Other headings use sentence case ("Two runtimes, one UI").
- Do not number headings or add emoji to them.

## Links

- Use descriptive link text (`the [getting started guide](…)`), never "here"
  or a bare URL.
- Link to the website for user documentation, and to repository files with
  relative paths (`[BRANDING.md](BRANDING.md)`).
- Link to other Soundor repositories by their canonical URL,
  `https://github.com/soundor/<repository>`.
- Check every link before merging.

## Badges

Badges are optional. Use at most three, in one line after the primary links,
and only ones that tell a user something: CI status, the published package
version, the license. No badges for downloads, stars, or social media.

```md
[![Verify](https://github.com/soundor/<repository>/actions/workflows/verify.yml/badge.svg)](https://github.com/soundor/<repository>/actions/workflows/verify.yml)
```

## Screenshots

- Products with an interface (audio plugins, a component library) should show
  one screenshot or preview, after the header links.
- Store it in the repository (`preview.png` or `assets/`), at 2× resolution,
  at most 1600 px wide, with `alt` text that describes what it shows.
- Show the released product, not mockups. Replace the image when the interface
  changes noticeably.

## Installation commands and code examples

- Put commands in fenced `sh` blocks, one command per line, with no `$` prompt.
  Comments after a command explain what it does.
- Use pnpm in every command. Mention other package managers only where the
  project supports them.
- Code examples must be complete enough to run or paste into a project, and
  use the current public API. Fence them with the language (`tsx`, `ts`,
  `rust`, `sh`).
- Keep the README example short (around 30 lines); longer ones go in the
  documentation.
- State requirements (Node.js, Rust, platform toolchains) by major version,
  and link to the file or page that pins them, instead of repeating exact
  versions.

## Ecosystem section

Every Soundor README ends, before **License & Branding**, with the same table.
The current project is shown in bold, not linked.

```md
## Ecosystem

| Project                                                     | Description                                                              |
| ----------------------------------------------------------- | ------------------------------------------------------------------------ |
| [Soundor](https://github.com/soundor/soundor)               | A framework for building audio plugins with React, TypeScript, and Rust. |
| [Soundor Components](https://github.com/soundor/components) | A UI component library designed for audio applications.                  |
| [Soundor Icons](https://github.com/soundor/icons)           | Open-source icon collections for Soundor applications.                   |
| [Soundor Orbit](https://github.com/soundor/orbit)           | A three-voice stereo delay.                                              |
| [Soundor Prism](https://github.com/soundor/prism)           | A parametric equalizer with real-time spectrum analysis.                 |
```

These descriptions are canonical: the [organization profile](../profile/README.md)
uses the same ones. When a project is added, renamed, or redescribed, update
this table, the profile, and the templates together. The tables are maintained
by hand.

## License & Branding

- State the license with a link to `LICENSE`: `[MIT licensed](LICENSE)` or
  `licensed under the [GNU AGPL v3](LICENSE)`. Use the license the repository
  actually has; never infer it from the project type.
- Say that the Soundor names and logos are not covered by the software license,
  and link the logos' notice (`assets/brand/LICENSE.md`), the repository's
  `BRANDING.md`, and the [Soundor Brand Guidelines](https://soundor.dev/brand).
- Keep every project-specific legal notice: third-party attribution, font and
  icon licenses, earlier license grants, and the history of a license change.
  The template's wording is a minimum, not a replacement.
- Do not call a name or logo a registered trademark.

## Supporting files

| File              | When                                                                          |
| ----------------- | ----------------------------------------------------------------------------- |
| `LICENSE`         | Always.                                                                       |
| `BRANDING.md`     | Always, when the repository carries Soundor names or logos.                   |
| `AGENTS.md`       | Recommended: commands and rules for coding agents.                            |
| `CONTRIBUTING.md` | When contributing needs more than the README's Development section.           |
| `RELEASING.md`    | When the repository releases something and the process is more than a script. |

Do not add a file only because it appears here. Link supporting files from the
README section they extend, instead of repeating their contents.
