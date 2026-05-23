# 03 — Baseline MySQL StatefulSet

This phase builds the first database layer of the project.

Before introducing Percona XtraDB Cluster, the application needed a simple working database.  
The first version used a single MySQL Pod managed by a Kubernetes StatefulSet, backed by an Amazon EBS volume.

This was not the final high availability database design.  
It was the baseline database used to prove that WordPress could run correctly before moving to Percona.

---

## Goal

The goal of this phase is to deploy a basic MySQL database inside Kubernetes using:

- A Kubernetes StatefulSet.
- A Headless Service for stable DNS.
- A Kubernetes Secret for credentials.
- An EBS-backed PersistentVolumeClaim.
- Startup, readiness, and liveness probes.
- A functional SQL test.

This phase represents the first working data tier.

---

## Why This Phase Matters

A WordPress application depends on a database.

Before building high availability, migration, backups, or scaling, the project first needed a simple working database.

This phase answers these questions:

```text
Can Kubernetes run a stateful MySQL workload?
Can MySQL store data persistently on EBS?
Can WordPress reach MySQL using an internal Kubernetes DNS name?
Can MySQL credentials be managed using Kubernetes Secrets?
Can we verify database health using probes?
```

Once this baseline worked, the project could safely move to the WordPress layer.

---

## Why StatefulSet Instead of Deployment?

MySQL is a stateful workload.

A Deployment is great for stateless applications, but a database needs stronger identity and storage behavior.

A StatefulSet provides:

- Stable Pod naming.
- Stable network identity.
- Stable storage association.
- Ordered startup and termination behavior.

In this project, the MySQL Pod was created as:

```text
mysql-0
```

The `mysql-0` Pod received its own persistent storage through a `volumeClaimTemplate`.

This made the database data survive Pod restarts and rescheduling.

---

## Architecture Context

At this point in the project, the architecture looked like this:

```text
WordPress Pods
  ↓
mysql-headless Service
  ↓
mysql-0 Pod
  ↓
EBS-backed PVC
```

The final project later migrated away from this MySQL StatefulSet into Percona XtraDB Cluster, but this baseline was essential because it created the original WordPress database and content.

---

## Resources Created

This phase created the following Kubernetes resources:

```text
Namespace: wordpress

Secret:
  mysql-secret

Service:
  mysql-headless

StatefulSet:
  mysql

Pod:
  mysql-0

PVC:
  mysql-data-mysql-0

Storage:
  Amazon EBS through mysql-ebs-gp3 StorageClass
```

---

## Manifests Used

### MySQL Secret Example

Manifest:

```text
manifests/mysql/mysql-secret.example.yaml
```

This file stores example values only.

The real Secret should not be committed to GitHub with real passwords.

Expected keys:

```text
MYSQL_ROOT_PASSWORD
MYSQL_DATABASE
MYSQL_USER
MYSQL_PASSWORD
```

These values are consumed by the MySQL container and later reused by WordPress.

---

### MySQL Headless Service

Manifest:

```text
manifests/mysql/mysql-headless-service.yaml
```

The service is defined as:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-headless
  namespace: wordpress
spec:
  type: ClusterIP
  clusterIP: None
  selector:
    app: mysql
  ports:
    - name: mysql
      port: 3306
      targetPort: 3306
```

The key field is:

```yaml
clusterIP: None
```

This makes it a Headless Service.

A Headless Service does not allocate a normal virtual ClusterIP.  
Instead, it provides stable DNS records directly to the selected Pods.

For a StatefulSet, this is useful because each Pod has a stable identity.

WordPress initially used:

```text
WORDPRESS_DB_HOST=mysql-headless
```

to connect to this database.

---

### MySQL StatefulSet

Manifest:

```text
manifests/mysql/mysql-statefulset.yaml
```

The StatefulSet uses:

```text
name: mysql
namespace: wordpress
replicas: 1
image: mysql:8.0
containerPort: 3306
serviceName: mysql-headless
```

The important parts are:

- `serviceName: mysql-headless`
- `replicas: 1`
- environment variables from `mysql-secret`
- EBS-backed `volumeClaimTemplates`
- health probes

---

## Storage Design

The StatefulSet uses a `volumeClaimTemplate`:

```yaml
volumeClaimTemplates:
  - metadata:
      name: mysql-data
    spec:
      accessModes:
        - ReadWriteOnce
      storageClassName: mysql-ebs-gp3
      resources:
        requests:
          storage: 10Gi
