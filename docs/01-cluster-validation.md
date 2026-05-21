# 01 - Cluster Validation

## Purpose

Before deploying WordPress and MySQL, the Kubernetes cluster was validated to make sure the core components are healthy and the required AWS storage CSI drivers are installed.

This step is important because the project depends on Kubernetes networking, DNS, persistent storage, and node availability.

## What Was Checked

The following checks were performed:

~~~bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get sc
kubectl get csidrivers
kubectl get csinodes.storage.k8s.io
~~~

## Cluster Nodes

The cluster contains three nodes:

- One control-plane node
- Two worker nodes

All nodes were in the Ready state.

This is important because WordPress will run with multiple replicas, and having more than one worker node allows better workload distribution.

## System Pods

The system pods were checked across all namespaces.

The following components were running successfully:

- CoreDNS
- kube-proxy
- Flannel CNI
- EBS CSI driver
- EFS CSI driver
- Kubernetes control plane components

Old test workloads in the test-mars namespace were removed to keep the cluster clean.

## CSI Drivers

The required CSI drivers were found:

~~~text
ebs.csi.aws.com
efs.csi.aws.com
~~~

The EBS CSI driver will be used for MySQL persistent storage.

The EFS CSI driver will be used for WordPress shared storage.

## StorageClass Status

No StorageClass was found in the cluster.

~~~text
No resources found
~~~

This means a StorageClass must be created before deploying MySQL, because the MySQL StatefulSet will use a PersistentVolumeClaim created through volumeClaimTemplates.

## Notes

There is a small Kubernetes patch version difference between nodes.

One worker node is running v1.34.8, while the control-plane and another worker are running v1.34.7.

This is not blocking the deployment, but it is useful to document.

Some system pods had restarts, but all required pods were running at the time of validation.

## Screenshot

![Cluster Nodes](../screenshots/01-cluster-nodes.png)

## Result

Cluster validation passed.

The cluster is ready for the next phase: creating the required StorageClass resources.
EOF