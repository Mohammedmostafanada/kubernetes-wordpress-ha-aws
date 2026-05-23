# Kubernetes WordPress High Availability Project on AWS

This repository documents a full hands-on Kubernetes project where a basic WordPress deployment was gradually evolved into a highly available, scalable, and operator-managed architecture on AWS.

The project started with a simple WordPress application connected to a single MySQL StatefulSet, then evolved into a multi-replica WordPress web tier, a Percona XtraDB Cluster database layer, native S3 backups, and external access through an AWS Application Load Balancer.

The goal of this project was not only to deploy WordPress, but to understand how real Kubernetes production concepts fit together:

```text
storage
networking
secrets
probes
autoscaling
disruption protection
database migration
operators
backup
external load balancing
final validation
troubleshooting
```

---

## Final Architecture

![Final Architecture](screenshots/00-final-architecture.png)

> Final architecture of the self-managed Kubernetes cluster running on AWS EC2 using kubeadm.  
> This lab uses a manually configured AWS Application Load Balancer that forwards traffic to the WordPress NodePort service on the EC2 worker nodes.  
> WordPress runs with multiple replicas, shared EFS storage for `wp-content`, and a Percona XtraDB Cluster backend with native backups to Amazon S3.

---

## Architecture Notes

This project was implemented as a self-managed Kubernetes cluster using `kubeadm` on AWS EC2 instances, not Amazon EKS.

The external traffic path is:

```text
Users
  → AWS Application Load Balancer
  → Target Group on EC2 instances port 30080
  → wordpress-service NodePort
  → WordPress Pods
```

The database traffic path is:

```text
WordPress Pods
  → pxc-haproxy Service
  → Percona XtraDB Cluster
  → EBS-backed persistent volumes
```

The backup path is:

```text
Percona Backup Custom Resource
  → Percona Operator
  → Amazon S3 Bucket
```

### Important Design Decisions

- The lab uses **manual AWS ALB exposure**, not Kubernetes Ingress or AWS Load Balancer Controller.
- The ALB listens on **HTTP port 80**. HTTPS can be added later using ACM in a production setup.
- The ALB Target Group sends traffic to the Kubernetes NodePort service on **port 30080**.
- WordPress runs as a Kubernetes Deployment using the `wordpress:6.6-apache` image.
- WordPress shared content is stored on **Amazon EFS** using RWX storage.
- Percona XtraDB Cluster uses **Amazon EBS** volumes, one persistent volume per PXC node.
- PXC was scaled to **3 database nodes** for database-level high availability.
- HAProxy was kept as **1 replica in this lab** to reduce resource usage and complexity.
- In production, HAProxy should be scaled to **2 or more replicas**.
- The control-plane node is isolated from application workloads using node affinity.
- The web tier uses replicas, probes, PDB, HPA, anti-affinity, and topology spread constraints.

---

## Project Goals

The project was designed to answer a practical question:

> How can a simple WordPress application be moved step by step toward a highly available Kubernetes architecture?

The final result includes:

- WordPress running as a Kubernetes Deployment with multiple replicas.
- Shared WordPress content stored on Amazon EFS.
- A baseline MySQL StatefulSet used at the beginning of the project.
- Database migration from the old MySQL StatefulSet to Percona XtraDB Cluster.
- Percona Operator managing the database lifecycle.
- Percona XtraDB Cluster scaled from one node to three nodes.
- Percona native backups stored in Amazon S3.
- AWS Application Load Balancer exposing the application externally.
- Health checks, readiness checks, liveness checks, and troubleshooting lessons documented.

---

## Technologies Used

