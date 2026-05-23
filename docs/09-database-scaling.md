# 09 — Database Scaling: Scaling Percona XtraDB Cluster from 1 Node to 3 Nodes

This phase scales the database layer.

After the WordPress database was migrated from the old MySQL StatefulSet into Percona XtraDB Cluster, and after S3 backups were configured, the next step was to scale the database from a single PXC node to a three-node PXC cluster.

This is the phase where the project moved from a migration-friendly database target into a real clustered database layer.

---

## Goal

The goal of this phase is to scale the Percona XtraDB Cluster database layer from:

```text
PXC size: 1
```

to:

```text
PXC size: 3
```

The phase also documents the final lab decision for HAProxy:

```text
HAProxy size: 1 in this lab
Production recommendation: 2 or more HAProxy replicas
```

This phase proves that the database layer can run as a real PXC cluster with three synchronized database nodes.

---

## Why This Phase Matters

The original MySQL database was a single StatefulSet Pod.

Then Percona XtraDB Cluster was introduced as a single-node migration target.

That was useful for migration, but it was not the final database high availability state.

A single PXC node is still a single database node.

The real database HA improvement happens when PXC is scaled to three nodes.

This matters because PXC is a cluster, not just a normal StatefulSet with more Pods.

When PXC is scaled correctly, the nodes join the same database cluster and synchronize data.

---

## Important Concept: Scaling PXC Is Not the Same as Scaling MySQL StatefulSet

A normal MySQL StatefulSet with `replicas: 3` does not automatically become a safe MySQL cluster.

It would create multiple Pods, but that does not automatically give:

- replication,
- quorum,
- consistency,
- cluster membership,
- safe failover behavior.

Percona XtraDB Cluster is different.

PXC nodes join one logical database cluster.

The important idea is:

```text
PXC node 0
PXC node 1
PXC node 2
  ↓
one logical database cluster
```

When new PXC nodes are added, they synchronize from the existing cluster.

The dump is imported once into the cluster.  
It is not imported manually into every node.

---

## Architecture Before Scaling

Before scaling, the PXC layer looked like this:

```text
WordPress Pods
  ↓
PXC HAProxy Service
  ↓
HAProxy Pod
  ↓
PXC node 0
  ↓
EBS PVC
```

This was the migration state.

It was enough to import the old WordPress database and switch WordPress to the new PXC endpoint.

---

## Architecture After Scaling

After scaling, the final database layer became:

```text
WordPress Pods
  ↓
PXC HAProxy Service
  ↓
HAProxy Pod
  ↓
PXC node 0
PXC node 1
PXC node 2
  ↓
EBS PVC per PXC node
```

Final database state:

```text
PXC nodes: 3
HAProxy replicas: 1 in lab
ProxySQL: disabled
Backup: enabled to S3
```

---

## Why 3 PXC Nodes?

Three nodes are important because clustered databases need quorum.

A two-node cluster is risky because if communication is lost between the nodes, it becomes difficult to decide which side is authoritative.

Three nodes make the cluster safer because a majority can still be calculated.

In this project, the final PXC validation showed:

```text
wsrep_cluster_size: 3
wsrep_cluster_status: Primary
wsrep_ready: ON
```

That means the cluster had three members and was operating as the primary component.

---

## Lab Decision: HAProxy Kept as One Replica

During testing, HAProxy was temporarily scaled to two replicas.

One of the HAProxy replicas stayed in a `1/2 Running` state because the HAProxy container readiness probe was not becoming ready, while the PXC nodes themselves were already healthy.

The project decision was:

```text
Keep PXC at 3 nodes.
Keep HAProxy at 1 replica for the lab.
Document that production should use 2+ HAProxy replicas.
```

This is an important distinction.

The database cluster itself was scaled to three nodes.

The HAProxy access layer was kept single-replica only to reduce lab complexity and resource usage.

---

## Why ProxySQL Was Not Used

ProxySQL was discussed during the project.

ProxySQL can provide advanced SQL-aware routing, query rules, and read/write splitting.

However, WordPress in this lab uses one database endpoint.

The application was not configured for advanced read/write splitting.

Adding ProxySQL would have increased complexity without improving the main learning goal.

The final decision was:

```text
HAProxy: enabled
ProxySQL: disabled
```

ProxySQL is documented as a future enhancement.

---

## Manifests Used

### Initial Minimal PXC Values

Manifest:

```text
manifests/percona/pxc-values-minimal.yaml
```

Used for the first migration target:

```yaml
unsafeFlags:
  pxcSize: true
  proxySize: true

pxc:
  size: 1

haproxy:
  enabled: true
  size: 1

proxysql:
  enabled: false
```

