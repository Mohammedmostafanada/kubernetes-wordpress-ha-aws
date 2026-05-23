# 08 — Percona Native Backup to Amazon S3

This phase adds database backup to the Percona XtraDB Cluster.

After the WordPress database was migrated from the old MySQL StatefulSet into PXC, the next important step was protecting the new database with backups.

Instead of writing a custom Kubernetes CronJob with `mysqldump`, this project uses the native backup mechanism provided by Percona Operator.

---

## Goal

The goal of this phase is to configure database backups for the PXC cluster using:

- Amazon S3 as the backup storage.
- A restricted AWS IAM user/policy for the backup bucket.
- A Kubernetes Secret containing S3 credentials.
- Percona Operator backup storage configuration.
- A manual Percona backup.
- A scheduled Percona backup.
- Verification that backup objects were created in S3.

---

## Why This Phase Matters

A database migration is not complete without a backup strategy.

At this point in the project:

```text
WordPress was running.
The old MySQL database was migrated.
WordPress was connected to PXC.
The imported data was verified.
```

The next question was:

```text
If the database fails, how can the data be recovered?
```

That is why backup was configured before final scaling and final validation.

---

## Why Native Percona Backup Instead of a CronJob?

At the beginning of the project, a custom backup CronJob was considered for the old MySQL StatefulSet.

However, after moving to Percona XtraDB Cluster, the better design was to use the Operator's native backup resources.

A custom CronJob would require manually handling:

- dump command logic.
- database credentials.
- S3 upload logic.
- error handling.
- retention.
- restore process.
- logging and troubleshooting.

Percona Operator already understands the PXC cluster and provides custom resources for backup and restore.

So the final design uses:

```text
PerconaXtraDBClusterBackup
Percona backup storage configuration
Percona scheduled backup configuration
```

This keeps backup closer to the database lifecycle.

---

## Backup Architecture

The backup flow is:

```text
PerconaXtraDBClusterBackup CR
  ↓
Percona Operator
  ↓
Percona XtraBackup
  ↓
Amazon S3 bucket
```

The PXC cluster defines an S3 storage target.

Manual and scheduled backups reference that storage target by name.

---

## AWS S3 Design

The backup bucket was created specifically for PXC backups.

The project used a restricted AWS identity with permissions limited to the backup bucket.

The goal was:

```text
Allow backup access only to the intended S3 bucket.
Avoid using broad AWS permissions.
Store credentials in a Kubernetes Secret.
Reference the Secret from the PXC backup configuration.
```

---

## Kubernetes Secret for S3 Credentials

The S3 credentials were stored in the `pxc` namespace.

Example manifest:

```text
manifests/percona/pxc-s3-backup-secret.example.yaml
```

Example structure:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: pxc-s3-backup-secret
  namespace: pxc
type: Opaque
stringData:
  AWS_ACCESS_KEY_ID: "<replace-me>"
  AWS_SECRET_ACCESS_KEY: "<replace-me>"
```

> Real AWS credentials must never be committed to GitHub.

Apply the real Secret locally:

```bash
kubectl apply -f manifests/percona/pxc-s3-backup-secret.example.yaml
```

Verify:

```bash
kubectl get secret pxc-s3-backup-secret -n pxc
```

---

## PXC Backup Storage Configuration

The PXC values file defines the backup storage target.

Manifest:

```text
manifests/percona/pxc-values-minimal.yaml
```

Backup section:

```yaml
backup:
  enabled: true
  storages:
    s3-us-east-2:
      type: s3
      s3:
        bucket: <replace-with-your-s3-bucket>
        region: us-east-2
        credentialsSecret: pxc-s3-backup-secret
```

Important fields:

| Field | Meaning |
|---|---|
| `backup.enabled` | Enables backup support |
| `storages.s3-us-east-2` | Logical name of the backup storage |
| `type: s3` | Uses Amazon S3 as the storage backend |
| `bucket` | Target S3 bucket |
| `region` | AWS region |
| `credentialsSecret` | Kubernetes Secret containing AWS credentials |

---

## Manual Backup

The manual backup was created using a Percona custom resource.

Manifest:

```text
manifests/percona/pxc-manual-backup.yaml
```

Example:

```yaml
apiVersion: pxc.percona.com/v1
kind: PerconaXtraDBClusterBackup
metadata:
  name: wordpress-pxc-manual
  namespace: pxc