| Layer | Technology |
|---|---|
| Cloud Provider | AWS |
| Kubernetes Cluster | kubeadm on EC2 |
| Application | WordPress |
| Web Runtime | `wordpress:6.6-apache` |
| Initial Database | MySQL StatefulSet |
| Final Database | Percona XtraDB Cluster |
| Database Operator | Percona Operator for MySQL |
| External Access | AWS Application Load Balancer |
| Shared Web Storage | Amazon EFS |
| Database Storage | Amazon EBS |
| Backup Storage | Amazon S3 |
| Autoscaling | Kubernetes HPA |
| Metrics | metrics-server |
| Visualization | KubeView, k9s |
| Package Management | Helm |
| Secrets | Kubernetes Secrets |

---

## Repository Structure

```text
.
├── README.md
├── MANIFESTS_REVIEW.md
├── docs/
│   ├── 00-repository-structure.md
│   ├── 01-cluster-validation.md
│   ├── 02-storage.md
│   ├── 03-mysql-statefulset.md
│   ├── 04-wordpress-deployment.md
│   ├── 05-ha-probes-hpa-pdb.md
│   ├── 06-percona-operator.md
│   ├── 07-database-migration.md
│   ├── 08-backup-restore.md
│   ├── 09-database-scaling.md
│   ├── 10-alb-exposure.md
│   ├── 11-final-validation.md
│   └── 12-troubleshooting.md
├── manifests/
│   ├── namespace/
│   ├── mysql/
│   ├── storage/
│   ├── wordpress/
│   ├── ops/
│   └── percona/
├── migration/
│   └── README.md
└── screenshots/
```

---

## Documentation Roadmap

The project is documented as a story.  
Each phase builds on the previous one.

| Phase | Document | Description |
|---:|---|---|
| 00 | [Repository Structure](docs/00-repository-structure.md) | Explains how the repository is organized |
| 01 | [Cluster Validation](docs/01-cluster-validation.md) | Validates the kubeadm cluster on EC2 |
| 02 | [Storage Preparation](docs/02-storage.md) | Explains EBS, EFS, CSI drivers, PVs, and PVCs |
| 03 | [MySQL StatefulSet](docs/03-mysql-statefulset.md) | Builds the first baseline MySQL database |
| 04 | [WordPress Deployment](docs/04-wordpress-deployment.md) | Deploys baseline WordPress connected to MySQL |
| 05 | [WordPress HA, Probes, HPA, PDB](docs/05-ha-probes-hpa-pdb.md) | Adds web-tier availability and scaling features |
| 06 | [Percona Operator](docs/06-percona-operator.md) | Installs Percona Operator and bootstraps PXC |
| 07 | [Database Migration](docs/07-database-migration.md) | Migrates WordPress data from MySQL to PXC |
| 08 | [Backup and Restore](docs/08-backup-restore.md) | Configures Percona native backups to S3 |
| 09 | [Database Scaling](docs/09-database-scaling.md) | Scales PXC from 1 node to 3 nodes |
| 10 | [ALB Exposure](docs/10-alb-exposure.md) | Exposes WordPress using a manual AWS ALB |
| 11 | [Final Validation](docs/11-final-validation.md) | Proves the final architecture works end to end |
| 12 | [Troubleshooting](docs/12-troubleshooting.md) | Collects the major problems and fixes |
| 13 | [Lessons Learned](docs/13-lessons-learned.md) | Summarizes the key engineering lessons from the project |

---

## Implementation Journey

### Phase 1 — Cluster, Storage, and Secrets Preparation

The project started by preparing the Kubernetes and AWS foundation.

At this stage, the focus was not high availability yet.  
The goal was to make sure the cluster could run stateful workloads and mount persistent storage correctly.

The following components were prepared:

- Kubernetes namespaces.
- StorageClasses for EBS and EFS.
- Amazon EBS CSI Driver.
- Amazon EFS CSI Driver.
- EFS Access Point.
- Kubernetes Secrets for MySQL credentials.
- Kubernetes Secrets for AWS/S3 access.
- IAM roles and policies for AWS storage access.
- Security Group rules for EFS NFS traffic.

Storage design:

```text
MySQL / PXC database data → EBS RWO block storage
WordPress wp-content      → EFS RWX shared file storage
```

Documentation:

- [Cluster Validation](docs/01-cluster-validation.md)
- [Storage Preparation](docs/02-storage.md)

Screenshots:

- `01-cluster-nodes.png`
- `02-namespace-created.png`
- `03-mysql-ebs-storageclass.png`
- `09-efs-security-group-nfs-rule.png`
- `10-efs-access-point-created.png`
- `11-wordpress-efs-pvc-bound.png`

---

### Phase 2 — Baseline MySQL StatefulSet

The first database layer was a simple MySQL StatefulSet.

This was the baseline database before introducing Percona XtraDB Cluster.

The MySQL deployment included:

- MySQL StatefulSet.
- EBS-backed PersistentVolumeClaim.
- Headless Service for stable DNS.
- Kubernetes Secret for database name, user, and password.
- Functional database test.

The MySQL Headless Service provided stable internal access for WordPress:

```text
mysql-headless.wordpress.svc.cluster.local
```

Documentation:

- [MySQL StatefulSet](docs/03-mysql-statefulset.md)

Manifests:

- `manifests/mysql/mysql-secret.example.yaml`
- `manifests/mysql/mysql-headless-service.yaml`
- `manifests/mysql/mysql-statefulset.yaml`

Screenshots:

- `04-mysql-secret-created.png`
- `05-mysql-headless-service.png`
- `06-mysql-statefulset-running.png`
- `07-mysql-health-probes.png`
- `08-mysql-functional-test.png`

---

### Phase 3 — Baseline WordPress Deployment

After the database was ready, WordPress was deployed as a basic Kubernetes Deployment.

At this stage, WordPress was not highly available yet.  
The goal was to get the application running and connected to the initial MySQL database.

The WordPress deployment included:

- WordPress Deployment.
- Environment variables for database connection.
- EFS mount for `/var/www/html/wp-content`.
- NodePort Service for external testing.
- Connection to the MySQL Headless Service.

Initial traffic flow:

```text
Browser
  ↓
NodePort Service
  ↓
WordPress Pod
  ↓
mysql-headless Service
  ↓
MySQL StatefulSet
```

Documentation:

- [WordPress Deployment](docs/04-wordpress-deployment.md)

Manifests:

- `manifests/wordpress/wordpress-deployment-baseline.yaml`
- `manifests/wordpress/wordpress-service.yaml`
- `manifests/storage/wordpress-pv.yaml`
- `manifests/storage/wordpress-pvc.yaml`

Screenshots:

- `12-wordpress-deployment-running.png`
- `13-wordpress-service-nodeport.png`
- `14-wordpress-browser-install-page.png`

---

### Phase 4 — WordPress Web Tier High Availability

Once the baseline application worked, the next step was improving the WordPress web tier.

The WordPress web layer was improved using:

- Multiple WordPress replicas.
- PodDisruptionBudget.
- Startup, readiness, and liveness probes.
- Pod anti-affinity.
- Topology spread constraints.
- Node affinity to avoid scheduling application workloads on the control-plane node.
- Resource requests.
- metrics-server.
- Horizontal Pod Autoscaler.

This phase focused only on the web tier.

The idea was:

```text
If one WordPress Pod fails,
another replica should continue serving traffic.

If load increases,
HPA can scale the number of WordPress Pods.

If nodes are drained,
PDB helps keep at least one Pod available.
```

Documentation:

- [WordPress HA, Probes, HPA, and PDB](docs/05-ha-probes-hpa-pdb.md)

Manifests:

- `manifests/wordpress/wordpress-deployment.yaml`
- `manifests/ops/wordpress-pdb.yaml`
- `manifests/ops/wordpress-hpa.yaml`

Screenshots:

- `15-wordpress-pdb.png`
- `17-wordpress-hpa.png`
- `19-load-test-start.png`
- `20-load-test-end.png`

---

### Phase 5 — The Database High Availability Challenge

At this point, the web tier had better availability, but the database was still a single MySQL StatefulSet.

