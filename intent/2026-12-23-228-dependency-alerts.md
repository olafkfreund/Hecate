---
status: approved
issue: 228
author: olafkfreund
---

# Intent: Clear the open dependency security alerts in one update

## Problem

The repository has 47 open Dependabot alerts (2026-12-23): 38 in the UI's npm
tree and 9 in Go modules. By severity: 8 critical, 14 high, 23 medium, 2 low.
The critical ones are in `next`, `tinypool` and `vite`. The high ones include
`go-jose`, `grpc` and `klauspost/compress`, which are linked into Hecate's
binaries.

Dependabot has 13 pull requests open for them (#204, #209, #216-#220,
#222-#227). Each covers only a part, and none updates the Nix `vendorHash`
when Go modules change.

## Proposed outcome

- **O1.** GitHub shows no open Dependabot alert for any of the 47 listed today.
- **O2.** Go and UI build, lint, typecheck and tests pass with the updated
  dependencies, and `nix build .#default` succeeds.
- **O3.** The exported UI still loads and works when served by the API.
- **O4.** The 13 Dependabot pull requests are closed as superseded.

## Affected users and systems

- Users of the `hecate`, `hecate-api`, `hecate-controller` and `hecate-mcp`
  binaries and images, and of the web UI.
- Contributors: the test runner moves a major version (vitest 3 to 4).
- Release 0.9.0, which follows this task and should ship the update.

## Constraints

- One pull request. Change only dependency manifests, lockfiles and
  `vendorHash`, unless a check shows that code must change.
- `vite` stays on major 7. The `go` directive stays `1.26.5`.
- Do not count `nix flake check` as test evidence: its `checks.tests` can
  succeed without running any test (`flake.nix`, `go vet ./... && go test ./...`
  followed by `touch $out`).
- The e2e workflow has failed intermittently, including on `main`. A red run
  must be read, not just rerun.

## Open questions

1. `golang.org/x/net` has reachable `govulncheck` findings that are not among
   the 47 alerts. Include the bump here? Recommended: no, separate task.
2. Fix the hollow flake test check here? Recommended: no, separate issue, since
   it also needs the Go modules to be available inside the sandbox.
