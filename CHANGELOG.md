# Changelog

All notable changes follow Keep a Changelog and Semantic Versioning.

## Unreleased

### Changed

- Run CI with this repository's own `scripts/check.sh` and standard tools
  pinned in `tools/go.mod`: `go vet`, race-enabled tests, glippy, govulncheck,
  gosec, gitleaks and apidiff, with PostgreSQL as a service container. The
  repository no longer depends on go-library-tools; `.golib.yaml`,
  `modules.json`, `packages.json`, the Makefiles, the cspell setup, the API
  text baselines and the `.verification` evidence are removed.

## [6.0.0] - 2026-10-23

### Changed

- Move the module to `github.com/faustbrian/go-localized/v6` and adopt
  `go-api-query/v5`, `go-http-client/v3`, `go-international/v5` and
  `go-validation/v3`; tests use `go-config/v3`. Text, matching, encoding and
  persistence behaviour are unchanged.

### Removed

- Remove the `localizedconfig`, `localizedhttpclient`, `localizedquery`,
  `localizedvalidation` and `localizedwire` packages. Their implementations
  moved unchanged into `adapters/config`, `adapters/httpclient`,
  `adapters/query`, `adapters/validation` and `adapters/wire`, which now own
  the named types and errors instead of aliasing them. Selectors change
  with the package identifier (for example `localizedconfig.Text` becomes
  `config.Text`) unless the old identifier is kept as an import alias. Published v5 releases
  keep the former paths; only the latest major receives security fixes.

## [5.0.2] - 2026-10-14

### Fixed