For a real production system, Amazon RDS would normally be a simpler managed choice.

However, this project intentionally used a Kubernetes-native database approach for learning purposes.

The goal was to understand:

- Kubernetes Operators.
- Stateful database clusters.
- Database migration.
- Native backup and restore.
- Cluster scaling.
- Database high availability inside Kubernetes.

For that reason, Percona XtraDB Cluster was introduced.

---

### Phase 6 — Percona Operator and PXC Bootstrap

Percona Operator was installed using Helm in a dedicated namespace.

The operator created and managed the Percona XtraDB Cluster resources, including:

- Custom Resource Definitions.
- PXC StatefulSet.
- PXC Services.
- HAProxy Service.
- Database credentials.
- Backup custom resources.

The cluster was initially started with a single PXC node to make the migration easier and safer.

Initial PXC state:

```text
PXC nodes: 1
HAProxy: 1
ProxySQL: disabled
```

Documentation:

- [Percona Operator](docs/06-percona-operator.md)

Manifests:

- `manifests/percona/pxc-values-minimal.yaml`

Screenshots:

- `21-percona-precheck.png`
- `22-percona-operator-installed.png`
- `23-pxc-cluster-created.png`
- `24-pxc-cluster-running.png`
- `25-pxc-services-and-pvc.png`
- `26-pxc-connection-test.png`

---

### Phase 7 — Database Migration from MySQL to Percona PXC

Before migration, test content was created inside WordPress:

- A project page.
- A migration test post.
- WordPress settings and users.

This content was used as proof that the database migration worked.

Migration flow:

```text
Old MySQL StatefulSet
  ↓
mysqldump
  ↓
SQL dump file
  ↓
Import into Percona XtraDB Cluster
  ↓
Switch WordPress DB host to PXC HAProxy Service
```

The database host changed from:

```text
mysql-headless
```

to:

```text
wordpress-pxc-pxc-db-haproxy.pxc.svc.cluster.local
```

Migration proof:

- The old WordPress pages still existed.
- The old migration test post still existed.
- WordPress worked even after isolating the old MySQL database.

Documentation:

- [Database Migration](docs/07-database-migration.md)

Screenshots:

- `27-wordpress-project-page-before-migration.png`
- `28-wordpress-migration-post-before-migration.png`
- `29-wordpress-settings-before-migration.png`
- `30-old-mysql-data-before-migration.png`
- `31-mysql-dump-created.png`
- `32-pxc-data-after-import.png`
- `33-wordpress-connected-to-pxc.png`
- `34-wordpress-post-after-pxc-migration.png`
- `35-wordpress-db-host-pxc.png`
- `36-pxc-wordpress-data-verification.png`
- `38-old-mysql-isolated.png`
- `39-wordpress-working-after-old-mysql-isolation.png`

---

### Phase 8 — WordPress Session Fix with Auth Keys and Salts

After running multiple WordPress replicas, an important issue appeared.

The WordPress admin session kept logging out.

The reason was that multiple WordPress Pods were serving requests, but the authentication keys and salts were not fixed consistently across replicas.

The fix was to create a Kubernetes Secret containing WordPress auth keys and salts, then inject them into the WordPress Deployment as environment variables.

Examples:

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

This made login cookies valid across all WordPress replicas.

Another important fix was:

```yaml
enableServiceLinks: false
```

This prevents Kubernetes from injecting unwanted Service environment variables into the WordPress container.

This issue is documented in:

- [WordPress HA, Probes, HPA, and PDB](docs/05-ha-probes-hpa-pdb.md)
- [Troubleshooting](docs/12-troubleshooting.md)

---

### Phase 9 — Percona Native Backup to Amazon S3

After the migration worked, backup was configured using Percona native backup features.

No custom Kubernetes CronJob was needed for the final PXC backup design.

The backup setup included:

- Amazon S3 bucket.
- Restricted AWS IAM user/policy for backup access.
- Kubernetes Secret for S3 credentials.
- Percona backup storage configuration.
- Manual backup.
- Scheduled backup.
- Verification from S3 bucket objects.

