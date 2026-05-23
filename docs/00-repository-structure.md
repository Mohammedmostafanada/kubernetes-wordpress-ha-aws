# Repository Structure

This document explains how the project repository is organized and how each part of the repository maps to the Kubernetes WordPress HA project.

The goal of this repository is not only to store YAML files, but also to document the full implementation journey: from a simple WordPress deployment to a highly available architecture using Kubernetes, AWS storage, Percona XtraDB Cluster, S3 backups, and an AWS Application Load Balancer.

---

## Repository Layout

```text
.
├── README.md
├── docs/
│   ├── 00-repository-structure.md
│   ├── 01-cluster-validation.md
│   ├── 02-storage.md
│   ├── 03-mysql-statefulset.md
│   ├── 04-wordpress-deployment.md
│   ├── 05-ha-probes-hpa-pdb.md
│   ├── 06-backup-restore.md
│   └── 07-troubleshooting.md
├── manifests/
│   ├── namespace.yaml
│   ├── mysql/
│   ├── storage/
│   ├── wordpress/
│   └── ops/
└── screenshots/
```

---

## Main README

The root `README.md` is the entry point of the project.

It provides:

- The project story.
- The final architecture diagram.
- The final traffic flow.
- The implementation phases.
- The final validation proof.
- Links to detailed documentation files.
- Production notes and lessons learned.

The README is designed to be readable for someone reviewing the project from GitHub or LinkedIn.

---

## docs/

The `docs/` directory contains the detailed documentation for each phase of the project.

Each document focuses on one area of the implementation and follows the same general structure:

```text
Goal
Concept
What was created
Commands or manifests used
Validation
Screenshots
Troubleshooting notes
```

### Documentation Files

| File | Purpose |
|---|---|
| `00-repository-structure.md` | Explains how the repository is organized. |
| `01-cluster-validation.md` | Validates the Kubernetes cluster, nodes, namespaces, pods, and services. |
| `02-storage.md` | Documents EBS, EFS, StorageClasses, PVCs, and storage decisions. |
| `03-mysql-statefulset.md` | Documents the initial MySQL StatefulSet baseline. |
| `04-wordpress-deployment.md` | Documents the initial WordPress deployment and NodePort access. |
| `05-ha-probes-hpa-pdb.md` | Documents WordPress HA features such as probes, HPA, PDB, affinity, and topology spread. |
| `06-backup-restore.md` | Documents backup concepts, S3 integration, and Percona native backups. |
| `07-troubleshooting.md` | Collects the main issues faced during the project and how they were solved. |

---

## manifests/

The `manifests/` directory contains Kubernetes YAML files used during the project.

The manifests are grouped by component to make the repository easier to understand and maintain.

### Root Manifests

```text
manifests/namespace.yaml
```

This file creates the main namespaces used by the project.

### MySQL Manifests

```text
manifests/mysql/
├── mysql-headless-service.yaml
├── mysql-secret.example.yaml
└── mysql-statefulset.yaml
```

These files define the initial MySQL database baseline.

This MySQL setup was used before migrating WordPress to Percona XtraDB Cluster.

| File | Purpose |
|---|---|
| `mysql-secret.example.yaml` | Example secret structure for MySQL credentials. Real secrets should not be committed. |
| `mysql-headless-service.yaml` | Provides stable internal DNS for the MySQL StatefulSet. |
| `mysql-statefulset.yaml` | Runs the initial MySQL database with persistent storage. |

### Storage Manifests

```text
manifests/storage/
├── ebs-storageclass.yaml
├── efs-storageclass.yaml
├── wordpress-pv.yaml
└── wordpress-pvc.yaml
```

These files define the storage layer.

| File | Purpose |
|---|---|
| `ebs-storageclass.yaml` | StorageClass for EBS-backed database volumes. |
| `efs-storageclass.yaml` | StorageClass for EFS shared storage. |
| `wordpress-pv.yaml` | PersistentVolume for WordPress shared content. |
| `wordpress-pvc.yaml` | PersistentVolumeClaim used by the WordPress Deployment. |

### WordPress Manifests

```text
manifests/wordpress/
├── wordpress-deployment.yaml
├── wordpress-secret.yaml
└── wordpress-service.yaml
```

These files define the WordPress application layer.

| File | Purpose |
|---|---|
| `wordpress-deployment.yaml` | Runs WordPress replicas and includes DB env vars, probes, storage mount, HA scheduling rules, and auth salts. |
| `wordpress-secret.yaml` | Stores WordPress-related secret values. |
| `wordpress-service.yaml` | Exposes WordPress using a NodePort service. |

