# Changelog

## [Unreleased]

### Added
- **8-language source discovery and offline symbol extraction (`src/delivery.ts`, `src/impact.ts`, `src/release-notes.ts`)** — extracted shared `SOURCE_EXTENSIONS`, `isSourceFile()`, and `isRuntimeSourceFile()` helpers across `changeContext()`, `analyzeDocUpdates()`, and `summarizeChanges()` so `.java`, `.kt`/`.kts`, `.swift`, `.tsx`, and `.jsx` changes are included alongside TypeScript, JavaScript, Python, C#, Go, Rust, and `.an5` schemas (excluding `Package.swift`, `*.gradle.kts` manifests, and test paths from runtime classification), and extended offline `symbols()` extraction to cover public/exported declarations across all 8 languages and `.an5` schemas; updated `README.md` and added coverage in `test/release-notes.test.js`.

### Security
- Updated `ui/package.json` and `ui/package-lock.json` `vite` requirement to `^8.4.4` to address critical advisory `GHSA-p4f5-76q4-ffq7`.

## [0.2.1] - 2026-11-28

### Added
- Collect commits since the previous release for versioned changelogs, with `--since <ref>` to override the boundary.

### Changed
- Generate commit messages from current source and new files, with specific file/API summaries when an LLM is unavailable or returns generic output.
- Generate release notes independently of commit messages, retaining breaking-change migration details.

### Fixed
- Promote `Unreleased` notes into dated releases, deduplicate repeated entries, and preserve unrelated pending notes for selected-file releases.
- Determine release boundaries from committed changelog history so a prepared next-version header cannot hide unreleased commits.

## [0.2.0] - 2026-10-04

- Preserve already staged deletions when resuming a selected-file release after a validation failure.

### Changed
- The UI palette now resolves from the `an5Brand` tokens. `--color-primary` was
  `#a855f7` and `--color-accent` was `#06b6d4`, neither of which is an AN5 brand
  colour; they are now the brand indigo and cyan, and the legacy `.btn-primary` /
  `.btn-accent` gradients in `public/style.css` use the brand gradient.
- The favicons in `public/` and `ui/public/` are generated from the brand tokens
  instead of hand-copied SVGs that drew the wordmark as live text.
- `npm test` also runs `brand:check`, which fails if a favicon or stylesheet drifts
  from `an5Brand/tokens.json`.

- Reject malformed SemVer prerelease/build identifiers before release and honor `--skip-llm` during interactive code review.

### Added
- Rename preview mode to `--preview` and the workspace command to `npm run preview`;
  remove the previous flag and workspace script alias.
- Reconcile docs with changed source, Git diff, and package commands through
  `--update-docs`; reuse the same updater in CLI, sync, and Web UI.
- Deliver selected paths with `--files` and reviewed notes with `--changelog-file`.
- Set npm/lockfile and synchronized static Python versions with `--version`.
- Verify tag CI, recognized npm/PyPI artifacts, and GitHub Releases using
  `--verify-release`; expose version/tag/docs/verification controls in the UI.

### Fixed
- Keep preview read-only, including workspace submodule checkouts and build steps.
- Propagate failed checks, commits, pushes, tags, and documentation generation.
- Generate changelog notes from the diff and preserve existing release history.
- Create missing guides, deduplicate doc targets, and preserve deleted guides.
- Preserve unrelated edits during selected-file delivery and reject staged/output
  conflicts; verify child commits are reachable before a parent push.
- Report local commits, pushes, and verified releases separately in the UI.
- Pass command arguments directly on Unix and fail on signal-terminated commands.

- Stage tracked build artifacts inside ignored directories without including ignored, untracked build output.

## [0.1.1] - 2026-08-19

- chore: update build

## [0.1.0] - 2026-07-04

- Initial release
  - CLI for release automation
  - LLM-powered commit messages
  - Workspace orchestration (ws command)
