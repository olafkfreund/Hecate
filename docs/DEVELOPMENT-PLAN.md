# Hecate — Development Plan

Companion to [PRODUCT-PLAN.md](PRODUCT-PLAN.md) and [ARCHITECTURE.md](ARCHITECTURE.md).
This is the *how*.

---

## 1. What exists

| Component | State |
|---|---|
| `api/v1alpha1` — Beacon, Bundle, Gate, Passage + generated CRDs | ✅ done |
| `pkg/flux` — Flux status evaluation | ✅ done |
| `pkg/health` — Checker interface, registry, Flux checker | ✅ done |
| `pkg/passage` — Step interface, registry, execution engine | ✅ done |
| `pkg/passage/steps` — `flux-wait`, `flux-reconcile`, the git steps, `edit-yaml`, `set-image` | ✅ done |
| `pkg/provider` — GitHub and GitLab pull requests, `git-pull-request` step | ✅ done |
| `pkg/fides` + `hecate verify` — evidence client and chain verification | ✅ done |
| `evidence-gate` — all four Fides gates | ✅ done |
| `pkg/ops` — the operations layer every surface sits on | ✅ done |
| `hecate-mcp` — MCP server, read tools, gated writes, both protocol eras | ✅ done |
| `pkg/llm` — OpenAI-compatible client, fenced untrusted input | ✅ done |
| `pkg/beacon` — discovery, image resolution, Beacon controller | ✅ done |
| `pkg/gate` — eligibility, promotion windows, Gate controller | ✅ done |
| `pkg/passage` — execution engine and Passage controller | ✅ done |
| `cmd/hecate-controller` — the binary | ✅ done |
| Nix flake, k3d dev cluster, CI workflows | ✅ done |
| Helm chart, RBAC, hardened deployment | ✅ done |
| GHCR images, release pipeline, in-cluster e2e | ✅ done |
| Step library (git, render, OCI) | M2 |
| Providers (git hosts, registries) | M3 |
| Fides evidence | M4 |
| OpenTelemetry | M5 |
| CLI + `pkg/ops` | M6 |
| MCP server, LLM assist | M6.5 |
| API server | M7 |
| UI | M8 |

310 tests, no cluster required, ~1s.

## 2. Technology

| Decision | Choice | Why |
|---|---|---|
| Language | Go 1.26 | Matches Flux, Fides, and the ecosystem we integrate with |
| Controller framework | controller-runtime | The default; no reason to be exotic |
| Flux API access | `unstructured` | No dependency on four Flux modules; survives version bumps |
| Git | `go-git`, shelling out only where it cannot | Most of a "git step" is wiring, not algorithms |
| Helm | `helm.sh/helm/v3` SDK | Template and chart resolution without a binary |
| Kustomize | `sigs.k8s.io/kustomize/api` | Same |
| Registries | `google/go-containerregistry` | Tag listing, digest resolution, cloud keychains for free |
| Expressions | `expr-lang/expr` | Sandboxed, fast, no template injection surface |
| LLM access | One OpenAI-compatible HTTP client | Ollama, llama.cpp, vLLM and the hosted vendors all speak `/v1/chat/completions` |
| MCP | Hand-rolled JSON-RPC | Small protocol; a dependency buys nothing |
| Observability | OpenTelemetry (traces + metrics), OTLP | Requirement; DORA falls out of it |
| UI | Next.js 16 · React 19 · Tailwind v4 · lucide-react · recharts | Identical to the Fides portal |
| CLI | cobra | Convention |
| Packaging | Helm chart + OCI images on GHCR | Flux users consume charts via `OCIRepository` |

**The registry/git/helm choices are the scope mitigation.** Most of what a promotion
engine does in that layer is call these libraries. We call them directly.

## 3. Milestones

Each maps to a GitHub Epic.

### M0 — Foundations ✅
API, status evaluation, health framework, step engine, first step.

### M1 — Control plane ✅
Controllers for all four kinds: Beacon discovers and emits Bundles; Gate computes
eligibility and health; Passage runs the engine. Helm chart, RBAC, GHCR images.

