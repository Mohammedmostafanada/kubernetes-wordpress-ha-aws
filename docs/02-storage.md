# 02 — Storage Preparation: EBS, EFS, StorageClasses, PVs, and PVCs

This phase prepares the persistent storage layer for the WordPress high availability project.

Before deploying MySQL, WordPress, or Percona XtraDB Cluster, the cluster needed a storage design that matched the behavior of each workload.

The project uses two different AWS storage services:

```text
Amazon EBS → database storage
Amazon EFS → shared WordPress content storage
```

This was an important design decision because WordPress and databases have very different storage requirements.

---

## Goal

The goal of this phase is to prepare Kubernetes storage resources for both the database layer and the web layer.

This includes:

- Creating a StorageClass for MySQL/PXC database volumes using Amazon EBS.
- Creating a StorageClass for WordPress shared content using Amazon EFS.
- Creating an EFS Access Point.
- Creating a static PersistentVolume for WordPress EFS storage.
- Creating a PersistentVolumeClaim for WordPress Pods.
- Validating that WordPress can mount shared storage.
- Preparing IAM permissions and CSI drivers for AWS storage integration.

---

## Why This Phase Matters

Kubernetes Pods are temporary by nature.

If a Pod is deleted or recreated, anything stored inside the container filesystem is lost.

That is not acceptable for:

- MySQL database files.
- Percona XtraDB Cluster data directories.
- WordPress uploaded media.
- WordPress themes and plugins stored under `wp-content`.

So the project needed persistent storage.

But not all storage is the same.

A database needs block storage that is mounted by one node at a time.

WordPress replicas need shared file storage that can be mounted by more than one Pod at the same time.

That is why the project uses both EBS and EFS.

---

## Storage Design

### Database Storage

Database workloads use Amazon EBS.

```text
MySQL StatefulSet
Percona XtraDB Cluster nodes
  ↓
Amazon EBS volumes
  ↓
ReadWriteOnce
```

EBS is a good fit for database data because it provides block storage and is commonly used with stateful workloads.

In this project, EBS was used for:

- The initial MySQL StatefulSet.
- Percona XtraDB Cluster PVCs.

---

### WordPress Shared Storage

WordPress uses Amazon EFS for shared content.

```text
WordPress Pods
  ↓
/var/www/html/wp-content
  ↓
Amazon EFS
  ↓
ReadWriteMany
```

This is required because the WordPress web tier runs multiple replicas.

If each WordPress Pod had its own local `wp-content`, uploads, themes, or plugins could become inconsistent between replicas.

EFS solves this because multiple WordPress Pods can mount the same shared filesystem.

---

## Why EFS Is Mounted Only on `wp-content`

The WordPress Deployment mounts EFS at:

```text
/var/www/html/wp-content
```

This is intentional.

The container image already provides the WordPress core files.  
The shared content that needs persistence is usually inside:

```text
wp-content/
  plugins/
  themes/
  uploads/
```

Mounting EFS on the entire `/var/www/html` directory could hide or override WordPress core files from the image.

So the safer design is:

```text
WordPress core files → container image
WordPress user content → EFS volume mounted on wp-content
```

---

## AWS CSI Drivers

To use AWS storage from Kubernetes, CSI drivers are required.

The project uses:

```text
EBS CSI Driver
EFS CSI Driver
```

### EBS CSI Driver

The EBS CSI Driver allows Kubernetes to provision and attach Amazon EBS volumes to nodes.

It is used by:

```text
mysql-ebs-gp3 StorageClass
MySQL PVC
PXC PVCs
```

### EFS CSI Driver

The EFS CSI Driver allows Kubernetes Pods to mount Amazon EFS filesystems.

It is used by:

```text
efs-sc StorageClass
wordpress-efs-pv
wordpress-efs-pvc
WordPress Pods
```

---

## IAM and Security Requirements

AWS storage integration requires AWS-side permissions and networking.