spec:
  pxcCluster: wordpress-pxc-pxc-db
  storageName: s3-us-east-2
```

The important values are:

```text
pxcCluster: wordpress-pxc-pxc-db
storageName: s3-us-east-2
```

`pxcCluster` tells the Operator which cluster to back up.  
`storageName` tells it which backup storage target to use.

---

## Creating the Manual Backup

Apply the backup custom resource:

```bash
kubectl apply -f manifests/percona/pxc-manual-backup.yaml
```

Watch backup resources:

```bash
kubectl get perconaxtradbclusterbackup -n pxc
```

Describe the backup:

```bash
kubectl describe perconaxtradbclusterbackup wordpress-pxc-manual -n pxc
```

Watch backup Pods or Jobs:

```bash
kubectl get pods -n pxc | grep backup
kubectl get jobs -n pxc
```

If a backup Pod exists, check logs:

```bash
kubectl logs -n pxc <backup-pod-name>
```

---

## Important Naming Rule

Kubernetes resource names must follow lowercase RFC 1123 rules.

A failed example was:

```text
TestBackup_22-05-26
```

This failed because it used:

```text
uppercase letters
underscore
```

Correct examples:

```text
wordpress-pxc-manual
wordpress-pxc-manual-220526
daily-s3-backup
```

This was an important troubleshooting lesson.

---

## Scheduled Backup

After the manual backup succeeded, scheduled backup was configured.

Manifest:

```text
manifests/percona/pxc-scheduled-backup-values.yaml
```

Example:

```yaml
backup:
  storages:
    s3-us-east-2:
      type: s3
      s3:
        bucket: <replace-with-your-s3-bucket>
        region: us-east-2
        credentialsSecret: pxc-s3-backup-secret

  schedule:
    - name: daily-s3-backup
      schedule: "33 13 * * *"
      keep: 5
      storageName: s3-us-east-2
```

Important fields:

| Field | Meaning |
|---|---|
| `name` | Name of the scheduled backup |
| `schedule` | Cron expression |
| `keep` | Number of backups to keep |
| `storageName` | Backup storage target defined in `backup.storages` |

---

## Applying Scheduled Backup

The scheduled backup values were applied through Helm.

```bash
helm upgrade wordpress-pxc percona/pxc-db \
  -n pxc \
  -f manifests/percona/pxc-values-minimal.yaml \
  -f manifests/percona/pxc-scheduled-backup-values.yaml
```

Verify the schedule in the PXC custom resource:

```bash
kubectl get pxc wordpress-pxc-pxc-db -n pxc -o yaml | grep -A 25 "schedule:"
```

---

## Backup Verification

Backups were verified in two places.

### Kubernetes Verification

```bash
kubectl get perconaxtradbclusterbackup -n pxc
kubectl get pods -n pxc
kubectl get jobs -n pxc
```

A completed backup should show a successful state or a completed backup Pod/Job.

---

### S3 Verification

The S3 bucket was checked from the AWS Console.

The backup object appeared inside the configured S3 bucket.

This proved that:

```text
The Percona backup CR worked.
The Operator could read S3 credentials.
The backup process reached S3.
The bucket policy allowed the required access.
```

---

## Screenshots

### PXC S3 Secret Created

![PXC S3 Secret Created](../screenshots/40-pxc-s3-secret-created.png)

This screenshot shows the Kubernetes Secret used by Percona backup storage.

---

### Manual Backup Created

![PXC Manual Backup Created](../screenshots/41-pxc-manual-backup-created.png)

This screenshot shows the manual `PerconaXtraDBClusterBackup` resource.

---

### Manual Backup Object in S3

![PXC Manual Backup Object in S3](../screenshots/42-pxc-manual-backup-created-in-s3.png)

This screenshot confirms that the manual backup reached Amazon S3.

---

### Scheduled Backup Configuration

![PXC Scheduled Backup Config](../screenshots/48-pxc-scheduled-backup-config.png)

This screenshot shows the scheduled backup configuration inside the PXC custom resource.

---

### S3 Backup View

![S3 Backup](../screenshots/50-s3-backup.png)

This screenshot shows backup objects in the S3 bucket.

---

### Final S3 Backup Object

![Final S3 Backup Object](../screenshots/final-11-s3-backup-object.png)

This final validation screenshot proves that S3 backups existed at the end of the project.

---

## Restore Plan

A full restore test was not the main focus of this phase, but the restore plan is important.

A restore should generally be tested in a separate environment or separate cluster to avoid overwriting the working database.

The restore flow would be:

```text
Existing S3 backup
  ↓
