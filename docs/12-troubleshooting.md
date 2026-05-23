# 12 — Troubleshooting and Lessons Learned

This document collects the main troubleshooting cases from the Kubernetes WordPress HA project.

The goal is not only to show the final working architecture, but also to document the real problems that appeared during the implementation and how they were solved.

This is one of the most important documents in the project because it explains the practical lessons behind the final design.

---

## Table of Contents

1. [PersistentVolume YAML Structure Error](#1-persistentvolume-yaml-structure-error)
2. [EFS Mount and NFS Access Issues](#2-efs-mount-and-nfs-access-issues)
3. [MySQL StatefulSet and PVC Issues](#3-mysql-statefulset-and-pvc-issues)
4. [WordPress NodePort and Service Issues](#4-wordpress-nodeport-and-service-issues)
5. [WordPress Health Probe Redirect Issues](#5-wordpress-health-probe-redirect-issues)
6. [HPA and metrics-server Issues](#6-hpa-and-metrics-server-issues)
7. [Load Testing Image Pull Issues](#7-load-testing-image-pull-issues)
8. [Percona Operator Safe Defaults and unsafeFlags](#8-percona-operator-safe-defaults-and-unsafeflags)
9. [mysqldump PROCESS Privilege Error](#9-mysqldump-process-privilege-error)
10. [PXC Strict Mode and LOCK TABLES Error](#10-pxc-strict-mode-and-lock-tables-error)
11. [Partial Import Cleanup](#11-partial-import-cleanup)
12. [Kubernetes Backup Resource Name Error](#12-kubernetes-backup-resource-name-error)
13. [WordPress Database Connection Error After Deployment Changes](#13-wordpress-database-connection-error-after-deployment-changes)
14. [WordPress Admin Session Logout Between Replicas](#14-wordpress-admin-session-logout-between-replicas)
15. [WordPress siteurl/home Redirect Issue](#15-wordpress-siteurlhome-redirect-issue)
16. [ALB Target Group Port 80 vs NodePort 30080](#16-alb-target-group-port-80-vs-nodeport-30080)
17. [ALB Health Check Path Issue](#17-alb-health-check-path-issue)
18. [HAProxy Second Replica Readiness Issue](#18-haproxy-second-replica-readiness-issue)
19. [Final Lessons Learned](#final-lessons-learned)

---

## 1. PersistentVolume YAML Structure Error

### Problem

While creating the WordPress EFS PersistentVolume, Kubernetes rejected the YAML with an error similar to:

```text
PersistentVolume in version "v1" cannot be handled as a PersistentVolume:
strict decoding error: unknown field "csi", unknown field "storageClassName"
```

### Cause

The `csi` and `storageClassName` fields were placed at the wrong YAML level.

They must be under:

```yaml
spec:
```

not beside it.

### Fix

Correct structure:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: wordpress-efs-pv
spec:
  capacity:
    storage: 5Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: efs-sc
  mountOptions:
    - tls
  csi:
    driver: efs.csi.aws.com
    volumeHandle: fs-xxxxxxxxxxxxxxxxx::fsap-xxxxxxxxxxxxxxxxx
```

### Lesson

YAML indentation is not cosmetic in Kubernetes.  
A field at the wrong level can completely change the meaning of the manifest.

---

## 2. EFS Mount and NFS Access Issues

### Problem

WordPress Pods may fail to start or mount the EFS volume.

Common symptoms:

```text
ContainerCreating
MountVolume.SetUp failed
timeout
permission denied
```

### Cause

Possible causes include:

- EFS security group does not allow NFS traffic.
- Worker nodes cannot reach EFS.
- Wrong EFS filesystem ID.
- Wrong EFS Access Point ID.
- EFS CSI Driver is not installed or not healthy.
- Incorrect `volumeHandle` in the PersistentVolume.

### Fix

Check the EFS security group:

```text
Inbound TCP 2049 from worker node security group
```

Check Kubernetes resources:

```bash
kubectl get pv
kubectl get pvc -n wordpress
kubectl describe pod <wordpress-pod> -n wordpress
```

Check CSI driver Pods:

```bash
kubectl get pods -A | grep efs
```

### Lesson

EFS requires both Kubernetes configuration and AWS networking configuration.

A correct PVC is not enough if the AWS security group blocks NFS traffic.

---

## 3. MySQL StatefulSet and PVC Issues

### Problem

The MySQL Pod may stay in `Pending` or fail to start.

### Cause

Possible causes:

- EBS CSI Driver not installed.
- `mysql-ebs-gp3` StorageClass missing.
- PVC not bound.
- Node and EBS volume zone mismatch.
- Not enough node resources.
- Wrong Secret values.

### Useful Commands

```bash
kubectl get pods -n wordpress
kubectl describe pod mysql-0 -n wordpress
kubectl get pvc -n wordpress
kubectl describe pvc mysql-data-mysql-0 -n wordpress
kubectl get events -n wordpress --sort-by=.lastTimestamp
```

### Lesson

For stateful workloads, always check the PVC and events first.  
A database Pod may fail because of storage, not because of MySQL itself.

---

## 4. WordPress NodePort and Service Issues

### Problem

WordPress is running inside the cluster, but the browser cannot open:

```text
http://<node-public-ip>:30080
```

### Cause

Possible causes:

- NodePort Service does not exist.
- Service selector does not match Pod labels.
- EC2 Security Group does not allow port `30080`.
- WordPress Pods are not Ready.
- Node public IP is wrong.

### Fix

Check the Service:

```bash
kubectl get svc wordpress-service -n wordpress -o wide
```

Expected:

```text
80:30080/TCP
```

Check endpoints:

```bash
kubectl get endpointslices.discovery.k8s.io -n wordpress
```

Check Pods:

```bash
kubectl get pods -n wordpress -o wide
```

Check EC2 Security Group:

```text
Inbound TCP 30080 from your IP
```

or later:

```text
Inbound TCP 30080 from ALB Security Group
```

### Lesson

A Kubernetes Service can be correct internally, but AWS Security Groups can still block external access.

---

## 5. WordPress Health Probe Redirect Issues

### Problem

WordPress Pods were restarted or marked unhealthy because probes were checking the wrong path or port.

A common event looked like:

```text
Startup probe failed
Readiness probe failed
Liveness probe failed
```

Another issue appeared when probes tried to reach:

```text
PodIP:30080
```

### Cause

NodePort is not the correct port for Pod-level probes.

Probes should check the container port:

```text
80
```

or a named port:

```text
http
```

Also, using `/` as a probe path can cause WordPress redirects.

### Fix

Use a static file for HTTP probes:

```yaml
startupProbe:
  httpGet:
    path: /wp-includes/images/blank.gif
    port: http

readinessProbe:
  httpGet:
    path: /wp-includes/images/blank.gif
    port: http
```

Use TCP for liveness:

```yaml
livenessProbe:
  tcpSocket:
    port: http
```

### Lesson

For WordPress, `/` is application logic.  
A health check should be simple and predictable.

The project used:

```text
/wp-includes/images/blank.gif
```

because it is a static file served directly by Apache.

---

## 6. HPA and metrics-server Issues

### Problem

HPA does not show metrics or does not scale.

Symptoms:

```text
CPU: <unknown>
unable to get metrics
```

### Cause

Possible causes:

- metrics-server is not installed.
- metrics-server is not healthy.
- WordPress Deployment has no CPU requests.
- Load is not high enough.
- HPA is watching the wrong Deployment.

### Fix

Check metrics-server:

```bash
kubectl get pods -A | grep metrics
kubectl top nodes
kubectl top pods -n wordpress
```

Check HPA:

```bash
kubectl get hpa -n wordpress
kubectl describe hpa wordpress-hpa -n wordpress
```

Make sure WordPress has CPU requests:

```yaml
resources:
  requests:
    cpu: 250m
    memory: 256Mi
```

### Lesson

HPA needs metrics and resource requests.  
Without CPU requests, percentage-based CPU scaling cannot be calculated correctly.

---

## 7. Load Testing Image Pull Issues

### Problem

A load testing Pod failed with:

```text
ErrImagePull
ImagePullBackOff
```

### Cause

The selected test image was unavailable or could not be pulled.

### Fix

Use a simple available image such as BusyBox:

```bash
kubectl run load-test \
  -n wordpress \
  --image=busybox:1.36 \
  --restart=Never \
  -- sh -c 'while true; do wget -q -O- http://wordpress-service; done'
```

Stop the test:

```bash
kubectl delete pod load-test -n wordpress
```

### Lesson

For simple internal load tests, use simple images and commands.  
The load test is only there to generate traffic, not to be complex.

---

## 8. Percona Operator Safe Defaults and unsafeFlags

### Problem

The initial PXC cluster showed an error similar to:

```text
check safe defaults: PXC size must be at least 3.
Set spec.unsafeFlags.pxcSize to true to disable this check
```

### Cause

Percona protects users from unsafe production defaults.

A PXC cluster should normally run with at least three nodes.

But this project intentionally started with one PXC node as a migration target.

### Fix

For the initial lab bootstrap:

```yaml
unsafeFlags:
  pxcSize: true
  proxySize: true

pxc:
  size: 1

haproxy:
  size: 1
```

After migration and scaling:

```yaml
unsafeFlags:
  pxcSize: false
  proxySize: true

pxc:
  size: 3

haproxy:
  size: 1
```

### Lesson

`unsafeFlags` were used only to support the lab workflow.  
The final database cluster was scaled to three PXC nodes.

---

## 9. mysqldump PROCESS Privilege Error

### Problem

The first dump attempt returned:

```text
Access denied; you need (at least one of) the PROCESS privilege(s)
for this operation when trying to dump tablespaces
```

### Cause

`mysqldump` attempted to export tablespace information that required the `PROCESS` privilege.

### Fix

Use:

```text
--no-tablespaces
```

Final dump command included:

```bash
mysqldump \
  --single-transaction \
  --quick \
  --skip-lock-tables \
  --skip-add-locks \
  --no-tablespaces
```

### Lesson

A migration dump should be created with flags that match the source privileges and the target database behavior.

---

## 10. PXC Strict Mode and LOCK TABLES Error

### Problem

During import into PXC, the import failed with:

```text
Percona-XtraDB-Cluster prohibits use of LOCK TABLE/FLUSH TABLE
with pxc_strict_mode = ENFORCING
```

### Cause

The SQL dump included locking statements.

PXC strict mode rejected these statements.

### Fix

Create a new dump with:

```text
--skip-lock-tables
--skip-add-locks
```

Then clean the partial import and import again.

### Lesson

A dump that works for standalone MySQL may need adjustments before importing into a clustered database like PXC.

---

## 11. Partial Import Cleanup

### Problem

After a failed import, only some WordPress tables existed in PXC.

Example:

```text
wp_commentmeta
```

but other tables were missing.

### Cause

The import failed mid-way because of incompatible SQL statements.

### Fix

Drop and recreate the database before importing again:

```sql
DROP DATABASE IF EXISTS `wordpress`;
CREATE DATABASE `wordpress` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Then re-import using the clean dump.

### Lesson

After a failed import, do not continue blindly.  
Clean the partial target database and retry with a corrected dump.

---

## 12. Kubernetes Backup Resource Name Error

### Problem

Creating a backup resource failed with:

```text
metadata.name: Invalid value
a lowercase RFC 1123 subdomain must consist of lower case alphanumeric characters, '-' or '.'
```

### Cause

The backup name used invalid characters.

Invalid example:

```text
TestBackup_22-05-26
```

Problems:

```text
uppercase letters
underscore
```

### Fix

Use lowercase names with hyphens:

```text
wordpress-pxc-manual
testbackup-22-05-26
```

### Lesson

Kubernetes resource names must follow RFC 1123 naming rules.

---

## 13. WordPress Database Connection Error After Deployment Changes

### Problem

WordPress displayed:

```text
Error establishing a database connection
```

### Cause

Possible causes:

- `WORDPRESS_DB_HOST` was wrong.
- The Deployment YAML indentation was broken.
- The Secret was not referenced correctly.
- PXC HAProxy Service was not reachable.
- `wp-config.php` was generated with old values.
- DB user/password mismatch.

One real issue was bad indentation around the WordPress auth key environment variables.

### Fix

Check WordPress environment:

```bash
kubectl exec -n wordpress deploy/wordpress -- printenv | grep WORDPRESS_DB
```

Expected:

```text
WORDPRESS_DB_HOST=wordpress-pxc-pxc-db-haproxy.pxc.svc.cluster.local
WORDPRESS_DB_NAME=wordpress
WORDPRESS_DB_USER=wordpress_user
```

Check PXC:

```bash
kubectl get pxc -n pxc
kubectl get svc -n pxc | grep haproxy
```

Restart WordPress Pods after fixing the Deployment:

```bash
kubectl rollout restart deployment wordpress -n wordpress
kubectl rollout status deployment wordpress -n wordpress
```

### Lesson

When a Deployment is edited manually, YAML indentation and environment variable placement must be reviewed carefully.

---

## 14. WordPress Admin Session Logout Between Replicas

### Problem

After logging into WordPress admin, the session kept logging out.

This became worse when WordPress had multiple replicas.

### Cause

Multiple WordPress Pods were serving traffic, but authentication keys and salts were not fixed consistently across replicas.

The browser could log in through one Pod, then the next request could go to another Pod that could not validate the same cookie.

### Fix

Create a Secret with fixed WordPress auth keys and salts:

```text
wordpress-auth-keys
```

Inject these into the WordPress Deployment:

```text
WORDPRESS_AUTH_KEY
WORDPRESS_SECURE_AUTH_KEY
WORDPRESS_LOGGED_IN_KEY
WORDPRESS_NONCE_KEY
WORDPRESS_AUTH_SALT
WORDPRESS_SECURE_AUTH_SALT
WORDPRESS_LOGGED_IN_SALT
WORDPRESS_NONCE_SALT
```

Also keep:

```yaml
enableServiceLinks: false
```

### Lesson

For multiple WordPress replicas, auth keys and salts must be consistent across Pods.  
Otherwise, login cookies may become invalid between requests.

---

## 15. WordPress siteurl/home Redirect Issue

### Problem

After moving to ALB, WordPress redirected to the old NodePort URL:

```text
http://<node-ip>:30080
```

or:

```text
http://<alb-dns>:30080
```

### Cause

WordPress stores canonical URLs in the database:

```text
wp_options.siteurl
wp_options.home
```

These values were created while accessing the site through NodePort.

### Fix

Update the values to the ALB DNS name:

```bash
ALB_URL="http://wordpress-alb-518857326.us-east-2.elb.amazonaws.com"

kubectl -n pxc exec -i wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -uroot -p"$ROOT_PASSWORD" wordpress <<EOF
UPDATE wp_options
SET option_value='${ALB_URL}'
WHERE option_name IN ('siteurl','home');

SELECT option_name, option_value
FROM wp_options
WHERE option_name IN ('siteurl','home');
EOF
```

### Lesson

When WordPress moves behind a new external endpoint, `siteurl` and `home` must match the new access URL.

---

## 16. ALB Target Group Port 80 vs NodePort 30080

### Problem

ALB Target Group health checks timed out.

In AWS, the targets were registered on port:

```text
80
```

### Cause

The ALB does not talk directly to the WordPress container.

It talks to the EC2 node on the Kubernetes NodePort.

The correct target port is:

```text
30080
```

not:

```text
80
```

### Fix

Deregister the wrong targets and register the worker nodes again using port:

```text
30080
```

Correct flow:

```text
ALB
  ↓
EC2 instance :30080
  ↓
wordpress-service NodePort
  ↓
WordPress Pod :80
```

### Lesson

`targetPort: 80` is inside Kubernetes.  
`nodePort: 30080` is what the ALB must target.

---

## 17. ALB Health Check Path Issue

### Problem

Health checks on `/` were unreliable.

Example:

```text
HTTP/1.1 301 Moved Permanently
```

### Cause

WordPress redirects `/` depending on `siteurl` and `home`.

ALB health checks should be simple and stable.

### Fix

Use:

```text
/wp-includes/images/blank.gif
```

Target Group health check:

```text
Protocol: HTTP
Port: traffic port
Path: /wp-includes/images/blank.gif
Success code: 200
```

### Lesson

Do not use a dynamic WordPress page as a health check path when a static file is available.

---

## 18. HAProxy Second Replica Readiness Issue

### Problem

When HAProxy was scaled to two replicas, the second HAProxy Pod stayed:

```text
1/2 Running
```

The `pxc-monit` container was ready, but the `haproxy` container was not.

### Observation

The PXC database nodes were healthy and reported:

```text
wsrep_cluster_size = 3
wsrep_cluster_status = Primary
wsrep_ready = ON
```

So the database cluster itself was healthy.

### Decision

The final lab state used:

```text
PXC nodes: 3
HAProxy replicas: 1
ProxySQL: disabled
```

Production recommendation:

```text
HAProxy replicas: 2 or more
```

### Lesson

The project separated two concerns:

```text
Database cluster HA → achieved with PXC size 3
HAProxy access layer HA → kept simple in the lab, documented as production improvement
```

---

## Final Lessons Learned

This project showed that high availability is not one setting.

It is a combination of many layers:

```text
Storage design
Pod replicas
Health probes
Service routing
Autoscaling
Disruption protection
Scheduling rules
Database clustering
Backup strategy
External load balancing
Troubleshooting discipline
```

The most important lesson is that every layer has its own failure mode.

A working Pod is not enough.  
A working Service is not enough.  
A working database is not enough.  
A real system needs validation across the whole path.

Final validation must include:

```text
kubectl checks
database checks
curl checks
browser checks
ALB health checks
S3 backup verification
visual topology checks
```

---

## References

Kubernetes references:

- [Kubernetes Troubleshooting Applications](https://kubernetes.io/docs/tasks/debug/debug-application/)
- [Kubernetes Events](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_events/)
- [Kubernetes Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [PodDisruptionBudget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)
- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

Percona references:

- [Percona Operator for MySQL Documentation](https://docs.percona.com/percona-operator-for-mysql/pxc/)
- [Percona Operator Architecture](https://docs.percona.com/percona-operator-for-mysql/pxc/architecture.html)
- [Percona Operator Backups](https://docs.percona.com/percona-operator-for-mysql/pxc/backups.html)
- [Percona XtraDB Cluster 8.4 Quickstart Overview](https://docs.percona.com/percona-xtradb-cluster/8.4/quickstart-overview.html)

AWS references:

- [Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Target Group Health Checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [Amazon EFS Documentation](https://docs.aws.amazon.com/efs/)
- [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/)
- [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/)

WordPress references:

- [Changing the Site URL](https://wordpress.org/documentation/article/changing-the-site-url/)
- [WordPress Secret Keys](https://developer.wordpress.org/apis/wp-config-php/#security-keys)
- [Docker Official WordPress Image](https://hub.docker.com/_/wordpress)