### IAM Requirements

The EC2 nodes or CSI drivers need permissions to interact with AWS storage APIs.

The project prepared IAM roles/policies for:

- EBS CSI usage.
- EFS CSI usage.
- S3 backup access later in the project.

### EFS Security Group

EFS requires NFS traffic.

The EFS security group must allow:

```text
TCP 2049
```

from the Kubernetes worker nodes.

Without this rule, the WordPress Pods may stay stuck in mount errors or fail to start.

---

## Manifests Used

### EBS StorageClass

Manifest:

```text
manifests/storage/ebs-storageclass.yaml
```

Purpose:

```text
Defines an encrypted gp3 EBS StorageClass for database workloads.
```

Example:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: mysql-ebs-gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  fsType: ext4
  encrypted: "true"
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

Important fields:

| Field | Meaning |
|---|---|
| `provisioner: ebs.csi.aws.com` | Uses the AWS EBS CSI driver |
| `type: gp3` | Creates gp3 EBS volumes |
| `encrypted: "true"` | Enables EBS encryption |
| `reclaimPolicy: Retain` | Keeps the volume even if the PVC is deleted |
| `WaitForFirstConsumer` | Delays volume binding until Pod scheduling is known |
| `allowVolumeExpansion: true` | Allows volume expansion later |

---

### EFS StorageClass

Manifest:

```text
manifests/storage/efs-storageclass.yaml
```

Purpose:

```text
Defines an EFS StorageClass for WordPress shared file storage.
```

Example:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-sc
provisioner: efs.csi.aws.com
reclaimPolicy: Retain
```

> Note: `StorageClass` is a cluster-scoped resource, so it should not require a namespace.

---

### WordPress EFS PersistentVolume

Manifest:

```text
manifests/storage/wordpress-pv.yaml
```

Purpose:

```text
Creates a static PersistentVolume backed by an existing EFS filesystem and EFS Access Point.
```

Example:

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

Important fields:

| Field | Meaning |
|---|---|
| `ReadWriteMany` | Allows multiple WordPress Pods to mount the same volume |
| `storageClassName: efs-sc` | Binds this PV to the EFS StorageClass |
| `mountOptions: tls` | Uses encrypted EFS mount traffic |
| `volumeHandle` | References the EFS filesystem and access point |
| `Retain` | Keeps the EFS data even if Kubernetes objects are deleted |

---

### WordPress EFS PersistentVolumeClaim

Manifest:

```text
manifests/storage/wordpress-pvc.yaml
```

Purpose:

```text
Allows WordPress Pods to request and mount the EFS PersistentVolume.
```

Example:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: wordpress-efs-pvc
  namespace: wordpress
  labels:
    app: wordpress
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: efs-sc
  volumeName: wordpress-efs-pv
  resources:
    requests:
      storage: 5Gi
```

This PVC is later mounted by the WordPress Deployment.

---

## Commands Used

### Apply the EBS StorageClass

```bash
kubectl apply -f manifests/storage/ebs-storageclass.yaml
```

Validate:

```bash
kubectl get storageclass
```

---

### Apply the EFS StorageClass

```bash
kubectl apply -f manifests/storage/efs-storageclass.yaml
```

Validate:

```bash
kubectl get storageclass
```

---

### Apply the WordPress EFS PV and PVC

```bash
kubectl apply -f manifests/storage/wordpress-pv.yaml
kubectl apply -f manifests/storage/wordpress-pvc.yaml
```

Validate:

```bash
kubectl get pv
kubectl get pvc -n wordpress
```

Expected result:

```text
wordpress-efs-pvc   Bound
```

---

## Verification

The storage phase was considered successful when:

- The EBS StorageClass existed.
- The EFS StorageClass existed.
- The EFS Access Point was created.
- The EFS security group allowed NFS traffic from the worker nodes.
- The WordPress EFS PersistentVolume existed.
- The WordPress EFS PersistentVolumeClaim was `Bound`.
- WordPress Pods were able to mount `/var/www/html/wp-content`.

