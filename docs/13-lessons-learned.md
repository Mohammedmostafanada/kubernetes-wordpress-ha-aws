# 13 — Lessons Learned

This document summarizes the most important lessons learned from the Kubernetes WordPress High Availability project.

The goal of this file is to act as a quick reference after finishing the full implementation.

It is written as a practical reflection: what was learned, why it mattered, and how each lesson changed the final design.

---

## 1. High Availability Is Not One Feature

The biggest lesson from this project is that high availability is not a single Kubernetes object.

It is not only:

```text
replicas: 2
```

and it is not only:

```text
HPA
```

High availability is a combination of many layers working together:

```text
Pod replicas
Service routing
Health probes
Storage design
Scheduling rules
Disruption protection
Database replication
Backup strategy
External load balancing
Monitoring and validation
```

A system can have multiple WordPress Pods and still fail if the database is a single point of failure.

That is why the project moved step by step from a simple deployment to a complete architecture.

---

## 2. Start Simple Before Adding HA

The project started with a simple design:

```text
WordPress Deployment
  ↓
mysql-headless Service
  ↓
MySQL StatefulSet
```

This was important.

Starting simple made it easier to validate:

- Kubernetes networking.
- Storage.
- Secrets.
- MySQL connectivity.
- WordPress installation.
- NodePort access.

If the project started directly with Percona, HPA, ALB, backups, and multiple replicas, troubleshooting would have been much harder.

The baseline deployment gave a known working starting point.

---

## 3. Stateful Workloads Need a Different Mindset

Stateless applications can usually be scaled with replicas.

Databases cannot be treated the same way.

A normal Deployment or StatefulSet with more replicas does not automatically create:

```text
replication
consistency
quorum
failover
safe recovery
```

That is why the project used MySQL StatefulSet only as a baseline, then moved to Percona XtraDB Cluster for the database HA layer.

---

## 4. EBS and EFS Solve Different Problems

The project used both Amazon EBS and Amazon EFS because the workloads had different storage requirements.

### Database Storage

```text
MySQL / PXC
  ↓
Amazon EBS
  ↓
ReadWriteOnce
```

Databases need block storage and stable volume attachment.

### WordPress Content Storage

```text
WordPress wp-content
  ↓
Amazon EFS
  ↓
ReadWriteMany
```

WordPress replicas need shared access to uploads, themes, and plugins.

This distinction was one of the key architecture decisions.

---

## 5. Mounting EFS on `wp-content` Is Safer

WordPress was not mounted entirely on EFS.

Instead, EFS was mounted at:

```text
/var/www/html/wp-content
```

This kept the WordPress core files inside the container image while storing user-generated content on shared storage.

That is cleaner than mounting over the entire WordPress document root.

---

## 6. Kubernetes Secrets Are Required, But Not Enough

Secrets were used for:

```text
MySQL credentials
WordPress database credentials
WordPress auth keys and salts
S3 backup credentials
```

But the project also showed that Secrets must be used carefully.

Important lessons:

- Do not commit real Secrets to GitHub.
- Use example Secret files with placeholder values.
- Keep real credentials local or use a proper external secret manager.
- WordPress auth keys and salts must be consistent across replicas.

The session logout issue proved that not all Secrets are only about passwords.  
Some Secrets are required for application behavior.

---

## 7. WordPress Replicas Need Fixed Auth Keys and Salts

When WordPress ran with multiple replicas, the admin session kept logging out.

The reason was that different Pods could invalidate each other's cookies if auth keys and salts were not consistent.

The fix was to inject fixed values through a Kubernetes Secret:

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

This was one of the most important real-world lessons in the project.

---

## 8. Probes Must Check the Right Thing

The project initially hit probe and health check issues because WordPress can redirect `/`.

Using `/` as a health check path can involve:

```text
WordPress PHP logic
database access
siteurl/home redirects
admin/login behavior
```

The final design used:

```text
/wp-includes/images/blank.gif
```

for startup/readiness checks and ALB health checks.

This path is static and predictable.

Lesson:

```text
Health checks should be simple, fast, and stable.
```

---

## 9. NodePort and TargetPort Are Not the Same

One important ALB issue came from registering targets on port `80` instead of `30080`.

Inside Kubernetes:

```text
targetPort: 80
```

means the WordPress container listens on port `80`.

But outside the cluster, the ALB targets the EC2 node through:

```text
nodePort: 30080
```

Correct path:

```text
ALB
  ↓
EC2 node :30080
  ↓
wordpress-service
  ↓
WordPress Pod :80
```

This was a key networking lesson.

---

## 10. Manual ALB Works, But It Is Not the Production Ideal

Because the cluster was self-managed with `kubeadm` on EC2, the ALB was created manually.

That worked well for the lab.

But in production, especially if nodes scale dynamically, a better approach would be:

```text
AWS Load Balancer Controller
Kubernetes Ingress
ACM certificate for HTTPS
ExternalDNS if needed
```

The manual ALB was a good educational step because it made the traffic path very clear.

---

## 11. Operators Make Stateful Systems More Manageable

Percona Operator made the database layer easier to manage compared to building every database component manually.

The operator handled:

```text
PXC custom resources
PXC StatefulSets
HAProxy
PVCs
Secrets
Backups
Cluster reconciliation
```

This showed the value of Kubernetes Operators:

```text
Declare the desired database state.
Let the operator reconcile the required Kubernetes resources.
```

---

## 12. `unsafeFlags` Should Be Understood, Not Copied Blindly

The project used `unsafeFlags` during the initial single-node PXC bootstrap.

That was intentional.

The initial state was:

```text
PXC size: 1
HAProxy size: 1
```

This made migration easier in a lab.

