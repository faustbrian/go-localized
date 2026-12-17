# Dependencies

[Documentation index](README.md) · [Repository entry](../README.md)

Core depends on `international/locale` for bounded BCP 47 identity,
canonicalization, parent fallback, and registry provenance. It uses `x/text`
privately for language matching and Unicode normalization. PostgreSQL and
optional wire/config/query packages introduce pgx, wire, config, and
api-query. The HTTP client adapter adds http-client. Versions and
checksums are pinned in `go.mod` and `go.sum`.

Development tools (glippy, govulncheck, gosec, gitleaks and apidiff) are pinned
in `tools/go.mod`.
GitHub Actions use full commit SHAs with human-readable version comments.

Owned dependencies are consumed as released modules. `go.mod` contains no
checkout-relative replacements or workspace-only resolution. CI's dependency
review checks new dependencies, and govulncheck checks the module graph. See
[compatibility](compatibility.md).

Choose the next guide in the [documentation index](README.md)
or return to the [repository entry](../README.md) for installation and ownership.
