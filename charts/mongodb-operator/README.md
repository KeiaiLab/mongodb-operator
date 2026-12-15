# MongoDB Operator Helm Chart

<p align="center">
  <img src="https://raw.githubusercontent.com/KeiaiLab/mongodb-operator/main/docs/branding/symbol.png" alt="Keiailab MongoDB Operator symbol" width="96"/>
</p>

A lightweight, **MIT-licensed** Kubernetes Operator for running **vanilla official `mongo` 8.0–9.0** images on Kubernetes — managing ReplicaSets, Sharded Clusters (with declarative shard scale-out, member-state readiness, and marker-based resync), self-managed `$search` / `$vectorSearch` (`mongot`, Public Preview), cert-manager TLS, and Prometheus monitoring.

> **Licensing note:** The operator itself is MIT-licensed and does not bundle or redistribute MongoDB. At runtime it pulls official `mongo` community images; you remain responsible for complying with MongoDB's [SSPL](https://www.mongodb.com/licensing/server-side-public-license) license terms.

## Feature Maturity

| Capability | State | Notes |
|---|---|---|
| ReplicaSet lifecycle (`MongoDB`) | **Stable** (on by default) | StatefulSet, `rs.initiate()`, admin bootstrap, TLS, PDB, NetworkPolicy, Prometheus |
| Sharded Cluster (`MongoDBSharded`) | **On by default** | Config servers, shard replica sets, `mongos`, declarative `sh.addShard()`, member-state readiness |
| Self-managed `$search` / `$vectorSearch` (`MongoDBSearch`, `MongoDBSearchIndex`) | **Public Preview** (on by default, CR opt-in) | Runs `mongot` sidecar; no effect unless you create a `MongoDBSearch` CR |
| Validating admission webhooks | **Opt-in** (`webhook.enabled=true`) | Single-step version upgrade & spec validation; requires cert-manager |
| S3 / PVC Backup (`MongoDBBackup`) | **Experimental** (off by default) | `features.backup.enabled=false` — no automated test coverage yet |
| `mongos` HPA | **Experimental** (off by default) | `features.autoscaling.enabled=false` |

> **Note:** ReplicaSet scale-down reduces StatefulSet replicas without automatically running `rs.remove()`; remove decommissioned members manually before/after scaling down.

## How It Compares

| Feature | **KeiaiLab `mongodb-operator`** | **MongoDB Community Operator** | **Percona Operator for MongoDB** |
|---|---|---|---|
| **Operator license** | MIT | Apache 2.0 | Apache 2.0 |
| **Database image** | Vanilla official `mongo` (8.0–9.0) | Official `mongo` (SSPL) | Percona Server for MongoDB |
| **ReplicaSet management** | Yes | Yes | Yes |
| **Sharded Clusters + shard scale-out** | Yes (built-in) | No (Enterprise Operator only) | Yes |
| **Self-managed `$search` / `$vectorSearch`** | **Yes (`mongot` sidecar, Preview)** | No | No |
| **Backup & PITR maturity** | Experimental (off by default) | No (manual / Ops Manager) | **Production-mature (PBM)** |
| **Best fit** | Vanilla `mongo` 8.0–9.0 + Sharding + `$search`/`$vectorSearch` | Simple ReplicaSets | Production Backup/PITR & Percona Server |

## Prerequisites

- Kubernetes 1.26+
- Helm 3.8+
- `kubectl` configured to communicate with your cluster

### Optional Dependencies