```

This creates a PVC automatically for the MySQL Pod.

For `mysql-0`, Kubernetes creates a PVC similar to:

```text
mysql-data-mysql-0
```

The PVC uses:

```text
StorageClass: mysql-ebs-gp3
AccessMode: ReadWriteOnce
Size: 10Gi
```

This is a good fit for a single MySQL Pod because EBS is block storage and is mounted by one node at a time.

---

## MySQL Health Probes

The StatefulSet includes three probes:

```text
startupProbe
readinessProbe
livenessProbe
```

Each one has a different role.

---

### Startup Probe

The startup probe gives MySQL enough time to initialize.

```yaml
startupProbe:
  exec:
    command:
      - sh
      - -c
      - mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD"
  failureThreshold: 30
  timeoutSeconds: 5
  periodSeconds: 10
```

This prevents Kubernetes from killing the container too early while MySQL is still starting.

---

### Readiness Probe

The readiness probe checks whether MySQL can actually run a query.

```yaml
readinessProbe:
  exec:
    command:
      - sh
      - -c
      - mysql -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SELECT 1"
```

This is deeper than just checking whether the port is open.

If this succeeds, MySQL is ready to receive application traffic.

---

### Liveness Probe

The liveness probe checks whether MySQL is still alive.

```yaml
livenessProbe:
  exec:
    command:
      - sh
      - -c
      - mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD"
