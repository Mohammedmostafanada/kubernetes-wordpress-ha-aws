# 03 - MySQL StatefulSet

## Purpose

This phase deploys MySQL inside Kubernetes as a StatefulSet with persistent storage.

MySQL is the database backend for WordPress, so it needs stable storage, stable identity, and safe health checks.

## Why StatefulSet for MySQL?

MySQL is a stateful application.

Unlike stateless applications, a database must keep its data even if the Pod is restarted or recreated.

A StatefulSet is used because it provides:

- Stable Pod name
- Stable network identity
- Stable PersistentVolumeClaim
- Ordered deployment and termination behavior

In this project, MySQL runs as a single replica:

~~~text
mysql-0
~~~

The single replica design provides persistence, but it does not provide full database high availability.

For true MySQL high availability, a MySQL cluster/operator would be required.

## Resources Created

The MySQL phase includes the following Kubernetes resources:

~~~text
Namespace: wordpress
Secret: mysql-secret
StorageClass: mysql-ebs-gp3
Service: mysql-headless
StatefulSet: mysql
Pod: mysql-0
PVC: mysql-data-mysql-0
~~~

## MySQL Secret

The MySQL credentials were stored in a Kubernetes Secret named:

~~~text
mysql-secret
~~~

The Secret contains:

~~~text
MYSQL_ROOT_PASSWORD
MYSQL_DATABASE
MYSQL_USER
MYSQL_PASSWORD
~~~

The Secret was created using kubectl instead of storing real passwords directly in the GitHub repository.

This avoids exposing sensitive credentials in YAML files.

## Why Not Store Passwords in the StatefulSet?

Passwords should not be written directly inside the StatefulSet manifest.

Instead, the StatefulSet reads the values from the Kubernetes Secret using secretKeyRef.

Example:

~~~yaml
valueFrom:
  secretKeyRef:
    name: mysql-secret
    key: MYSQL_PASSWORD
~~~

This keeps the manifest reusable and avoids hardcoding credentials.

## MySQL Storage

MySQL uses EBS-backed persistent storage.

The StorageClass used for MySQL is:

~~~text
mysql-ebs-gp3
~~~

The MySQL StatefulSet uses volumeClaimTemplates to create a PersistentVolumeClaim automatically.

The created PVC is:

~~~text
mysql-data-mysql-0
~~~

This PVC is mounted inside the MySQL container at:

~~~text
/var/lib/mysql
~~~

This is the directory where MySQL stores its database files.

## PVC and PV Verification

The PVC was verified using:

~~~bash
kubectl get pods,pvc -n wordpress
kubectl get pv
kubectl describe pvc mysql-data-mysql-0 -n wordpress
~~~

The PVC was successfully bound:

~~~text
mysql-data-mysql-0   Bound   10Gi   RWO   mysql-ebs-gp3
~~~

This confirms that Kubernetes created an EBS-backed PersistentVolume through the EBS CSI driver.

## Access Mode

The MySQL PVC uses:

~~~text
ReadWriteOnce
~~~

ReadWriteOnce means the volume can be mounted for read/write by one node at a time.

This is suitable for a single MySQL instance because multiple database Pods should not write to the same database files at the same time.

## Headless Service

A Headless Service was created for MySQL:

~~~text
mysql-headless
~~~

The Service has:

~~~yaml
clusterIP: None
~~~

This makes it a Headless Service.

A Headless Service is useful with StatefulSets because it gives stable DNS identity to StatefulSet Pods.

The MySQL Pod can be addressed as:

~~~text
mysql-0.mysql-headless.wordpress.svc.cluster.local
~~~

In this project, the same Headless Service is also used as the database endpoint for WordPress because MySQL is running as a single replica.

WordPress will connect to MySQL using:

~~~text
mysql-headless
~~~

## Service Endpoint Verification

The Headless Service was verified using:

~~~bash
kubectl get svc -n wordpress
kubectl describe svc mysql-headless -n wordpress
~~~

After the MySQL Pod started successfully, the Service endpoint was populated:

~~~text
Endpoints: <mysql-pod-ip>:3306
~~~

This means the Service selector matched the MySQL Pod correctly.

## Health Probes

Health probes were added to improve reliability.

The MySQL container uses:

- startupProbe
- readinessProbe
- livenessProbe

## startupProbe

