# Release Runbook

One `vX.Y.Z-beta.N` tag on `main` runs `.github/workflows/release.yml`, which:

1. re-runs every quality gate (`make qa`);
2. builds, Trivy-scans, publishes, and Cosign-signs `gateway` and `operator`
   images on GHCR, then mirrors the same digests to Docker Hub and signs them;
3. builds `kavryctl` for Linux, macOS, and Windows (amd64, arm64), signs
   `SHA256SUMS`, and creates a GitHub prerelease in this repository;
4. pushes the chart to `oci://ghcr.io/kavrynt/charts/kavrynt` and mirrors it
   to `oci://registry-1.docker.io/kavrynt/kavrynt`;
5. installs the published Docker Hub chart and images in Kind and runs the
   product loop (`make e2e-release`).

Nothing is published if step 1 fails. Images are published only after their
Trivy scan passes.

## One-Time Setup

| Item | Where | Why |
| --- | --- | --- |
| `release` environment | Repository settings → Environments | Referenced by the publish jobs |
| `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` | Repository or `release` environment secrets | Docker Hub mirror for images and chart. Use an access token scoped to the `kavrynt` namespace with read/write |
| Actions write access for `kavrynt/kavrynt` | GHCR package settings for `gateway`, `operator`, `charts/kavrynt` → Manage Actions access | Packages created by the archived component repositories are linked to them |
| Public Docker Hub repositories `kavrynt/gateway`, `kavrynt/operator`, `kavrynt/kavrynt` | Docker Hub | Trial users pull anonymously |
| Artifact Hub repository for `oci://ghcr.io/kavrynt/charts/kavrynt` | [artifacthub.io](https://artifacthub.io/) → Control Panel → Add repository (kind Helm charts, OCI URL) | Chart discovery. Then push the ownership metadata once, and again whenever `charts/artifacthub-repo.yml` changes (see below) |

Artifact Hub ownership metadata (requires [ORAS](https://oras.land/) and a
GHCR login with package write access). Add the `repositoryID` Artifact Hub
shows to `charts/artifacthub-repo.yml` first to get the Verified Publisher
badge:

```bash
oras push ghcr.io/kavrynt/charts/kavrynt:artifacthub.io \
  --config /dev/null:application/vnd.cncf.artifacthub.config.v1+yaml \
  charts/artifacthub-repo.yml:application/vnd.cncf.artifacthub.repository-metadata.layer.v1.yaml
```

Chart metadata shown on Artifact Hub (license, images, CRDs, links,
prerelease flag) lives in the `annotations` of `charts/kavrynt/Chart.yaml`.
The image tags and the prerelease flag are part of the release contract.

On the GitHub Free plan, environment secrets and required reviewers are not
available for private repositories. Use repository secrets until the
organization moves to GitHub Team, then move the secrets into the `release`
environment and require an owner approval.

## Release Steps

```bash
set -euo pipefail
test -z "$(git status --porcelain --untracked-files=all)"  # Include untracked files.

# 1. Before tagging, review the MCP alignment page.
#    Check docs/MCP-ALIGNMENT.md against the MCP changelog: add a table for
#    any revision newer than the newest one there, update rows whose Kavrynt
#    behavior changed, and confirm every spec it cites is still Implemented in
#    specs/README.md.
#    If edits are needed, commit them and land them on develop through a pull
#    request before promotion.

# 2. Sync local develop to the merged remote commit and verify that commit.
git switch develop
git fetch origin develop
git merge --ff-only origin/develop
DEVELOP_COMMIT=$(git rev-parse origin/develop)
test "$(git rev-parse HEAD)" = "$DEVELOP_COMMIT"  # Stop if local develop has other commits.
test -z "$(git status --porcelain --untracked-files=all)"
make qa
test -z "$(git status --porcelain --untracked-files=all)"  # QA must leave the verified commit unchanged.
#    Confirm the QA workflow passed for this exact commit.
gh run list -R kavrynt/kavrynt --commit "$DEVELOP_COMMIT" --workflow qa.yml \
  --limit 1 --json conclusion --jq '.[0].conclusion' | grep -qx success
```

Before promotion, verify in GitHub that **every applicable required CI check**
for `DEVELOP_COMMIT` passed, including CodeQL where required. The QA workflow
check alone does not cover other workflows. Continue in the same shell only
after confirming the repository's current required checks and their results.

```bash
set -euo pipefail

# 3. Promote the verified develop commit to main.
git fetch origin develop
test "$(git rev-parse origin/develop)" = "$DEVELOP_COMMIT"  # Reverify if develop advanced.
git switch main
git pull --ff-only origin main
git merge --no-ff "$DEVELOP_COMMIT" -m "Release 0.0.2-beta.1"
git push origin main

# 4. Tag and push (the version must equal charts/kavrynt/Chart.yaml).
git tag -a v0.0.2-beta.1 -m "Kavrynt 0.0.2-beta.1"
git push origin v0.0.2-beta.1

# 5. Watch the workflow.
gh run watch -R kavrynt/kavrynt "$(gh run list -R kavrynt/kavrynt --workflow release.yml --limit 1 --json databaseId --jq '.[0].databaseId')"
```

## Verify

Use Cosign 3.0 or newer: the workflow signs with Cosign 3, and Cosign 2
reports "no signatures found".

```bash
VERSION=0.0.2-beta.1
for image in gateway operator; do
  cosign verify \
    --certificate-identity "https://github.com/kavrynt/kavrynt/.github/workflows/release.yml@refs/tags/v${VERSION}" \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com \
    "docker.io/kavrynt/${image}:${VERSION}"
done
helm show chart oci://registry-1.docker.io/kavrynt/kavrynt --version "$VERSION"
```

Only after verification: merge the prepared `product-docs` and `website`
branches that describe the new version.

Then, on `develop`, set the default `UPGRADE_FROM_VERSION` in
`scripts/e2e-kind.sh` to the version just released, so every later change is
tested as an upgrade from it and a rollback to it. `LEGACY_FROM_VERSION`
stays `0.0.5-beta.1`: it covers the one-time CRD adoption and the
authentication choice for installs that predate both.

## If The Workflow Fails

- Before any publish step: fix on `develop`, promote again, delete and recreate
  the tag (`git push --delete origin vX` then re-tag). Nothing was published.
- After images were published: never overwrite a published tag. Fix forward
  with the next prerelease number (`0.0.2-beta.2`).
