# 01 — Cluster Validation

This phase validates the Kubernetes cluster before deploying the application stack.

The project is built on a self-managed Kubernetes cluster created with `kubeadm` on AWS EC2 instances. Before creating WordPress, MySQL, Percona, storage resources, backups, or the ALB, the first step was to make sure that the cluster itself was healthy and ready to run workloads.

---

## Goal

The goal of this phase is to confirm that:

- The Kubernetes control plane is reachable.
- Worker nodes are joined and ready.
- Namespaces are created correctly.
- The cluster can list and manage resources with `kubectl`.
- The final cluster state can be used as a reliable baseline for the rest of the project.

This phase is simple, but it is important because every later component depends on a healthy cluster.

---

## Why This Phase Matters

A Kubernetes project can fail for many reasons that are not related to the application itself.

For example:

- Pods may remain pending if nodes are not ready.
- Services may not route traffic if the cluster networking is broken.
- Storage may fail if the CSI drivers are not installed or the nodes cannot mount volumes.
- Autoscaling may not work if metrics are missing.
- Stateful workloads may fail if scheduling or persistent volumes are not healthy.

Because of that, the first validation step was to check the cluster foundation before deploying the application.

---

## Architecture Context

At this point in the story, the cluster is the empty foundation.

The final project architecture looks like this:

```text
Users
  ↓
AWS ALB
  ↓
NodePort Service
  ↓
WordPress Pods
  ↓
Percona HAProxy Service
  ↓
Percona XtraDB Cluster
  ↓
Amazon EBS persistent volumes
```

But before reaching that final state, the cluster had to prove that the nodes, namespaces, and basic Kubernetes control plane were working.

---

## Cluster Type

This project uses:

```text
Self-managed Kubernetes cluster
Provisioned with kubeadm
Running on AWS EC2 instances
```

It is not an Amazon EKS cluster.

This distinction is important because some design decisions were different from an EKS setup:

- The AWS ALB was created manually instead of using AWS Load Balancer Controller.
- EC2 instances were registered manually as ALB targets.
- The cluster used a kubeadm-style node layout.
- The documentation explains the infrastructure as a learning lab, not a managed EKS platform.

---

## Namespaces Used

The project uses separate namespaces to make the architecture easier to understand and manage.

```text
wordpress
pxc
```

### `wordpress` namespace

This namespace contains the WordPress web tier and the original baseline MySQL resources.

Examples:

```text
WordPress Deployment
WordPress Service
WordPress HPA
WordPress PDB
MySQL StatefulSet
MySQL Headless Service
WordPress EFS PVC
```

### `pxc` namespace

This namespace contains the Percona Operator and Percona XtraDB Cluster resources.

Examples:

```text
Percona Operator
PerconaXtraDBCluster
PXC Pods
PXC HAProxy Service
PXC PVCs
Percona backup resources
S3 backup secret
```

Keeping the database operator resources in a separate namespace made it easier to isolate and document the database layer.

---

## Manifests Used

The namespace manifest is stored here:

```text
manifests/namespace/namespaces.yaml
```

Example structure:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: wordpress
---
apiVersion: v1
kind: Namespace
metadata:
  name: pxc
```

> Note: older or duplicate namespace files should be removed or ignored to keep the repository clean.

---

## Commands Used

### Check cluster nodes

```bash
kubectl get nodes -o wide
```

This command confirms that all nodes are visible to the control plane and are in the `Ready` state.

Expected result:

```text
control-plane node: Ready
worker nodes: Ready
```

---

### Check namespaces

```bash
kubectl get ns
```

Expected project namespaces:

```text
wordpress
pxc
```

---

### Check all running resources

```bash
kubectl get pods -A
kubectl get svc -A
```

These commands provide a high-level cluster overview.

They are useful after each major phase because they quickly show whether a new component is running or failing.

---

### Check final cluster state

At the end of the project, the final validation command was:

```bash
kubectl get pods -A
```

This was used to capture the final cluster overview after WordPress, Percona, backups, and ALB validation were complete.

---

## Verification

The cluster was considered ready when:

- All expected nodes were in the `Ready` state.
- The `wordpress` namespace existed.
- The `pxc` namespace existed.
- Core Kubernetes components were running.
- Project workloads could be listed successfully.
- No critical workload was stuck in `Pending`, `CrashLoopBackOff`, or `ImagePullBackOff`.

---

## Screenshots

### Cluster Nodes

![Cluster Nodes](../screenshots/01-cluster-nodes.png)

This screenshot validates that the kubeadm cluster nodes were created and joined successfully.

---

### Namespace Created

![Namespace Created](../screenshots/02-namespace-created.png)

This screenshot shows the creation of the project namespace used for the WordPress application layer.

---

### Final Cluster Overview

![Final Cluster Overview](../screenshots/final-01-cluster-overview.png)

This final screenshot proves that the cluster reached a healthy end state after all major components were deployed.

---

## What This Phase Proved

This phase proved that the Kubernetes foundation was working before deploying the application.

It confirmed that:

```text
The cluster was reachable.
The nodes were Ready.
The project namespaces were created.
kubectl could inspect cluster resources.
The cluster was ready for storage and workload deployment.
```

This gave a stable starting point for the next phase: storage preparation.

---

## Notes Not Covered in the Main README

The main README summarizes the final architecture, but this phase is focused only on the early validation work.

A few important details are worth highlighting:

- Cluster validation should happen before deploying storage, databases, or applications.
- Namespaces make the project easier to understand and troubleshoot.
- `kubectl get pods -A` is useful throughout the project because it gives a fast cross-namespace health check.
- In self-managed clusters, the user is responsible for validating node readiness, networking, storage drivers, and add-ons.

---

## Troubleshooting Notes

Common issues at this stage may include:

### Node is not Ready

Possible causes:

- kubelet is not running.
- container runtime is not healthy.
- CNI plugin is not ready.
- node disk pressure or memory pressure exists.
- node could not join the cluster properly.

Useful commands:

```bash
kubectl describe node <node-name>
kubectl get events -A --sort-by=.lastTimestamp
systemctl status kubelet
```

---

### Namespace not found

If a command fails because the namespace does not exist, create or re-apply the namespace manifest:

```bash
kubectl apply -f manifests/namespace/namespaces.yaml
```

---

### Wrong context or kubeconfig

If `kubectl` cannot connect to the cluster, check:

```bash
kubectl config current-context
kubectl cluster-info
ls -la ~/.kube/config
```

---

## References

- [Kubernetes Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Creating a Kubernetes cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [kubeadm reference documentation](https://kubernetes.io/docs/reference/setup-tools/kubeadm/)
- [Kubernetes Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [kubectl command reference](https://kubernetes.io/docs/reference/kubectl/)