Backup flow:

```text
Percona Backup CR
  ↓
Percona Operator
  ↓
Percona XtraBackup
  ↓
Amazon S3 Bucket
```

Documentation:

- [Backup and Restore](docs/08-backup-restore.md)

Manifests:

- `manifests/percona/pxc-s3-backup-secret.example.yaml`
- `manifests/percona/pxc-manual-backup.yaml`
- `manifests/percona/pxc-scheduled-backup-values.yaml`

Screenshots:

- `40-pxc-s3-secret-created.png`
- `41-pxc-manual-backup-created.png`
- `42-pxc-manual-backup-created-in-s3.png`
- `48-pxc-scheduled-backup-config.png`
- `50-s3-backup.png`
- `final-11-s3-backup-object.png`

---

### Phase 10 — Scaling the Database Cluster

After the single-node migration was complete, the PXC database was scaled from one node to three nodes.

Final database state:

```text
PXC nodes: 3
wsrep_cluster_size: 3
wsrep_cluster_status: Primary
wsrep_ready: ON
```

This means the database became a real Percona XtraDB Cluster with three synchronized nodes.

The HAProxy layer was kept as one replica in this lab to reduce complexity and resource usage.

Production note:

```text
For production, HAProxy should be scaled to two or more replicas.
In this lab, HAProxy was kept as one replica while PXC itself was scaled to three nodes.
```

ProxySQL was not used in this project because WordPress uses a single database endpoint.

Documentation:

- [Database Scaling](docs/09-database-scaling.md)

Manifests:

- `manifests/percona/pxc-scale-db-only-values.yaml`
- `manifests/percona/pxc-scale-ha-values.yaml`

Screenshots:

- `final-03-pxc-namespace.png`
- `final-04-pxc-cluster-size-3.png`
- `final-09-kubeview-pxc-namespace.png`

---

### Phase 11 — AWS ALB Exposure

After the application and database layers were validated, WordPress was exposed through an AWS Application Load Balancer.

In this kubeadm-on-EC2 lab, the ALB was configured manually.

ALB traffic flow:

```text
Users
  ↓
AWS ALB
  ↓
Target Group
  ↓
EC2 instances on NodePort 30080
  ↓
wordpress-service
  ↓
WordPress Pods
```

The Target Group health check was configured to use a static WordPress file:

```text
/wp-includes/images/blank.gif
```

This avoided WordPress redirects on `/`.

A key troubleshooting lesson was that the Target Group targets must be registered on port `30080`, not port `80`.

Documentation:

- [ALB Exposure](docs/10-alb-exposure.md)

Screenshots:

- `51-alb-target-group-nodeport.png`
- `52-alb-created-listener.png`
- `final-05-alb-wordpress-200-ok.png`
- `final-06-wordpress-home-via-alb.png`
- `final-07-wordpress-admin-dashboard.png`
- `final-10-alb-target-group-healthy.png`

---

## Final Validation

The final system was validated using Kubernetes commands, database checks, ALB checks, browser tests, and KubeView.

Documentation:

- [Final Validation](docs/11-final-validation.md)

### Cluster Overview

![Cluster Overview](screenshots/final-01-cluster-overview.png)

### WordPress Namespace

![WordPress Namespace](screenshots/final-02-wordpress-namespace.png)

### PXC Namespace

![PXC Namespace](screenshots/final-03-pxc-namespace.png)

### PXC Cluster Size

![PXC Cluster Size](screenshots/final-04-pxc-cluster-size-3.png)

The PXC cluster reported:

```text
wsrep_cluster_size    3
wsrep_cluster_status  Primary
wsrep_ready           ON
```

### ALB Response

![ALB Response](screenshots/final-05-alb-wordpress-200-ok.png)

### WordPress Home Page

![WordPress Home](screenshots/final-06-wordpress-home-via-alb.png)

