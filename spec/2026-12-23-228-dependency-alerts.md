---
status: approved
issue: 228
intent: intent/2026-12-23-228-dependency-alerts.md
---

# Spec: Clear the open dependency security alerts in one update

## Design

One pull request that changes five files and no source code: `go.mod`, `go.sum`,
`flake.nix`, `ui/package.json` and `ui/package-lock.json`. It was trialled in a
throwaway clone of ce38da6, where a comparison of every resolved version with
every alert's vulnerable range left 0 of 47 uncleared.

**Go.** Raise the alerted modules and let `go mod tidy` settle the rest:

| Module | To |
|---|---|
| `github.com/go-jose/go-jose/v4` | v4.1.6 |
| `google.golang.org/grpc` | v1.83.2 |
| `github.com/klauspost/compress` | v1.20.2 |
| `go.opentelemetry.io/otel`, `/sdk`, `/trace`, `/sdk/log` | v1.47.0 |
| `.../otlp/otlptrace/otlptracegrpc`, `/otlptracehttp` | v1.47.0 |

`go-openapi/swag/yamlutils` lands on 0.28.0 because the 1.47 exporters need it.
The `go 1.26.5` directive does not move. `vendorHash` (`flake.nix:38`) changes in
the same commit, because the hash is valid only for exactly one `go.mod`.

**UI.** In `ui/package.json`: `next` to `^16.4.5`, `vitest` to `^4.1.12`,
`overrides.sharp` to `^0.35.5`, and a new `overrides.vite` of `^7.3.8`. The other
alerted packages are transitive and move in the lockfile only. `tinypool` leaves
the tree, because vitest 4 does not use it.

`vite` is pinned to major 7 because vitest 4 also accepts 8, and moving two majors
at once would make a failure harder to read.

**What ships.** The UI is a static export (`output: "export"` in `next.config`), so
no Next.js server runs, and the server-side advisories should not be reachable.
`go-jose` is in `hecate-api` under OIDC verification, and `klauspost/compress` and
`grpc` are in the binaries. These are read from the configuration and
`go list -deps`, not from exploit tests.

## Alternatives rejected

- **Merge the 13 Dependabot PRs.** They do not cover every alert, the ones that
  touch `ui/package-lock.json` would conflict in turn, and the Go ones leave
  `vendorHash` stale.
- **Dismiss the alerts that look unreachable.** Reachability is inferred here, and
  the updates cost less than defending each dismissal.
- **Move vite to 8.** Not needed to clear any alert.
- **Include `golang.org/x/net` v0.64.0.** Not one of the 47. Separate task.
- **Fix the flake test check that can pass without running tests.** Separate task.

## Risks

- **OIDC login** depends on `go-jose`. A regression would lock users out of the API.
  The API tests cover verification; nobody has tried a login against a real
  identity provider with the new version.
- **vitest 3 to 4** is a major version. The trial ran the same 18 files and 118
  tests as before.
- **Lockfile drift.** Resolving again later can pick other versions, so the plan
  must check the result against the alert ranges, not assume the trial's result.
- **New alerts** can appear between the trial and the merge. O1 is about the 47.
- **The E2E workflow** can fail from the kine bug (#110) until that fix merges.
- **The demo deployment** redeploys on every merge to `main`.

## Verification

- O1: before the merge, compare each resolved version with each alert's range, 0
  uncleared. After it, none of the 47 alert numbers is open on GitHub.
- O2: `go build`, `go vet` (also with the `e2e`, `fides` and `registrymatrix`
  tags), `go test -race`, `golangci-lint`; `npm ci`, lint, typecheck, test and
  build; `nix build .#default`; the Docker image build; CI green on the PR.
- O3: serve the built UI from `hecate-api` and open each page in a browser with no
  console error and no failed request.
- O4: `gh pr list` shows none of the 13 PRs open after the merge.
