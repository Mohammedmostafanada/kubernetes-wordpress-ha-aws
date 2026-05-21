# 02 - Storage Setup

## Purpose

This phase prepares Kubernetes storage resources required by the project.

The project uses two storage types:

- EBS for MySQL
- EFS for WordPress shared files

In this step, an EBS StorageClass was created for MySQL.

## Why StorageClass?

A StorageClass defines how Kubernetes dynamically provisions persistent storage.

Instead of manually creating an EBS volume in AWS and attaching it to a Pod, Kubernetes can create the volume automatically when a PersistentVolumeClaim requests storage.

This is called dynamic provisioning.

## Why EBS for MySQL?

MySQL is a database and needs persistent block storage.

EBS is a suitable choice for MySQL because it provides block storage that can be attached to a Kubernetes node and used by the MySQL Pod.

In this project, MySQL will run as a StatefulSet and use an EBS-backed PersistentVolumeClaim.

## Why not EFS for MySQL?

EFS is a shared filesystem and is better suited for shared application files.

WordPress needs shared storage for files such as uploads, plugins, and themes when multiple WordPress Pods are running.

MySQL database files are better placed on block storage, so EBS is used for MySQL.

## StorageClass Manifest

The StorageClass was created using the following file:

~~~text
wordpress-mysql-sc.yaml
~~~

The StorageClass name is:

~~~text
mysql-ebs-gp3
~~~

## Important Settings

### provisioner

~~~yaml
provisioner: ebs.csi.aws.com
~~~

This tells Kubernetes to use the AWS EBS CSI Driver.

### gp3 volume type

~~~yaml
parameters:
  type: gp3
~~~

The gp3 EBS type is used as a general-purpose volume type.

### encryption

~~~yaml
encrypted: "true"
~~~

This enables encryption for the created EBS volume.

### reclaimPolicy

~~~yaml
reclaimPolicy: Retain
~~~

This prevents the underlying EBS volume from being deleted automatically if the Kubernetes PVC is deleted.

This is safer for database storage.

### volumeBindingMode

~~~yaml
volumeBindingMode: WaitForFirstConsumer
~~~

This is important for EBS because EBS volumes belong to a specific Availability Zone.

With WaitForFirstConsumer, Kubernetes waits until a Pod is scheduled before creating the volume. This helps ensure that the EBS volume is created in the correct Availability Zone.

## Verification

The StorageClass was verified using:

~~~bash
kubectl get sc
kubectl describe sc mysql-ebs-gp3
~~~

The output confirmed:

- Provisioner: ebs.csi.aws.com
- ReclaimPolicy: Retain
- VolumeBindingMode: WaitForFirstConsumer
- AllowVolumeExpansion: true

## Screenshot

![MySQL EBS StorageClass](../screenshots/03-mysql-ebs-storageclass.png)

## Reference

- Kubernetes StorageClass Documentation: https://kubernetes.io/docs/concepts/storage/storage-classes/

## Result

The MySQL EBS StorageClass was created successfully and is ready to be used by the MySQL StatefulSet.