This was the initial single-node lab bootstrap.

---

### Final Lab Scaling Values

Manifest:

```text
manifests/percona/pxc-scale-db-only-values.yaml
```

Used to scale the database cluster to three PXC nodes while keeping one HAProxy replica:

```yaml
unsafeFlags:
  pxcSize: false
  proxySize: true

pxc:
  size: 3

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

Important values:

| Field | Value | Meaning |
|---|---:|---|
| `pxc.size` | `3` | Scale the database cluster to three PXC nodes |
| `haproxy.size` | `1` | Keep one HAProxy replica in the lab |
| `proxysql.enabled` | `false` | Do not use ProxySQL |
| `unsafeFlags.pxcSize` | `false` | PXC is now at a safe cluster size |
| `unsafeFlags.proxySize` | `true` | Allow single HAProxy replica in the lab |

---

### HAProxy 2-Replica Reference

Manifest:

```text
manifests/percona/pxc-scale-ha-values.yaml
```

This file was kept as a reference for a more production-like HAProxy setup.

It represents the idea:

```text
PXC size: 3
HAProxy size: 2
```

However, the final lab state used:

```text
PXC size: 3
HAProxy size: 1
```

because the goal was to finish the database cluster scaling while keeping the lab stable.

---

## Scaling Command

The database scaling was applied with Helm.

If scheduled backup values are also part of the current release:

```bash
helm upgrade wordpress-pxc percona/pxc-db \
  -n pxc \
  -f manifests/percona/pxc-values-minimal.yaml \
  -f manifests/percona/pxc-scheduled-backup-values.yaml \
  -f manifests/percona/pxc-scale-db-only-values.yaml
```

If scheduled backup is not included in the current test:

```bash
helm upgrade wordpress-pxc percona/pxc-db \
  -n pxc \
  -f manifests/percona/pxc-values-minimal.yaml \
  -f manifests/percona/pxc-scale-db-only-values.yaml
```

The important rule is:

```text
Do not include the HAProxy 2-replica values file if the desired lab state is HAProxy size 1.
```

If the 2-replica file is included, the operator will keep recreating `haproxy-1`.

---

## Watch the Scaling Process

```bash
kubectl get pods -n pxc -w
```

Expected final Pods:

```text
wordpress-pxc-pxc-db-pxc-0        1/1 Running
wordpress-pxc-pxc-db-pxc-1        1/1 Running
wordpress-pxc-pxc-db-pxc-2        1/1 Running
wordpress-pxc-pxc-db-haproxy-0    2/2 Running
```

The backup completed Pod may also still appear:

```text
xb-cron-...   Completed
```

That is normal.

---

## Verify the Desired State

Check the PXC custom resource:

```bash
kubectl get pxc -n pxc
```

Expected final state:

```text
PXC      3
HAPROXY  1
```

Check Pods:

```bash
kubectl get pods -n pxc -o wide
```

Check PVCs:

```bash
kubectl get pvc -n pxc
```

Expected result:

```text
one EBS-backed PVC per PXC node
```

---

## Verify the Cluster Internally

Retrieve the PXC root password:

```bash
ROOT_PASSWORD=$(kubectl -n pxc get secret wordpress-pxc-pxc-db-secrets \
  -o jsonpath='{.data.root}' | base64 --decode)
```

Check Galera/PXC status:

```bash
kubectl -n pxc exec -it wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -uroot -p"$ROOT_PASSWORD" \
  -e "
