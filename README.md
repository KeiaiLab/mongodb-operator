<p align="center">
  <a href="https://keiailab.com">
    <img src="docs/branding/symbol.png" alt="keiailab" width="96"/>
  </a>
</p>

# mongodb-operator

A lightweight, **MIT-licensed** Kubernetes operator for running **vanilla official `mongo` 8.0–9.0** images on Kubernetes. It manages ReplicaSets, Sharded Clusters (with declarative shard scale-out, member-state readiness, and marker-based resync), self-managed `$search` / `$vectorSearch` (`mongot`), cert-manager TLS, and Prometheus observability.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/keiailab)](https://artifacthub.io/packages/helm/keiailab/mongodb-operator)
[![Go](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go)](go.mod)
[![MongoDB](https://img.shields.io/badge/MongoDB-8.0%20|%208.2%20|%208.3%20|%209.0-47A248?logo=mongodb)](#supported-mongodb-versions)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.26+-326CE5?logo=kubernetes)](#requirements)

The operator does not bundle or redistribute MongoDB. It pulls official `mongo` community images at runtime and orchestrates them; you remain responsible for complying with MongoDB's [SSPL](https://www.mongodb.com/licensing/server-side-public-license) license terms.

## Architecture at a Glance

```text
  CRDs (v1beta1)                          Managed Workloads
  ──────────────                          ─────────────────
  MongoDB          ──┐
  MongoDBSharded   ──┼──▶ mongodb-operator ──▶ StatefulSets (mongod / configsvr / shards)
  MongoDBSearch    ──┤       (Go / driver v2)   Deployments (mongos) + Services + PDB + NetworkPolicy
  MongoDBSearchIndex ┘                          Optional sidecars: mongot ($search/$vectorSearch), exporter
                                                Optional integrations: cert-manager TLS, ServiceMonitor
```

All MongoDB operations (`rs.initiate()`, `sh.addShard()`, admin bootstrap, readiness checks, and search index lifecycle) run natively through `mongo-go-driver/v2` — no `kubectl exec` or piped shell scripts.

## Features

- **Replica sets (`MongoDB`)** — creates StatefulSets, headless and client Services, keyfile, runs `rs.initiate()`, waits for primary election, and bootstraps the admin user via the localhost exception.
- **Sharded clusters (`MongoDBSharded`)** — brings up config servers, shard replica sets, and `mongos` routers, initiates each replica set, and registers shards. Increasing `spec.shards.count` adds and registers new shards (`sh.addShard()`). Includes optional `MemberState` readiness gating and `Marker`-based pod resync.
- **Self-managed `$search` & `$vectorSearch` (`MongoDBSearch`, `MongoDBSearchIndex`)** — *Public Preview*. Injects and configures Community `mongot` sidecars on ReplicaSets or Sharded Clusters and reconciles full-text and vector search indexes declaratively. See [docs/advanced/search.md](docs/advanced/search.md).
- **TLS & authentication** — SCRAM-SHA-256 with admin credentials sourced from a Secret, plus optional cert-manager integration for in-transit encryption.
- **Observability** — Prometheus `mongodb_exporter` sidecars (with configurable per-member resources), `ServiceMonitor`, and optional `PrometheusRule` alerts & Grafana dashboards.
- **Security hardening** — restricted PodSecurity profile, opt-in `PodDisruptionBudget`, and deny-by-default `NetworkPolicy` generation.

## How It Compares

| Feature | **KeiaiLab `mongodb-operator`** | **MongoDB Community Operator** | **Percona Operator for MongoDB** |
|---|---|---|---|
| **Operator license** | MIT | Apache 2.0 | Apache 2.0 |
| **Database image** | Vanilla official `mongo` (8.0–9.0) | Official `mongo` (SSPL) | Percona Server for MongoDB |
| **ReplicaSet lifecycle** | Yes | Yes | Yes |
| **Sharded Clusters + shard scale-out** | Yes (built-in) | No (Enterprise Operator only) | Yes |
| **Self-managed `$search` / `$vectorSearch`** | **Yes (`mongot` sidecar, Preview)** | No | No |
| **Backup & PITR maturity** | Experimental (off by default) | No (manual / Ops Manager) | **Production-mature (PBM)** |
| **Best fit** | Vanilla `mongo` 8.0–9.0 + Sharding + `$search`/`$vectorSearch` | Simple ReplicaSets | Production Backup/PITR & Percona Server |

> **Honest guidance:** If you need battle-tested automated PITR backups out of the box today, use the **Percona Operator for MongoDB**. Choose **KeiaiLab `mongodb-operator`** if you want an MIT-licensed operator managing vanilla `mongo` 8.0–9.0 images with built-in sharding and self-managed `$search` / `$vectorSearch`.

## Requirements

- Kubernetes 1.26+
- Helm 3.8+ (for Helm installation)
- For TLS & webhooks: [cert-manager](https://cert-manager.io/)
- For metrics scraping: a Prometheus stack that understands `ServiceMonitor` (e.g. `kube-prometheus-stack`; disable via `--set metrics.serviceMonitor.enabled=false` if absent)

## Installation

### Helm (OCI — Recommended)

```bash
helm install mongodb-operator oci://ghcr.io/keiailab/charts/mongodb-operator \
  --namespace mongodb-operator-system --create-namespace
```

### Helm Repository

```bash
helm repo add keiailab https://keiailab.github.io/charts
helm repo update

helm install mongodb-operator keiailab/mongodb-operator \
  --namespace mongodb-operator-system --create-namespace
```

The replica-set, sharded, and search controllers (`features.sharded.enabled=true`, `features.search.enabled=true`) are enabled by default; `MongoDBSearch` is a no-op unless you create a `MongoDBSearch` resource. Experimental and opt-in features (`features.backup.enabled`, `features.autoscaling.enabled`, `webhook.enabled`) are off by default (webhooks require cert-manager).

### From source

```bash
make install   # install CRDs into the current kube context
make deploy IMG=<your-registry>/mongodb-operator:<tag>
```

## Usage

### Replica set

```yaml
apiVersion: mongodb.keiailab.com/v1beta1
kind: MongoDB
metadata:
  name: my-mongodb
  namespace: database
spec:
  members: 3
  version:
    version: "9.0.2"
  storage:
    storageClassName: standard
    size: 10Gi
  auth:
    mechanism: SCRAM-SHA-256
    adminCredentialsSecretRef:
      name: mongodb-admin
  monitoring:
    enabled: true
```

```bash
kubectl create namespace database
kubectl create secret generic mongodb-admin \
  --from-literal=username=admin \
  --from-literal=password=change-me \
  -n database
kubectl apply -f my-mongodb.yaml
```

### Sharded cluster

```yaml
apiVersion: mongodb.keiailab.com/v1beta1
kind: MongoDBSharded
metadata:
  name: my-sharded
  namespace: database
spec:
  version:
    version: "9.0.2"
  configServer:
    members: 3
    storage:
      size: 5Gi
  shards:
    count: 2
    membersPerShard: 3
    storage:
      size: 50Gi
  mongos:
    replicas: 2
```

To add shards, raise the count — the operator brings up the new shard's replica
set and runs `sh.addShard()`, after which MongoDB's balancer migrates chunks:

```bash
kubectl patch mongodbsharded my-sharded --type=merge \
  -p '{"spec":{"shards":{"count":3}}}'
```

### Self-managed `$search` / `$vectorSearch` (Public Preview)

```yaml
apiVersion: mongodb.keiailab.com/v1beta1
kind: MongoDBSearch
metadata:
  name: my-search
  namespace: database
spec:
  source:
    kind: MongoDB
    mongodbResourceRef:
      name: my-mongodb
```

Declare indexes with `MongoDBSearchIndex` (`search` or `vectorSearch`). Full guide: [docs/advanced/search.md](docs/advanced/search.md).

More examples — minimal, production, GitOps, monitoring — live in
[`examples/`](examples/), and runnable samples in [`config/samples/`](config/samples/).

> The CRDs are served at both `v1alpha1` and `v1beta1`; `v1beta1` is the storage
> version. New manifests should use `v1beta1`.

## Supported MongoDB versions

MongoDB 8.0, 8.2, 8.3 and 9.0 (default `9.0.2`). The admission webhook also
enforces single-step upgrades (e.g. 8.0 → 8.2, not 8.0 → 8.3; across the major
only 8.3 → 9.0). Version support is enforced by `IsSupportedMongoDBVersion`; see
[`api/v1beta1/version_validation_test.go`](api/v1beta1/version_validation_test.go).

## Status

What is wired into the manager and exercised by tests:

| Capability | State |
|---|---|
| Replica set lifecycle (initiate, admin bootstrap, TLS, metrics) | **Stable**, on by default |
| Sharded cluster lifecycle + shard scale-out | **On by default**; scale-out covered by unit tests, soak-test before relying on it for production |
| Self-managed `$search` / `$vectorSearch` (`MongoDBSearch`, `MongoDBSearchIndex`) | **Public Preview**, on by default (CR opt-in; uses Community `mongot` sidecar) |
| Validating admission webhooks | **Gated off by default** — requires cert-manager |
| Backups to S3 / PVC (`MongoDBBackup`) | **Gated off by default** — no automated test coverage and credentials are not yet handled safely; treat as experimental |
| HPA for `mongos` | **Gated off by default** — experimental |

Replica-set member removal is not automated: scaling down only reduces
StatefulSet replicas without calling `rs.remove()`, so remove members manually.

## Roadmap

The repository also contains CRDs and reconcile loops that are scaffolding for
future work — they watch their resources and update status, but do not yet perform
their real external integrations, and are off by default:

- Point-in-time recovery (oplog upload)
- Cross-cluster federation (`MongoDBFederation`, `MongoDBClusterGroup`)
- Query insights / advisories (`MongoDBInsights`)
- Encryption-at-rest via external KMS (Vault, AWS, GCP, Azure)
- LDAP authentication

## Development

```bash
make build       # build the manager binary
make test-unit   # unit tests (no cluster required)
make test        # full suite, requires envtest binaries
make run         # run the controller against the current kube context
make lint        # go vet + staticcheck + golangci-lint
```

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md); commits must
carry a `Signed-off-by` trailer ([DCO](https://developercertificate.org/)).

## License & Branding

- License: [MIT](LICENSE)
- Brand assets and usage guidelines: [docs/BRANDING.md](docs/BRANDING.md)
