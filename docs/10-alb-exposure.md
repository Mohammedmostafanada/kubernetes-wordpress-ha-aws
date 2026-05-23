# 10 — AWS ALB Exposure: Manual ALB to Kubernetes NodePort

This phase exposes WordPress to users through an AWS Application Load Balancer.

Up to this point, WordPress was reachable through a Kubernetes NodePort Service.  
That was useful for testing, but it was not the clean final access method for the project.

The final external access layer uses:

```text
AWS Application Load Balancer
  ↓
Target Group
  ↓
EC2 worker nodes on NodePort 30080
  ↓
wordpress-service
  ↓
WordPress Pods
```

This project used a manually configured ALB because the cluster was created with `kubeadm` on EC2, not Amazon EKS.

---

## Goal

The goal of this phase is to expose the WordPress site through an AWS ALB while keeping the Kubernetes Service as NodePort.

This includes:

- Creating an AWS Application Load Balancer.
- Creating a Target Group.
- Registering EC2 worker nodes as targets.
- Sending ALB traffic to Kubernetes NodePort `30080`.
- Configuring the correct health check path.
- Fixing WordPress redirects after moving from NodePort access to ALB access.
- Validating browser access, admin access, and ALB health.

---

## Why This Phase Matters

NodePort is useful for testing, but it is not ideal as the main user-facing entry point.

NodePort requires users to access:

```text
http://<node-public-ip>:30080
```

That is not a clean production-style access pattern.

An Application Load Balancer gives a better external entry point:

```text
http://<alb-dns-name>
```

It also provides:

- Load balancing across EC2 nodes.
- Health checks.
- A stable DNS name.
- A cleaner path toward HTTPS later.
- Better separation between public access and Kubernetes internals.

---

## Important Design Decision: Manual ALB, Not Ingress

This project did not use:

```text
Kubernetes Ingress
AWS Load Balancer Controller
EKS-managed load balancing
```

Instead, the ALB was configured manually in the AWS Console.

Reason:

```text
The cluster is self-managed using kubeadm on EC2.
Node autoscaling was not part of this lab.
The EC2 worker nodes were static.
Manual ALB configuration was simpler and clear for the learning goal.
```

In production, especially on EKS or a dynamic node environment, AWS Load Balancer Controller with Ingress would usually be preferred.

---

## Final Traffic Flow

The final traffic path is:

```text
User Browser
  ↓
AWS ALB on HTTP port 80
  ↓
Target Group
  ↓
EC2 worker nodes on TCP port 30080
  ↓
wordpress-service NodePort
  ↓
WordPress Pods on container port 80
  ↓
Percona HAProxy Service
  ↓
Percona XtraDB Cluster
```

The ALB does not talk directly to the WordPress Pods.

It talks to the EC2 instances on the NodePort.

Then Kubernetes Service routing sends traffic to the WordPress Pods.

---

## Kubernetes Service Configuration

WordPress uses a NodePort Service.

Manifest:

```text
manifests/wordpress/wordpress-service.yaml
```

Expected structure:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: wordpress-service
  namespace: wordpress