---

## Screenshots

### EBS StorageClass

![MySQL EBS StorageClass](../screenshots/03-mysql-ebs-storageclass.png)

This screenshot validates the EBS StorageClass used by the MySQL and Percona database layer.

---

### EFS Security Group NFS Rule

![EFS Security Group NFS Rule](../screenshots/09-efs-security-group-nfs-rule.png)

This screenshot shows the AWS security group rule that allows NFS traffic on port `2049`.

---

### EFS Access Point

![EFS Access Point](../screenshots/10-efs-access-point-created.png)

This screenshot shows the EFS Access Point used by the WordPress EFS PersistentVolume.

---

### WordPress EFS PVC Bound

![WordPress EFS PVC Bound](../screenshots/11-wordpress-efs-pvc-bound.png)

This screenshot proves that the WordPress EFS PVC was successfully bound and ready to be mounted by WordPress Pods.

---

## Troubleshooting Notes

### 1. PersistentVolume YAML Structure Error

One issue appeared when the PV YAML had incorrect indentation.

The error was similar to:

```text
strict decoding error: unknown field "csi", unknown field "storageClassName"
```

The cause was that `storageClassName` and `csi` were placed at the wrong level in the YAML file.

Correct structure:

```yaml
spec:
  storageClassName: efs-sc
  csi:
    driver: efs.csi.aws.com
    volumeHandle: fs-xxxx::fsap-xxxx
```

They must be under `spec`, not under `metadata`, and not outside the `spec` block.

---

### 2. EFS Mount Problems

If WordPress Pods cannot mount EFS, check:

```bash
kubectl describe pod <wordpress-pod> -n wordpress
kubectl get pvc -n wordpress
kubectl get pv
```

Possible causes:

- EFS security group does not allow TCP 2049.
- Worker node security group is not allowed to reach EFS.
- EFS Access Point ID is wrong.
- EFS CSI Driver is not installed or not healthy.
- The PV `volumeHandle` is incorrect.

---

### 3. StorageClass Namespace Confusion

`StorageClass` and `PersistentVolume` are cluster-scoped resources.

They do not belong to a namespace.

This means the final manifests should avoid setting namespaces on:

```text
StorageClass
PersistentVolume
```

The PVC, however, is namespace-scoped and should be created in:

```text
wordpress
```

---

### 4. Why `Retain` Was Used

The `Retain` reclaim policy was used to avoid accidental data deletion.

This is useful in a lab where resources may be deleted and recreated while troubleshooting.

The trade-off is that old volumes may need to be cleaned manually.

---

## Notes Not Covered in the Main README

The main README mentions EBS and EFS at a high level, but this phase explains why both were needed.

Key details:

- EBS and EFS solve different problems.
- EBS is better for database block storage.
- EFS is better for shared WordPress content across replicas.
- WordPress should mount EFS on `wp-content`, not necessarily the whole WordPress directory.
- EFS requires AWS security group configuration, not just Kubernetes YAML.
- Static EFS PVs require correct EFS filesystem and access point IDs.

---

## References

- [Kubernetes Storage Concepts](https://kubernetes.io/docs/concepts/storage/)
- [Kubernetes StorageClasses](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [AWS EBS CSI Driver Documentation](https://github.com/kubernetes-sigs/aws-ebs-csi-driver)
- [AWS EFS CSI Driver Documentation](https://github.com/kubernetes-sigs/aws-efs-csi-driver)
- [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/)
- [Amazon EFS Documentation](https://docs.aws.amazon.com/efs/)
- [Amazon EFS Access Points](https://docs.aws.amazon.com/efs/latest/ug/efs-access-points.html)
- [Amazon EFS Security Groups](https://docs.aws.amazon.com/efs/latest/ug/network-access.html)
