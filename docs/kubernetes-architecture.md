# Rombay Local Kubernetes Architecture

This document defines the Kubernetes environment used to demonstrate Rombay locally. The cluster runs as a single-node Minikube profile on a developer workstation. Every runtime dependency runs inside Kubernetes; GitHub and GHCR remain external source-control and artifact services.

## 1. Goals and non-goals

### Goals

- Reproduce the complete environment from documented commands.
- Demonstrate Kubernetes, Helm, Argo CD, GitOps, stateful workloads, and observability.
- Keep application and platform ownership separated across repositories.
- Run Gateway, Core, Ledger, PostgreSQL, Kafka, and Redis together on one workstation.
- Provide a clear demo flow for reviewers without requiring a paid cloud account.

### Non-goals

- Production availability or disaster recovery.
- Multi-node scheduling and node-failure tolerance.
- Cloud provisioning or Terraform automation.
- Production-scale traffic, storage, security, or retention.
- Permanent public access to the local cluster.

## 2. Local topology

```mermaid
flowchart TB
  user["Developer or reviewer"]
  github["GitHub repositories"]
  ghcr["GitHub Container Registry"]

  subgraph laptop["Developer workstation"]
    ansible["Ansible local setup"]

    subgraph minikube["Minikube: single Kubernetes node"]
      entry["Ingress or kubectl port-forward"]

      subgraph argons["Namespace: argocd"]
        argocd["Argo CD"]
      end

      subgraph appns["Namespace: rombay"]
        gateway["Gateway Deployment"]
        core["Core Deployment"]
        ledger["Ledger Deployment"]
        migrations["Database migration Jobs"]
      end

      subgraph datans["Namespace: rombay-data"]
        coredb[("Core PostgreSQL")]
        ledgerdb[("Ledger PostgreSQL")]
        kafka[("Kafka single broker")]
        redis[("Redis standalone")]
      end

      subgraph obsns["Namespace: observability"]
        prometheus["Prometheus"]
        grafana["Grafana"]
      end
    end
  end

  ansible --> minikube
  github -->|desired state| argocd
  argocd --> appns
  argocd --> datans
  argocd --> obsns
  ghcr -->|pull images| appns
  user --> entry --> gateway
  gateway --> core
  core --> coredb
  core --> kafka
  kafka --> ledger
  ledger --> ledgerdb
  gateway --> redis
```

## 3. Workstation and cluster setup

`rombay-ansible` prepares the workstation and Minikube profile. It owns installation and local lifecycle automation for:

- Docker or another supported Minikube driver.
- `kubectl`.
- Helm.
- Minikube.
- The Minikube profile, resource allocation, and required add-ons.

Recommended starting allocation:

```bash
minikube start \
  --profile rombay \
  --driver docker \
  --cpus 4 \
  --memory 8192 \
  --disk-size 40g
```

A workstation with sufficient capacity should use six CPUs and 12 GiB of memory. Resource requests and limits must keep the stack usable at the smaller baseline.

The selected context must be verified before any bootstrap command:

```bash
kubectl config use-context rombay
kubectl cluster-info
```

## 4. Namespace model

| Namespace | Contents |
|---|---|
| `argocd` | Argo CD controllers, API server, and repository server |
| `rombay` | Gateway, Core, Ledger, migration Jobs, Services, and application configuration |
| `rombay-data` | Core PostgreSQL, Ledger PostgreSQL, Kafka, Redis, and their PVCs |
| `observability` | Prometheus, Grafana, dashboards, and scrape configuration |

Namespaces provide organization and policy boundaries, not failure isolation. All workloads still share one Minikube node.

## 5. Argo CD bootstrap

Argo CD runs inside Minikube in the `argocd` namespace. It is bootstrapped once from the workstation because it cannot install itself before its custom resources and controllers exist.

The bootstrap uses a pinned non-HA Argo CD release:

```bash
kubectl create namespace argocd

kubectl apply \
  --namespace argocd \
  --server-side \
  --force-conflicts \
  --filename https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.2/manifests/install.yaml
```

After the controllers are ready, the workstation applies one root `Application` from `rombay-kubernetes/bootstrap/argocd/root-application.yaml`. The root application points to `environments/local` and allows Argo CD to reconcile the rest of the stack.

```mermaid
flowchart LR
  bootstrap["One-time kubectl bootstrap"] --> argocd["Argo CD"]
  root["Root Application"] --> argocd
  git["rombay-kubernetes<br/>environments/local"] --> argocd
  argocd --> platform["Platform resources"]
  argocd --> apps["Rombay applications"]
```

The Argo CD UI is accessed locally and is not published permanently:

```bash
kubectl port-forward \
  --namespace argocd \
  service/argocd-server \
  8080:443
```

## 6. GitOps repository layout

The target structure for `rombay-kubernetes` is:

```text
rombay-kubernetes/
├── bootstrap/
│   └── argocd/
│       └── root-application.yaml
├── charts/
│   └── rombay-service/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
├── applications/
│   ├── gateway/
│   │   └── values-local.yaml
│   ├── core/
│   │   └── values-local.yaml
│   └── ledger/
│       └── values-local.yaml
├── platform/
│   ├── postgresql/
│   ├── kafka/
│   ├── redis/
│   ├── ingress/
│   └── observability/
├── environments/
│   └── local/
│       ├── kustomization.yaml
│       ├── applications.yaml
│       └── platform.yaml
└── .github/
    └── workflows/
        └── validate.yaml
```

The reusable Helm chart packages Kubernetes resources for a stateless service. It does not turn the application source repository into a Helm project.

## 7. Application resources

Each application uses, at minimum:

- One `Deployment` with one replica.
- One internal `ClusterIP` `Service`.
- Liveness, readiness, and startup probes.
- Explicit CPU and memory requests and limits.
- A dedicated `ServiceAccount` when Kubernetes API access is required.
- `ConfigMap` references for non-sensitive configuration.
- Existing `Secret` references for credentials.

Only Gateway receives an Ingress route. Core and Ledger remain cluster-internal.

A `PodDisruptionBudget`, topology spread constraints, and horizontal autoscaling are not baseline features for the single-node profile. They would not create real availability with one node and one replica.

## 8. Stateful services

The local profile deliberately uses reduced topologies:

| Service | Local topology | Ownership |
|---|---|---|
| Core PostgreSQL | One instance and one PVC | Runtime configuration in `rombay-kubernetes`; schema migration in `rombay-core` |
| Ledger PostgreSQL | One instance and one PVC | Runtime configuration in `rombay-kubernetes`; schema migration in `rombay-ledger` |
| Kafka | One broker using KRaft and one PVC | `rombay-kubernetes` |
| Redis | One standalone instance | `rombay-kubernetes` |

The default Minikube storage class is sufficient for the demo. Rook-Ceph is explicitly excluded because one node cannot provide meaningful Ceph failure-domain redundancy and the additional resource usage is unnecessary.

PVCs preserve state across Pod restarts, but they may be lost when the Minikube profile is deleted. Seed scripts and migrations must be able to recreate the demo state.

## 9. Database migrations

Core and Ledger own their schema migrations. Argo CD runs migrations as `PreSync` Jobs before updating the corresponding Deployment.

```mermaid
flowchart TD
  digest["Desired image digest changes"] --> job["Run PreSync migration Job"]
  job --> result{"Migration succeeded?"}
  result -- No --> stop["Stop sync and report failure"]
  result -- Yes --> rollout["Update Deployment"]
  rollout --> ready["Wait for readiness"]
```

Migration rules:

- The Job uses the same image digest as the application release.
- Runtime and migration database credentials are separate when practical.
- Migrations must remain compatible with the previous application version during a rolling update.
- Reverting an application image does not automatically reverse a database migration.
- Demo reset automation may recreate the local databases, but normal deployments must not depend on destructive resets.

## 10. Configuration and secrets

Non-sensitive settings are stored in Helm values or `ConfigMap` resources. Secret values are not stored in Git, including base64-encoded values.

The local bootstrap creates required Secrets from an ignored local environment file or generates them at setup time. The repository may contain only a documented example such as `.secrets.example.env`.

Argo CD manifests reference existing Secret names. GitHub Actions and application repositories do not receive the local cluster kubeconfig or local secret values.

## 11. Networking and demo access

- Gateway is the only application entry point.
- Core, Ledger, databases, Kafka, and Redis use `ClusterIP` Services.
- Argo CD and Grafana use temporary `kubectl port-forward` access for the demo.
- NetworkPolicies may document intended communication paths, but their enforcement depends on the Minikube networking configuration.
- No PostgreSQL, Kafka, or Redis port is exposed on the workstation network.

Recommended demo access:

```text
Gateway:  Ingress or temporary port-forward
Argo CD:  https://localhost:8080
Grafana:  http://localhost:3000
```

## 12. Observability

The local profile keeps observability intentionally small:

- Prometheus collects application and Kubernetes metrics.
- Grafana displays service health and payment-flow dashboards.
- Application logs remain available through `kubectl logs`.
- Loki and distributed tracing are optional and disabled by default to preserve memory.

Minimum demo signals include request rate, error rate, latency, Pod readiness, Pod restarts, Kafka consumer lag, outbox backlog, and payment outcomes.

## 13. Lifecycle

The environment should expose simple top-level commands:

```text
make setup       Install prerequisites and create Minikube
make bootstrap   Install Argo CD and apply the root Application
make status      Display Pods and Argo CD application health
make demo        Open or print local demo endpoints
make reset       Recreate application demo data
make down        Stop Minikube without deleting its data
make destroy     Delete the Minikube profile and all local data
```

`destroy` must be clearly documented as destructive. Stopping the profile is the normal end-of-demo action.

## 14. Accepted limitations

- The cluster, control plane, storage, and workloads share one workstation.
- There is no service-level or node-level high availability.
- Argo CD can reconcile only while Minikube and the workstation network are available.
- GitHub Actions cannot directly reach the local Kubernetes API.
- Local volumes are not backups.
- Resource limits favor demonstration reliability over production sizing.

These constraints must remain visible in the project documentation so the portfolio demonstrates sound engineering judgment without presenting the lab as production infrastructure.
