# Threat model

Read this before writing, reviewing or triaging code that touches the build, the workflows, secrets or
the published files. To report a vulnerability, see [SECURITY.md](../SECURITY.md).

## What this is and where it runs

This repository builds static brand artwork, SVG, PNG and ICO files, and publishes it to npm as
`@vipengele/brand`. The two build scripts in `source/brand/packages/brand/assets/tools/` run on a
contributor's machine and in GitHub Actions. Nothing is deployed, nothing listens on a network, and the
package runs no code where it is installed.

## What we protect

1. The ability to publish `@vipengele/brand`, and the provenance attestation that says a version came
   from a commit here. Products that install the package show what it contains.
2. The credentials in the workflows: the npm OIDC exchange in `release.yml`, and the GitHub App key in
   `dependabot-auto-merge.yml`, which can merge pull requests.
3. The integrity of the artwork.

It holds no personal data and stores no npm secret.

## Who is trusted

- **The maintainers of this repository**, to merge, to release and to configure it.
- **Whoever runs the build**, with their own machine and account.
- **The owner's own tools**, `gt`, `lydite` and `toleo`, which CI runs.

Trust in a party does not extend to the content of a change under review. That is untrusted whoever
wrote it. Forks, issue text and anything fetched from the network are untrusted too.

## Rules

- **A published SVG is inert.** It never contains a script, an event handler, embedded HTML or an
  external reference. Products may embed these files in their pages, where such content would run or load
  with the page. This covers `assets/src/` and whatever the build scripts write.
- **A stored secret is used only through a GitHub environment that is protected to `main`.** The
  `GITHUB_TOKEN` a job receives is not a stored secret.
- **A release comes from `main`**, by merging a toleo release pull request, never from a tag. The release
  workflow does not meet this yet, and [#35](https://github.com/vipengele/brand/issues/35) tracks it: a
  finding whose whole content is that releases start from a tag is deferred to that issue.

## Untrusted input

| Input | Enters at | Before it is used |
|---|---|---|
| Code run by dependencies in the release build | the `build` job of `.github/workflows/release.yml` | the job has a read-only token, no publish credential, and does not leave a token in the checkout |
| The build artefact | the `publish` job of `.github/workflows/release.yml` | unpacked outside the checkout, and refused if it holds a file outside a package's `dist/`; manifests come from the job's own checkout |
| New dependency versions | `source/brand/pnpm-lock.yaml` | a seven-day wait, no fall in trust evidence and no git or tarball sources (`source/brand/pnpm-workspace.yaml`); CI installs from the frozen lockfile |
| The release tag name | the `tag` job of `.github/workflows/release.yml` | matched against `<project>@vX.Y.Z` before it is used in a path |

## Mechanisms to reuse

- **Publishing** goes through npm trusted publishing in the `publish` job, under the `npm-release`
  environment. A long-lived npm token is never added.
- **The job that publishes runs no dependency code**: it installs and publishes with
  `--ignore-scripts`, and everything a package ships is built in the job that holds no credentials.
- **A third-party action** in `ci-build.yml` and `release.yml` is pinned to a full commit SHA.
- **A value in a script of those two workflows** arrives through `env:` or a runner variable,
  not as an expression inside `run:`.

## Logs

Opaque internal IDs may be logged, IP addresses may be in server logs and audit records, and a request or
user object only when redacted. Credentials, session and reset tokens, and contact details such as email
addresses never are.

An API method that takes an ID assumes the ID is opaque, and so safe to log. Passing a contact detail as an
ID is the caller's error.

The build scripts print file names and errors.

## Accepted risks

| Risk | Why it is accepted | Holds as long as |
|---|---|---|
| A compromised build tool could alter the published artwork, because nothing checks the content of the generated files | the output is images, and the guards are proportionate to that | all four stay: the seven-day wait on new versions, the locked dependency list, no fall in trust evidence, and no publish credential in the build job |
| CI runs the owner's own tools at moving versions, such as `gt@v5` | they have the same owner as this repository | the owner stays the same, and every third-party action or download is pinned |
| Minor and patch dependency updates merge without a person reading them | the wait gives a bad release time to be noticed | the waiting period and the passing checks stay, and a major update needs a person |
| Once added, a dependency is trusted in every job, its install scripts included, even where a job publishes or signs | adding a dependency means vetting it | it was vetted when it was added |

## Judging a finding

1. Does the attacker it needs already hold a trusted position above, without going through a change
   under review? Then it is a correctness bug at most, not a vulnerability.
2. Does untrusted input reach something it can harm, without the handling stated above? Then it is a
   vulnerability.
3. Is its whole harm an accepted risk, under the stated condition? Then it is settled.
4. Is it not covered here? Say so, and judge it on its own.
