# Manifest Review Notes

These manifests were cleaned and organized from the working server files.

## Important cleanup decisions

- `wordpress-before-pxc.sql` was not included because it is application data, not a manifest.
- `wordpress-pv.yaml` uses placeholder EFS IDs: `<EFS_FILE_SYSTEM_ID>::<EFS_ACCESS_POINT_ID>`.
- Percona S3 bucket names were replaced with `<S3_BACKUP_BUCKET_NAME>`.
- Secret manifests are provided only as `.example.yaml` files.
- `wordpress-deployment-baseline.yaml` was added to document the initial MySQL phase.
- `wordpress-deployment.yaml` represents the final state after switching DB host to PXC HAProxy.
- `pxc-scale-ha-values.yaml` is kept only as a reference/future production direction; the final lab state uses `pxc-scale-db-only-values.yaml`.

## Final lab state

- WordPress Deployment: 2 replicas.
- WordPress Service: NodePort 30080.
- WordPress shared storage: EFS PVC.
- Initial DB: MySQL StatefulSet with EBS PVC.
- Final DB: Percona XtraDB Cluster, 3 PXC nodes.
- HAProxy: 1 replica in lab.
- Backup: Percona native backups to S3.