### Operations Manifests

```text
manifests/ops/
├── mysql-backup-cronjob.yaml
├── mysql-pdb.yaml
├── wordpress-hpa.yaml
└── wordpress-pdb.yaml
```

These files contain operational resources.

| File | Purpose |
|---|---|
| `wordpress-hpa.yaml` | Horizontal Pod Autoscaler for WordPress. |
| `wordpress-pdb.yaml` | PodDisruptionBudget for WordPress. |
| `mysql-pdb.yaml` | PodDisruptionBudget used during the MySQL baseline phase. |
| `mysql-backup-cronjob.yaml` | Earlier backup approach for the baseline MySQL phase. The final PXC design uses native Percona backups instead. |

---

## screenshots/

The `screenshots/` directory contains proof screenshots captured during implementation and final validation.

Screenshots are important in this project because they show:

- Kubernetes resources actually running.
- WordPress working in the browser.
- Migration proof before and after switching databases.
- PXC cluster status.
- ALB target group health.
- S3 backup objects.
- KubeView resource visualization.

### Screenshot Naming Convention

The screenshots are numbered to match the project journey.

Examples:

```text
01-cluster-nodes.png
06-mysql-statefulset-running.png
13-wordpress-service-nodeport.png
24-pxc-cluster-running.png
31-mysql-dump-created.png
34-wordpress-post-after-pxc-migration.png
final-04-pxc-cluster-size-3.png
final-10-alb-target-group-healthy.png
```

The `final-*` screenshots are used as the final validation proof.

---

## Final Validation Screenshots

The most important final screenshots are:

| Screenshot | What it proves |
|---|---|
| `final-01-cluster-overview.png` | Cluster-wide pods and services are running. |
| `final-02-wordpress-namespace.png` | WordPress namespace contains pods, service, PVC, HPA, and PDB. |
| `final-03-pxc-namespace.png` | PXC namespace contains the operator, HAProxy, PXC nodes, PVCs, and backups. |
| `final-04-pxc-cluster-size-3.png` | PXC cluster reports `wsrep_cluster_size = 3`. |
| `final-05-alb-wordpress-200-ok.png` | ALB returns HTTP 200 OK. |
| `final-06-wordpress-home-via-alb.png` | WordPress home page works through ALB. |
| `final-07-wordpress-admin-dashboard.png` | WordPress admin dashboard is accessible. |
| `final-08-kubeview-wordpress-namespace.png` | KubeView shows WordPress resources visually. |
| `final-09-kubeview-pxc-namespace.png` | KubeView shows PXC resources visually. |
| `final-10-alb-target-group-healthy.png` | ALB target group is healthy on NodePort 30080. |
| `final-11-s3-backup-object.png` | Backup objects exist in the S3 bucket. |

---

## Secrets and Sensitive Data

Real secrets should not be committed to Git.

For this reason, secret manifests should either:

- Use `.example.yaml` files, or
- Contain placeholder values only.

Examples of sensitive data:

```text
MySQL passwords
WordPress auth salts
AWS access keys
S3 credentials
Root database passwords
```

A safe pattern is:

```text
mysql-secret.example.yaml
wordpress-secret.example.yaml
pxc-s3-secret.example.yaml
```

Then create the real secrets manually in the cluster or through a secure secrets management tool.

---

## How to Read This Repository

Recommended reading order:

1. Start with the root `README.md`.
2. Review the final architecture diagram.
3. Read the docs in numerical order.
4. Check the related manifests for each phase.
5. Review the screenshots for validation.
6. Read the troubleshooting document to understand the real issues and fixes.

Suggested order:

```text
README.md
docs/00-repository-structure.md
docs/01-cluster-validation.md
docs/02-storage.md
docs/03-mysql-statefulset.md
docs/04-wordpress-deployment.md
docs/05-ha-probes-hpa-pdb.md
docs/06-backup-restore.md
docs/07-troubleshooting.md
```

---

## Notes

This repository represents an educational lab.

Some parts were intentionally implemented manually to understand the underlying Kubernetes and AWS concepts.

Examples:

- The AWS ALB was configured manually instead of using AWS Load Balancer Controller.
- The database was moved to Percona XtraDB Cluster instead of using Amazon RDS.
- HAProxy was kept as one replica in the lab, while production should use two or more replicas.

These decisions are explained in the main README and the relevant documentation sections.
