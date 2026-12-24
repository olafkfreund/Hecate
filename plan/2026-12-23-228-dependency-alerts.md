---
status: approved
issue: 228
spec: spec/2026-12-23-228-dependency-alerts.md
tiers:
  1: "heavy - security update of modules linked into the binaries, including the JWT library under OIDC"
  2: "heavy - security update of the UI tree, with a major test runner bump"
  3: "standard - runs a real sign-in and the built UI; changes no file"
reviewers:
  - codex          # plan review: a heavy security change needs an independent read
  - codex (diff)   # diff review: go.sum and the lockfile are large; check that nothing unnamed moved
files:
  - intent/2026-12-23-228-dependency-alerts.md
  - spec/2026-12-23-228-dependency-alerts.md
  - plan/2026-12-23-228-dependency-alerts.md
  - go.mod
  - go.sum
  - flake.nix
  - ui/package.json
  - ui/package-lock.json
dependencies:
  - go.mod
  - go.sum
  - flake.nix               # vendorHash
  - ui/package.json
  - ui/package-lock.json
---

# Plan: Clear the open dependency security alerts in one update

One pull request, no source changes. It clears the 47 Dependabot alerts open on
2026-12-23 and replaces 13 Dependabot pull requests. `vite` stays on major 7, the
`go 1.26.5` directive does not move, and `vendorHash` changes in the same commit as
`go.mod`. Not included: `golang.org/x/net` v0.64.0 and the flake check that can pass
without running tests; each is its own task. No `coders:`: the steps are sequential.

## Done when

| Outcome | Proven by | When |
|---|---|---|
| O1 no alert of the 47 listed is open | the alert script reports 0 uncleared before the merge; GitHub shows none of the 47 numbers open after it | post-merge |
| O2 Go and UI build, lint, typecheck and tests pass, and the Nix build succeeds | the commands under Tests, and CI on the PR | pre-merge |
| O3 the exported UI loads and works when served by the API | step 3 | pre-merge |
| O4 the 13 Dependabot pull requests are closed | `gh pr list` after the merge | post-merge |

The alert script, used by steps 1 and 2. Save it outside the repository as
`alerts.py` and run it from the repository root with `python3 -I alerts.py`. It
compares every resolved version with each open alert's vulnerable range. On
`main` it prints `47 alerts, 47 uncleared`; on the trial it printed 0 uncleared.

   ```python
   import json, re, subprocess, sys
   alerts = json.loads(subprocess.check_output(["gh", "api", "--paginate", "--slurp",
       "repos/olafkfreund/Hecate/dependabot/alerts?per_page=100"]))
   alerts = [a for page in alerts for a in page if a["created_at"] < "2026-12-24" and a["state"] in ("open", "fixed")]
   only = set(map(int, sys.argv[1:]))
   alerts = [a for a in alerts if a["number"] in only] if only else [a for a in alerts if a["state"] == "open"]
   have = {}
   for path, p in json.load(open("ui/package-lock.json"))["packages"].items():
       have.setdefault(("npm", path.split("node_modules/")[-1]), set()).add(p.get("version", "0.0.0"))
   for line in subprocess.check_output(["go", "list", "-m", "all"], text=True).splitlines():
       f = line.split()
       if len(f) > 1: have[("go", f[0])] = {f[-1].lstrip("v")}
   def key(v): return [int(x) for x in re.split(r"[-+]", v)[0].split(".")] + [0 if "-" in v else 1]
   ops = {"<": lambda a, b: a < b, "<=": lambda a, b: a <= b, ">": lambda a, b: a > b, ">=": lambda a, b: a >= b, "=": lambda a, b: a == b}
   def hit(v, rng): return all(ops[o](key(v), key(b)) for o, b in (c.split() for c in rng.split(",")))
   bad = 0
   for a in alerts:
       s = a["security_vulnerability"]; pkg = (s["package"]["ecosystem"], s["package"]["name"])
       got = [v for v in have.get(pkg, ()) if hit(v, s["vulnerable_version_range"])]
       if got: bad += 1; print("UNCLEARED", a["number"], *pkg, got, s["vulnerable_version_range"])
   print(len(alerts), "alerts,", bad, "uncleared")
   ```

## Steps

1. `go.mod`, `go.sum`, `flake.nix:38`:

   ```bash
   go get github.com/go-jose/go-jose/v4@v4.1.6 google.golang.org/grpc@v1.83.2 \
     github.com/klauspost/compress@v1.20.2 go.opentelemetry.io/otel@v1.47.0 \
     go.opentelemetry.io/otel/sdk@v1.47.0 go.opentelemetry.io/otel/trace@v1.47.0 \
     go.opentelemetry.io/otel/sdk/log@v1.47.0 \
     go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc@v1.47.0 \
     go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp@v1.47.0
   go mod tidy
   ```

   Set `vendorHash` to `sha256-IxKLsVgSDWvOuSwQdfByc7sbeSRxmOREvuWeTxhUUjI=`.
   → verify by the alert script listing no `go` line, `go mod tidy -diff` empty,
   `grep '^go ' go.mod` still `go 1.26.5`, and `nix build .#default`.
   Deps: none
   Traps: the hash fits only this exact `go.mod`. If a version differs, take the
   `got:` value from the mismatch error, never a guess. `yamlutils` resolves to
   0.28.0, not 0.27.1, because the 1.47 exporters need it.
   Skills: none