SHOW STATUS LIKE 'wsrep_cluster_size';
SHOW STATUS LIKE 'wsrep_cluster_status';
SHOW STATUS LIKE 'wsrep_ready';
"
```

Expected output:

```text
wsrep_cluster_size     3
wsrep_cluster_status   Primary
wsrep_ready            ON
```

This is the most important validation command in this phase.

---

## Verify WordPress After Scaling

After scaling the database, WordPress was checked again through the ALB.

```bash
curl -I --max-time 10 http://wordpress-alb-518857326.us-east-2.elb.amazonaws.com/
```

Expected:

```text
HTTP/1.1 200 OK
```

This proved that WordPress continued working after the database cluster was scaled.

---

## Screenshots

### Final PXC Namespace

![Final PXC Namespace](../screenshots/final-03-pxc-namespace.png)

This screenshot shows the final `pxc` namespace with three PXC Pods and one HAProxy Pod.

---

### PXC Cluster Size 3

![PXC Cluster Size 3](../screenshots/final-04-pxc-cluster-size-3.png)

This screenshot proves that the PXC cluster reported:

```text
wsrep_cluster_size = 3
wsrep_cluster_status = Primary
wsrep_ready = ON
```

---

### KubeView PXC Namespace

![KubeView PXC Namespace](../screenshots/final-09-kubeview-pxc-namespace.png)

This screenshot provides a visual view of the final PXC namespace and its relationships.

---

### WordPress Still Working After Database Scale

![WordPress Home via ALB](../screenshots/final-06-wordpress-home-via-alb.png)

This screenshot proves that the application still worked from the browser after the database scale.

---

## What This Phase Proved

This phase proved that the database layer could be scaled from a migration target into a real clustered database.

It confirmed:

```text
PXC was scaled from 1 node to 3 nodes.
New PXC nodes joined the existing cluster.
The database cluster reported wsrep_cluster_size = 3.
The cluster status was Primary.
The cluster was ready.
WordPress continued working after scaling.
HAProxy was kept as one replica in the lab by design.
```

---

## Lab vs Production

### Lab Final State

```text
PXC nodes: 3
HAProxy replicas: 1
ProxySQL: disabled
Worker nodes: limited lab environment
```

This was enough to demonstrate database clustering and data consistency.

### Production Recommendation

```text
PXC nodes: 3 or more
HAProxy replicas: 2 or more
Worker nodes: 3 or more across availability zones
Backup restore testing: required
Monitoring: required
TLS/SSL: recommended
```

The project intentionally documents the difference between what was implemented in the lab and what should be improved for production.

---

## Notes Not Covered in the Main README

The main README summarizes the final PXC state, but this document explains the reasoning.

Important notes:

- PXC was not scaled before migration.
- The database dump was imported once before scaling.
- New PXC nodes synchronized from the existing cluster.
- Scaling PXC is not the same as scaling a normal MySQL StatefulSet.
- HAProxy 2 replicas were tested but not kept in the final lab state.
- ProxySQL was discussed but intentionally not used.
- `unsafeFlags.pxcSize` was set back to `false` after PXC reached 3 nodes.
- `unsafeFlags.proxySize` remained `true` because HAProxy stayed at 1 replica in the lab.

---

## Troubleshooting Notes

### 1. HAProxy Replica Keeps Reappearing

If `haproxy-1` keeps coming back, the desired state still says:

```text
haproxy.size: 2
```

Check Helm values:

```bash
helm get values wordpress-pxc -n pxc
```

Check the PXC custom resource:

```bash
kubectl get pxc wordpress-pxc-pxc-db -n pxc -o yaml | grep -A10 "haproxy:"
```

Fix:

```text
Apply the scale-db-only values file without the HAProxy 2-replica file.
```

---

### 2. HAProxy Pod Shows `1/2 Running`

This happened when HAProxy was tested with two replicas.

The HAProxy sidecar was running, but the HAProxy container readiness check did not become ready.

The database cluster itself was already healthy.

The lab decision was to keep one HAProxy replica and document the production recommendation separately.

---

### 3. PXC Status Stays Initializing

Check:

```bash
kubectl get pxc -n pxc
kubectl get pods -n pxc
kubectl logs -n pxc <pxc-pod-name> -c pxc --tail=100
```

Possible causes:

- PXC nodes are still joining.
- SST is still running.
- PVC provisioning is slow.
- Node resources are limited.
- HAProxy readiness is not complete.

---

### 4. WordPress Fails After Scaling

Check whether the HAProxy Service still exists:

```bash
kubectl get svc -n pxc | grep haproxy
```

Check WordPress DB host:

```bash
kubectl exec -n wordpress deploy/wordpress -- printenv | grep WORDPRESS_DB_HOST
```

Expected:

```text
WORDPRESS_DB_HOST=wordpress-pxc-pxc-db-haproxy.pxc.svc.cluster.local
```

---

### 5. Do Not Re-Import the Dump After Scaling

The SQL dump was imported when PXC had one node.

After scaling to three nodes, the new nodes synchronize from the cluster.

Do not import the dump into each new PXC Pod manually.

---

## References

Official Percona references:

- [Percona Operator for MySQL — Design and architecture](https://docs.percona.com/percona-operator-for-mysql/pxc/architecture.html)
- [Percona XtraDB Cluster 8.4 Quickstart Overview](https://docs.percona.com/percona-xtradb-cluster/8.4/quickstart-overview.html)
- [Percona Operator for MySQL Documentation](https://docs.percona.com/percona-operator-for-mysql/pxc/)
- [Percona Helm Charts — pxc-db and pxc-operator](https://github.com/percona/percona-helm-charts)

Kubernetes references:

- [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)

Project note:

- The final lab state intentionally keeps HAProxy at one replica while documenting the production recommendation of two or more replicas.
