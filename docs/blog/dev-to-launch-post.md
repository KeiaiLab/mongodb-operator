---
title: "Running Vanilla MongoDB 9.0 Sharded Clusters and $vectorSearch (mongot) on Kubernetes: Lessons from Building an MIT Operator"
published: false
description: "Why we built a lightweight MIT Kubernetes operator for official mongo 8.0–9.0 images, how we handle sharded scale-out and Community mongot sidecars on Ceph RBD, and how it honestly compares to Percona."
tags: kubernetes, mongodb, opensource, devops
cover_image: https://github.com/keiailab/mongodb-operator/raw/main/docs/branding/cover.png
canonical_url: https://github.com/keiailab/mongodb-operator
---

## Why Another MongoDB Operator?

When you want to run MongoDB on Kubernetes, two mature options dominate:

1. **Percona Operator for MongoDB** (Apache 2.0) — battle-tested, great sharding, and production-mature backups/PITR via Percona Backup for MongoDB (PBM), built around Percona Server for MongoDB.
2. **MongoDB Community Operator** — official, simple ReplicaSets, but sharded clusters and automated backups are gated behind MongoDB Enterprise / Ops Manager.

We needed something narrower and more specific for our own clusters:

- **Official vanilla `mongo` 8.0–9.0 images** (with the understanding that the `mongo` database engine itself remains under MongoDB's SSPL license)
- **Sharded clusters with declarative shard scale-out** (`MongoDBSharded`)
- **Self-managed `$search` and `$vectorSearch`** using Community `mongot` sidecars (`MongoDBSearch` / `MongoDBSearchIndex`)
- **Pure Go driver operations** (`mongo-go-driver/v2`) instead of `kubectl exec` + shell scripts

So we built [**`keiailab/mongodb-operator`**](https://github.com/keiailab/mongodb-operator) (MIT-licensed).

> **Upfront honesty:** If your top priority today is battle-tested, automated S3/PITR backup out of the box, use the **Percona Operator for MongoDB** — our `MongoDBBackup` controller is still experimental and gated off by default. Where `mongodb-operator` shines is running vanilla `mongo` 8.0–9.0 ReplicaSets, Sharded Clusters, and `$search`/`$vectorSearch` (`mongot`) cleanly on Kubernetes.

## What Actually Matters in Production (Lessons Learned)

Building CRDs is easy. Keeping a multi-shard cluster healthy during rolling updates and storage pressure is where the real lessons live:

### 1. The `mongot` `configJournal.json` fsync storm on Ceph RBD

When we ran Community `mongot` sidecars backed by our `mongod` data PVCs (Ceph RBD), we measured `mongot` rewriting and `fsync`-ing `configJournal.json` more than once per second — even when nothing changed. On network block storage, every `fsync` became an ext4 journal commit: **13–16 replicated writes per second per member**, accounting for roughly half of total pool writes across a 5-shard × 3-member cluster.

Because `mongot` index state is derived from `mongod` and automatically rebuilt via initial sync on restart (measured ~36s for 420k 72-dim vectors), we added an opt-in annotation:

```yaml
metadata:
  annotations:
    search.mongodb.keiailab.com/mongot-data-memory: "2Gi"
```

This swaps `/var/lib/mongot` to a bounded `emptyDir{medium: Memory}`, eliminating the RBD journal write amplification while keeping pod memory strictly bounded.

### 2. Gating readiness without causing cascading PDB deadlocks

During rolling restarts of a shard with `mongot`, restarting one peer causes remaining peers' `mongot` sidecars to re-establish replication, briefly dropping `queryable` index status. If readiness probes check `queryable` continuously on every tick, all 3 members of a shard can simultaneously flip `NotReady` and hit `PDB available = 0`.

Our fix (`v1.16.16`): in `MemberState` readiness mode, the search check gates **initial container startup** (writing a marker in the container layer once indexes are queryable), after which steady-state readiness tracks `hello` member state (`PRIMARY` / `SECONDARY`). New/restarted pods wait for indexes again; healthy peers stay available.

### 3. StatefulSet `volumeClaimTemplates` drift and member-level observability

- When `spec.*.storage.size` or `storageClassName` changes, the operator orphans and recreates the StatefulSet (using UID/resourceVersion preconditions and refusing if replica preservation would lose state) so new members pick up the updated template without deleting existing PVCs.
- `MongoDBSharded` supports per-member `mongodb_exporter` sidecars (`monitoring.members: Enabled`) with configurable `spec.monitoring.exporter.resources`, preventing scrape-time CPU throttling on busy shards.

## Quick Start

Install via Helm (OCI or repository):

```bash
helm install mongodb-operator oci://ghcr.io/keiailab/charts/mongodb-operator \
  --namespace mongodb-operator-system \
  --create-namespace
```

Deploy a 3-member MongoDB 9.0 ReplicaSet:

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

Add `$search` / `$vectorSearch` (Public Preview):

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

## Tech Stack

| Component | Version |
|---|---|
| Go | 1.26 |
| `controller-runtime` | v0.24.1 |
| `k8s.io/client-go` | v0.36.2 |
| `mongo-go-driver/v2` | v2.8.0 |
| Kubernetes | 1.26+ |
| MongoDB | 8.0 / 8.2 / 8.3 / 9.0 (vanilla) |

## Links

- **GitHub**: [keiailab/mongodb-operator](https://github.com/keiailab/mongodb-operator)
- **Artifact Hub**: [keiailab/mongodb-operator](https://artifacthub.io/packages/helm/keiailab/mongodb-operator)
- **Search Guide**: [docs/advanced/search.md](https://github.com/keiailab/mongodb-operator/blob/main/docs/advanced/search.md)
- **Discussions**: [GitHub Discussions](https://github.com/keiailab/mongodb-operator/discussions)

If you're running vanilla MongoDB 8/9 or experimenting with self-managed `mongot` on Kubernetes, feedback, issues, and real-world edge cases are very welcome.
