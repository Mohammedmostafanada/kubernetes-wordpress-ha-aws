# 05 — WordPress High Availability: Probes, PDB, HPA, and Scheduling

This phase improves the WordPress web tier after the baseline deployment was already working.

The previous phase proved that WordPress could run inside Kubernetes, connect to the baseline MySQL database, mount EFS storage, and be reached through a NodePort Service.

This phase focuses on making the WordPress web layer more available, more resilient, and more scalable.

---

## Goal

The goal of this phase is to improve the WordPress web tier using Kubernetes high availability and autoscaling concepts:

- Multiple WordPress replicas.
- Startup, readiness, and liveness probes.
- PodDisruptionBudget.
- Horizontal Pod Autoscaler.
- metrics-server.
- Pod anti-affinity.
- Topology spread constraints.
- Node affinity to avoid the control-plane node.
- Resource requests for CPU and memory.
- Load testing to trigger scaling behavior.

This phase focuses only on the web tier.

The database tier is handled later using Percona XtraDB Cluster.

---

## Why This Phase Matters

A single WordPress Pod is a single point of failure.

If that Pod crashes, restarts, or is evicted, the application becomes unavailable.

The web tier should be able to handle:

- Pod restarts.
- Node maintenance.
- Rolling updates.
- Temporary load increases.
- Application health check failures.
- Scheduling across multiple worker nodes.

Kubernetes provides several tools to improve this situation.

This phase combines them into a practical WordPress web-tier design.

---

## Architecture Context

Before this phase, the traffic path was:

```text
Browser
  ↓
wordpress-service NodePort
  ↓
Single WordPress Pod
  ↓
mysql-headless Service
  ↓
MySQL StatefulSet
```

After this phase, the web layer became:

```text
Browser
  ↓
wordpress-service NodePort
  ↓
WordPress Deployment replicas
  ↓
Shared EFS wp-content volume
  ↓
Database Service
```

The important change is that WordPress now runs with multiple replicas and Kubernetes can manage availability and scaling more intelligently.

---

## Resources Used

This phase uses the following resources:

```text
Deployment:
  wordpress

Service:
  wordpress-service

PersistentVolumeClaim:
  wordpress-efs-pvc

PodDisruptionBudget:
  wordpress-pdb

HorizontalPodAutoscaler:
  wordpress-hpa

Add-on:
  metrics-server
```

---

## Manifests Used

### WordPress Final Deployment

Manifest:

```text
manifests/wordpress/wordpress-deployment.yaml
```

This final deployment includes the HA-related configuration used by the web tier:

```text
replicas: 2
RollingUpdate strategy
startupProbe
readinessProbe
livenessProbe
resource requests
podAntiAffinity
nodeAffinity
topologySpreadConstraints
EFS volume mount
enableServiceLinks: false
```

---

### WordPress PodDisruptionBudget

Manifest:

```text
manifests/ops/wordpress-pdb.yaml
```

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: wordpress-pdb
  namespace: wordpress
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: wordpress
```

This means at least one WordPress Pod should remain available during voluntary disruptions such as node drain operations.

---

### WordPress HorizontalPodAutoscaler

Manifest:

```text
manifests/ops/wordpress-hpa.yaml
```

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: wordpress-hpa
  namespace: wordpress
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: wordpress
  minReplicas: 2
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60
```

This HPA watches CPU utilization and scales WordPress between 2 and 5 Pods.

---

## WordPress Replicas

The Deployment was updated to use:

```yaml
replicas: 2
```

This means Kubernetes should keep two WordPress Pods running.

Why this matters:

```text
If one Pod is restarted, another Pod can still serve traffic.
If a rolling update happens, the application has another replica available.
If the Service receives traffic, it can distribute it across multiple Pods.
```

This is the first step toward web-tier high availability.

---

## Rolling Update Strategy

The Deployment uses:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
    maxSurge: 1
