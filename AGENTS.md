# AGENTS.md

Instructions for coding agents (Codex, Cursor, Copilot, Gemini, Claude, and
others) working in the Kavrynt runtime repository.

**[CLAUDE.md](CLAUDE.md) is the contract for this repository. Read all of it
before changing anything.** It holds the architecture, what works today, the
security and engineering standards, the end-to-end contract, and the current
state and next steps. This file only summarizes it so that tools that read
`AGENTS.md` start in the right place. When the two disagree, CLAUDE.md wins;
fix this file.

## The project in one paragraph

Kavrynt is a Kubernetes-native MCP control plane that teams install in their
own clusters: an `MCPServer` CRD and an Operator that validates servers and
discovers their tools, a Gateway that authenticates MCP clients, applies
policy, writes audit events, and proxies HTTP MCP traffic at
`/mcp/<namespace>.<name>`, a read-only web console on the Gateway, and the
`kavryctl` CLI. One Go module, one version, one Helm chart
(`charts/kavrynt`). The repository is public under Apache-2.0.

## Layout

| Path | What |
| --- | --- |
| `cmd/`, `internal/gateway`, `internal/operator`, `internal/kavryctl` | The three binaries |
| `internal/{egress,mcpmeta,mcpsession,scope,upstreamcred}` | Code shared by the Gateway and the Operator |
| `api/v1alpha1`, `config/`, `charts/kavrynt` | API types, CRD and RBAC, Helm chart (the CRD exists twice; keep both identical) |
| `specs/` | Feature specs with requirement IDs; user-visible changes start here |
| `docs/` | ADRs, release, e2e, testing, runbooks, component docs |
| `test/`, `scripts/` | Kind e2e, alert, dashboard, and console tests; installers; release contract |

## Commands

```bash
make qa              # every local gate; must pass before a pull request
make test            # go test -race ./...
make spec-check      # spec format and requirement-to-test traceability
make console-test    # console unit tests (Node 22+)
make helm-unittest   # chart tests (run make helm-plugins once)
make e2e-kind        # disposable Kind cluster, full product loop
```

Toolchain: Go 1.26+, Node 22+, Docker, Helm 3 or 4, kubectl, Kind. Unit
tests run without network access (fake `http.RoundTripper`s,
`t.TempDir()`); `make e2e-kind` needs the network to install the previous
published chart and pull its images.

## Rules that are easy to break

- **Specs first.** A user-visible change (the `MCPServer` API, Gateway
  endpoints or security behavior, the console, `kavryctl`, Helm values, the
  Cloud connector) starts from a spec in `specs/NNNN-name/`
  ([process](specs/README.md)); if none exists, write one as `Draft` and
  stop for review. Never implement a `Draft` spec. Bug fixes, refactors,
  dependency bumps, and docs need no spec. Cite requirement IDs in tests
  (`// Verifies SPEC-0001-R03.`); never renumber them.
- **Do not overstate.** Docs, comments, and release notes describe only what
  is implemented and tested. Approvals are not implemented.
- **Component boundaries.** The Gateway has no reconciliation logic; the
  Operator never proxies traffic; `kavryctl` imports no server internals.
- **Untrusted input.** Manifests, MCP payloads, tool metadata, and traffic
  are untrusted. The console inserts data with `textContent` only, uses
  classic scripts, and has no build step.
- **Chart values.** Every new value goes into the hand-written
  `values.schema.json` and is covered in `charts/kavrynt/tests/`.
- **Security.** No secrets, tokens, kubeconfigs, or keys in commits or logs.
  Gateway RBAC stays read-only with no Secret access. Actions are pinned by
  commit SHA and base images by digest; the chart's runtime image tags equal
  the chart version (release contract).
- **Public repository.** Keep internal infrastructure, cloud accounts,
  pricing, customer names, and undisclosed vulnerabilities out of commits,
  issues, and pull requests. Report vulnerabilities as described in
  [SECURITY.md](SECURITY.md).

## Workflow

- GitFlow: branch `feature/<name>` from `develop`; pull requests target
  `develop`, or the parent branch of a stacked pull request; releases are
  tagged on `main` only.
- Commit, push, open pull requests, merge, tag, or release only when the
  owner asks. Never force-push shared branches. Preserve uncommitted work.
- Before pushing: `make qa`, then a local CodeRabbit review against the pull
  request's base (`coderabbit review --agent --base <base> -c CLAUDE.md`),
  fixing what holds. Merge only after every CI check and the CodeRabbit review pass.
- Version bumps touch several files at once; follow "Bumping The Version" in
  CLAUDE.md and [docs/RELEASE.md](docs/RELEASE.md).

## Where to pick up

Read "Current State And Next Steps" at the end of CLAUDE.md, then check the
live state:

```bash
gh issue list -R kavrynt/kavrynt --state open --label accepted
gh pr list -R kavrynt/kavrynt --state open
```