spec:
  type: NodePort
  selector:
    app: wordpress
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
```

Important values:

| Field | Value | Meaning |
|---|---:|---|
| `type` | `NodePort` | Exposes the Service on each node |
| `port` | `80` | Internal Service port |
| `targetPort` | `80` | WordPress container port |
| `nodePort` | `30080` | Port exposed on EC2 nodes |

---

## AWS Target Group Design

The Target Group was created with:

```text
Target type: Instances
Protocol: HTTP
Port: 30080
Health check path: /wp-includes/images/blank.gif
Health check port: traffic port
Success code: 200
```

The targets should be the EC2 worker nodes.

In this lab, the ALB sends traffic to:

```text
EC2 worker node :30080
```

Then the Kubernetes NodePort Service forwards traffic to the WordPress Pods.

---

## Why the Target Port Must Be 30080

A major troubleshooting issue happened when the Target Group registered the EC2 instances on port `80`.

That was wrong for this project.

The WordPress Pods listen on container port `80`, but the ALB does not talk directly to the Pods.

The ALB talks to the EC2 instances.

The Kubernetes Service exposes WordPress on the nodes through:

```text
NodePort 30080
```

So the Target Group must target:

```text
EC2 instance :30080
```

not:

```text
EC2 instance :80
```

Correct:

```text
ALB Target Group → EC2 instances :30080
```

Wrong:

```text
ALB Target Group → EC2 instances :80
```

The wrong configuration caused health check timeouts.

---

## Health Check Path

The Target Group health check should not use:

```text
/
```

WordPress can redirect `/` depending on `siteurl` and `home`.

This can return:

```text
301 Moved Permanently
```

or redirect to a URL that is not suitable for health checking.

The project used a static WordPress file:

```text
/wp-includes/images/blank.gif
```

This file is served directly by Apache and avoids:

- WordPress PHP application logic.
- Database access.
- Login/session logic.
- Canonical URL redirects.
- `siteurl` and `home` mismatch issues.

This same path was also used earlier for Kubernetes readiness and startup probes.

---

## Security Group Design

### ALB Security Group

Inbound rule:

```text
HTTP 80 from 0.0.0.0/0
```

This allows users to reach the ALB.

### Worker Node Security Group

Inbound rule:

```text
TCP 30080 from the ALB Security Group
```

This is better than opening NodePort `30080` to the whole internet.

Recommended pattern:

```text
Users → ALB SG :80
ALB SG → Worker node SG :30080
```

---

## WordPress URL Redirect Issue

After switching access from NodePort to ALB, WordPress initially redirected users to the old NodePort URL.

Example problem:

```text
HTTP/1.1 301 Moved Permanently
Location: http://<alb-dns-name>:30080/
```

or:

```text
Location: http://<node-ip>:30080/
```

This happened because WordPress stores its site URL in the database:

```text
wp_options.siteurl
wp_options.home
```

These values were originally set while accessing WordPress through NodePort.

After the ALB was created, they had to be updated.

---

## Updating WordPress `siteurl` and `home`

Retrieve the PXC root password:

```bash
ROOT_PASSWORD=$(kubectl -n pxc get secret wordpress-pxc-pxc-db-secrets \
  -o jsonpath='{.data.root}' | base64 --decode)
```

Set the ALB URL:

```bash
ALB_URL="http://wordpress-alb-518857326.us-east-2.elb.amazonaws.com"
```

Update WordPress URLs:

```bash
kubectl -n pxc exec -i wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -uroot -p"$ROOT_PASSWORD" wordpress <<EOF
UPDATE wp_options
SET option_value='${ALB_URL}'
WHERE option_name IN ('siteurl','home');

SELECT option_name, option_value
FROM wp_options
WHERE option_name IN ('siteurl','home');
EOF
```

After this update, WordPress stopped redirecting to NodePort and started serving correctly through the ALB DNS name.

---

## Commands Used

### Verify WordPress Service

```bash
kubectl get svc wordpress-service -n wordpress -o wide
```

Expected:

```text
wordpress-service   NodePort   80:30080/TCP
```

---

### Verify WordPress Endpoints

```bash
kubectl get endpointslices.discovery.k8s.io -n wordpress
```

Expected:

```text
wordpress-service endpoint slice includes WordPress Pod IPs
```

---

### Test NodePort Internally from the VPC

```bash
curl -I --max-time 10 http://<worker-private-ip>:30080/wp-includes/images/blank.gif
```

Expected:

```text
HTTP/1.1 200 OK
```

This proves the NodePort works from inside the VPC.

---

### Test ALB Static Health Path

```bash
curl -I --max-time 10 \
  http://wordpress-alb-518857326.us-east-2.elb.amazonaws.com/wp-includes/images/blank.gif
```

Expected:

```text
HTTP/1.1 200 OK
```

---

### Test ALB Home Page

```bash
curl -I --max-time 10 \
  http://wordpress-alb-518857326.us-east-2.elb.amazonaws.com/