```

This means Kubernetes can replace Pods gradually during updates.

The idea is:

```text
Do not stop all WordPress Pods at the same time.
Create one extra Pod if needed.
Allow only one unavailable Pod during rollout.
```

This helps reduce downtime during Deployment changes.

---

## Health Probes

The WordPress Deployment uses three kinds of probes:

```text
startupProbe
readinessProbe
livenessProbe
```

Each one answers a different question.

---

### Startup Probe

The startup probe gives WordPress enough time to start before Kubernetes begins normal health checking.

```yaml
startupProbe:
  httpGet:
    path: /wp-includes/images/blank.gif
    port: http
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 30
```

This avoids killing WordPress too early while Apache and WordPress are still initializing.

---

### Readiness Probe

The readiness probe decides whether the Pod should receive traffic from the Service.

```yaml
readinessProbe:
  httpGet:
    path: /wp-includes/images/blank.gif
    port: http
  initialDelaySeconds: 15
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3
```

If readiness fails, Kubernetes removes that Pod from Service endpoints.

That means traffic should not be sent to a Pod that is not ready.

---

### Liveness Probe

The liveness probe checks whether the container is still alive.

```yaml
livenessProbe:
  tcpSocket:
    port: http
  initialDelaySeconds: 60
  periodSeconds: 20
  timeoutSeconds: 5
  failureThreshold: 3
```

The liveness probe uses a TCP socket instead of an HTTP request.

This was intentional.

For WordPress, HTTP `/` can trigger redirects, PHP processing, or database-related behavior.  
A TCP liveness probe is simpler and checks whether Apache is listening on the container port.

---

## Why the Probe Path Uses `blank.gif`

The project originally experienced probe issues when health checks used:

```text
/
```

WordPress can return redirects from `/`, especially when `siteurl` and `home` values do not match the accessed URL.

This caused confusing behavior where probes followed redirects toward the NodePort.

To avoid this, the project changed the probe path to a static file:

```text
/wp-includes/images/blank.gif
```

This file is served directly by Apache from the WordPress core files.

It avoids:

- WordPress redirects.
- PHP application logic.
- Database dependency.
- Admin login behavior.
- Site URL canonical redirects.

This same path was later reused for the AWS ALB Target Group health check.

---

## Resource Requests

The WordPress Deployment defines resource requests:

```yaml
resources:
  requests:
    cpu: 250m
    memory: 256Mi
```

This is important because HPA needs resource requests to calculate CPU utilization percentages.

Without CPU requests, HPA cannot correctly evaluate:

```text
averageUtilization: 60
```

Resource requests also help the scheduler place Pods on nodes more predictably.

---

## PodDisruptionBudget

The PDB was created to protect the WordPress web tier during voluntary disruptions.

Manifest:

```text
manifests/ops/wordpress-pdb.yaml
```

The important setting is:

```yaml
minAvailable: 1
```

This means Kubernetes should keep at least one matching WordPress Pod available during voluntary disruptions.

Examples of voluntary disruptions:

- Draining a node.
- Cluster maintenance.
- Manual eviction operations.

PDB does not protect against every possible failure.  
For example, it cannot prevent a sudden node crash.

But it helps during controlled maintenance.

---

## Horizontal Pod Autoscaler

The HPA was created to scale WordPress based on CPU utilization.

Manifest:

```text
manifests/ops/wordpress-hpa.yaml
```

Configuration:

```text
minReplicas: 2
maxReplicas: 5
CPU target: 60%
```

This means:

```text
Keep at least 2 WordPress Pods.
Scale up to 5 Pods if CPU utilization increases.
Scale based on average CPU utilization.
```

The project used load testing to verify that the HPA could react when WordPress received traffic.

---

## metrics-server

The HPA needs metrics to work.

In Kubernetes, resource-based HPA commonly depends on metrics-server to expose CPU and memory usage.

Without metrics-server, HPA may show metrics as:

```text
<unknown>
```

or fail to make scaling decisions.

Useful commands:

```bash
kubectl top nodes
kubectl top pods -n wordpress
kubectl get hpa -n wordpress
```

If these work, metrics-server is likely functioning.

---

## Pod Anti-Affinity

The Deployment uses pod anti-affinity:

```yaml
podAntiAffinity:
  preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 100
      podAffinityTerm:
        labelSelector:
          matchExpressions:
            - key: app
              operator: In
              values:
                - wordpress
        topologyKey: kubernetes.io/hostname
```

This tells the scheduler:

```text
Prefer not to place WordPress Pods on the same node.
```

It is a preferred rule, not a hard requirement.

That means Kubernetes tries to spread Pods, but it can still schedule them on the same node if resources are limited.

This is useful in a lab environment because strict rules can make Pods remain pending if there are not enough eligible nodes.

---

## Topology Spread Constraints

The Deployment also uses topology spread constraints:

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels:
        app: wordpress
```

This helps spread WordPress Pods across nodes using the `kubernetes.io/hostname` topology key.

