# Rombay Local CI and GitOps Pipeline Architecture

This document defines the delivery pipeline for the local Rombay portfolio environment. GitHub Actions performs continuous integration and publishes immutable container images. Argo CD runs inside Minikube and pulls the desired state from `rombay-kubernetes` whenever the local cluster is running.

GitHub Actions never connects to the workstation or receives a local kubeconfig.

## 1. Key decisions

- The only runnable environment is a local Minikube cluster.
- Application repositories own source code, tests, Dockerfiles, database migrations, and image builds.
- GHCR stores immutable application images.
- `rombay-kubernetes` is the GitOps source of truth for the local cluster.
- Helm renders Kubernetes resources; Argo CD performs reconciliation.
- Argo CD runs in Minikube and pulls from GitHub.
- Image updates use immutable digests rather than `latest` tags.
- `rombay-ansible` prepares the workstation and Minikube, but does not deploy application manifests.
- Terraform is not part of the Rombay pipeline.

## 2. End-to-end flow

```mermaid
flowchart LR
  developer["Developer"] --> pr["Application pull request"]

  subgraph github["GitHub"]
    pr --> ci["Lint, test, build, and scan"]
    ci --> merge["Merge to default branch"]
    merge --> image["Build release image once"]
    image --> ghcr["Push image to GHCR"]
    ghcr --> digest["Resolve immutable digest"]
    digest --> update["Open image update PR"]
    update --> validate["Validate Helm and manifests"]
    validate --> gitops["Merge desired-state change"]
  end

  subgraph local["Developer workstation"]
    minikube["Minikube"]
    argocd["Argo CD"]
    migrations["PreSync migration Job"]
    workloads["Gateway, Core, and Ledger"]

    minikube --> argocd
    argocd --> migrations
    migrations --> workloads
  end

  gitops -->|pull desired state| argocd
  ghcr -->|pull image by digest| workloads
```

The pipeline can complete its GitHub work while the workstation is offline. Deployment occurs the next time Minikube and Argo CD are running and can reach GitHub and GHCR.

## 3. Repository responsibilities

| Repository | Pipeline responsibility |
|---|---|
| `rombay-gateway` | Gateway linting, tests, image build, scan, and publication |
| `rombay-core` | Core linting, tests, integration tests, migrations, image build, scan, and publication |
| `rombay-ledger` | Ledger linting, tests, integration tests, migrations, image build, scan, and publication |
| `rombay-kubernetes` | Helm chart, local values, Argo CD Applications, platform resources, and manifest validation |
| `rombay-ansible` | Local dependency checks, Minikube setup, and bootstrap orchestration |
| `rombay` | Architecture and portfolio documentation |

Application repositories never store local cluster credentials. `rombay-kubernetes` never rebuilds an application image.

## 4. Application pull-request workflow

Every application pull request runs checks appropriate to its language and service:

```mermaid
flowchart LR
  pr["Pull request"] --> format["Format and lint"]
  format --> unit["Unit tests"]
  unit --> integration["Integration tests"]
  integration --> build["Build container without publishing"]
  build --> scan["Dependency and image scan"]
  scan --> checks["Required checks"]
```

Integration tests may use ephemeral PostgreSQL, Kafka, and Redis containers on the GitHub-hosted runner. These test containers are independent from the Minikube demo environment.

The pull request is the human review gate for source-code changes.

## 5. Application release workflow

After a change is merged into the application's default branch:

1. Run the required tests again against the merged commit.
2. Build one release image.
3. Generate an SBOM.
4. Scan the final image.
5. Push the image to GHCR with a commit-SHA tag.
6. Resolve the registry digest.
7. Open an image-only pull request against `rombay-kubernetes`.

The deployed identity is the digest:

```text
ghcr.io/rombay-tbk/rombay-core@sha256:0123456789abcdef...
```

Tags remain useful for humans but are not treated as immutable deployment identities.

## 6. Desired-state update

The release workflow changes only the selected application's digest in its local values file:

```diff
 image:
   repository: ghcr.io/rombay-tbk/rombay-core
-  digest: sha256:old
+  digest: sha256:new
```

The update pull request runs:

- `helm lint`.
- `helm template` for the local environment.
- Kubernetes schema validation.
- YAML formatting checks.
- Secret scanning.
- A guard that rejects unexpected files in an image-only update.

An image-only pull request may be auto-merged after every required check succeeds. Platform, security, resource, database topology, and Argo CD changes require human review.

There is no promotion service. The update is created by a GitHub Actions workflow using narrowly scoped repository credentials.

## 7. Local reconciliation

Argo CD watches `rombay-kubernetes`:

```text
Repository:      https://github.com/rombay-tbk/rombay-kubernetes.git
Revision:        main
Path:            environments/local
Destination:     https://kubernetes.default.svc
Sync policy:     automated, prune, self-heal
```