PerconaXtraDBClusterRestore CR
  ↓
Percona Operator
  ↓
Restored PXC cluster or restored target
```

Recommended restore validation steps:

```text
1. Create a separate restore target.
2. Reference the backup stored in S3.
3. Run the restore custom resource.
4. Verify WordPress tables.
5. Verify wp_options, wp_users, and wp_posts.
6. Connect a test WordPress instance if needed.
```

The project documents backup creation and S3 verification, while restore testing is listed as a production improvement.

---

## What This Phase Proved

This phase proved that the PXC database layer had a working backup mechanism.

It confirmed:

```text
S3 credentials were stored in Kubernetes Secret.
PXC backup storage was configured.
Manual backup worked.
Scheduled backup configuration was added.
Backup objects were created in S3.
No custom CronJob was needed for the final PXC backup design.
```

---

## Notes Not Covered in the Main README

The main README summarizes S3 backup, but this document captures the implementation details.

Important notes:

- The old MySQL CronJob backup idea was not used in the final PXC design.
- Percona native backup is cleaner because it is managed through CRDs.
- Backup credentials should be restricted to the backup bucket.
- Real credentials should not be committed to GitHub.
- Scheduled backup should be added only after a manual backup succeeds.
- Restore testing should be done carefully in a separate environment.

---

## Troubleshooting Notes

### 1. Backup Resource Name Invalid

Error:

```text
metadata.name: Invalid value
a lowercase RFC 1123 subdomain must consist of lower case alphanumeric characters, '-' or '.'
```

Cause:

```text
uppercase letters or underscore in the resource name
```

Fix:

```text
Use lowercase names with hyphens.
```

Example:

```text
wordpress-pxc-manual
```

---

### 2. Backup Cannot Access S3

Possible causes:

- Wrong AWS access key.
- Wrong AWS secret key.
- Wrong S3 bucket name.
- Wrong region.
- IAM policy does not allow required S3 actions.
- Kubernetes Secret name does not match `credentialsSecret`.
- Secret is in the wrong namespace.

Useful checks:

```bash
kubectl get secret pxc-s3-backup-secret -n pxc
kubectl get pxc wordpress-pxc-pxc-db -n pxc -o yaml | grep -A 20 "storages:"
kubectl describe perconaxtradbclusterbackup wordpress-pxc-manual -n pxc
```

---

### 3. Backup Pod Exists but Fails

Check logs:

```bash
kubectl logs -n pxc <backup-pod-name>
```

Check events:

```bash
kubectl get events -n pxc --sort-by=.lastTimestamp
```

Possible causes:

- Network access to S3 blocked.
- Credentials invalid.
- Bucket permissions too limited.
- Backup image pull issue.
- PXC cluster not ready.

---

### 4. Scheduled Backup Not Appearing Immediately

A scheduled backup only runs at its cron time.

If the schedule is configured correctly but no new backup appears immediately, check:

```bash
kubectl get pxc wordpress-pxc-pxc-db -n pxc -o yaml | grep -A 25 "schedule:"
```

Then wait until the scheduled time or temporarily set a near-term cron expression for testing.

---

### 5. Do Not Commit Real Backup Secrets

The repository should contain only:

```text
pxc-s3-backup-secret.example.yaml
```

The real Secret should be applied locally and excluded from version control.

---

## References

Official Percona references:

- [Percona Operator for MySQL — Backups](https://docs.percona.com/percona-operator-for-mysql/pxc/backups.html)
- [Percona Operator for MySQL — Make an on-demand backup](https://docs.percona.com/percona-operator-for-mysql/pxc/backups-ondemand.html)
- [Percona Operator for MySQL — Scheduled backups](https://docs.percona.com/percona-operator-for-mysql/pxc/backups-scheduled.html)
- [Percona Operator for MySQL — Restore from a backup](https://docs.percona.com/percona-operator-for-mysql/pxc/backups-restore.html)

Kubernetes references:

- [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)

AWS references:

- [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/)
- [IAM Policies and Permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)