```

Expected:

```text
HTTP/1.1 200 OK
```

---

## Screenshots

### Target Group for NodePort

![ALB Target Group NodePort](../screenshots/51-alb-target-group-nodeport.png)

This screenshot shows the Target Group configured for NodePort-based access.

---

### ALB Listener Created

![ALB Listener Created](../screenshots/52-alb-created-listener.png)

This screenshot shows the ALB listener forwarding HTTP traffic to the WordPress Target Group.

---

### Final ALB WordPress 200 OK

![ALB WordPress 200 OK](../screenshots/final-05-alb-wordpress-200-ok.png)

This screenshot proves that the ALB returned `HTTP/1.1 200 OK`.

---

### WordPress Home via ALB

![WordPress Home via ALB](../screenshots/final-06-wordpress-home-via-alb.png)

This screenshot proves that the WordPress home page was reachable through the ALB DNS name.

---

### WordPress Admin Dashboard

![WordPress Admin Dashboard](../screenshots/final-07-wordpress-admin-dashboard.png)

This screenshot proves that the WordPress admin dashboard was accessible after fixing the URL and session issues.

---

### ALB Target Group Healthy

![ALB Target Group Healthy](../screenshots/final-10-alb-target-group-healthy.png)

This screenshot validates that the ALB Target Group targets were healthy on the correct NodePort.

---

## What This Phase Proved

This phase proved that WordPress could be exposed through AWS ALB while still using Kubernetes NodePort internally.

It confirmed:

```text
The WordPress Service exposed NodePort 30080.
The ALB Target Group forwarded traffic to EC2 nodes on port 30080.
The health check path returned 200.
The Target Group became healthy.
WordPress siteurl/home were updated to the ALB URL.
The WordPress home page opened from the browser.
The WordPress admin dashboard was accessible.
```

---

## Lab vs Production

### Lab Design

```text
Manual AWS ALB
Target Group: EC2 instances
Target port: 30080
Kubernetes Service: NodePort
HTTP only
```

This was suitable because the lab did not use node autoscaling.

### Production Recommendation

For production, consider:

```text
AWS Load Balancer Controller
Kubernetes Ingress
HTTPS with ACM certificate
ExternalDNS
WAF if required
Target Group stickiness if needed
More than two worker nodes
```

If nodes are dynamic, manual Target Group registration becomes harder to maintain.

---

## Notes Not Covered in the Main README

The main README summarizes ALB exposure, but this document captures the practical issues.

Important details:

- The project used manual ALB, not Ingress.
- The ALB listens on HTTP port 80 only in this lab.
- HTTPS was not configured.
- The Target Group must use port 30080.
- Health check path `/` was not reliable because of WordPress redirects.
- The static health path `/wp-includes/images/blank.gif` solved the health check issue.
- WordPress `siteurl` and `home` had to be updated after moving behind ALB.
- The old NodePort URL may stay cached in the browser, so Incognito or hard refresh can help.

---

## Troubleshooting Notes

### 1. Target Group Unhealthy Because Port Is Wrong

Symptom:

```text
Target Group health check times out
Targets registered on port 80
```

Cause:

```text
ALB was checking EC2 instances on port 80 instead of NodePort 30080.
```

Fix:

```text
Deregister the targets.
Register worker nodes again using port 30080.
```

---

### 2. Health Check Fails on `/`

Symptom:

```text
curl -I http://<node-ip>:30080/
HTTP/1.1 301 Moved Permanently
```

Cause:

```text
WordPress redirects `/` based on siteurl/home.
```

Fix:

```text
Use /wp-includes/images/blank.gif as the health check path.
```

---

### 3. ALB Works with Static File but Browser Is Slow or Redirects

Check:

```bash
curl -I --max-time 10 http://<alb-dns>/
```

If it returns `301` to a NodePort URL, update WordPress:

```sql
UPDATE wp_options
SET option_value='http://<alb-dns>'
WHERE option_name IN ('siteurl','home');
```

---

### 4. NodePort Works Internally but Public IP Times Out

This can happen if the worker node Security Group does not allow external access to port `30080`.

For the final ALB setup, the better rule is:

```text
Allow TCP 30080 from ALB Security Group only.
```

Not from the whole internet.

---

### 5. Browser Still Opens Old NodePort URL

Possible cause:

```text
Browser cached the old redirect.
```

Fix:

```text
Open Incognito window.
Clear browser cache.
Use Ctrl + F5.
Check siteurl/home in the database.
```

---

### 6. WordPress Admin Session Logs Out

This was not caused by ALB itself.

It was caused by WordPress replicas using inconsistent auth keys/salts.

That issue was fixed by adding a Kubernetes Secret containing fixed WordPress auth keys and salts, then injecting them into the WordPress Deployment.

That fix is documented in the WordPress session troubleshooting section.

---

## References

AWS references:

- [Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Target Groups for Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html)
- [Health Checks for Target Groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
- [Security Groups for Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-update-security-groups.html)

Kubernetes references:

- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Service Type NodePort](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport)

WordPress references:

- [Changing the Site URL](https://wordpress.org/documentation/article/changing-the-site-url/)
- [WordPress Administration over HTTPS](https://wordpress.org/documentation/article/administration-over-ssl/)  
  Note: HTTPS was not implemented in this lab, but this is useful for future production improvement.