The startupProbe gives MySQL enough time to start.

This is important because MySQL may take some time during the first startup while initializing its data directory.

~~~yaml
startupProbe:
  exec:
    command:
      - sh
      - -c
      - mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD"
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 30
~~~

This allows MySQL up to 300 seconds to start:

~~~text
30 attempts x 10 seconds = 300 seconds
~~~

## readinessProbe

The readinessProbe checks whether MySQL is ready to accept traffic.

~~~yaml
readinessProbe:
  exec:
    command:
      - sh
      - -c
      - mysql -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SELECT 1"
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3
~~~

The query:

~~~sql
SELECT 1;
~~~

is a lightweight SQL query that does not modify data.

It confirms that MySQL is not only running, but also able to accept authentication and execute SQL queries.

## livenessProbe

The livenessProbe checks whether MySQL is still alive.

~~~yaml
livenessProbe:
  exec:
    command:
      - sh
      - -c
      - mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD"
  initialDelaySeconds: 60
  periodSeconds: 20
  timeoutSeconds: 5
  failureThreshold: 3
~~~

If this probe fails repeatedly, Kubernetes restarts the MySQL container.

The livenessProbe is configured to be less aggressive than the readinessProbe because restarting a database should not happen too quickly during temporary delays.

## Resource Requests

Resource requests were added without hard limits.

~~~yaml
resources:
  requests:
    cpu: 250m
    memory: 512Mi
~~~

CPU and memory requests help Kubernetes schedule the Pod on a suitable node.

No resource limits were added for MySQL to avoid unnecessary CPU throttling or memory-related restarts.

After adding requests, the Pod QoS class changed from:

~~~text
BestEffort
~~~

to:

~~~text
Burstable
~~~

This is better for a database workload.

## MySQL Functional Test

After the StatefulSet was deployed, MySQL was tested directly from inside the Pod.

Local MySQL test:

~~~bash
kubectl exec -n wordpress mysql-0 -- sh -c 'mysql -h 127.0.0.1 -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" -e "SELECT 1 AS mysql_ready; USE wordpress; SELECT DATABASE();"'
~~~

Service DNS test:

~~~bash
kubectl exec -n wordpress mysql-0 -- sh -c 'mysql -h mysql-headless -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" -e "SELECT 1 AS service_dns_working; USE wordpress; SELECT DATABASE();"'
~~~

The Service DNS test confirmed that the name:

~~~text
mysql-headless
~~~

resolves correctly and reaches the MySQL Pod.

This is important because WordPress will use the same database host.

## Verification Commands

The following commands were used to verify the MySQL deployment:

~~~bash
kubectl get pods -n wordpress
kubectl get pods,pvc -n wordpress
kubectl get svc -n wordpress
kubectl describe svc mysql-headless -n wordpress
kubectl describe pod mysql-0 -n wordpress
kubectl get pv
kubectl describe pvc mysql-data-mysql-0 -n wordpress
~~~

## Screenshots

### MySQL Secret

![MySQL Secret](../screenshots/04-mysql-secret-created.png)

### MySQL Headless Service

![MySQL Headless Service](../screenshots/05-mysql-headless-service.png)

### MySQL StatefulSet Running

![MySQL StatefulSet Running](../screenshots/06-mysql-statefulset-running.png)

### MySQL Health Probes

![MySQL Health Probes](../screenshots/07-mysql-health-probes.png)

### MySQL Functional Test

![MySQL Functional Test](../screenshots/08-mysql-functional-test.png)

## Result

MySQL was successfully deployed as a StatefulSet inside Kubernetes.

The database is running with:

- Persistent EBS storage
- Kubernetes Secret-based credentials
- Headless Service DNS
- Startup, readiness, and liveness probes
- Resource requests without hard limits
- Successful functional connection test

## Limitations

This setup uses a single MySQL replica.

It provides persistent storage and self-healing at the Pod level, but it does not provide full database high availability.

If the node or volume has a serious failure, database downtime may occur.

For production-grade MySQL high availability, a MySQL operator or database cluster solution should be used.

## References

- Kubernetes StorageClass Documentation: https://kubernetes.io/docs/concepts/storage/storage-classes/
- Kubernetes WordPress and MySQL Persistent Volume Example: https://kubernetes.io/docs/tutorials/stateful-application/mysql-wordpress-persistent-volume/