```

If this fails repeatedly, Kubernetes restarts the container.

---

## Commands Used

### Apply the MySQL Secret

For GitHub, use the example file and replace the placeholder values locally.

```bash
kubectl apply -f manifests/mysql/mysql-secret.example.yaml
```

Verify:

```bash
kubectl get secret mysql-secret -n wordpress
```

---

### Apply the MySQL Headless Service

```bash
kubectl apply -f manifests/mysql/mysql-headless-service.yaml
```

Verify:

```bash
kubectl get svc -n wordpress
```

Expected:

```text
mysql-headless   ClusterIP   None   3306/TCP
```

---

### Apply the MySQL StatefulSet

```bash
kubectl apply -f manifests/mysql/mysql-statefulset.yaml
```

Watch the Pod:

```bash
kubectl get pods -n wordpress -w
```

Expected:

```text
mysql-0   1/1   Running
```

---

### Verify the PVC

```bash
kubectl get pvc -n wordpress
```

Expected:

```text
mysql-data-mysql-0   Bound
```

---

## Functional Test

After MySQL was running, a functional test was performed from inside the MySQL Pod.

Example:

```bash
kubectl exec -n wordpress mysql-0 -- sh -c \
'mysql -h 127.0.0.1 -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE" -e "SELECT 1 AS mysql_ok;"'
```

Expected output:

```text
mysql_ok
1
```

This proved that:

- MySQL was running.
- Credentials from the Secret worked.
- The database existed.
- The user could connect successfully.

---

## Screenshots

### MySQL Secret Created

![MySQL Secret Created](../screenshots/04-mysql-secret-created.png)

This screenshot shows that the MySQL Secret was created inside the `wordpress` namespace.

---

### MySQL Headless Service

![MySQL Headless Service](../screenshots/05-mysql-headless-service.png)

This screenshot shows the `mysql-headless` Service with `clusterIP: None`.

---

### MySQL StatefulSet Running

![MySQL StatefulSet Running](../screenshots/06-mysql-statefulset-running.png)

This screenshot validates that `mysql-0` was running successfully.

---

### MySQL Health Probes

![MySQL Health Probes](../screenshots/07-mysql-health-probes.png)

This screenshot documents the startup, readiness, and liveness checks used to protect the MySQL Pod.

---

### MySQL Functional Test

![MySQL Functional Test](../screenshots/08-mysql-functional-test.png)

This screenshot proves that MySQL accepted a real SQL query.

---

## What This Phase Proved

This phase proved that the cluster could run a stateful database workload.

It confirmed:

```text
MySQL can run as a StatefulSet.
MySQL can persist data using EBS.
The mysql-headless Service provides internal DNS.
Secrets can inject database credentials.
Health probes can validate database readiness.
WordPress can later connect to MySQL through mysql-headless.
```

This became the starting point for the WordPress deployment phase.

---

## Limitations of This Baseline Design

This database layer was intentionally simple.

It had important limitations:

- Only one MySQL Pod.
- No database cluster.
- No automatic failover.
- No replication.
- No native S3 backup.
- Scaling MySQL directly would not create a consistent multi-node database cluster.

This is why the project later introduced Percona XtraDB Cluster.

The initial MySQL StatefulSet was useful as a learning baseline, but it was not the final database architecture.

---

## Notes Not Covered in the Main README

The main README mentions the initial MySQL StatefulSet, but this document explains the actual Kubernetes mechanics behind it.

Important details:

- The `mysql-headless` Service was used before the migration.
- The final WordPress application no longer uses `mysql-headless`.
- The final WordPress database host is the Percona HAProxy Service.
- The old MySQL StatefulSet was used to generate the migration dump.
- The old MySQL data became the source for the Percona import.

---

## Troubleshooting Notes

### 1. MySQL Pod Pending

Possible causes:

- PVC could not bind.
- EBS CSI Driver is not working.
- StorageClass does not exist.
- Node does not match volume zone.
- Not enough node resources.

Useful commands:

```bash
kubectl describe pod mysql-0 -n wordpress
kubectl get pvc -n wordpress
kubectl describe pvc mysql-data-mysql-0 -n wordpress
kubectl get events -n wordpress --sort-by=.lastTimestamp
```

---

### 2. MySQL Pod Running but Not Ready

Possible causes:

- MySQL is still initializing.
- Wrong Secret values.
- Probe command cannot authenticate.
- Database container is slow to start.
- EBS volume is slow to attach or mount.

Useful commands:

```bash
kubectl logs mysql-0 -n wordpress
kubectl describe pod mysql-0 -n wordpress
```

---

### 3. Access Denied Errors

If MySQL returns access denied, check the Secret values.

```bash
kubectl get secret mysql-secret -n wordpress -o yaml
```

Decode values carefully:

```bash
kubectl get secret mysql-secret -n wordpress \
  -o jsonpath='{.data.MYSQL_USER}' | base64 --decode
```

Do not commit real decoded values to GitHub.

---

### 4. Headless Service Has No Endpoints

Check that the Service selector matches the Pod labels.

Service selector:

```yaml
selector:
  app: mysql
```

Pod label:

```yaml
labels:
  app: mysql
```

If these do not match, the Service will not route to the MySQL Pod.

Useful command:

```bash
kubectl get endpointslices.discovery.k8s.io -n wordpress
```

---

### 5. Why This Was Not Scaled Directly

A normal MySQL StatefulSet with `replicas: 3` does not automatically become a consistent MySQL cluster.

Scaling stateful databases requires replication, quorum, recovery behavior, and cluster-aware management.

That is why the project later used Percona Operator and Percona XtraDB Cluster instead of simply increasing the MySQL StatefulSet replica count.

---

## References

- [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Headless Services](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services)
- [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [MySQL Docker Official Image](https://hub.docker.com/_/mysql)
- [AWS EBS CSI Driver](https://github.com/kubernetes-sigs/aws-ebs-csi-driver)
