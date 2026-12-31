# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Attributors

- **Bert Berrevoets** — Author (2026-08-27)
- **Dependabot** — Dependency updates (PRs #1, #5–#8, #11, #14, #16, #17, #20, #21, #23, #25, #27, #29, #31, #32, #34, #36, #37, #39, 2026-08-27)
- **Claude (Anthropic)** — Co-author (2026-08-27)

## [Unreleased]

### Added

Author: *Bert Berrevoets*

- `.github/dependabot.yml`: weekly npm updates for `ui/` (minor and patch grouped into one PR) and weekly updates for the Dockerfile base image.
  Major updates of `react`, `react-dom`, `@types/react`, `@types/react-dom` and `@mui/material` are ignored until `@docker/docker-mui-theme` supports them.
- GitHub Actions CI ([.github/workflows/ci.yml](.github/workflows/ci.yml)) on pull requests and pushes to `main`, with three jobs:
  `ui` (type-check, build and test), `docker` (multi-arch image build for `linux/amd64` and `linux/arm64`, without pushing) and `markdown` (markdownlint).
  All three are required status checks on `main`.
- Dependabot now also updates the GitHub Actions used by the workflow (weekly).
- [AGENTS.md](AGENTS.md) with instructions for AI coding agents: architecture, commands, dependency and CI constraints, release steps and conventions.
  [CLAUDE.md](CLAUDE.md) imports it, so both Codex and Claude Code read the same file.
- [LICENSE](LICENSE): MIT. The repository was public without one, so by default nobody else could reuse the code.
- [.markdownlint-cli2.jsonc](.markdownlint-cli2.jsonc): `npx markdownlint-cli2 "**/*.md"` now skips `ui/node_modules` locally too,
  as CI already did.

### Changed

Author: *Bert Berrevoets*

- Upgraded `typescript` 4.9 → 7.0 (the native compiler). `tsconfig.json` and `tsconfig.node.json` now use `moduleResolution: "Bundler"`
  and no longer set `esModuleInterop`/`allowSyntheticDefaultImports`, which TypeScript 7 removed. The build output is unchanged.
- Bumped `@types/node` 18 → 24 to match the `node:24-alpine` build image. This also resolves a peer-dependency conflict with Vite 8,
  which requires `@types/node` 20.19 or later, so a fresh `npm install` works again.
- React stays on 18.3 and MUI on 6.5: `@docker/docker-mui-theme` 0.0.13, the latest release, only supports `react` 17–18 and `@mui/material` 5–6.
- Author name in this changelog is now Bert Berrevoets, and the 1.0.0 section lists the author under each section heading.
- Bumped the Dockerfile build image `node:24-alpine` → `node:26-alpine` and `@types/node` 24 → 26 to match (Dependabot, PRs #5 and #7).
- Bumped `vite` 8.2 → 8.3 and `@vitejs/plugin-react` 6.1.0 → 6.1.1 (Dependabot, PR #6).
- Bumped `jest` and `@types/jest` 29 → 30 (Dependabot, PR #8). The repository has no tests yet, so this only affects `npm test`.
- The build output of these Dependabot updates is unchanged.
- Bumped `vite` 8.3.0 → 8.3.1 (Dependabot, PR #11), the first Dependabot PR gated by CI. It also moves the bundler `rolldown` 1.2.6 → 1.2.11,
  so the UI bundle is slightly different (304.50 → 304.48 kB, new asset hash). The type-check, UI build and multi-arch image build all pass in CI.
- Bumped `@types/node` 26.6.2 → 26.6.3 (Dependabot, PR #14). Type definitions only, so the build output is unchanged; the Node major stays at 26.
- Bumped `vite` 8.3.1 → 8.3.2 and `@types/node` 26.6.3 → 26.6.4 (Dependabot, PR #16). Patch releases with no other lockfile changes;
  the type-check, UI build and multi-arch image build pass in CI, and the Node major stays at 26.
- Bumped `@types/node` 26.6.4 → 26.6.5 and `@vitejs/plugin-react` 6.1.1 → 6.1.2 (Dependabot, PR #21). It replaces group PR #19,
  whose `vite` 8.3.4 was already overtaken by the security update in PR #20. The build output is unchanged; the Node major stays at 26.
- Bumped the CI action `DavidAnson/markdownlint-cli2-action` 24 → 25 (Dependabot, PR #23), which brings markdownlint-cli2 0.24.0
  and markdownlint 0.42.0 with stricter checks for several rules. All Markdown files still pass; the extension itself is unaffected.
- `npm test` now runs `jest src --passWithNoTests`, so it passes while there are no tests and can serve as a CI gate.
- Replaced `jest` and `@types/jest` with Vitest 5, which reuses the Vite configuration and compiles TypeScript and JSX without extra setup.
  `npm test` now runs `vitest run --dir src --passWithNoTests`, with the same scope and the same pass while there are no tests.
  Tests import `test` and `expect` from `vitest`. The lockfile shrinks from 442 to 168 packages; the build output is unchanged.
- Bumped `@types/node` 26.6.5 → 26.6.6 (Dependabot, PR #25).
- Brought the AI setup to the current standard: the repo-init blocks in `AGENTS.md`, `.gitignore` and `.gitattributes`, the
  canonical `CLAUDE.md` stub, and Conventions, License and Author sections in the README. `AGENTS.md` gains a short Project
  Overview and the Dependabot routine; its rules that the block now holds moved there. PRs are squash-merged from now on.
- Bumped `@vitejs/plugin-react` 6.1.2 → 6.3.0, `vite` 8.3.5 → 8.3.6 and `vitest` 5.0.5 → 5.1.0 (Dependabot, PR #27). Build and test
  tooling only, within the same majors. It also moves the bundler `rolldown` 1.2.14 → 1.2.16; the lockfile stays at 168 packages.
- Bumped `vite` 8.3.6 → 8.3.8 (Dependabot, PR #29). Build tooling only; the release notes list no breaking changes and no security fixes.
  It also moves the bundler `rolldown` 1.2.16 → 1.2.19, which adds an optional WebAssembly fallback binding (`@rolldown/binding-wasm32-wasi`)
  and its helper packages, so the lockfile grows from 168 to 175 packages.
- Bumped `vitest` 5.1.0 → 5.1.1 (Dependabot, PR #31). Test tooling only, a patch release.
- Bumped `@types/node` 26.6.6 → 26.6.11, `vite` 8.3.8 → 8.4.0 and `vitest` 5.1.1 → 5.1.2 (Dependabot, PR #32). Build and test tooling
  only, within the same majors; the Vite 8.4 release notes list no breaking changes and no security fixes. It also moves the bundler
  `rolldown` 1.2.19 → 1.3.4, whose WebAssembly fallback binding no longer needs its six helper packages, and Vite gains an optional
  Windows-only native addon (`napi-windows-process-start-time`), which its command line uses to report a Vite process that is already
  running for the same project. The lockfile goes from 175 to 170 packages and the UI bundle shrinks from 304.39 to 303.89 kB.
- Bumped `@vitejs/plugin-react` 6.3.0 → 6.3.1 and `vite` 8.4.0 → 8.4.1 (Dependabot, PR #34). Build tooling only, patch releases;
  the release notes list no breaking changes and no security fixes. The plugin's helper `@rolldown/pluginutils` moves 1.0.1 → 1.1.1;
  the bundler `rolldown` stays at 1.3.4 and the lockfile stays at 170 packages.
- Bumped `@types/node` 26.6.11 → 26.6.12 and `vite` 8.4.1 → 8.4.2 (Dependabot, PR #36). Type definitions and build tooling only, patch
  releases; the Vite release notes list no breaking changes and no security fixes. It also moves the bundler `rolldown` 1.3.4 → 1.4.0;
  the lockfile stays at 170 packages and the UI bundle goes from 303.89 to 303.87 kB.
- Bumped `typescript` 7.0.2 → 7.1.2 and `vite` 8.4.2 → 8.4.4 (Dependabot, PR #37). Build tooling only. TypeScript 7.1 is a minor release
  of the native compiler: `ui/src` and `vite.config.ts` type-check without any source or `tsconfig` change, on Linux (CI) and on Windows.
  It adds an optional compiler binary for Android (`@typescript/typescript-android-arm64`), so the lockfile grows from 170 to 171 packages.
  The Vite release notes list no breaking changes and no security fixes; the bundler `rolldown` moves 1.4.0 → 1.5.1 and the UI bundle
  shrinks from 303.87 to 302.60 kB.
- Bumped `@vitejs/plugin-react` 6.3.1 → 6.4.0 and `vite` 8.4.4 → 8.4.6 (Dependabot, PR #39). Build tooling only. The plugin's minor release
  adds an option this project does not use (an experimental React Compiler transform for server-side rendering); the Vite patch releases
  list bug fixes and small improvements, no breaking changes and no security fixes. The bundler `rolldown` moves 1.5.1 → 1.6.0 and the plugin's helper
  `@rolldown/pluginutils` 1.1.1 → 1.1.2; the lockfile stays at 171 packages and the UI bundle shrinks from 302.60 to 301.74 kB.

### Fixed

Author: *Bert Berrevoets*

- The Makefile help for `push-extension` now shows `TAG=0.1` instead of `tag=0.1`. Make variables are case-sensitive, so the lowercase form
  left `TAG` at `latest`, and the push was skipped because that tag already exists.

### Security

Author: *Bert Berrevoets*

- Bumped `source-map-js` 1.2.1 → 1.2.2 (Dependabot, PR #17), fixing a high-severity denial of service from malicious indexed source maps
  (CVE-2026-93749). It is a transitive build-time dependency, so only the lockfile changes; the UI build and image build pass in CI.
- Bumped `vite` 8.3.2 → 8.3.5 (Dependabot security update, PR #20), fixing three flaws in the `launch-editor` code that Vite's dev server
  uses to open files in an editor: a Windows `fs.existsSync()` check bypass (high, CVE-2026-112942), editor CLI flag misinterpretation
  that allows arbitrary commands (medium, CVE-2026-112944) and missing `%` escaping on Windows (medium, CVE-2026-112943).
  Only the dev server is affected; the extension's UI bundle never contained this code. The bump also moves `rolldown` 1.2.11 → 1.2.14,
  so the UI bundle is slightly different (304.48 → 304.45 kB, new asset hash). The type-check, UI build and multi-arch image build pass in CI.
- Removing `jest` (see Changed) clears Dependabot alerts #20 (`deepmerge` prototype poisoning, low, CVE-2026-93753, no patched release),
  #21 (`glob`, medium, CVE-2026-118773, auto-dismissed by GitHub) and #22 (`minimatch` denial of service, medium, CVE-2026-118764).
  All three were development-only and came in through jest 30.5.2, its latest release, so no update could fix them.

## 2026-09-26 — Maintenance release (1.0.1)

### Changed

Author: *Bert Berrevoets*

- Bumped `vite` 3 → 8 and `@vitejs/plugin-react` 2 → 6 in `ui/` (Dependabot, PR #1). The build output is unchanged.
- Binary assets (`*.png`, `*.jpg`, `*.jpeg`, `*.zip`, `*.pdf`, `*.step`, `*.3mf`, `*.stl`) are now stored in Git LFS;
  the history was rewritten to migrate `docs/screenshot.png`.
- The marketplace screenshot label now points at `media.githubusercontent.com`, which serves LFS-backed files
  (`raw.githubusercontent.com` returns the LFS pointer instead of the image).
- Added `.markdownlint.json` (180-character line limit) and ignored `*.code-workspace` files and the local `.claude/` directory.

### Fixed

Author: *Bert Berrevoets*

- The extension detail description (Dockerfile label) and this changelog no longer describe a hardcoded `seq-data` volume;
  they now match the image-based discovery that shipped in 1.0.0.

## 2026-08-27 — First public release (1.0.0)

### Added

Author: *Bert Berrevoets*

- Published the extension image to Docker Hub as `bberrevoets/seqcleanup-extension:1.0.0` (multi-arch: amd64 + arm64).
- Published the source at <https://github.com/bberrevoets/seqcleanup-extension>; the marketplace labels (icon,
  screenshot, publisher URL, additional URLs) now point at hosted GitHub URLs.

- Custom extension icon (`docker.svg`): navy badge with a broom sweeping log lines, replacing the default Docker whale icon.
  Used both as the sidebar tab icon (`metadata.json`) and, embedded as a base64 data URI in the `com.docker.desktop.extension.icon` label, as the Manage-extensions card icon.
- Cleanup button that stops the containers using the selected Seq data volume, removes the `Stream` directory from the volume root,
  and restarts the containers that were running.
- Confirmation dialog before deletion and a step-by-step progress log in the extension UI.
- Changelog content in the `com.docker.extension.changelog` Dockerfile label, shown in Docker Desktop's extension detail dialog.
- Marketplace metadata labels: detailed description (Details tab) and categories (`volumes,utility-tools`).
  Screenshots, publisher URL, and additional URLs remain TODO until the project has a public home (see the TODO in the `Dockerfile`).

### Changed

Author: *Bert Berrevoets*

- `make push-extension` now passes `--provenance=false --sbom=false`, so the pushed manifest list contains only the
  real platforms (no `unknown/unknown` attestation entries).
- The volume is no longer hardcoded: the extension discovers Seq containers by image (`datalust/seq`), reads the
  volume mounted at `/data`, and asks which instance to clean when several are found. Bind-mounted data
  directories are supported as well.
- Converted the extension to UI-only: removed the template Go backend, its Unix-socket wiring (`vm` section in `metadata.json`, Go build stage in the `Dockerfile`), and `docker-compose.yaml`.
  The final image is now built `FROM scratch`.
- Rewrote `README.md` to describe the actual extension instead of the `docker extension init` template.

### Fixed

Author: *Bert Berrevoets*

- Corrected the extension title from "Seq Cleaneup" to "Seq Cleanup" in `metadata.json` and the `Dockerfile` labels.