The goal is to avoid concentrating all WordPress replicas on one node.

This improves availability because one node failure should not remove all replicas.

---

## Why Use Both Anti-Affinity and Topology Spread?

They are similar, but not identical.

Pod anti-affinity expresses a preference:

```text
Try not to place WordPress Pods together.
```

Topology spread expresses a distribution rule:

```text
Try to keep the number of Pods balanced across topology domains.
```

Using both makes the scheduling intention clearer:

```text
Prefer separation.
Prefer balanced spreading.
Avoid overloading one worker node.
```

Because this was a lab cluster, both were configured with non-blocking behavior where possible.

That avoids unnecessary scheduling failures.

---

## Node Affinity to Avoid the Control-Plane

The Deployment includes node affinity:

```yaml
nodeAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
    nodeSelectorTerms:
      - matchExpressions:
          - key: node-role.kubernetes.io/control-plane
            operator: DoesNotExist
```

This prevents WordPress Pods from being scheduled on the control-plane node.

The goal is:

```text
Keep application workloads on worker nodes.
Protect the control-plane from application traffic and resource pressure.
```

This is especially useful in a kubeadm cluster where the control-plane node exists inside the same cluster.

---

## enableServiceLinks: false

The Deployment includes:

```yaml
enableServiceLinks: false
```

This prevents Kubernetes from injecting automatic Service environment variables into the WordPress container.

This mattered because WordPress-specific environment variables start with:

```text
WORDPRESS_
```

Kubernetes Service environment variables can also create names that begin with the Service name, such as:

```text
WORDPRESS_SERVICE_PORT
WORDPRESS_SERVICE_SERVICE_HOST
```

Those injected variables made debugging harder and could conflict conceptually with WordPress image configuration.

Disabling service links made the WordPress container environment cleaner and more predictable.

---

## Commands Used

### Apply the WordPress PDB

```bash
kubectl apply -f manifests/ops/wordpress-pdb.yaml
```

Verify:

```bash
kubectl get pdb -n wordpress
```

---

### Apply the WordPress HPA

```bash
kubectl apply -f manifests/ops/wordpress-hpa.yaml
```

Verify:

```bash
kubectl get hpa -n wordpress
```

---

### Apply the Final WordPress Deployment

```bash
kubectl apply -f manifests/wordpress/wordpress-deployment.yaml
```

Watch rollout:

```bash
kubectl rollout status deployment wordpress -n wordpress
kubectl get pods -n wordpress -o wide
```

---

### Check Metrics

```bash
kubectl top nodes
kubectl top pods -n wordpress
kubectl get hpa -n wordpress
```

---

### Load Test

A simple load test can be run from inside the cluster.

Example using BusyBox:

```bash
kubectl run load-test \
  -n wordpress \
  --image=busybox:1.36 \
  --restart=Never \
  -- sh -c 'while true; do wget -q -O- http://wordpress-service; done'
```

After the test:

```bash
kubectl get hpa -n wordpress
kubectl get pods -n wordpress
```

To stop it:

```bash
kubectl delete pod load-test -n wordpress
```

---

## Verification

This phase was considered successful when:

- WordPress had at least 2 running replicas.
- The PDB existed.
- The HPA existed.
- The HPA could read CPU metrics.
- WordPress Pods were scheduled on worker nodes.
- WordPress Pods were not scheduled on the control-plane node.
- Service endpoints included ready WordPress Pods.
- Load testing showed that the system could respond to increased traffic.
- WordPress remained reachable after the HA changes.

---

## Screenshots

### WordPress PDB

![WordPress PDB](../screenshots/15-wordpress-pdb.png)

This screenshot validates that the PodDisruptionBudget was created.

---

### WordPress HPA

![WordPress HPA](../screenshots/17-wordpress-hpa.png)

This screenshot validates that the HPA was created and linked to the WordPress Deployment.

---

### Load Test Start

![Load Test Start](../screenshots/19-load-test-start.png)

This screenshot shows the load test starting against the WordPress Service.

---

### Load Test End

![Load Test End](../screenshots/20-load-test-end.png)

This screenshot shows the state after stopping the load test.

---

### Final WordPress Namespace

![Final WordPress Namespace](../screenshots/final-02-wordpress-namespace.png)

This final screenshot shows the WordPress namespace after the project reached its final state.

---

### KubeView WordPress Namespace

![KubeView WordPress Namespace](../screenshots/final-08-kubeview-wordpress-namespace.png)

