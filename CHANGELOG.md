# Changelog

## 2026-12-25

- Moved `examples/verdict-service` from Spring Boot 3.5.16 to 4.2.1. The old
  version had 19 high and critical findings in Trivy, and Spring's fixes are
  only in newer lines. CI now runs its tests, and Dependabot watches its Maven
  dependencies.
- Updated Vite for GHSA-p4f5-76q4-ffq7, which affects the dev server only.

## 2026-10-20

- Fixed NaN and Inf Prometheus samples (no traffic, empty histogram) being
  cast to `int32` as -2147483648; they now read as no signal.
- Added a `go-quality` CI job (gofmt, staticcheck, per-package coverage
  floors in `scripts/go-coverage-gate.sh`) and required it, with the other CI
  jobs, on `main`. Added tests for the NATS notifier, Prometheus provider,
  webhook update and delete, and CORS.
- Moved to controller-runtime 0.25 and Kubernetes 0.37 libraries, Svelte 5,
  Vite 8 and Node 24. TypeScript stays on 6 until svelte-check supports 7.
- Grouped Dependabot updates so related bumps land in one PR.
- Added a project site under `site/`, deployed to GitHub Pages, with a browser port of the gate logic whose tests run in CI.

## 2026-09-21

- Added an optional NATS notifier (`internal/notify`): a `Notifier`
  interface with a no-op default, and a real `NATSNotifier` behind
  `github.com/nats-io/nats.go`, wired in via a new `-nats-url` flag
  (empty by default, disabled). The reconciler now captures a
  `CheckoutGate`'s previous `Status.Verdict` and calls the notifier only
  when the verdict actually changes (Pass->Warn, Warn->Breach, etc),
  never on every reconcile, publishing a JSON payload to
  `checkoutgate.<namespace>.<name>.verdict`. Same interface-at-the-
  boundary pattern already used for `MetricsProvider`. Added table-driven
  tests for `internal/notify` and extended the controller test suite to
  cover exactly-once notification on a transition and zero notifications
  across two unchanged reconciles, none of it needs a live NATS server.
  Pulled in `golang.org/x/crypto` as a new indirect dependency via
  `nats-io/nkeys`, pinned to v0.55.0 (not latest) to keep the module's Go
  version at 1.25.0 while still landing ahead of the CVE Trivy flagged in
  the version `go get`'s default resolution picked.

## 2026-09-11

- Initial build: `CheckoutGate` CRD, `controller-runtime` reconciler
  against live error rate/p99 latency/CPU saturation, a validating
  admission webhook over cert-manager TLS, a Svelte dashboard on a Go
  status API, a distroless nonroot image, Trivy + govulncheck +
  keyless Cosign wired into CI.
- Fixed a wrong pinned `trivy-action` version tag in CI (a guessed tag
  GitHub couldn't resolve, replaced with the same pinned SHA already
  proven working in this author's other repos).
- Fixed `govulncheck`'s own toolchain requirement in CI (the scanner
  needs a newer Go than this module targets to run at all).
- Bumped `golang.org/x/net` and `golang.org/x/text` for 3 real,
  reachable CVEs `govulncheck` flagged in the actual `Reconcile` call
  path.
- Bumped `golang.org/x/net` again (a second, different CVE) and
  `golang.org/x/oauth2`, both flagged by Trivy's broader
  (non-reachability-based) filesystem scan after the `govulncheck` fix
  had already shipped, the module's minimum Go version moved to 1.25
  as a result. Verified clean locally with both scanners before the
  next push, not just after CI failed a second time.
- Added `docs/`: an architecture doc, a getting-started guide, and a
  dedicated technology deep-dive for each real piece of this stack
  (`controller-runtime`, CRDs/codegen, admission webhooks,
  cert-manager/TLS, RBAC, Cosign/Sigstore, Trivy/govulncheck,
  distroless containers, Prometheus/PromQL, Svelte, Kustomize).
- Added `CONTRIBUTING.md`, `SECURITY.md`.
