# 06 — Percona Operator and Percona XtraDB Cluster Bootstrap

This phase introduces the database operator layer.

Up to this point, the project had a working WordPress web tier and a baseline MySQL StatefulSet.  
The web tier had already been improved with replicas, probes, PDB, HPA, scheduling rules, and shared EFS storage.

However, the database layer was still a single MySQL Pod.

That meant the web layer was improving, but the database remained the most important single point of failure.

This phase starts the move from a simple MySQL StatefulSet to an operator-managed Percona XtraDB Cluster.

---

## Goal

The goal of this phase is to introduce Percona Operator and create the first Percona XtraDB Cluster environment.

This includes:

- Understanding why the original MySQL StatefulSet was not enough.
- Installing Percona Operator with Helm.
- Creating a dedicated `pxc` namespace.
- Verifying Percona CRDs.
- Deploying a Percona XtraDB Cluster using Helm values.
- Starting with a single PXC node for the migration phase.
- Exposing the database through the Percona HAProxy Service.
- Keeping ProxySQL disabled for this project.
- Preparing the cluster for the later migration from old MySQL.

---

## Why This Phase Matters

A normal MySQL StatefulSet with one Pod is not a highly available database.

Even if the WordPress web tier has multiple replicas, the application still depends on the database.

If the single database Pod or its node fails, WordPress cannot work correctly.

The goal of this project was educational, so instead of using Amazon RDS directly, the database layer was moved into a Kubernetes-native operator-managed architecture.

In a production system, Amazon RDS or Aurora could simplify operations.  
But in this lab, using Percona Operator made it possible to learn:

- Kubernetes Operators.
- Custom Resource Definitions.
- Stateful database clusters.
- HAProxy database routing.
- PXC cluster scaling.
- Native backup resources.
- Migration from an old MySQL database into a new database cluster.

---

## Why Percona Operator?

Percona Operator automates the lifecycle of Percona database clusters inside Kubernetes.

Instead of manually creating every StatefulSet, Service, Secret, backup job, and database configuration, the operator watches custom resources and reconciles the required Kubernetes objects.

In this project, the operator manages:

```text
PerconaXtraDBCluster
PXC StatefulSet
HAProxy Service and Pods
PXC Services
PXC PVCs
Secrets
Backup custom resources
Restore custom resources
```

This is the main reason it fits this project.

The database becomes declarative:

```text
I describe the desired cluster state.
The operator creates and maintains the required resources.
```

---

## Percona XtraDB Cluster Concept

Percona XtraDB Cluster is not three independent MySQL databases.

It is one database cluster where nodes contain the same data set and synchronize writes through Galera-style synchronous replication.

The important concept is:

```text
PXC node 0
PXC node 1
PXC node 2
  ↓
one logical database cluster
```

This is why scaling PXC later from 1 node to 3 nodes does not mean creating three unrelated databases.

New nodes join the same cluster and synchronize from the existing cluster data.

---

## Architecture Context

Before this phase:

```text
WordPress Pods
  ↓
mysql-headless Service
  ↓
mysql-0 StatefulSet
  ↓
EBS PVC
```

After introducing Percona:

```text
WordPress Pods
  ↓
Percona HAProxy Service
  ↓
Percona XtraDB Cluster
  ↓
EBS PVCs
```

During this phase, WordPress was not switched yet.

The new PXC cluster was created and tested first.

---

## Namespace Design

A dedicated namespace was created:

```text
pxc
```

This namespace contains:

```text
Percona Operator
PerconaXtraDBCluster custom resource
PXC Pods
PXC HAProxy
PXC Services
PXC PVCs
Backup resources
S3 backup Secret
```

The separation makes the architecture clearer:

```text
wordpress namespace → application layer
pxc namespace       → database operator and PXC layer
```

---

## Why Start With One PXC Node?

The cluster was initially started with:

```text
PXC size: 1
HAProxy size: 1
ProxySQL: disabled
```

This was a lab decision.

The reason was to make the migration safer and easier:

```text
1. Start a small PXC cluster.
2. Import the old WordPress database dump.
3. Verify the data.
4. Switch WordPress to the PXC HAProxy Service.
5. Then scale PXC from 1 node to 3 nodes.
```

This avoided doing too many changes at the same time.

---

## Important Lab Note About `unsafeFlags`

Percona expects safe production-style sizes.

For production, a PXC cluster should normally run with at least 3 PXC nodes.

In the lab, the first PXC cluster was started with only 1 node.

That required unsafe flags:

```yaml
unsafeFlags:
  pxcSize: true
  proxySize: true
```

This does not mean the final design stayed unsafe.

It means the project intentionally started in a lab bootstrap mode so the migration could be performed step by step.

Later, PXC was scaled to 3 nodes.

---

## Why HAProxy Was Used

Percona Operator can expose database traffic through HAProxy or ProxySQL.

This project used HAProxy because WordPress uses a single database endpoint.

The application does not need advanced query routing.

The final application only needs to connect to:

```text
wordpress-pxc-pxc-db-haproxy.pxc.svc.cluster.local
```

HAProxy provides a stable database endpoint that routes traffic to healthy PXC backend nodes.

---

## Why ProxySQL Was Not Used

ProxySQL is powerful, especially when the application needs SQL-aware routing, query rules, or read/write splitting.

But this project did not use read/write splitting.

WordPress was configured with one database host.

Adding ProxySQL would have increased complexity without adding value to this lab.

So the decision was:

```text
HAProxy: enabled
ProxySQL: disabled
```

ProxySQL is documented as a future improvement, not part of the implemented design.

---

## Resources Created

This phase created or introduced the following resources:

```text
Namespace:
  pxc

Helm release:
  pxc-operator

Operator Deployment:
  pxc-operator

CRDs:
  perconaxtradbclusters.pxc.percona.com
  perconaxtradbclusterbackups.pxc.percona.com
  perconaxtradbclusterrestores.pxc.percona.com

PXC Helm release:
  wordpress-pxc

PXC resources:
  wordpress-pxc-pxc-db
  wordpress-pxc-pxc-db-pxc-0
  wordpress-pxc-pxc-db-haproxy-0
  wordpress-pxc-pxc-db-haproxy Service
  PXC PVCs
```

---

## Manifests and Values Used

### Minimal PXC Values

Manifest:

```text
manifests/percona/pxc-values-minimal.yaml
```

Purpose:

```text
Create the first small PXC cluster used for migration.
```

Important values:

```yaml
unsafeFlags:
  pxcSize: true
  proxySize: true

pxc:
  size: 1
  persistence:
    enabled: true
    storageClass: mysql-ebs-gp3
    accessMode: ReadWriteOnce
    size: 10Gi

haproxy:
  enabled: true
  size: 1

proxysql:
  enabled: false

pmm:
  enabled: false

logcollector:
  enabled: false
```

This creates a small lab PXC environment with one PXC node and one HAProxy Pod.

---

### Future Scale Values

Manifest:

```text
manifests/percona/pxc-scale-db-only-values.yaml
```

Purpose:

```text
Scale PXC from 1 node to 3 nodes later in the project.
```

This file is used in the database scaling phase, not during the initial bootstrap.

---

## Helm Installation

### Add the Percona Helm repository

```bash
helm repo add percona https://percona.github.io/percona-helm-charts/
helm repo update
```

---

### Create the PXC namespace

```bash
kubectl create namespace pxc
```

or apply:

```bash
kubectl apply -f manifests/namespace/namespaces.yaml
```

---

### Install the Percona Operator

```bash
helm install pxc-operator percona/pxc-operator -n pxc
```

Verify:

```bash
kubectl get pods -l app.kubernetes.io/name=pxc-operator --namespace pxc
```

