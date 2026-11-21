# Rombay System Architecture

This document describes the Rombay payment platform and the repository boundaries used by the local portfolio environment. The runnable environment is a single-node Minikube cluster on a developer workstation. It is a demonstration environment, not a highly available production system.

Detailed documents:

- [Local Kubernetes Architecture](kubernetes-architecture.md)
- [CI and GitOps Pipeline Architecture](pipeline-architecture.md)

## 1. Scope

The portfolio demonstrates:

- A payment API split into Gateway, Core, and Ledger services.
- Asynchronous processing through Kafka.
- Service-owned PostgreSQL schemas and migrations.
- Redis-backed rate limiting and short-lived coordination data.
- Container delivery through GitHub Actions, GHCR, Helm, and Argo CD.
- A reproducible local Kubernetes environment prepared with Ansible and Minikube.

The environment intentionally does not claim multi-node availability, production disaster recovery, or cloud infrastructure automation.

## 2. Runtime architecture

Only `rombay-gateway` is exposed to the demo client. Core, Ledger, PostgreSQL, Kafka, and Redis remain internal to the cluster.

```mermaid
flowchart LR
  client["Demo client"]

  subgraph cluster["Local Minikube cluster"]
    ingress["Ingress or port-forward"]

    subgraph apps["Namespace: rombay"]
      gateway["rombay-gateway<br/>Go"]
      core["rombay-core<br/>Spring Boot"]
      ledger["rombay-ledger<br/>Rust"]
    end

    subgraph data["Namespace: rombay-data"]
      redis[("Redis")]
      coredb[("Core PostgreSQL")]
      ledgerdb[("Ledger PostgreSQL")]
      kafka[("Kafka")]
    end

    subgraph platform["Platform namespaces"]
      argocd["Argo CD"]
      metrics["Prometheus and Grafana"]
    end
  end

  client --> ingress --> gateway
  gateway --> redis
  gateway --> core
  core --> coredb
  core -->|payment.created| kafka
  kafka -->|payment.created| ledger
  ledger --> ledgerdb
  ledger -->|payment.settled or payment.failed| kafka
  kafka -->|status events| core
  kafka -->|status events| gateway
  argocd -.-> apps
  gateway -.-> metrics
  core -.-> metrics
  ledger -.-> metrics
```

## 3. Service responsibilities

| Component | Responsibility | Persistent state |
|---|---|---|
| `rombay-gateway` | Authentication, rate limiting, idempotency checks, request routing, and webhooks | No application database; Redis is used only for short-lived coordination |
| `rombay-core` | Payment lifecycle, balance holds, transaction state, and event outbox | Dedicated Core PostgreSQL database |
| `rombay-ledger` | Double-entry journal, settlement result, and reconciliation records | Dedicated Ledger PostgreSQL database |
| Kafka | Payment events between services | Single-broker local data volume |
| Redis | Rate limits, cache, and temporary idempotency assistance | Standalone local data volume when persistence is enabled |

PostgreSQL deployment resources belong to `rombay-kubernetes`. Database schemas and migrations belong to the application that owns the data:

```text
rombay-core/migrations/      -> Core database schema
rombay-ledger/migrations/    -> Ledger database schema
rombay-kubernetes/           -> PostgreSQL runtime resources
```

Services must not read or write another service's database directly.

## 4. Repository boundaries

```mermaid
flowchart TB
  hub["rombay<br/>Project documentation"]
  ansible["rombay-ansible<br/>Local workstation and Minikube setup"]
  kubernetes["rombay-kubernetes<br/>Helm and GitOps desired state"]
  gatewayrepo["rombay-gateway<br/>Source and tests"]
  corerepo["rombay-core<br/>Source, tests, and Core migrations"]
  ledgerrepo["rombay-ledger<br/>Source, tests, and Ledger migrations"]
  ghcr["GHCR<br/>Immutable service images"]
  cluster["Local Minikube cluster"]

  hub -.-> ansible
  hub -.-> kubernetes
  hub -.-> gatewayrepo
  hub -.-> corerepo
  hub -.-> ledgerrepo
  gatewayrepo --> ghcr
  corerepo --> ghcr
  ledgerrepo --> ghcr
  ansible --> cluster
  kubernetes --> cluster
  ghcr --> cluster
```

| Repository | Owns | Does not own |
|---|---|---|
| `rombay` | Project overview, business architecture, Kubernetes architecture, and pipeline documentation | Runtime manifests or application source |
| `rombay-ansible` | Local prerequisites, Minikube lifecycle, and cluster bootstrap commands | Application and platform desired state |
| `rombay-kubernetes` | Argo CD bootstrap, Helm charts, local values, platform resources, and application deployment configuration | Application builds or database schema source files |
| Application repositories | Source code, tests, Dockerfile, service-owned migrations, and CI workflow | Cluster credentials and platform manifests |

`rombay-terraform` is not part of the Rombay local deployment architecture.

## 5. Payment flow

The merchant receives a pending response before the asynchronous Ledger operation completes.

```mermaid
sequenceDiagram
  participant Client as Demo client
  participant Gateway
  participant Core
  participant Kafka
  participant Ledger

  Client->>Gateway: POST /payments
  Gateway->>Gateway: Authenticate, rate-limit, and check idempotency
  Gateway->>Core: Create payment
  Core->>Core: Hold funds and write outbox event
  Core-->>Gateway: PENDING
  Gateway-->>Client: 202 PENDING
  Core->>Kafka: payment.created
  Kafka->>Ledger: payment.created
  Ledger->>Ledger: Write balanced journal entry
  Ledger->>Kafka: payment.settled or payment.failed
  Kafka->>Core: Update payment status
  Kafka->>Gateway: Prepare final webhook
  Gateway-->>Client: Final status webhook
```

Every Kafka consumer must be idempotent because the local architecture still assumes at-least-once delivery.

## 6. Payment states

```mermaid
stateDiagram-v2
  [*] --> PENDING: funds held
  PENDING --> SUCCESS: payment.settled
  PENDING --> FAILED: payment.failed
  PENDING --> EXPIRED: timeout
  SUCCESS --> [*]
  FAILED --> [*]
  EXPIRED --> [*]
```

`SUCCESS`, `FAILED`, and `EXPIRED` are terminal states. The Core service remains the source of truth for the payment status; Redis and Kafka are not sources of truth.

## 7. Security boundaries

- Only Gateway is reachable by the demo client.
- Core, Ledger, PostgreSQL, Kafka, and Redis use cluster-internal services.
- Database credentials are different for Core and Ledger.
- Runtime database identities should not receive schema migration privileges.
- Secrets are created locally and are never committed to Git.
- Application repositories and GitHub Actions do not receive a local kubeconfig.
- Logs must not include JWTs, API keys, passwords, or complete sensitive payloads.

## 8. Local environment limitations

The local environment uses one Kubernetes node and reduced replica counts. Therefore:

- Node failure stops the complete environment.
- Persistent volumes are local to Minikube.
- PostgreSQL, Kafka, and Redis do not provide high availability.
- A `PodDisruptionBudget` cannot provide availability when only one replica and one node exist.
- Horizontal scaling is optional and does not add node-level resilience.
- Deleting the Minikube profile may delete all local data.

These limitations are accepted because the environment is designed for repeatable portfolio demonstrations. A production reference architecture would require separate sizing, availability, security, backup, and disaster-recovery decisions.
