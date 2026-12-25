# Architecture

Read this before changing how the artwork is built, what the package exports or how a release runs.
Terms in bold are defined in [CONTEXT.md](../CONTEXT.md), and the reasons behind the font and the
outliner are in [ADR 0001](adr/0001-the-name-stays-as-text-in-the-artwork.md).

## Overview

This repository holds the vipengele logo, mark and wordmark, and publishes them to npm as
`@vipengele/brand`. A person edits an **Artwork source**; the build turns the sources into the
**Published set** of vectors and rasters, and a release puts it on npm. The package is files only: it has no code
to import and no runtime dependencies.

```mermaid
flowchart LR
  src["assets/src: SVG with live text"] --> svg[build-svg.js]
  fonts["assets/fonts: Poppins Bold"] --> svg
  svg --> distsvg["dist/svg: outlined vectors"]
  distsvg --> png[build-png.js]
  png --> distpng["dist/png: rasters, favicon.ico"]
  distsvg --> npm["@vipengele/brand on npm"]
  distpng --> npm
```

## Code map

`source/brand/` is the one **Project**, a pnpm workspace. Its one package is
`source/brand/packages/brand/`, and the paths below are inside it unless they start with a dot.

| Where | Purpose | Reads |
|---|---|---|
| `assets/src/` | the artwork, edited by hand | nothing |
| `assets/fonts/` | Poppins Bold and its licence, for the outliner only | nothing |
| `assets/tools/build-svg.js` | **Outlining**: `<text>` becomes `<path>`; a file with no text is copied as it is | `assets/src/`, `assets/fonts/` |
| `assets/tools/build-png.js` | renders the rasters named in the manifest at its top, and assembles `favicon.ico` | `dist/svg/` |
| `package.json` | the `exports` map, which is the package's whole interface | `dist/` |
| `README.md` | the brand guidance and the engineer's reference | nothing |
| `.github/workflows/ci-build.yml` | lint, format check and build on every change | the project |
| `.github/workflows/release.yml` | checks the tag, builds, publishes | the project, `docs/release-notes/` |

The other workflows are rendered by `gt` from `.gt-repo.yaml` and are not edited here.

## Invariants

- **Invariant:** a lockup carries the name as live `<text>` in `assets/src/`, never as outlined paths.
  (ADR 0001)
- **Invariant:** no published vector depends on an installed font: a vector with text reaches `dist/`
  only through the outliner. (ADR 0001)
- **Invariant:** the published package contains no font software. (ADR 0001; `files` in `package.json`)
- **Invariant:** `assets/fonts/` stays committed, because the build needs it. (ADR 0001)
- **Invariant:** a font weight missing from `FONT_SPECS` fails the build. No other face is substituted.
  (ADR 0001, `ensureFont` in `build-svg.js`)
- **Invariant:** generated output is never committed. (ADR 0001, `source/brand/.gitignore`)
- **Invariant:** rasters are rendered from `dist/svg/`, never from `assets/src/`.
  (`assets/tools/README.md`)
- **Invariant:** a raster is published only by being named in the manifest in `build-png.js`.
  (`assets/tools/README.md`)
- **Invariant:** the package publishes no design tokens, in any form. A product interface takes its
  colours from `@vipengele/react-tokens`. ([CONTEXT.md](../CONTEXT.md))
- **Invariant:** the package has no runtime dependencies and no barrel that re-exports its files.
  (the package `README.md`)
- **Invariant:** the package `README.md` is the only brand guidance document. (the package `README.md`)
- **Invariant:** a published SVG contains no script, event handler, embedded HTML or external
  reference, because products may embed it in their pages. ([threat model](THREAT_MODEL.md))
- **Invariant:** every non-private package in the project is released at one version. (`release.yml`,
  which fails otherwise)
- **Invariant:** a release is the merge of a toleo release pull request on `main`, and no workflow
  publishes from a tag. `release.yml` does not meet this yet: it starts from a tag
  `<project>@vX.Y.Z`. [#35](https://github.com/vipengele/brand/issues/35) tracks the change.

## Boundaries

The build reads and writes local files. It uses the network only when the committed font is missing.
CI and the release meet GitHub and the npm registry. What crosses and who is trusted is in the
[threat model](THREAT_MODEL.md).

## Cross-cutting concerns

- **Failure**: a build script that cannot finish a file prints the error and exits non-zero, so CI and
  the release stop.
- **Testing**: there is no test suite. A successful build is the check, and `.lydite/components.yml`
  declares the package build-only. Whether the artwork looks right is seen only by building locally and
  looking.
- **Lint and format**: Biome covers the scripts and configuration, not the SVG files.

## What this is not

- Not a design system: it has no components, theme or tokens.
- Not a font distribution: a consumer who sets text in Poppins gets the font from Google Fonts.
- Not a rasterising service: it does not make sizes on demand.