Ships with the safety properties that are cheap now and breaking later: cross-namespace
references refused by default ([D11](DECISIONS.md)), Bundle garbage collection and
capped status lists ([D13](DECISIONS.md)), and Kubernetes Events so Flux's
notification-controller handles alerting ([D12](DECISIONS.md)).

**Exit:** `helm install hecate`, then a Bundle crosses a Gate on a kind cluster
running Flux, in CI.

### M2 — Step library
Done: `flux-wait`, `flux-reconcile`, `git-clone`, `git-commit`, `git-push`,
`git-pull-request`, `edit-yaml`, `set-image`, `http`, `render-kustomize`,
`render-helm`, `oci-push`, `oci-pull`, and expression evaluation over Bundle
artifacts and prior step outputs.

**M2 is complete.**

Step configuration is checked when a Gate is applied, by the controller rather
than a webhook ([D31](DECISIONS.md)): a bad step marks the Gate `InvalidSteps`
and it opens no Passage.

**Exit:** a Gate can render, commit, push, open a PR, wait for merge, and wait for Flux.
Everything but rendering is there, and the rest is demonstrated rather than
asserted: `TestDeployedControllerPromotesThroughGit` runs clone → repin → edit →
commit → push → reconcile → wait in the deployed controller against a real git
host, and asserts on the state Flux applied.

### M3 — Providers
**GitHub and GitLab first**, both including their self-hosted forms (Enterprise Server,
self-managed) from day one rather than as a retrofit. Bitbucket, Gitea and Azure DevOps
follow demand rather than a completeness urge.

The surface is smaller than it looks: clone, commit and push work against **any** host
over HTTPS or SSH with no provider code at all. Host-specific code is needed only for
pull/merge requests, commit status, and inbound webhooks — and for webhooks we follow
Flux v2.9's OIDC-secured Receivers rather than inventing shared-secret handling.

Registries (ECR, GAR, ACR, GHCR, Docker Hub, Quay, Harbor) come via
`go-containerregistry`, whose keychains cover most cloud identity cases.

**Exit:** the support matrix in the README is generated from passing CI jobs.

### M4 — Evidence
Fides client, `evidence-gate` step covering **all four** Fides gates (`assert`,
`policy check`, `allowlist check`, `change-gate` — two of which are environment-scoped
and map onto a Gate), Gate-to-Fides-environment mapping, attestation per Passage,
approvals mapped to segregation of duties, Bundle image digests reported as artifacts,
verdict and risk surfaced on the Gate, and `hecate verify` so the tamper-evidence claim
is checkable rather than asserted.

**Exit:** a crossing into production is blocked by a HOLD verdict and released by an
approval.

### M5 — OpenTelemetry
Tracer bootstrap, Passage traces and step spans, trace context in git commit trailers,
DORA metrics, exemplar Grafana dashboard.

**Exit:** one trace spans CI → crossing → Flux reconciliation.

### M6 — CLI, over a shared operations layer
`pkg/ops` first — one implementation of "list, explain, cross, approve, abort" that the
CLI, API server, MCP server and UI all call. Then the CLI on top: full surface, three
output formats, documented exit codes, `hecate cross --watch`, shell completion.

**Exit:** every operation is scriptable; gates usable in CI by exit code alone.

### M6.5 — MCP server and LLM assist
An MCP server so LLM clients can drive Hecate, and an optional LLM to help explain a
stuck Passage. Both are thin adapters over `pkg/ops`, which is why they sit here rather
than earlier: built before it, they would each grow their own copy of the rules.

One OpenAI-compatible client covers Ollama, llama.cpp, vLLM and the hosted vendors —
no provider abstraction ([D9](DECISIONS.md)). Untrusted-input handling ships with the
first prompt, not as later hardening. Hecate stays fully usable with no LLM configured,
and an LLM never decides what crosses.

**Exit:** an LLM client can inspect a stuck Passage and request a crossing through MCP;
`hecate diagnose` explains a wedged Passage against a local Ollama model.

### M7 — API server
Read/write API, SSO/OIDC, RBAC. The UI's backend.

### M8 — UI
Pipeline graph, Bundle timeline, Gate health detail, one-click crossing, approval
queue, evidence panel, theme parity with Fides.

### M9 — v1.0
CRD stability, upgrade path, security review, cosign + SBOM, ecosystem listing.