This screenshot provides a visual overview of the WordPress namespace using KubeView.

---

## What This Phase Proved

This phase proved that the WordPress web tier could be improved using Kubernetes-native availability and scaling features.

It confirmed:

```text
WordPress can run with multiple replicas.
PDB can protect the web tier during voluntary disruption.
HPA can monitor CPU and scale the Deployment.
metrics-server is required for CPU-based autoscaling.
Pods can be spread across worker nodes.
Application Pods can be kept away from the control-plane node.
Health probes can be tuned to avoid redirect-related failures.
```

This made the web tier much stronger before moving to the database HA challenge.

---

## Limitations of This Phase

This phase improves the web tier, not the database tier.

At this point in the story:

```text
WordPress web tier: improved
Database tier: still single MySQL StatefulSet
```

That is why the next major challenge was the database layer.

A highly available WordPress web tier is not enough if the database is still a single point of failure.

---

## Notes Not Covered in the Main README

The main README summarizes the HA features, but this document explains how the pieces work together.

Important notes:

- HPA scales Pods, not nodes.
- PDB helps with voluntary disruptions, not sudden node failures.
- Node affinity protects the control-plane from application workload scheduling.
- Pod anti-affinity and topology spread are related but solve slightly different scheduling problems.
- Readiness controls Service endpoints.
- Liveness can restart unhealthy containers.
- Startup probes are useful for slow-starting applications.
- Static health paths can avoid WordPress redirect issues.

---

## Troubleshooting Notes

### 1. HPA Does Not Scale

Possible causes:

- metrics-server is not installed.
- `kubectl top pods` does not work.
- WordPress CPU requests are missing.
- Load is not high enough.
- The application is I/O or DB bound instead of CPU bound.

Useful commands:

```bash
kubectl get hpa -n wordpress
kubectl describe hpa wordpress-hpa -n wordpress
kubectl top pods -n wordpress
```

---

### 2. Load Test Pod Image Pull Error

An earlier load testing attempt using another image failed with:

```text
ErrImagePull
ImagePullBackOff
```

The solution was to use a simpler available image such as:

```text
busybox:1.36
```

and run a loop with `wget`.

---

### 3. Probes Fail with Redirects

If probes use:

```text
/
```

WordPress may return:

```text
301
302
```

or redirect to a NodePort or ALB URL.

The fix used in this project was:

```text
/wp-includes/images/blank.gif
```

for HTTP readiness and startup probes.

---

### 4. Probe Tries to Use NodePort

If logs or events show health checks trying to reach:

```text
PodIP:30080
```

that is wrong.

NodePort is for node-level access, not Pod-level health checks.

Pod probes should target the container port:

```text
80
```

or the named port:

```text
http
```

---

### 5. Pods Still Schedule on the Control-Plane

Check node labels:

```bash
kubectl get nodes --show-labels
```

The project used:

```text
node-role.kubernetes.io/control-plane
```

with the `DoesNotExist` operator to avoid the control-plane node.

---

### 6. Service Has No Ready Endpoints

If the Service has no endpoints, check readiness probes.

```bash
kubectl get endpointslices.discovery.k8s.io -n wordpress
kubectl describe pod <wordpress-pod> -n wordpress
```

A Pod must be Ready before it is used as a Service endpoint.

---

## References

Official Kubernetes references used in this phase:

- [Specifying a Disruption Budget for your Application](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)
- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [HorizontalPodAutoscaler API walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)
- [Pod Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

Project-related external references reviewed:

- [Scaling WordPress with Kubernetes — DeveloperSteve](https://blog.developersteve.com/scaling-wordpress-with-kubernetes-b3bacdb53d20)
- [Deploy a High-Availability WordPress Site on Kubernetes with KubeBlocks MySQL Operator](https://kubeblocks.io/blog/deploy-wordpress-on-kubeblocks)

Notes about the external references:

- The DeveloperSteve article was useful as a general reference for the idea of scaling WordPress on Kubernetes.
- The KubeBlocks article was reviewed for comparison, but the project did not use KubeBlocks. This project used Percona Operator later for the database layer.
- The official Kubernetes documentation was used as the primary reference for PDB, probes, HPA, and scheduling behavior.

Video reference:

- [YouTube reference provided during the project](https://www.youtube.com/watch?v=7t0qOMPPsrg)

This video was kept as supporting learning material for Kubernetes scheduling and high availability concepts.
