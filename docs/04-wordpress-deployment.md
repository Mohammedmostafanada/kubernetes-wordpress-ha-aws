# 04 — Baseline WordPress Deployment

This phase deploys the first working WordPress web layer.

At this point in the project, the database layer already existed as a single MySQL StatefulSet exposed internally through the `mysql-headless` Service.  
The next step was to deploy WordPress and connect it to that database.

This was the baseline WordPress deployment before adding web-tier high availability, HPA, Percona XtraDB Cluster, database migration, S3 backups, and ALB exposure.

---

## Goal

The goal of this phase is to run WordPress on Kubernetes using:

- A Kubernetes Deployment.
- The official `wordpress:6.6-apache` image.
- Environment variables for database connection.
- EFS shared storage mounted on `wp-content`.
- A NodePort Service for external testing.
- Internal database access through the `mysql-headless` Service.

This phase proves that WordPress can run successfully inside the cluster and connect to the baseline MySQL database.

---

## Why This Phase Matters

Before building a highly available WordPress architecture, the application had to work in the simplest possible form.

This phase answers the following questions:

```text
Can WordPress start successfully inside Kubernetes?
Can WordPress connect to MySQL using an internal Service?
Can WordPress store uploaded content on EFS?
Can the site be reached from outside the cluster using NodePort?
Can the browser complete the WordPress installation page?
```

Only after this baseline worked did the project move to HA, autoscaling, database migration, and ALB exposure.

---

## Architecture Context

At this stage, the architecture was intentionally simple:

```text
Browser
  ↓
NodePort Service :30080
  ↓
WordPress Deployment
  ↓
mysql-headless Service
  ↓
MySQL StatefulSet
  ↓
EBS PVC
```

WordPress content storage:

```text
WordPress Pod
  ↓
/var/www/html/wp-content
  ↓
wordpress-efs-pvc
  ↓
Amazon EFS
```

This means:

- MySQL stored the database data.
- EFS stored WordPress shared content.
- WordPress connected to MySQL using Kubernetes DNS.
- NodePort was used only for external testing before ALB was added later.

---

## Resources Created

This phase created the following Kubernetes resources:

```text
Namespace:
  wordpress

Deployment:
  wordpress

Service:
  wordpress-service

PVC:
  wordpress-efs-pvc

External test access:
  NodePort 30080
```

The MySQL resources from the previous phase were already running:

```text
mysql StatefulSet
mysql-0 Pod
mysql-headless Service
mysql-secret
mysql-data PVC
```

---

## Manifests Used

### WordPress Deployment

Manifest:

```text
manifests/wordpress/wordpress-deployment-baseline.yaml
```

This is the baseline WordPress deployment used before the Percona migration.

The important baseline configuration was:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wordpress
  namespace: wordpress
spec:
  replicas: 1
  selector:
    matchLabels:
      app: wordpress
  template:
    metadata:
      labels:
        app: wordpress
    spec:
      containers:
        - name: wordpress
          image: wordpress:6.6-apache
          ports:
            - name: http
              containerPort: 80
          env:
            - name: WORDPRESS_DB_HOST
              value: mysql-headless
```

The final deployment file later changed the database host to the Percona HAProxy Service, but this phase used:

```text
WORDPRESS_DB_HOST=mysql-headless
```

That means WordPress originally connected to the baseline MySQL StatefulSet.

---

### Final WordPress Deployment

Manifest:

```text
manifests/wordpress/wordpress-deployment.yaml
```

This file represents the final state after the Percona migration and session fix.

The final version includes:

```text
replicas: 2
WORDPRESS_DB_HOST=wordpress-pxc-pxc-db-haproxy.pxc.svc.cluster.local
fixed WordPress auth keys and salts
enableServiceLinks: false
startup/readiness/liveness probes
anti-affinity
node affinity
topology spread constraints
```

That final file is documented more deeply in later phases.

---

### WordPress Service

Manifest:

```text
manifests/wordpress/wordpress-service.yaml
```

The WordPress Service was created as a NodePort Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: wordpress-service
  namespace: wordpress
spec:
  type: NodePort
  selector:
    app: wordpress
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
```