- Preserve retained translations when Remove or Filter selects a subset of
  a value admitted above default limits. Canonical order, present-empty values
  and receiver immutability are retained; content-changing transforms preserve
  their existing output limits. [d497fff694](https://github.com/faustbrian/go-localized/commit/d497fff69470a3efcb2de8867d4910475c260eee)

### Changed

- Clarify construction/callback ownership, selection/resource-limit scope and
  adapter boundaries. Align contributor tooling and standalone adoption
  guidance with the configured public verifier. [739ae5f744](https://github.com/faustbrian/go-localized/commit/739ae5f744d5204a4353d2a55e729313f7a713fe), [e3847ed734](https://github.com/faustbrian/go-localized/commit/e3847ed73478fdee1a7526f1bd429e47fdf5bad0), [a952552a07](https://github.com/faustbrian/go-localized/commit/a952552a073ba1162bf81fe0ee660d4f260734fd)
- Maintain bounded authenticated CI/source-documentation assurance and shared
  repository policy without changing the public API or dependency selection.
  [c438087be4](https://github.com/faustbrian/go-localized/commit/c438087be432a6ce110ae47c97778b4357785f9a), [79b5eead28](https://github.com/faustbrian/go-localized/commit/79b5eead2878e62a2285d9fb1ca7a1123c28bfc9), [a231c5c60d](https://github.com/faustbrian/go-localized/commit/a231c5c60db231626b15094e58f5dbf5ce75c503), [3a5d2c03f8](https://github.com/faustbrian/go-localized/commit/3a5d2c03f81b611d24e4045de4fffb35af7c1d80), [7c08afd18f](https://github.com/faustbrian/go-localized/commit/7c08afd18fe862b4be1992adcc3c00de0e5488fe)

## [5.0.1] - 2026-10-09

### Changed

- Use Go 1.27.2 for development and CI with compiler-compatible source
  tooling, preserving the public Go 1.27.0 minimum. Rebuild applications
  with a patched toolchain to receive standard-library security fixes.

## [Unreleased]

### Changed

- List `LastWins` and `RightWins` explicitly in the duplicate and merge
  switches for the Golib lint floor. Construction and merge results are
  unchanged.

- Clarify construction and callback ownership, exact versus approximate selection,
  adapter boundaries and resource-limit scope. Document existing default-limit
  transform failures and entry-array/surrogate decoding limitations without
  changing runtime behavior or specification requirements.

- Prepare the root `github.com/faustbrian/go-localized/v4` module to adopt
  API Query v4 values, operators and predicates in both canonical and retained
  query adapters. International v3 and Validation v2 identities remain unchanged.
  Preserve the v1–v3 API projections; v4 publication and consumer qualification
  remain pending.
- Use the published Config v2.0.0 decoder for configuration-hook integration
  coverage. The localized config hooks and retained adapter aliases keep their
  existing public types and decoding behavior.
- Prepare the official `github.com/faustbrian/go-localized/v3` module with
  API Query and International v3.0.0 nominal identities while retaining
  Validation v2.0.0. Migrate locale and query imports together; all 16 package
  paths move to `/v3`, including canonical and retained adapters. Text
  algorithms, encoded formats and resource ownership remain unchanged.
  Preserve the v1 and v2 API projections and select a separate v3 projection.
- Prepare the official `github.com/faustbrian/go-localized/v2` module on main
  with published API Query, Validation and International v2.0.0 dependencies.
  Applications must migrate the nominal locale, query and validator imports
  together. Text algorithms, retained adapter aliases and encoded formats are
  unchanged; v1 remains independently available at its existing tags.
- Preserve the v1 API projection and select a separate v2 projection.

## [5.0.0] - 2026-10-07

### Changed

- Adopt published International v4.0.0, HTTP Client v2.0.0 and Wire v3.0.0
  through the root `github.com/faustbrian/go-localized/v5` module. Migrate
  locale tags, request specs/layers and codec options together in canonical
  and retained adapters. API Query v4, Validation v2 and Config v2 remain
  selected; value semantics, encoded formats and historical API projections
  are preserved. See the [migration guide](docs/migration.md) for the
  coordinated import changes.

## [1.1.2] - 2026-09-30

### Fixed

- Enforce existing JSON, entry-array and collection budgets before further
  parsing or allocation, including config and normalized PostgreSQL rows.
- Reject fallback graphs beyond their longest-path depth or source-count
  budget, and bound shared-graph resolution to one visit per chain.
- Return a privacy-safe error for nil localized PostgreSQL codec destinations
  instead of panicking.

### Security

- Document trust boundaries, residual-risk owners and coordinated reporting.
  Valid encodings and public APIs remain unchanged; oversized inputs and
  invalid fallback graphs can now fail earlier.

## [1.1.0] - 2026-09-09

### Added

- Add target-oriented `adapters/config`, `adapters/httpclient`,
  `adapters/query`, `adapters/validation`, and `adapters/wire` entry points.
  Existing `localized*` imports retain their public types, errors, defaults,
  ownership, serialization, and runtime behavior.

### Changed

- Use the public `go-http-client` and `go-international` v1.1.0 contracts for
  canonical adapter composition and locale identity.

- Adopt the checksum-verified `go-library-tools` v1.6.1 CLI and immutable
  reusable workflow so pull requests use proportional local checks while
  online specification monitoring remains scheduled.
- Advance consumer navigation to the v1.6.1 ecosystem index and its
  foundations family guidance.

- Refresh the eight Golib v1.0.0 dependency checksums to their public proxy
  identities so local, hosted, and clean-consumer verification use the same
  immutable module archives.

- Publish complete schema-v2 cohesion metadata and versioned Golib ecosystem
  navigation for immutable localized values, matching, and focused adapters.

- Adopt the checksum-verified `go-library-tools` v1.3.0 CLI, add the local
  `make cohesion` validation entry point, and pin reusable-workflow cohesion
  enforcement to its final immutable revision.

- Use the released `go-library-tools` v1.2.0 CLI and immutable merged
  workflow at `1f9629e5f27418600460b55a50a5b2fc81697fab` while preserving
  package-owned verification evidence and source-specific checks.

### Documentation

- Record RFC 9110 Erratum 9162 as behavior-neutral for the localized HTTP
  adapter, with no decision or conformance-binding changes.

- Replace historical repository links and completed execution artifacts with a
  standalone, human-oriented documentation structure.
- Govern BCP 47 identity, IANA registry use, language matching, fallback,
  `Accept-Language`, and JSON choices through the
  [specification decision register](docs/specification-decisions.md).
- Current decision records: `LOCALIZED-DEC-001 sha256:37ebb82077f351332005c6004546474bfa67d618cf5bbeb855e406dd559de7c1`;
  `LOCALIZED-DEC-002 sha256:b7a30860890d67cfea8ce5c0bd2f6e4fc90bea708bb5b5c3b49b60b4f227f515`;
  `LOCALIZED-DEC-003 sha256:ad97d7ae459d27f9103e951c7cb020671d2f2d55deeb100fe114ba93b505af41`;
  `LOCALIZED-DEC-004 sha256:58f9434796ee9b5a9cc70aa43761d771168de04641a0105fde7b3e8fa087627a`;
  `LOCALIZED-DEC-005 sha256:d24678855c787b97e7567d1076b5cb590afc4046397e9f7d438b5f7bdc6bc891`;
  `LOCALIZED-DEC-006 sha256:b7ed14e5ee8d3817bc0c22c6f811c8a5139e757c9e78a56f2b60b1d1270ad82c`;
  `LOCALIZED-DEC-007 sha256:34bd3a418f23297185f8aab87bfae1c424ecd22817449e79f4cdaa0a1d032419`;
  `LOCALIZED-DEC-008 sha256:9b486e60b10afa18beae1d9f047bf10c9e282cbbca88bfbd801bce1df5d45e7b`.

## [1.0.0] - 2026-08-25

### Changed

- Exclude intentional nested modules from root local-proxy archives so local,
  bootstrap, CI, and public module checksums describe the same source
  boundary.

- Track the pinned documentation-tool lockfile so clean CI checkouts install
  the exact validated cspell dependency.

- Reconcile standalone dependency checksums against deterministic current
  module archives so CI, local verification, and release consumers resolve
  identical content.

- Harden standalone documentation validation with deterministic spelling and
  link checks, package-specific documentation gates, and repository-local
  contributor guidance.

### Documentation

- Replace obsolete repository links and workflow claims with current release
  guidance.
- Document the package's initial stable `v1.0.0` scope and security policy.

- Link the package README to package-owned documentation.

### Fixed

- Reject non-numeric matching weights instead of silently treating them as
  absent preferences.

### Changed

- Publish the module from its standalone `github.com/faustbrian/go-localized` identity while preserving its documented API and behavior.
- Refresh local `v0.0.0` owned-module checksums after dependency manifests and
  release notes were normalized; runtime behavior and public APIs are
  unchanged.
- Upgrade `golang.org/x/text` to v0.41.0 so the isolated module graph remains
  aligned with the repository security baseline.
- Pin owned dependencies to published source revisions so clean consumers can
  resolve the module before the first tags.
- Snapshot localized validation rules in an explicit immutable adapter instead
  of relying on analyzer-ambiguous closure capture.
- Refresh owned-module checksums against the final consolidated archives.
- Normalized standalone module metadata against the canonical owned dependency
  graph, including complete checksums for clean consumer resolution.
- Refreshed the canonical HTTP client checksum after its boundary tests
  changed, preserving isolated module verification.
- Refreshed the canonical API query checksum after its API compatibility
  tooling was standardized.

### Added

- Immutable localized text, explicit matching and fallback, deterministic
  encoding, validation, persistence, HTTP, config, wire, and test adapters.
- Bounded hostile-input, race, fuzz, mutation, PostgreSQL, benchmark, and
  compatibility gates.
- Public locale identity and registry provenance through
  `international/locale`.
- Typed `validation` findings with canonical locale paths and content-free
  diagnostic codes.
- Exact, presence-aware `api-query` values and predicates without implicit
  matching or persistence policy.
- Canonical bounded `Accept-Language` integration for immutable http-client
  request specs and standard responses.
- Strict ordered-pair construction with explicit duplicate and limit options.
- Enforced allocation ceilings for construction, lookup, matching, fallback,
  merge, and canonical JSON operations.
- Property fuzzing for canonicalization, merge identities, deterministic order,
  equality, hashes, and canonical round trips.
- Reproducible dependency pins matching the exact locally verified sibling
  revisions.

### v1.0.0 scope

The following initial scope is included in `v1.0.0`.

#### Added

- Initial production contract for localized domain values.

[Unreleased]: https://github.com/faustbrian/go-localized/compare/v6.0.0...HEAD
[6.0.0]: https://github.com/faustbrian/go-localized/compare/v5.0.2...v6.0.0
[5.0.0]: https://github.com/faustbrian/go-localized/compare/v4.0.0...v5.0.0
[1.1.0]: https://github.com/faustbrian/go-localized/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/faustbrian/go-localized/releases/tag/v1.0.0
[5.0.2]: https://github.com/faustbrian/go-localized/releases/tag/v5.0.2