### WordPress Admin Dashboard

![WordPress Admin](screenshots/final-07-wordpress-admin-dashboard.png)

### KubeView WordPress Namespace

![KubeView WordPress](screenshots/final-08-kubeview-wordpress-namespace.png)

### KubeView PXC Namespace

![KubeView PXC](screenshots/final-09-kubeview-pxc-namespace.png)

### ALB Target Group Healthy

![ALB Target Group Healthy](screenshots/final-10-alb-target-group-healthy.png)

### S3 Backup Objects

![S3 Backup Objects](screenshots/final-11-s3-backup-object.png)

---

## Troubleshooting Highlights

This project included several real troubleshooting scenarios.

Some of the most important ones were:

- Incorrect PersistentVolume YAML structure.
- WordPress probes failing because `/` caused redirects.
- Using a static file for health checks.
- `enableServiceLinks: false` to avoid unwanted environment variable injection.
- HPA needing metrics-server.
- `mysqldump` requiring special flags because of privileges and PXC strict mode.
- Kubernetes backup CR names needing lowercase RFC1123 format.
- WordPress admin session logout due to inconsistent auth keys/salts.
- ALB Target Group registered on port 80 instead of NodePort 30080.
- WordPress `siteurl` and `home` redirecting to the old NodePort URL.
- HAProxy second replica readiness issue, then choosing one HAProxy replica for the lab.

More details:

- [Troubleshooting and Lessons Learned](docs/12-troubleshooting.md)

---

## Final Architecture Summary

Final state:

```text
WordPress replicas: 2
WordPress storage: Amazon EFS
External access: AWS ALB
Service type: NodePort
NodePort: 30080
Database: Percona XtraDB Cluster
PXC nodes: 3
HAProxy replicas: 1 in lab
Backup: Percona native backup to S3
Autoscaling: HPA
Availability controls: PDB, probes, anti-affinity, topology spread
```

---

## Production Notes

This project was built as an educational lab.

For a production environment, the following improvements are recommended:

- Use managed Amazon RDS or Aurora if the goal is operational simplicity.
- Use AWS Load Balancer Controller instead of manually creating the ALB.
- Run at least three worker nodes across multiple Availability Zones.
- Scale HAProxy to two or more replicas.
- Use HTTPS with ACM certificates.
- Use external secrets management such as AWS Secrets Manager or External Secrets Operator.
- Add centralized logging and monitoring.
- Add backup restore testing as a required validation step.
- Use GitOps or Terraform for repeatable infrastructure provisioning.

---

## Key Lessons Learned

For the full reflection, see: [Detailed Lessons Learned](docs/13-lessons-learned.md).

The biggest lesson from this project is that high availability is not one feature.

It is a combination of many layers:

```text
Application replicas
Storage design
Service routing
Database replication
Health checks
Autoscaling
Disruption control
Backup strategy
Network exposure
Troubleshooting discipline
```

The project started as a simple WordPress deployment, but step by step it became a complete Kubernetes high availability case study.

---

## References

Main references used throughout the project:

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubernetes WordPress and MySQL with Persistent Volumes](https://kubernetes.io/docs/tutorials/stateful-application/mysql-wordpress-persistent-volume/)
- [Kubernetes PodDisruptionBudget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)
- [Assign Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Percona Operator for MySQL Documentation](https://docs.percona.com/percona-operator-for-mysql/pxc/)
- [Percona Operator Architecture](https://docs.percona.com/percona-operator-for-mysql/pxc/architecture.html)
- [Percona XtraDB Cluster 8.4 Quickstart Overview](https://docs.percona.com/percona-xtradb-cluster/8.4/quickstart-overview.html)
- [Percona Helm Charts](https://github.com/percona/percona-helm-charts)
- [AWS Application Load Balancer Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/)
- [Amazon EFS Documentation](https://docs.aws.amazon.com/efs/)
- [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/)
- [Docker Official WordPress Image](https://hub.docker.com/_/wordpress)