Important values:

| Field | Value | Purpose |
|---|---:|---|
| `type` | `NodePort` | Exposes WordPress outside the cluster through node IPs |
| `port` | `80` | Service port inside Kubernetes |
| `targetPort` | `80` | WordPress container port |
| `nodePort` | `30080` | External port exposed on the EC2 nodes |

This made the application reachable through:

```text
http://<node-public-ip>:30080
```

Later, the AWS ALB used this same NodePort.

---

### WordPress EFS PVC

Manifest:

```text
manifests/storage/wordpress-pvc.yaml
```

The WordPress Deployment mounts this PVC at:

```text
/var/www/html/wp-content
```

This allows WordPress replicas to share:

```text
uploads
themes
plugins
```

The PVC uses:

```text
AccessMode: ReadWriteMany
Storage: Amazon EFS
```

---

## Database Connection

The WordPress container reads database connection details from environment variables.

In the baseline stage:

```text
WORDPRESS_DB_HOST=mysql-headless
WORDPRESS_DB_NAME from mysql-secret
WORDPRESS_DB_USER from mysql-secret
WORDPRESS_DB_PASSWORD from mysql-secret
```

The important part is that WordPress did not need the MySQL Pod IP.

It only needed the Kubernetes Service name:

```text
mysql-headless
```

Kubernetes DNS resolved that name inside the `wordpress` namespace.

---

## Why NodePort Was Used First

NodePort was used because it was the simplest way to test WordPress from outside the cluster.

At this stage, the goal was not to build the final external access layer.

The goal was only to confirm:

```text
WordPress Pod is running.
WordPress Service routes traffic correctly.
The browser can reach the application.
WordPress can connect to MySQL.
```

Later in the project, external access was moved to:

```text
AWS ALB
  ↓
Target Group
  ↓
EC2 instances on NodePort 30080
```

So NodePort remained useful even after ALB was introduced.

---

## Commands Used

### Apply the WordPress PVC

```bash
kubectl apply -f manifests/storage/wordpress-pvc.yaml
```

Verify:

```bash
kubectl get pvc -n wordpress
```

Expected:

```text
wordpress-efs-pvc   Bound
```

---

### Apply the WordPress Deployment

Baseline deployment:

```bash
kubectl apply -f manifests/wordpress/wordpress-deployment-baseline.yaml
```

Verify:

```bash
kubectl get pods -n wordpress
```

Expected:

```text
wordpress-xxxxx   1/1   Running
```

---

### Apply the WordPress Service

```bash
kubectl apply -f manifests/wordpress/wordpress-service.yaml
```

Verify:

```bash
kubectl get svc -n wordpress
```

Expected:

```text
wordpress-service   NodePort   80:30080/TCP
```

---

### Test from the Browser

Open:

```text
http://<node-public-ip>:30080
```

Expected result:

```text
WordPress installation page
```

This proved that traffic could reach the WordPress container through the NodePort Service.

---

## Verification

This phase was considered successful when:

- The WordPress Pod was running.
- The WordPress Service exposed port `30080`.
- The WordPress EFS PVC was bound.
- The browser opened the WordPress installation page.
- WordPress successfully connected to the MySQL database through `mysql-headless`.

---

## Screenshots

### WordPress EFS PVC Bound

![WordPress EFS PVC Bound](../screenshots/11-wordpress-efs-pvc-bound.png)

This screenshot proves that the EFS-backed PVC was ready before WordPress mounted it.

---

### WordPress Deployment Running

![WordPress Deployment Running](../screenshots/12-wordpress-deployment-running.png)

This screenshot validates that the WordPress Deployment created a running Pod.

---

### WordPress NodePort Service

![WordPress NodePort Service](../screenshots/13-wordpress-service-nodeport.png)

This screenshot shows the NodePort Service exposing WordPress externally on port `30080`.