After the migration, PXC was scaled to:

```text
PXC size: 3
```

and `pxcSize` was set back to `false`.

Lesson:

```text
unsafeFlags are acceptable for a controlled lab step,
but they must be documented clearly and not confused with production design.
```

---

## 13. PXC Scaling Is Cluster Joining, Not Manual Data Copy

After importing the dump into the first PXC node, the project scaled PXC from one node to three nodes.

The data was not manually imported into every new node.

Instead:

```text
PXC node 1 and PXC node 2 joined the cluster
and synchronized from the existing cluster data.
```

This is the correct mental model.

PXC is one cluster, not three separate MySQL databases.

---

## 14. HAProxy and ProxySQL Are Different Tools

The project discussed both HAProxy and ProxySQL.

The final design used:

```text
HAProxy enabled
ProxySQL disabled
```

Reason:

```text
WordPress uses a single DB endpoint.
Read/write splitting was not part of the lab.
ProxySQL would add complexity without clear benefit here.
```

ProxySQL is a valid future enhancement for advanced routing, but it was not required for this project.

---

## 15. Backups Should Be Native When the Operator Supports Them

Before Percona, a custom CronJob backup approach was possible.

After moving to PXC, the better solution was:

```text
Percona native backup to S3
```

This avoided custom backup scripts and used the Operator’s backup CRDs.

Lesson:

```text
When a database operator provides native backup features,
use them before building custom backup automation.
```

---

## 16. Migration Needs Real Proof Data

The migration was valuable because it did not move an empty database.

Before migration, WordPress had:

```text
pages
posts
settings
users
admin data
```

After migration, those were verified again.

This made the migration proof much stronger.

A migration should prove that real application data survived, not just that a SQL command succeeded.

---

## 17. Failed Imports Should Be Cleaned Before Retrying

During import, PXC rejected `LOCK TABLES` because of strict mode.

That caused a partial import.

The correct response was not to continue blindly.

The correct response was:

```text
fix the dump flags
drop the partial database
recreate the database
import again cleanly
```

Lesson:

```text
After a failed database import, assume the target may be partially dirty.
Clean it before retrying.
```

---

## 18. Kubernetes Names Must Follow RFC 1123

A manual backup initially failed because the resource name used uppercase letters and an underscore.

Invalid:

```text
TestBackup_22-05-26
```

Valid:

```text
testbackup-22-05-26
wordpress-pxc-manual
```

Lesson:

```text
Kubernetes resource names should be lowercase and use hyphens.
```

---

## 19. KubeView and k9s Are Useful, But `kubectl` Is the Source of Truth

KubeView was useful for visual documentation.

k9s was useful for fast interactive inspection.

But the source of truth remained:

```text
kubectl get
kubectl describe
kubectl logs
kubectl exec
kubectl get events
```

Visual tools help explain the system.  
`kubectl` proves the system.

---

## 20. Final Validation Must Cover the Whole Path

The project was not considered done when the Pods were running.

Final validation included:

```text
kubectl get pods -A
kubectl get pods,svc,pvc,hpa,pdb -n wordpress
kubectl get pxc,pods,svc,pvc -n pxc
wsrep_cluster_size = 3
ALB curl 200 OK
WordPress browser access
Admin dashboard access
ALB Target Group healthy
S3 backup object exists
KubeView topology
```

This is the correct mindset.

A system is only complete when the full path works:

```text
User
  ↓
ALB
  ↓
Kubernetes Service
  ↓
WordPress
  ↓
Database
  ↓
Backup
```

---

## 21. Production Would Be Different

This project was an educational lab.

Important production improvements would include:

- Use Amazon RDS or Aurora if operational simplicity is the goal.
- Use AWS Load Balancer Controller instead of manual ALB.
- Use HTTPS with ACM.
- Use three or more worker nodes across Availability Zones.
- Run HAProxy with two or more replicas.
- Test restore procedures regularly.
- Add monitoring and alerting.
- Use external secret management.
- Use Infrastructure as Code for AWS resources.
- Use GitOps for Kubernetes deployment.

---

## Final Summary

This project started simple and became a complete Kubernetes case study.

The journey was:

```text
Simple MySQL StatefulSet
  ↓
Simple WordPress Deployment
  ↓
WordPress web-tier HA
  ↓
Percona Operator
  ↓
Database migration
  ↓
S3 backup
  ↓
PXC scale to 3 nodes
  ↓
Manual AWS ALB exposure
  ↓
Final validation
```

The most valuable lesson is that high availability is designed across the whole system, not added by one YAML file.

---

## References

Kubernetes:

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Kubernetes PodDisruptionBudget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)
- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)

Percona:

- [Percona Operator for MySQL Documentation](https://docs.percona.com/percona-operator-for-mysql/pxc/)
- [Percona Operator Architecture](https://docs.percona.com/percona-operator-for-mysql/pxc/architecture.html)
- [Percona XtraDB Cluster 8.4 Quickstart Overview](https://docs.percona.com/percona-xtradb-cluster/8.4/quickstart-overview.html)
- [Percona Operator Backups](https://docs.percona.com/percona-operator-for-mysql/pxc/backups.html)
- [Percona Helm Charts](https://github.com/percona/percona-helm-charts)

AWS:

- [AWS Application Load Balancer Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/)
- [Amazon EFS Documentation](https://docs.aws.amazon.com/efs/)
- [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/)

WordPress:

- [Docker Official WordPress Image](https://hub.docker.com/_/wordpress)
- [WordPress Secret Keys](https://developer.wordpress.org/apis/wp-config-php/#security-keys)
- [Changing the WordPress Site URL](https://wordpress.org/documentation/article/changing-the-site-url/)
