# 11 — Final Validation

This phase validates the final state of the project after all major components were deployed and connected.

At this point, the project had already completed:

```text
Baseline MySQL StatefulSet
Baseline WordPress Deployment
WordPress web-tier HA
Percona Operator installation
Database migration to PXC
WordPress session fix
Percona native S3 backup
PXC database scaling
Manual AWS ALB exposure
```

The goal of this phase is to prove that the final architecture is working end to end.

---

## Goal

The goal of final validation is to confirm that:

- The Kubernetes cluster is healthy.
- The WordPress namespace is healthy.
- The PXC namespace is healthy.
- WordPress is reachable through the AWS ALB.
- The WordPress admin dashboard works.
- The PXC database cluster has three nodes.
- The PXC cluster status is `Primary`.
- PXC is ready.
- The ALB Target Group is healthy.
- S3 backup objects exist.
- KubeView can visualize the application and database namespaces.

This is the proof section of the project.

---

## Final Architecture Summary

The final traffic path is:

```text
Users
  ↓
AWS Application Load Balancer :80
  ↓
Target Group
  ↓
EC2 worker nodes :30080
  ↓
wordpress-service NodePort
  ↓
WordPress Deployment replicas
  ↓
Percona HAProxy Service
  ↓
Percona XtraDB Cluster
  ↓
Amazon EBS persistent volumes
```

The final backup path is:

```text
Percona Backup Custom Resource
  ↓
Percona Operator
  ↓
Amazon S3 bucket
```

The final storage design is:

```text
WordPress wp-content → Amazon EFS
PXC database data    → Amazon EBS
PXC backups          → Amazon S3
```

---

## Final State

The final project state is:

```text
Kubernetes cluster: kubeadm on AWS EC2
External access: Manual AWS ALB
WordPress replicas: 2
WordPress Service: NodePort 30080
WordPress storage: Amazon EFS
Database: Percona XtraDB Cluster
PXC nodes: 3
HAProxy: 1 replica in lab
Backup: Percona native backup to Amazon S3
Autoscaling: HPA
Disruption protection: PDB
Scheduling controls: anti-affinity, topology spread, node affinity
Visualization: KubeView and k9s
```

---

## Validation Checklist

| Area | Validation |
|---|---|
| Cluster | Nodes and Pods visible through `kubectl` |
| WordPress | Pods, Service, HPA, PDB, PVC healthy |
| PXC | PXC Pods, HAProxy, PVCs, backups visible |
| Database | `wsrep_cluster_size = 3` |
| Database status | `wsrep_cluster_status = Primary` |
| Database readiness | `wsrep_ready = ON` |
| ALB | HTTP 200 from ALB DNS |
| Browser | WordPress home page opens |
| Admin | WordPress dashboard opens |
| S3 | Backup objects exist |
| KubeView | Visual topology confirms resources |

---

## Commands Used

### Cluster Overview

```bash
kubectl get pods -A
kubectl get svc -A
```

---

### WordPress Namespace

```bash
kubectl get pods,svc,pvc,hpa,pdb -n wordpress
```

This confirms:

```text
WordPress Pods are running.
wordpress-service exists.
wordpress-efs-pvc is bound.
wordpress-hpa exists.
wordpress-pdb exists.
```

---

### PXC Namespace

```bash
kubectl get pxc,pods,svc,pvc,perconaxtradbclusterbackup -n pxc
```

This confirms:

```text
The PXC custom resource exists.
PXC Pods are running.
HAProxy Service exists.
PXC PVCs exist.
Backup resources exist.
```

---

### PXC Cluster Size and Status

```bash
ROOT_PASSWORD=$(kubectl -n pxc get secret wordpress-pxc-pxc-db-secrets \
  -o jsonpath='{.data.root}' | base64 --decode)

kubectl -n pxc exec -it wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -uroot -p"$ROOT_PASSWORD" \
  -e "
SHOW STATUS LIKE 'wsrep_cluster_size';
SHOW STATUS LIKE 'wsrep_cluster_status';
SHOW STATUS LIKE 'wsrep_ready';
"
```