---

### WordPress Browser Installation Page

![WordPress Browser Install Page](../screenshots/14-wordpress-browser-install-page.png)

This screenshot proves that WordPress was reachable from outside the cluster and ready for browser-based setup.

---

## What This Phase Proved

This phase proved that the first version of WordPress worked.

It confirmed:

```text
WordPress can run as a Kubernetes Deployment.
WordPress can connect to MySQL using mysql-headless.
WordPress can persist shared content using EFS.
NodePort can expose the application for external testing.
The browser can reach and initialize the WordPress site.
```

This became the baseline before introducing web-tier high availability.

---

## Limitations of This Baseline Design

This baseline was intentionally simple.

It had the following limitations:

- WordPress had no full HA configuration yet.
- The database was still a single MySQL StatefulSet.
- There was no ALB yet.
- There was no Percona XtraDB Cluster yet.
- There was no database backup to S3 yet.
- There was no database migration yet.
- There was no fixed WordPress auth salts configuration yet.

These limitations were addressed in later phases.

---

## Notes Not Covered in the Main README

The main README summarizes the baseline WordPress deployment, but this document explains why the baseline was useful.

Important notes:

- NodePort was used first for fast external testing.
- The ALB later reused the same NodePort target.
- WordPress was not connected directly to a Pod IP.
- The initial database host was `mysql-headless`.
- The final database host later became the Percona HAProxy Service.
- EFS was mounted only on `wp-content`, not the whole WordPress directory.
- This phase intentionally avoided HA concepts so the baseline behavior would be clear.

---

## Troubleshooting Notes

### 1. WordPress Pod Running but Browser Does Not Open

Check the Service:

```bash
kubectl get svc -n wordpress
```

Make sure the Service exposes:

```text
80:30080/TCP
```

Also check the EC2 Security Group.

The node must allow inbound traffic to:

```text
TCP 30080
```

from your IP or from the ALB Security Group later.

---

### 2. WordPress Shows Database Connection Error

Possible causes:

- `WORDPRESS_DB_HOST` is wrong.
- `mysql-headless` Service does not exist.
- MySQL Pod is not ready.
- Secret values are wrong.
- MySQL user or password is incorrect.

Useful commands:

```bash
kubectl get pods -n wordpress
kubectl get svc -n wordpress
kubectl get endpointslices.discovery.k8s.io -n wordpress
kubectl logs -n wordpress deploy/wordpress --tail=100
```

---

### 3. WordPress Cannot Mount EFS

Check:

```bash
kubectl describe pod <wordpress-pod-name> -n wordpress
kubectl get pvc -n wordpress
kubectl get pv
```

Possible causes:

- EFS CSI Driver issue.
- Wrong EFS filesystem ID.
- Wrong EFS Access Point ID.
- EFS security group does not allow port `2049`.
- Worker nodes cannot reach EFS.

---

### 4. Service Has No Endpoints

If the Service does not route traffic, check that the Service selector matches the Pod labels.

Service selector:

```yaml
selector:
  app: wordpress
```

Pod label:

```yaml
labels:
  app: wordpress
```

Useful command:

```bash
kubectl get endpointslices.discovery.k8s.io -n wordpress
```

---

### 5. Why Health Probes Were Not the Main Focus Yet

In the baseline stage, the focus was to get WordPress running.

The full probe tuning happened later in the HA phase, where the project moved from using `/` to a static health path:

```text
/wp-includes/images/blank.gif
```

That later solved redirect-related health check problems.

---

## References

References used directly in this phase:

- [Kubernetes tutorial: Deploying WordPress and MySQL with Persistent Volumes](https://kubernetes.io/docs/tutorials/stateful-application/mysql-wordpress-persistent-volume/)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Docker Official WordPress Image](https://hub.docker.com/_/wordpress)

References saved for the next HA phase:

- [Kubernetes PodDisruptionBudget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)
- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- Video reference: Kubernetes scheduling / pod placement explanation — will be used in the HA and scheduling phase.