Expected:

```text
pxc-operator-xxxxx   1/1   Running
```

---

## Verify the CRDs

After installing the operator, verify the Custom Resource Definitions.

```bash
kubectl get crd | grep -i pxc
kubectl get crd | grep -i percona
```

Expected CRDs:

```text
perconaxtradbclusters.pxc.percona.com
perconaxtradbclusterbackups.pxc.percona.com
perconaxtradbclusterrestores.pxc.percona.com
```

These CRDs extend the Kubernetes API.

They allow Kubernetes to understand resources such as:

```text
PerconaXtraDBCluster
PerconaXtraDBClusterBackup
PerconaXtraDBClusterRestore
```

---

## Deploy the Initial PXC Cluster

The initial PXC cluster was installed using Helm:

```bash
helm install wordpress-pxc percona/pxc-db \
  -n pxc \
  -f manifests/percona/pxc-values-minimal.yaml
```

Verify:

```bash
kubectl get pxc -n pxc
kubectl get pods -n pxc
kubectl get svc -n pxc
kubectl get pvc -n pxc
```

Expected early state:

```text
PXC size: 1
HAProxy size: 1
ProxySQL: disabled
```

Expected important Pod names:

```text
wordpress-pxc-pxc-db-pxc-0
wordpress-pxc-pxc-db-haproxy-0
```

Expected important Service:

```text
wordpress-pxc-pxc-db-haproxy
```

---

## PXC Connection Test

After the cluster was running, the root password was retrieved from the generated Secret:

```bash
ROOT_PASSWORD=$(kubectl -n pxc get secret wordpress-pxc-pxc-db-secrets \
  -o jsonpath='{.data.root}' | base64 --decode)
```

Test direct connection to the PXC Pod:

```bash
kubectl -n pxc exec -it wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -uroot -p"$ROOT_PASSWORD" \
  -e "SELECT VERSION(); SHOW DATABASES;"
```

Then test the HAProxy endpoint:

```bash
kubectl -n pxc exec -it wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -h wordpress-pxc-pxc-db-haproxy.pxc.svc.cluster.local \
  -uroot -p"$ROOT_PASSWORD" \
  -e "SELECT @@hostname AS connected_backend, VERSION();"
```

This proved that the HAProxy Service could forward MySQL traffic to the PXC backend.

---

## Screenshots

### Percona Precheck

![Percona Precheck](../screenshots/21-percona-precheck.png)

This screenshot captures the precheck stage before installing or validating the Percona components.

---

### Percona Operator Installed

![Percona Operator Installed](../screenshots/22-percona-operator-installed.png)

This screenshot shows the Percona Operator running and the PXC CRDs installed.

---

### PXC Cluster Created

![PXC Cluster Created](../screenshots/23-pxc-cluster-created.png)

This screenshot shows the initial PXC custom resource after creation.

---

### PXC Cluster Running

![PXC Cluster Running](../screenshots/24-pxc-cluster-running.png)

This screenshot shows the PXC resources running inside the `pxc` namespace.

---

### PXC Services and PVCs

![PXC Services and PVCs](../screenshots/25-pxc-services-and-pvc.png)

This screenshot validates that the Operator created PXC Services and persistent storage.

---

### PXC Connection Test

![PXC Connection Test](../screenshots/26-pxc-connection-test.png)

This screenshot proves that the database could be reached through the PXC Pod and the HAProxy Service.

---

## What This Phase Proved

This phase proved that Percona Operator was successfully introduced into the Kubernetes cluster.

It confirmed:

```text
Percona Operator was installed with Helm.
Percona CRDs were created.
The pxc namespace was ready.
The initial PXC cluster was created.
HAProxy exposed a stable database endpoint.
PXC could accept MySQL connections.
The cluster was ready for the database migration phase.
```

---

## Limitations of This Phase

The initial cluster was intentionally small.

At this point:

```text
PXC nodes: 1
HAProxy replicas: 1
ProxySQL: disabled
```

This was not yet the final database HA state.

The purpose was to create a controlled migration target.

The final database HA improvement happened later, when PXC was scaled from 1 node to 3 nodes.

---

## Notes Not Covered in the Main README

The main README explains that Percona Operator was used, but this document explains the bootstrap reasoning.

Important details:

- Percona was installed in the `pxc` namespace.
- The first PXC deployment was intentionally single-node.
- `unsafeFlags` were required because the lab started below production-safe sizes.
- HAProxy was selected because WordPress uses a single database endpoint.
- ProxySQL was not implemented because read/write splitting was outside the scope.
- This phase prepared the target database for migration but did not switch WordPress yet.

---

## Troubleshooting Notes

### 1. PXC CR Shows Error After Creation

A common error can appear when running PXC with only one node:

```text
check safe defaults: PXC size must be at least 3
```

This happens because Percona protects against unsafe production defaults.

In this lab, the initial single-node PXC bootstrap required:

```yaml
unsafeFlags:
  pxcSize: true
  proxySize: true
```

Later, after scaling PXC to 3 nodes, `pxcSize` was set back to `false`.

---

### 2. Operator Pod Not Running

Check:

```bash
kubectl get pods -n pxc
kubectl logs -n pxc deploy/pxc-operator
kubectl get events -n pxc --sort-by=.lastTimestamp
```

Possible causes:

- Helm install failed.
- Image pull issue.
- Namespace missing.
- RBAC problem.
- Cluster resources are too low.

---

### 3. CRDs Missing

If `kubectl get crd | grep pxc` shows nothing, the operator chart may not have installed correctly.

Re-check Helm:

```bash
helm list -n pxc
helm status pxc-operator -n pxc
```

---

### 4. PXC Pod Pending

Possible causes:

- No available node resources.
- PVC cannot bind.
- EBS StorageClass is missing.
- EBS CSI Driver is not working.
- Node zone and EBS provisioning are not compatible.

Useful commands:

```bash
kubectl describe pod <pxc-pod-name> -n pxc
kubectl get pvc -n pxc
kubectl describe pvc <pvc-name> -n pxc
```

---

### 5. Cannot Connect Through HAProxy

Check HAProxy Service:

```bash
kubectl get svc -n pxc | grep haproxy
```

Check PXC status:

```bash
kubectl get pxc -n pxc
```

Check logs:

```bash
kubectl logs -n pxc <haproxy-pod-name> --all-containers --tail=100
```

---

## References

Official Percona references used in this phase:

- [Percona Operator for MySQL — Design and architecture](https://docs.percona.com/percona-operator-for-mysql/pxc/architecture.html)
- [Percona Kubernetes Operators Community Page](https://percona.community/projects/operators/)
- [Percona XtraDB Cluster 8.4 Quickstart Overview](https://docs.percona.com/percona-xtradb-cluster/8.4/quickstart-overview.html)
- [Percona Helm Charts — pxc-operator chart](https://github.com/percona/percona-helm-charts/tree/main/charts/pxc-operator)

Supporting external reference reviewed:

- [Tracardi guide: Installing MySQL using Percona on Kubernetes](https://manual.tracardi.com/qa/how_to_install_percons_on_k8s/)

Notes about references:

- The official Percona documentation was used as the primary reference for architecture, operator behavior, CRDs, and PXC concepts.
- The Percona Helm chart repository was used as a reference for Helm-based installation.
- The Tracardi guide was reviewed only as a supporting walkthrough, not as the main source of truth for this project.
## Youtube Video To learn Helm 

-  [johnyDev Helm شرح] (https://www.youtube.com/watch?v=O5-7xmid9y4&t=309s)
-  [Helm for Beginners | Complete Beginners Course] (https://www.youtube.com/watch?v=Zb1agTzXpAw)