- [cert-manager](https://cert-manager.io/) for TLS certificates and admission webhooks
- [Prometheus Operator](https://prometheus-operator.dev/) (`kube-prometheus-stack`) for `ServiceMonitor` and `PrometheusRule`

## Installation

### Option 1: OCI Registry (Recommended)

```bash
helm install mongodb-operator oci://ghcr.io/keiailab/charts/mongodb-operator \
  --namespace mongodb-operator-system \
  --create-namespace
```

### Option 2: Helm Repository

```bash
helm repo add keiailab https://keiailab.github.io/charts
helm repo update

helm install mongodb-operator keiailab/mongodb-operator \
  --namespace mongodb-operator-system \
  --create-namespace
```

### Install with Custom Values

```bash
helm install mongodb-operator oci://ghcr.io/keiailab/charts/mongodb-operator \
  --namespace mongodb-operator-system \
  --create-namespace \
  --set replicaCount=1 \
  --set monitoring.enabled=true \
  --set monitoring.prometheusRule.enabled=true
```

> If your cluster does **not** have Prometheus Operator CRDs (`ServiceMonitor`) installed, pass `--set metrics.serviceMonitor.enabled=false`.

## Configuration

See [values.yaml](./values.yaml) for the full list of configurable parameters.

### Common Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicaCount` | Number of operator replicas | `1` |
| `image.repository` | Operator image repository | `ghcr.io/keiailab/mongodb-operator` |
| `image.tag` | Operator image tag | Chart `appVersion` |
| `image.pullPolicy` | Image pull policy | `IfNotPresent` |

### RBAC Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `serviceAccount.create` | Create service account | `true` |
| `rbac.create` | Create RBAC resources | `true` |
| `rbac.clusterScope` | Use ClusterRole | `true` |

### Metrics Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `metrics.enabled` | Enable metrics endpoint | `true` |
| `metrics.secure` | Enable HTTPS for metrics | `true` |
| `metrics.serviceMonitor.enabled` | Create ServiceMonitor | `true` |
| `metrics.serviceMonitor.interval` | Scrape interval | `30s` |

### Resource Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `resources.requests.cpu` | CPU request | `100m` |
| `resources.requests.memory` | Memory request | `128Mi` |
| `resources.limits.cpu` | CPU limit | `500m` |
| `resources.limits.memory` | Memory limit | `512Mi` |

## Usage

### Create a MongoDB ReplicaSet

```bash
kubectl create namespace database
kubectl create secret generic mongodb-admin \
  --from-literal=username=admin \
  --from-literal=password=change-me \
  -n database
```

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

### Create a Sharded Cluster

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

### Enable Self-Managed `$search` / `$vectorSearch` (Public Preview)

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

See the [Search Guide](https://github.com/keiailab/mongodb-operator/blob/main/docs/advanced/search.md) for `MongoDBSearchIndex` examples and sharded cluster search details.

## Custom Resource Definitions

| CRD | Short Name | Maturity | Description |
|-----|------------|----------|-------------|
| `MongoDB` | `mdb` | Stable | MongoDB ReplicaSet |
| `MongoDBSharded` | `mdbsh` | Stable (soak-test before prod) | MongoDB Sharded Cluster |
| `MongoDBSearch` | `mdbsearch` | Public Preview | Self-managed `mongot` search engine |
| `MongoDBSearchIndex` | `mdbsearchidx` | Public Preview | Declarative `$search` / `$vectorSearch` index |
| `MongoDBBackup` | `mdbbackup` | Experimental (off by default) | S3 / PVC backup configuration |

### List MongoDB Resources

```bash
kubectl get mdb,mdbsh,mdbsearch,mdbsearchidx -A
```

## Uninstallation

```bash
helm uninstall mongodb-operator -n mongodb-operator-system
```

**Note**: CRDs are retained on uninstall by default (`crds.keep: true`). To remove them:

```bash
kubectl delete crd mongodbs.mongodb.keiailab.com \
  mongodbshardeds.mongodb.keiailab.com \
  mongodbsearches.mongodb.keiailab.com \
  mongodbsearchindices.mongodb.keiailab.com \
  mongodbbackups.mongodb.keiailab.com
```

## Upgrading

```bash
# OCI
helm upgrade mongodb-operator oci://ghcr.io/keiailab/charts/mongodb-operator \
  --namespace mongodb-operator-system

# Or Helm repo
helm repo update
helm upgrade mongodb-operator keiailab/mongodb-operator \
  --namespace mongodb-operator-system
```

## Troubleshooting

### Check Operator Logs

```bash
kubectl logs -n mongodb-operator-system -l app.kubernetes.io/name=mongodb-operator -f
```

### Check MongoDB Status

```bash
kubectl describe mdb my-mongodb -n database
```

### Check Events

```bash
kubectl get events -n database --sort-by='.lastTimestamp'
```

## License

This project is licensed under the MIT License.

## Contributing

Contributions are welcome! Please read our [Contributing Guide](https://github.com/keiailab/mongodb-operator/blob/main/docs/contributing.md) for details.

## Support

- [GitHub Issues](https://github.com/keiailab/mongodb-operator/issues)
- [Documentation](https://github.com/keiailab/mongodb-operator/blob/main/docs/README.md)

## Secure metrics scraping with Prometheus

When `metrics.secure: true` the operator exposes `/metrics` over HTTPS behind
kube-rbac-proxy (or the controller-runtime native authenticated handler). For
Prometheus to scrape it, the ServiceMonitor must present a bearer token and the
Prometheus ServiceAccount must be allowed to invoke a TokenReview.

### Minimal setup with kube-prometheus-stack

```yaml
metrics:
  enabled: true
  secure: true
  serviceMonitor:
    enabled: true
    bearerTokenFile: /var/run/secrets/kubernetes.io/serviceaccount/token
    tlsConfig:
      insecureSkipVerify: true   # or pin CA via caFile / ca.configMap
```

Grant the Prometheus ServiceAccount `system:auth-delegator` so kube-rbac-proxy's
TokenReview succeeds:

```bash
kubectl create clusterrolebinding prometheus-auth-delegator \
  --clusterrole=system:auth-delegator \
  --serviceaccount=monitoring:kube-prometheus-stack-prometheus
```

For a hardened setup, prefer `authorization.credentials` (referencing a Secret)
over `bearerTokenFile`, and pin the CA instead of `insecureSkipVerify`.