Expected:

```text
wsrep_cluster_size     3
wsrep_cluster_status   Primary
wsrep_ready            ON
```

---

### ALB HTTP Test

```bash
curl -I --max-time 10 http://wordpress-alb-518857326.us-east-2.elb.amazonaws.com/
```

Expected:

```text
HTTP/1.1 200 OK
```

---

### ALB Static Health Test

```bash
curl -I --max-time 10 \
  http://wordpress-alb-518857326.us-east-2.elb.amazonaws.com/wp-includes/images/blank.gif
```

Expected:

```text
HTTP/1.1 200 OK
```

---

## Final Screenshots

### 1. Cluster Overview

![Final Cluster Overview](../screenshots/final-01-cluster-overview.png)

This screenshot shows the final cross-namespace Kubernetes state.

It proves that the major workloads were visible and running after the full implementation.

---

### 2. WordPress Namespace

![Final WordPress Namespace](../screenshots/final-02-wordpress-namespace.png)

This screenshot validates the final WordPress namespace.

It shows the web-tier resources such as Pods, Service, PVC, HPA, and PDB.

---

### 3. PXC Namespace

![Final PXC Namespace](../screenshots/final-03-pxc-namespace.png)

This screenshot validates the final PXC namespace.

It shows the Percona database resources, including PXC Pods, HAProxy, Services, PVCs, and backup-related resources.

---

### 4. PXC Cluster Size

![Final PXC Cluster Size 3](../screenshots/final-04-pxc-cluster-size-3.png)

This is one of the most important validation screenshots.

It proves:

```text
wsrep_cluster_size = 3
wsrep_cluster_status = Primary
wsrep_ready = ON
```

This confirms that the database was running as a three-node PXC cluster.

---

### 5. ALB Returns 200 OK

![Final ALB 200 OK](../screenshots/final-05-alb-wordpress-200-ok.png)

This screenshot proves that the ALB DNS name returned:

```text
HTTP/1.1 200 OK
```

This means external traffic reached WordPress successfully.

---

### 6. WordPress Home Page via ALB

![WordPress Home via ALB](../screenshots/final-06-wordpress-home-via-alb.png)

This screenshot proves that the WordPress site opened successfully in the browser through the ALB.

---

### 7. WordPress Admin Dashboard

![WordPress Admin Dashboard](../screenshots/final-07-wordpress-admin-dashboard.png)

This screenshot proves that the WordPress admin dashboard was accessible after the database migration, session fix, and ALB exposure.

---

### 8. KubeView WordPress Namespace

![KubeView WordPress Namespace](../screenshots/final-08-kubeview-wordpress-namespace.png)

This screenshot gives a visual topology view of the WordPress namespace.

It helps show the relationship between the WordPress Deployment, Pods, Service, and related resources.

---

### 9. KubeView PXC Namespace

![KubeView PXC Namespace](../screenshots/final-09-kubeview-pxc-namespace.png)

This screenshot gives a visual topology view of the PXC namespace.

It helps show the Percona Operator-managed database resources.

---

### 10. ALB Target Group Healthy

![ALB Target Group Healthy](../screenshots/final-10-alb-target-group-healthy.png)

This screenshot validates that the AWS ALB Target Group targets were healthy.

The important part is that the targets use the correct NodePort:

```text
30080
```

not port `80`.

---

### 11. S3 Backup Object

![S3 Backup Object](../screenshots/final-11-s3-backup-object.png)

This screenshot proves that Percona backup objects were stored in the configured Amazon S3 bucket.

---

## What Final Validation Proved

This final validation phase proved that the complete system worked end to end.

It confirmed:

```text
The Kubernetes cluster was healthy.
The WordPress web tier was running.
The WordPress web tier had HA-related controls.
The PXC database cluster had three nodes.
The database cluster was Primary and Ready.
WordPress was connected to PXC.
The ALB exposed WordPress externally.
The ALB Target Group was healthy.
The WordPress admin dashboard worked.
Backups existed in S3.
KubeView visualized the final architecture.
```

---