2. `ui/package.json`: `next` `^16.4.5`, `vitest` `^4.1.12`, `overrides.sharp`
   `^0.35.5`, new `overrides.vite` `^7.3.8`. Then in `ui/`:

   ```bash
   O="--package-lock-only --include=dev --no-audit --no-fund --before=2026-12-01"
   npm install $O
   npm update brace-expansion cross-spawn es-toolkit js-yaml source-map-js sharp \
     typescript-eslint @typescript-eslint/typescript-estree $O
   ```

   → verify by the alert script printing `0 uncleared`, and in `ui/`: `npm ci`, then
   lint, typecheck, test (18 files, 118 tests, as on `main`) and build.
   Deps: none
   Traps: `--before` keeps out releases only days old. vitest 4 also accepts vite 8,
   which is why the override exists. `tinypool` leaving the tree is expected.
   Skills: none
3. No file changes. Prove a real login and the built UI, on a throwaway cluster:
   `make ui`, `make build`, then `HECATE_OIDC=1 make cluster`
   (`scripts/dev-cluster.sh:49`), start `bin/hecate-api` with the printed
   environment, and run `make oidc-check`. Then open every page of the UI in a
   browser, signed in.
   → verify by `make oidc-check` printing "sign-in works", and no console error or
   failed request on any page. End with `make cluster-rm`.
   Deps: 1, 2
   Traps: the script runs `kubectl apply` against the cluster it creates, which the
   owner's settings deny when run directly; approving this plan approves it for this
   throwaway cluster only. The cluster is called `hecate-dev`: stop if one already
   exists. Do not touch the `factory` cluster on this host. If the cluster cannot be
   created here, report O3 as not proven instead of passing it.
   Skills: none

## Post-merge

1. `gh api 'repos/olafkfreund/Hecate/dependabot/alerts?state=open' -q '.[].number'`
   lists none of: 40-46, 48-50, 52-61, 63-67, 71-85, 87-92, 94.
2. `gh pr list` shows none of #204, #209, #216-#220, #222-#227. Dependabot usually
   closes them itself. Close any left with a comment naming this pull request.
3. Watch the demo deployment that the merge starts.

## Tests

Independent, so run them at the same time:

- `go build ./...`, `go vet ./...`, `go vet -tags e2e,fides,registrymatrix ./...`
- `go test -race ./...`
- `golangci-lint run ./...`
- `ui/`: lint, typecheck, test, build
- `nix build .#default`
- `docker build .` (nobody has run this with the new versions yet)

All must pass. Do not count `nix flake check` as test evidence. CI on the pull
request must be green; read a red E2E run before rerunning it (#110).

## Rollback

Revert the merge commit. It restores the manifests, lockfile and `vendorHash`
together. No data or API changes.

## Deviations

- Step 2 also runs `npm update semver`. Alert #97 (semver 7.8.5, fixed in 7.8.6) was
  opened after the plan was written. It changes only `ui/package-lock.json`: semver
  7.8.5 to 7.8.6 and 6.3.1 to 6.3.2. Alert #96 (cross-spawn) was already covered.

## Evidence

- 1 red: `python3 -I alerts.py` on ce38da6 → 47 alerts, 47 uncleared
- 2 red: `python3 -I alerts.py` on ce38da6 → 47 alerts, 47 uncleared

- 1: `python3 -I alerts.py` → 49 alerts, 0 uncleared
- 1: `go mod tidy -diff` → empty; the go directive is still 1.26.5
- 1: `nix build .#default` → exit 0
- 2: `python3 -I alerts.py` → 49 alerts, 0 uncleared
- 2: `npm ci, then npm run lint, typecheck, test and build` → exit 0, 18 files and 118 tests passed
- O2: `go build, go vet with and without tags, go test -race, golangci-lint, docker build` → all exit 0
- 3: `make oidc-check` → sign-in works: Dex issued a token, the cluster accepted it, the API answered 200
- 3: `headless browser, signed in through Dex, opening all 8 pages` → 0 console errors, 0 failed requests (empty cluster, so no charts with data and no detail views)
- O3: `make oidc-check` → sign-in works

## Review triage

- codex r1: not obtained (quota_exhausted)
- codex-diff r1: not obtained (quota_exhausted)