## 4. Sequencing rationale

The CLI (M6) lands *before* the UI (M8) and the API server (M7) lands between them.
That order is deliberate: the CLI proves the API surface is coherent, and it is what
early adopters actually use. A UI built before the model settles is rework.

`pkg/ops` is the reason M6 comes where it does. Four consumers — CLI, MCP, API server,
UI — need the same operations, and the one thing that must not happen is four
implementations of "is this Bundle eligible" or "may this be approved". MCP and LLM
support (M6.5) are deliberately *after* it rather than early: they are thin adapters,
and built first they would each grow their own copy of those rules.

Fides (M4) and OTel (M5) come before both, because they are the differentiators and
because retrofitting tracing is far more expensive than building with it.

## 5. Supported versions

Stated, and mostly enforced in CI rather than asserted — with the exception named
below, because a matrix that overstates itself is the fiction this section exists to
prevent.

| | Supported | Proved by |
|---|---|---|
| Kubernetes | N-2 — currently v1.34, v1.35, v1.36 | one e2e leg each |
| Flux | The three minors Flux itself supports — v2.7, v2.8, v2.9 | one e2e leg each |
| Hecate | The latest **two** minors | nothing; no job tests an older minor |

The three e2e legs each pin one Flux **and** one Kubernetes, paired oldest-with-oldest.
That covers both ranges in three jobs rather than nine, at the cost of never testing the
cross product: new Flux on old Kubernetes is untested, and the README says so. The
pairing is chosen because oldest-with-oldest is where a compatibility break is most
likely to surface.

Hecate's own two-minor promise is enforced by nothing, and cannot be until there is a
release to support. Stated here so the gap is visible rather than assumed away.