## Final Result

The project successfully evolved from:

```text
Single WordPress Pod
  ↓
Single MySQL StatefulSet
```

to:

```text
WordPress Deployment with HA controls
  ↓
Percona XtraDB Cluster
  ↓
S3 backup
  ↓
AWS ALB exposure
```

This makes the project a complete Kubernetes WordPress high availability case study.

---

## What Was Intentionally Kept as Lab Scope

Some decisions were intentionally kept simple because this was an educational lab.

### Manual ALB

The ALB was configured manually.

Production improvement:

```text
Use AWS Load Balancer Controller and Kubernetes Ingress.
```

### HAProxy Replica Count

HAProxy was kept as one replica in the lab.

Production improvement:

```text
Run two or more HAProxy replicas.
```

### HTTPS

The ALB used HTTP port `80`.

Production improvement:

```text
Use HTTPS with AWS ACM certificates.
```

### Worker Node Count

The lab used limited EC2 nodes.

Production improvement:

```text
Use at least three worker nodes across multiple Availability Zones.
```

### Restore Test

Backups were created and verified in S3.

Production improvement:

```text
Run a full restore test in a separate environment.
```

---

## Notes Not Covered in the Main README

The main README shows the project story and final architecture, but this document acts as the final proof record.

Important details:

- Final validation should be performed after every major architecture change.
- `curl -I` is useful for checking ALB behavior quickly.
- KubeView is helpful for visual documentation, but `kubectl` remains the source of truth.
- S3 backup verification must include both Kubernetes backup resources and the actual S3 bucket object.
- A browser screenshot is important because a `curl` test alone does not prove the WordPress UI or admin dashboard works.

---

## Troubleshooting Notes

### 1. ALB Returns Timeout

Check:

```bash
kubectl get svc wordpress-service -n wordpress
```

Confirm:

```text
NodePort = 30080
```

Then check AWS Target Group:

```text
Targets must be registered on port 30080.
```

---

### 2. ALB Returns Redirect Instead of 200

Check WordPress values:

```bash
kubectl -n pxc exec -i wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -uroot -p"$ROOT_PASSWORD" wordpress \
  -e "SELECT option_name, option_value FROM wp_options WHERE option_name IN ('siteurl','home');"
```

They should point to the ALB URL, not the old NodePort URL.

---

### 3. WordPress Admin Logs Out

Check that WordPress auth keys and salts are fixed across replicas.

The Deployment should include environment variables from:

```text
wordpress-auth-keys
```

This prevents different WordPress Pods from invalidating each other's cookies.

---

### 4. PXC Cluster Size Is Not 3

Check:

```bash
kubectl get pxc -n pxc
kubectl get pods -n pxc
kubectl get pvc -n pxc
```

Then check PXC logs and events.

Possible causes:

- New PXC node still joining.
- PVC not created.
- Node resources insufficient.
- Helm values did not apply correctly.

---

### 5. Backup Object Missing in S3

Check:

```bash
kubectl get perconaxtradbclusterbackup -n pxc
kubectl describe perconaxtradbclusterbackup <backup-name> -n pxc
kubectl get secret pxc-s3-backup-secret -n pxc
```

Also verify:

```text
bucket name
region
IAM permissions
Secret name
backup storageName
```

---

## References

Kubernetes references:

- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Kubernetes PodDisruptionBudget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)

Percona references:

- [Percona Operator for MySQL Documentation](https://docs.percona.com/percona-operator-for-mysql/pxc/)
- [Percona Operator for MySQL Architecture](https://docs.percona.com/percona-operator-for-mysql/pxc/architecture.html)
- [Percona XtraDB Cluster 8.4 Quickstart Overview](https://docs.percona.com/percona-xtradb-cluster/8.4/quickstart-overview.html)
- [Percona Operator Backups](https://docs.percona.com/percona-operator-for-mysql/pxc/backups.html)

AWS references:

- [AWS Application Load Balancer Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Target Groups for Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html)
- [Amazon EFS Documentation](https://docs.aws.amazon.com/efs/)
- [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/)
- [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/)
