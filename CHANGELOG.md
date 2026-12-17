# Changelog

Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## [1.0.9](https://github.com/xyzzylabs/setup-zig/compare/v1.0.8...v1.0.9) (2026-12-17)


### Fixed

* **deps:** bump semver from 7.8.5 to 7.8.6 ([#55](https://github.com/xyzzylabs/setup-zig/issues/55)) ([79e8b36](https://github.com/xyzzylabs/setup-zig/commit/79e8b362f8980d91f15ed46e5a8e1313802df483))

## [1.0.8](https://github.com/xyzzylabs/setup-zig/compare/v1.0.7...v1.0.8) (2026-12-02)


### Fixed

* **deps:** bump fast-xml-parser from 5.12.0 to 5.12.1 ([#49](https://github.com/xyzzylabs/setup-zig/issues/49)) ([18c86d1](https://github.com/xyzzylabs/setup-zig/commit/18c86d1f9a6fa56681876cb5bbe583421d238f27))

## [1.0.7](https://github.com/xyzzylabs/setup-zig/compare/v1.0.6...v1.0.7) (2026-11-12)


### Fixed

* **deps:** bump fast-xml-parser from 5.8.0 to 5.12.0 ([#41](https://github.com/xyzzylabs/setup-zig/issues/41)) ([0db4d48](https://github.com/xyzzylabs/setup-zig/commit/0db4d48013002a3b15b29a46e2829201820e76b3))

## [1.0.6](https://github.com/xyzzylabs/setup-zig/compare/v1.0.5...v1.0.6) (2026-10-27)


### Fixed

* **deps:** bump undici from 6.29.0 to 6.29.1 ([#35](https://github.com/xyzzylabs/setup-zig/issues/35)) ([53bd2a8](https://github.com/xyzzylabs/setup-zig/commit/53bd2a8b3ffb6363a4d36561dad50154f2464335))


### Documentation

* update README examples to Zig 0.17.0 ([#36](https://github.com/xyzzylabs/setup-zig/issues/36)) ([26bb77b](https://github.com/xyzzylabs/setup-zig/commit/26bb77bc014264a7e2f43d146b6290b9ad944f1e))

## [1.0.5](https://github.com/xyzzylabs/setup-zig/compare/v1.0.4...v1.0.5) (2026-10-05)


### Fixed

* **deps:** bump @actions/cache to 6.3.0, undici to 6.29.0 and dev-deps ([#29](https://github.com/xyzzylabs/setup-zig/issues/29)) ([0a807f3](https://github.com/xyzzylabs/setup-zig/commit/0a807f35792bdf4a92c4604066e1af10f6a11204))

## [1.0.4](https://github.com/xyzzylabs/setup-zig/compare/v1.0.3...v1.0.4) (2026-09-09)


### Fixed

* retry version-index fetches and treat timeouts as transient ([#20](https://github.com/xyzzylabs/setup-zig/issues/20)) ([7d1bd82](https://github.com/xyzzylabs/setup-zig/commit/7d1bd828becaf8e5fcf08e5b759ba4269be8839d))

## [1.0.3](https://github.com/xyzzylabs/setup-zig/compare/v1.0.2...v1.0.3) (2026-08-21)


### Fixed

* **deps:** bump @actions/cache to 6.2.0 and dev-deps; adapt to @types/node 26 ([#14](https://github.com/xyzzylabs/setup-zig/issues/14)) ([ee9dc3b](https://github.com/xyzzylabs/setup-zig/commit/ee9dc3b36d5e8d729f070fba62d6c1cf1283ce7e))
* **deps:** bump brace-expansion to 1.1.18 ([#8](https://github.com/xyzzylabs/setup-zig/issues/8)) ([4b0bd01](https://github.com/xyzzylabs/setup-zig/commit/4b0bd01c32aaaa5311e3f21d1aef5fc0adf99bc2))

## [1.0.2](https://github.com/xyzzylabs/setup-zig/compare/v1.0.1...v1.0.2) (2026-07-09)


### Fixed

* **deps:** bump @actions/cache to 6.1.0 to resolve undici advisory ([#7](https://github.com/xyzzylabs/setup-zig/issues/7)) ([ed5b607](https://github.com/xyzzylabs/setup-zig/commit/ed5b6073162f03f30994d993024b65f836dbecd7))


### Documentation

* correct README claim that dist/ is not committed ([#3](https://github.com/xyzzylabs/setup-zig/issues/3)) ([81642f2](https://github.com/xyzzylabs/setup-zig/commit/81642f230e83bc7d737b02d5b4144696304b3518))

## [1.0.1](https://github.com/xyzzylabs/setup-zig/compare/v1.0.0...v1.0.1) (2026-06-03)


### Fixed

* decouple the bundle from the package version ([1576eb3](https://github.com/xyzzylabs/setup-zig/commit/1576eb3931a524a696e47c017f5619e4ec327753))


### Build

* bundle action with @vercel/ncc and stop vendoring node_modules ([42e8d28](https://github.com/xyzzylabs/setup-zig/commit/42e8d289a60bc271f0e9eadcd7df8c826a09d39b))
* drop ncc --minify for reproducible cross-Node bundles ([9e61566](https://github.com/xyzzylabs/setup-zig/commit/9e61566f15a2c5289f27f3ec658cc27fc9b5edd6))

## [1.0.0](https://github.com/xyzzylabs/setup-zig/compare/v1.0.0...v1.0.0) (2026-06-01)


### Added

* independent v1 — TypeScript/ESM rewrite on Node 24 ([0d679f1](https://github.com/xyzzylabs/setup-zig/commit/0d679f107035775d33caf7bbf677bcead56ca5d3))


### Fixed

* handle new tarball name format as of 0.14.1 ([7dccf5e](https://github.com/xyzzylabs/setup-zig/commit/7dccf5e6d09267c55f815f2db29495f30ba2ebca))


### Performance

* cancel losing mirror downloads when the race resolves ([8305478](https://github.com/xyzzylabs/setup-zig/commit/830547893540b56a224fbd4e2cfee02c3376d497))

## [1.0.0] - 2026-06-01

Initial release as an independent project. The codebase originated as a
fork but has diverged significantly and is no longer tracking any other
repository. Highlights:

### Added

- `zig-version-file` input: read the version from any file (`.zigversion`,
  `.tool-versions`, etc.).
- `libc` input: select `glibc` or `musl` tarballs on Linux runners.
- `zig-version`, `mirror-used`, and `cache-hit` step outputs.
- `branding:` block so the marketplace listing renders with an icon and
  color.
- TypeScript codebase, ESM end-to-end (`"type": "module"`). Node 24's
  native TypeScript stripping runs `src/main.ts` directly — there is no
  build step and no committed `dist/`. [tsgo][tsgo]
  (`@typescript/native-preview`) is used only for type checking
  (`tsgo --noEmit`).
- Bundled fallback mirror list at `data/fallback-mirrors.json`.
- Job summary table listing every mirror attempt, status, and duration.
- `restore-keys` on the global Zig cache so PR builds warm from main.
- Mirror-list response cached under the actions cache (6 hour TTL).
- Top-3 mirrors are raced in parallel (`Promise.any`) before sequential
  fallback.
- Real ZON value extractor (`src/zon.ts`); comments and nested structs no
  longer confuse `minimum_zig_version` detection.
- Streaming BLAKE2b hash for minisign verification.
- Cached tarballs are re-verified against their stored `.minisig` sidecar
  before being trusted.
- Defensive JSON shape checks on `ziglang.org/index.json` and the Mach
  versions JSON.
- 5 second timeout on the mirror list fetch.
- Workflow name included in cache key so two callers of the same reusable
  workflow do not share a cache scope.
- `engines: { node: ">=24" }` in `package.json`.
- `SECURITY.md`, `CONTRIBUTING.md`, `CODEOWNERS`, Renovate config,
  CodeQL workflow.
- CI hardening: every job uses `step-security/harden-runner`, every
  workflow has explicit `permissions:` and a `concurrency` group, every
  third-party action is pinned by commit SHA with a version comment.
- `.editorconfig`, `.npmrc` (engine-strict).
- Unit tests under `test/` using `node:test` and Node 24's native
  TypeScript type stripping (no transform step for tests). Coverage:
  `parseVersion`, `versionLessThan`, `getTarballName`, ZON parsing + a
  round-trip property test over printable strings, minisign roundtrip
  with synthetic keys, schema validators, and race-then-fallback
  semantics (fast wins, all-fail sequential fallback, error path).
- Dedicated mirror-race helper at `src/race.ts` (generic
  `raceThenFallback`) and schema validators at `src/schema.ts` for the
  JSON shapes we consume.
- Per-mirror automatic retry with jittered backoff on transient
  failures (5xx, abort, network reset). Deterministic failures
  (signature mismatch, filename mismatch) skip the retry.
- `.gitignore`.

### Changed

- Action runtime is `node24` (Node 20 is deprecated by GitHub Actions; EOL
  April 2026).
- `?source=` query tag is derived from `package.json` (`setup-zig/<version>`)
  rather than hardcoded.
- Mirror URL parsing uses `new URL()` and a case-insensitive host check.
- `cache-size-limit` is validated; non-numeric or negative values fail loudly.
- Minisign signature fetch checks `response.ok` and falls through on HTTP
  errors instead of attempting to parse the error body.

### Fixed

- The `dirSize` helper in `post.ts` now binds `err` in its inner `catch`.
  Previously every per-file stat failure threw `ReferenceError`, the real
  error was masked, and the function returned `0`, causing the
  `cache-size-limit` check to silently never fire when any file was
  unstatable.

### Removed

- Forgejo Actions support and the related mirror notice.

[tsgo]: https://github.com/microsoft/typescript-go