Flux currently ships [v2.9 (June 2026)](https://fluxcd.io/blog/2026/06/flux-v2.9.0/),
maintains three minors at a time, and releases roughly every four months following the
Kubernetes cadence. We support two rather than three because the team is smaller and an
unhonoured support promise is worse than a modest one.

## 6. Following Flux upstream

Hecate's value depends entirely on reading Flux's status contract correctly, and Flux
moves — v2.9 removed two beta API versions outright. The mechanism below is ordered
**automation first, humans last**, because a tracking plan whose only mechanism is
"review it quarterly" has already failed.

1. **CI is the tracker.** The e2e job runs against all three Flux minors Flux supports,
   not just the newest. A Flux release that breaks us fails a build. This is the only
   mechanism that cannot be forgotten.
2. **A weekly job compares the e2e matrix against Flux's latest release** and opens an
   issue when a new minor appears (`.github/workflows/flux-upstream.yml`). It reads the
   matrix out of the e2e workflow rather than restating it, so the two cannot drift.

   This was planned as a Renovate rule and is not one. Renovate bumps a version to a
   newer version; the matrix is a **set** of the three minors Flux supports, so a
   release means "add the newest, drop the oldest" — a rotation Renovate cannot
   express. A config that appeared to watch Flux and quietly did nothing would be
   worse than none, because you find out only when it fails to fire. Renovate still
   handles Go modules and Actions, which is work it is actually good at.
3. **Status fixtures per Flux minor.** `pkg/flux` tests read real captured status output
   for each supported version, so a contract change surfaces as a unit-test failure in
   milliseconds rather than as a user's support ticket. Captured off a running cluster,
   never hand-written — the first capture found a live bug (D45).
4. **Startup API discovery check.** Covers the gap CI cannot: a cluster running a Flux
   version we did not test. On startup the controller compares each Flux group version
   it defaults to against what the cluster serves and warns on a mismatch, naming the
   kinds affected and the fix. Warns rather than fails — refusing to start because Flux
   is newer than us turns one degraded watch into an outage.
5. **Quarterly upstream review**, aligned to Flux's cadence. Fixed checklist: new and
   removed API versions, deprecations, new extension points, roadmap deltas, support
   matrix refresh.
6. **Participate.** Watch `fluxcd/flux2` releases and discussions, and take gaps to
   Flux's RFC process rather than working around them privately.

The exact API versions and status fields we depend on are listed in
[ARCHITECTURE.md](ARCHITECTURE.md#flux-compatibility-surface). That list is the blast
radius of any Flux change.

## 7. Maintenance policy

| Policy | Commitment |
|---|---|
| Release cadence | A minor within ~1 month of each Flux minor (≈3/year); patches as needed |
| Supported versions | Latest two Hecate minors |
| API lifecycle | Mirrors Flux exactly — [the rules in full](#api-lifecycle) |
| Breaking changes | Majors only, announced one minor ahead, with documented migration |
| Security | `SECURITY.md`, private reporting, 90-day disclosure, patched across all supported minors |
| Dependencies | Renovate weekly and grouped; security updates immediately |
| Supply chain | cosign signatures and SBOM per release, with Hecate's own provenance recorded in Fides |

### API lifecycle

Mirrored from [Flux's own rules](https://fluxcd.io/flux/releases/) rather than
invented, because a second convention for the same thing is a second thing to
learn and to get wrong.

| Stage | Deprecated | Removed |
|---|---|---|
| **alpha** (`v1alpha1`) | when the next alpha or beta ships | **3 months** after deprecation |
| **beta** (`v1beta1`) | when the next beta or stable ships | 6 months after deprecation |
| **stable** (`v1`) | only by a new stable version | **never** within a major |

Hecate's API is `v1alpha1` today. Concretely, that means:

- **It can change, including incompatibly**, and the three-month clock only
  starts when a replacement exists. There is no promise that a manifest written
  now still applies in a year.
- **A removal is never silent.** The controller refuses to start against CRDs
  older than the build ([D39](DECISIONS.md)), so a missed upgrade is a failed
  rollout rather than fields being pruned by the API server while everything
  looks fine.
- **Conversion, when it is needed.** Moving to `v1beta1` means a conversion
  webhook and both versions served, not a flag day. Until then there is only one
  version, and a webhook for one version would be machinery with nothing to do.

The honest summary for anyone asking how long `v1alpha1` will be around: until
there is something better, plus three months' notice. If you need a stronger
promise than that, Hecate is not ready for you yet — which is the point of
saying so here rather than after you have adopted it.

**Long-term direction.** Stay a thin, removable layer above Flux. Every capability Flux
or its ecosystem absorbs, we delete rather than duplicate — that is the maintenance
strategy, not a concession to it. Beacon will not grow monorepo decomposition because
ArtifactGenerator owns it ([D15](DECISIONS.md)); we will never ship a notifier because
notification-controller owns it ([D12](DECISIONS.md)). What stays ours is the promotion
model, the evidence gate, and the operator experience.

## 8. Testing

| Layer | Approach | Cluster? |
|---|---|---|
| `pkg/flux` | Table-driven fixtures | no |
| `pkg/health`, `pkg/passage` | Fake clients, scripted runners | no |
| `pkg/fides` | httptest against recorded responses | no |
| Controllers | envtest | no |
| End to end | kind + Flux + Flagger + a real git provider | yes |
| Flux compatibility | e2e matrix across all three supported Flux minors | yes |
| Providers | Nightly, one job each | yes |

**Rule: anything that can be tested without a cluster must be.** The current suite
runs in 0.2s; that is the bar. End-to-end tests catch what fixtures cannot — real Flux
status output — and are not a substitute for unit tests.

## 9. Release

- SemVer; `v0.x` until the CRD contract is stable.
- **Cutting a release:** bump `version` in `flake.nix`, then `git tag vX.Y.Z && git push --tags`.
  The tag is the source of truth; the chart takes its version from a `helm package`
  flag, and the pipeline fails if `flake.nix` disagrees with the tag.
- `workflow_dispatch` on the release workflow runs everything except publishing,
  for exercising it before committing to a version that cannot be unpublished.
- Images to GHCR, chart to the same registry as an OCI artifact.
- Signed with cosign, SBOM attached, and **each release's provenance recorded in
  Fides**. If we will not gate our own releases with it, we should not ask anyone else
  to.

## 10. Definition of done

- [ ] Tests, running without a cluster wherever possible
- [ ] `gofmt` and `go vet` clean
- [ ] Docs updated
- [ ] An `examples/` entry if it adds a step, checker, or API field
- [ ] A [decision record](DECISIONS.md) entry if it settles a non-obvious question
- [ ] OTel spans if it touches the Passage path