When the desired digest changes:

```mermaid
sequenceDiagram
  participant Git as rombay-kubernetes
  participant Argo as Argo CD in Minikube
  participant Job as Migration Job
  participant K8s as Kubernetes
  participant GHCR

  Argo->>Git: Poll desired state
  Git-->>Argo: New image digest
  Argo->>Job: Run PreSync migration
  Job-->>Argo: Migration succeeded
  Argo->>K8s: Apply rendered manifests
  K8s->>GHCR: Pull image by digest
  K8s-->>Argo: Deployment ready
```

If Minikube is stopped, Argo CD performs no deployment. The Git commit remains the desired state and is reconciled after the cluster starts again.

## 8. Helm's role

Helm is a manifest renderer and packaging mechanism in this architecture:

```text
charts/rombay-service
        +
applications/core/values-local.yaml
        ↓
Argo CD renders Helm templates
        ↓
Deployment + Service + ConfigMap + migration Job
```

The application itself does not become Helm. Source code and image production remain in the application repository; Kubernetes resource templates remain in `rombay-kubernetes`.

GitHub Actions validates Helm output but does not run `helm upgrade` against Minikube.

## 9. Database migration flow

Core and Ledger migrations run before their application rollout:

```mermaid
flowchart TD
  update["Image digest update"] --> migration["Argo CD PreSync migration Job"]
  migration --> result{"Succeeded?"}
  result -- No --> failed["Sync fails and rollout stops"]
  result -- Yes --> rollout["Deployment rolling update"]
  rollout --> readiness["Readiness verification"]
```

Rules:

- The migration Job uses the same image digest as the application release.
- Core migrations target only the Core database.
- Ledger migrations target only the Ledger database.
- Runtime users should not receive schema-changing privileges.
- Schema changes must be backward-compatible with the previous image.
- Application rollback does not imply database rollback.

## 10. Verification

GitHub Actions can verify build and manifest quality, but it cannot declare the local deployment successful. Local deployment verification requires:

- Argo CD reports `Synced` and `Healthy`.
- Migration Jobs complete successfully.
- Deployments reach their desired available replicas.
- Readiness probes pass.
- Gateway smoke tests pass from the workstation.
- Kafka consumer lag and application error rates remain acceptable for the demo.

A local command should collect this evidence:

```text
make status
```

For a portfolio demonstration, screenshots or a short recording may show GitHub Actions, GHCR, Argo CD health, Kubernetes Pods, and Grafana dashboards.

## 11. Rollback

Rollback changes Git rather than the live cluster directly:

```text
Unhealthy release
    ↓
Revert the image-digest commit in rombay-kubernetes
    ↓
Merge after validation
    ↓
Argo CD reconciles the previous digest when Minikube is running
    ↓
Verify application and migration compatibility
```

Do not use a manual `helm rollback` for resources owned by Argo CD. A manual live-cluster change would be overwritten by self-healing and would diverge from Git.

## 12. Platform changes

Changes to PostgreSQL, Kafka, Redis, Argo CD, observability, ingress, secrets, RBAC, or resource limits use a normal reviewed pull request in `rombay-kubernetes`.

The validation pipeline renders the complete local environment before merge. Argo CD applies the merged change when the local cluster is available.

Operator and CRD upgrades must be reviewed separately from application image releases.

## 13. Secrets and access

- GitHub Actions receives only credentials needed to publish to GHCR and create the allowed GitOps update.
- GitHub Actions does not receive the workstation kubeconfig.
- Local Kubernetes Secrets are generated or created during bootstrap and are not committed.
- Private GHCR images require a locally created image pull secret.
- Public portfolio images may be pulled without registry credentials.
- Workflow logs must not print tokens, passwords, or secret payloads.

## 14. Workflow inventory

| Repository | Workflow | Trigger | Result |
|---|---|---|---|
| Application repository | `ci.yaml` | Pull request | Tests and validates the candidate change |
| Application repository | `release.yaml` | Merge to default branch | Publishes an immutable image and opens a digest update PR |
| `rombay-kubernetes` | `validate.yaml` | Pull request | Validates Helm and rendered Kubernetes resources |
| `rombay-ansible` | `lint.yaml` | Pull request | Runs Ansible lint and syntax checks only |

No GitHub workflow deploys directly to the local cluster.

## 15. Accepted limitations

- Continuous delivery depends on the workstation and Minikube being running.
- GitHub cannot perform a live post-deployment test against the local cluster.
- There is only one local environment; there is no development-to-staging-to-production promotion.
- The single-node cluster does not demonstrate high availability.
- Image-only auto-merge requires careful path restrictions and repository credentials.

These limitations are explicit design choices for a local, reproducible portfolio rather than hidden production assumptions.
