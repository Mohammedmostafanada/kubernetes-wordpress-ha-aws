# 07 — Database Migration: From MySQL StatefulSet to Percona XtraDB Cluster

This phase documents one of the most important parts of the project: migrating the WordPress database from the original single-node MySQL StatefulSet into the new Percona XtraDB Cluster.

The project did not start directly with Percona.  
It started with a simple MySQL StatefulSet to make the application work first.  
After WordPress had real data, posts, pages, settings, and users, the database was migrated into PXC.

This made the migration realistic instead of deploying an empty database.

---

## Goal

The goal of this phase is to migrate the existing WordPress data from:

```text
Old MySQL StatefulSet
```

to:

```text
Percona XtraDB Cluster
```

without losing the existing WordPress content.

This includes:

- Creating proof data inside WordPress before migration.
- Exporting the old MySQL database using `mysqldump`.
- Fixing dump issues related to privileges and PXC strict mode.
- Importing the dump into PXC.
- Verifying tables and WordPress data inside PXC.
- Updating WordPress to use the PXC HAProxy Service.
- Confirming the old data still appears from the browser.
- Proving the old MySQL database was no longer serving the site.

---

## Why This Phase Matters

Migration is usually one of the riskiest parts of any infrastructure project.

It is easy to create a new database cluster, but the real challenge is moving existing application data into it safely.

This phase proves that:

```text
The old WordPress data was exported.
The data was imported into PXC.
WordPress was switched to the new database endpoint.
The site still showed the same content after migration.
```

This is what makes the project more valuable than a simple fresh installation.

---

## Migration Strategy

The project used a simple and clear migration strategy:

```text
1. Keep the old MySQL StatefulSet running.
2. Create test WordPress content.
3. Create a SQL dump from old MySQL.
4. Prepare a matching database and user in PXC.
5. Import the SQL dump into PXC.
6. Verify tables and data inside PXC.
7. Update WordPress DB_HOST to the PXC HAProxy Service.
8. Restart WordPress Pods.
9. Confirm the site still works.
10. Isolate the old MySQL database to prove WordPress is using PXC.
```

---

## Architecture Before Migration

Before migration, WordPress used the baseline MySQL StatefulSet:

```text
WordPress Pods
  ↓
mysql-headless Service
  ↓
mysql-0 Pod
  ↓
EBS PVC
```

The Deployment used:

```text
WORDPRESS_DB_HOST=mysql-headless
```

---

## Architecture After Migration

After migration, WordPress used the Percona HAProxy Service:

```text
WordPress Pods
  ↓
wordpress-pxc-pxc-db-haproxy.pxc.svc.cluster.local
  ↓
Percona HAProxy
  ↓
Percona XtraDB Cluster
```

The Deployment was changed to:

```text
WORDPRESS_DB_HOST=wordpress-pxc-pxc-db-haproxy.pxc.svc.cluster.local
```

This moved the application from the old MySQL database to the new PXC database.

---

## Proof Data Before Migration

Before taking the dump, real WordPress content was created.

Examples:

```text
Project page
Migration test post
WordPress site settings
Admin user
```

This proof data was important because it allowed the migration to be verified visually and from the database.

If the migration worked, the same pages and posts should appear after switching WordPress to PXC.

---

## Screenshots Before Migration

### WordPress Login Page

![WordPress Login Page](../screenshots/27-wordpress-login-page.png)

This screenshot shows WordPress before the migration process.

> If the repository still contains the older screenshot name with spaces, rename it from `27- wordpress login page.png` to `27-wordpress-login-page.png`.

---

### Project Page Before Migration

![Project Page Before Migration](../screenshots/27-wordpress-project-page-before-migration.png)

This screenshot shows the project page that was created before migrating the database.

---

### Migration Post Before Migration

![Migration Post Before Migration](../screenshots/28-wordpress-migration-post-before-migration.png)

This screenshot shows the migration test post used to prove that content survived the database migration.

---

### WordPress Settings Before Migration

![WordPress Settings Before Migration](../screenshots/29-wordpress-settings-before-migration.png)

This screenshot documents WordPress settings before moving the database to PXC.

---

### Old MySQL Data Before Migration

![Old MySQL Data Before Migration](../screenshots/30-old-mysql-data-before-migration.png)

This screenshot shows that the original MySQL database contained real WordPress data before the dump.

---

## Exporting the Old MySQL Database

The database was exported from the original MySQL Pod:

```text
mysql-0
```

The initial dump attempt showed an important issue.

A normal dump command can include statements or metadata that are not compatible with the migration target or not allowed by the source user's privileges.

The final working dump command used safer flags:

```bash
kubectl exec -n wordpress mysql-0 -- sh -c 'mysqldump \
  --single-transaction \
  --quick \
  --skip-lock-tables \
  --skip-add-locks \
  --no-tablespaces \
  -uroot \
  -p"$MYSQL_ROOT_PASSWORD" \
  "$MYSQL_DATABASE"' > wordpress-before-pxc.sql
```

---

## Why These Dump Flags Were Used

### `--single-transaction`

This creates a consistent dump for InnoDB tables without locking all tables.

It is useful when dumping an active database.

---

### `--quick`

This streams rows instead of loading the full result into memory.

That is safer for larger databases.

---

### `--skip-lock-tables`

This avoids adding table locking behavior during the dump.

This was important because lock statements caused problems when importing into PXC.

---

### `--skip-add-locks`

This prevents the dump from adding `LOCK TABLES` statements around inserts.

This was required because PXC strict mode rejected those lock statements.

---

### `--no-tablespaces`

This avoids dumping tablespace metadata.

This fixed the earlier error related to missing `PROCESS` privilege.

---

## Verifying the Dump File

After creating the dump, the file was checked:

```bash
ls -lh wordpress-before-pxc.sql
tail -10 wordpress-before-pxc.sql
grep -c "^-- Table structure for table" wordpress-before-pxc.sql
```

Expected signs of a healthy dump:

```text
The file is not empty.
The tail output shows Dump completed.
The table count matches the WordPress tables.
```

---

## Screenshot: Dump Created

![MySQL Dump Created](../screenshots/31-mysql-dump-created.png)

This screenshot documents the successful creation of the SQL dump file.

---

## Preparing PXC for Import

Before importing, the PXC root password was retrieved:

```bash
ROOT_PASSWORD=$(kubectl -n pxc get secret wordpress-pxc-pxc-db-secrets \
  -o jsonpath='{.data.root}' | base64 --decode)
```

The original database name, user, and password were retrieved from the old MySQL Secret:

```bash
OLD_DB=$(kubectl -n wordpress get secret mysql-secret \
  -o jsonpath='{.data.MYSQL_DATABASE}' | base64 --decode)

OLD_USER=$(kubectl -n wordpress get secret mysql-secret \
  -o jsonpath='{.data.MYSQL_USER}' | base64 --decode)

OLD_PASS=$(kubectl -n wordpress get secret mysql-secret \
  -o jsonpath='{.data.MYSQL_PASSWORD}' | base64 --decode)
```

Then the target database and user were prepared inside PXC:

```bash
kubectl -n pxc exec -i wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -uroot -p"$ROOT_PASSWORD" <<EOF
DROP DATABASE IF EXISTS \`$OLD_DB\`;
CREATE DATABASE \`$OLD_DB\` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS '$OLD_USER'@'%' IDENTIFIED BY '$OLD_PASS';
GRANT ALL PRIVILEGES ON \`$OLD_DB\`.* TO '$OLD_USER'@'%';
FLUSH PRIVILEGES;
EOF
```

This made the PXC database compatible with the existing WordPress configuration.

---

## Importing the Dump Into PXC

The dump was imported into PXC:

```bash
time kubectl -n pxc exec -i wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -uroot \
  -p"$ROOT_PASSWORD" \
  "$OLD_DB" < wordpress-before-pxc.sql
```

A successful import returned exit code `0`.

---

## Verifying the Data Inside PXC

After the import, the PXC database was checked:

```bash
kubectl -n pxc exec -it wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -uroot -p"$ROOT_PASSWORD" \
  "$OLD_DB" \
  -e "
SHOW TABLES;

SELECT option_name, option_value
FROM wp_options
WHERE option_name IN ('blogname', 'blogdescription', 'admin_email', 'siteurl', 'home');

SELECT ID, user_login, user_email
FROM wp_users;

SELECT ID, post_title, post_status, post_type
FROM wp_posts
WHERE post_type IN ('post', 'page')
ORDER BY ID DESC
LIMIT 10;
"
```

This confirmed that:

```text
WordPress tables existed in PXC.
WordPress options were imported.
Users were imported.
Posts and pages were imported.
```

---

## Screenshot: PXC Data After Import

![PXC Data After Import](../screenshots/32-pxc-data-after-import.png)

This screenshot proves that the WordPress data was successfully imported into the PXC database.

---

## Switching WordPress to PXC

After verifying the import, WordPress was switched from the old MySQL Headless Service to the PXC HAProxy Service.

The old value was:

```yaml
- name: WORDPRESS_DB_HOST
  value: mysql-headless
```

The new value became:

```yaml
- name: WORDPRESS_DB_HOST
  value: wordpress-pxc-pxc-db-haproxy.pxc.svc.cluster.local
```

The final manifest is stored here:

```text
manifests/wordpress/wordpress-deployment.yaml
```

After applying the deployment:

```bash
kubectl apply -f manifests/wordpress/wordpress-deployment.yaml
kubectl rollout restart deployment wordpress -n wordpress
kubectl rollout status deployment wordpress -n wordpress
```

Verification:

```bash
kubectl exec -n wordpress deploy/wordpress -- printenv | grep WORDPRESS_DB_HOST
```

Expected:

```text
WORDPRESS_DB_HOST=wordpress-pxc-pxc-db-haproxy.pxc.svc.cluster.local
```

---

## Screenshots After Switching WordPress to PXC

### WordPress Connected to PXC

![WordPress Connected to PXC](../screenshots/33-wordpress-connected-to-pxc.png)

This screenshot shows WordPress after the database host was changed to the PXC HAProxy Service.

---

### WordPress Post After PXC Migration

![WordPress Post After PXC Migration](../screenshots/34-wordpress-post-after-pxc-migration.png)

This screenshot proves that the migration test post still existed after switching to PXC.

---

### WordPress DB Host PXC

![WordPress DB Host PXC](../screenshots/35-wordpress-db-host-pxc.png)

This screenshot verifies that WordPress was configured to use the PXC HAProxy Service.

---

### PXC WordPress Data Verification

![PXC WordPress Data Verification](../screenshots/36-pxc-wordpress-data-verification.png)

This screenshot validates the imported WordPress data directly inside PXC.

---

## Proving the Old MySQL Was No Longer Used

A strong migration proof is not only showing that the new database works.

The project also isolated the old MySQL database and confirmed that WordPress still worked.

This proved that WordPress was no longer depending on:

```text
mysql-headless
```

and was instead using:

```text
wordpress-pxc-pxc-db-haproxy.pxc.svc.cluster.local
```

### Old MySQL Isolated

![Old MySQL Isolated](../screenshots/38-old-mysql-isolated.png)

This screenshot shows the old MySQL layer being isolated after the migration.

---

### WordPress Working After Old MySQL Isolation

![WordPress Working After Old MySQL Isolation](../screenshots/39-wordpress-working-after-old-mysql-isolation.png)

This screenshot proves that WordPress continued working even after the old MySQL database was isolated.

---

## Important Migration Issues and Fixes

### 1. `PROCESS` Privilege Error During Dump

The first dump attempt produced an error similar to:

```text
Access denied; you need (at least one of) the PROCESS privilege(s) for this operation
```

This happened when `mysqldump` attempted to dump tablespace information.

Fix:

```text
--no-tablespaces
```

This removed the need for the `PROCESS` privilege.

---

### 2. PXC Strict Mode Rejected `LOCK TABLES`

During import, PXC rejected lock statements:

```text
Percona-XtraDB-Cluster prohibits use of LOCK TABLE/FLUSH TABLE
with pxc_strict_mode = ENFORCING
```

This happened because the dump included locking statements that were not allowed in PXC strict mode.

Fix:

```text
--skip-lock-tables
--skip-add-locks
```

A new clean dump was created and then imported successfully.

---

### 3. Partial Import Cleanup

One failed import created only part of the database.

The fix was to clean the partial database and import again:

```sql
DROP DATABASE IF EXISTS `wordpress`;
CREATE DATABASE `wordpress` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Then the clean dump was imported again.

---

### 4. Empty or Missing Shell Variables

During troubleshooting, some commands failed when variables such as `ROOT_PASSWORD` or `OLD_DB` were not set in the current shell session.

The fix was to re-export the variables before running database commands.

Example:

```bash
echo "DB=$OLD_DB USER=$OLD_USER"
```

This was used as a quick safety check before import.

---

## Security Note About the Dump File

The SQL dump file should not be committed to GitHub.

The file may contain:

- WordPress users.
- Email addresses.
- Password hashes.
- Site settings.
- Posts or private content.

The project keeps the migration commands in:

```text
migration/README.md
```

but does not commit the real dump file.

Recommended `.gitignore` rule:

```text
*.sql
```

---

## What This Phase Proved

This phase proved that the database migration was successful.

It confirmed:

```text
The old MySQL database contained real WordPress data.
The dump was created successfully.
The dump was cleaned to be compatible with PXC.
The data was imported into PXC.
WordPress was switched to the PXC HAProxy Service.
The old pages and posts still existed.
The old MySQL database was no longer required by WordPress.
```

This completed the move from the baseline database to the operator-managed database cluster.

---

## Notes Not Covered in the Main README

The main README summarizes the migration, but this document captures the details that matter during real troubleshooting.

Important notes:

- The migration was done after creating real WordPress content.
- The PXC cluster was first created as a single-node migration target.
- The database user and password were preserved so WordPress did not need a new application credential.
- `mysqldump` flags were critical to avoid import failures.
- The old MySQL database was isolated after migration as proof.
- The real dump file is intentionally excluded from the repository.

---

## Troubleshooting Notes

### 1. Import Hangs or Appears Stuck

Check the process list inside PXC:

```bash
kubectl -n pxc exec -it wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -uroot -p"$ROOT_PASSWORD" \
  -e "SHOW PROCESSLIST;"
```

If the import failed earlier, check how many tables were imported:

```bash
kubectl -n pxc exec -it wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -uroot -p"$ROOT_PASSWORD" wordpress \
  -e "SHOW TABLES;"
```

If only a few tables exist, clean the partial database and import again.

---

### 2. WordPress Shows Database Connection Error After Switch

Check the WordPress environment:

```bash
kubectl exec -n wordpress deploy/wordpress -- printenv | grep WORDPRESS_DB
```

Expected:

```text
WORDPRESS_DB_HOST=wordpress-pxc-pxc-db-haproxy.pxc.svc.cluster.local
```

Then test database connectivity from a temporary MySQL client Pod.

---

### 3. WordPress Still Redirects to Old URL

After switching external access later to ALB, WordPress may still have old `siteurl` and `home` values.

Check:

```bash
kubectl -n pxc exec -i wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql \
  -uroot -p"$ROOT_PASSWORD" wordpress \
  -e "SELECT option_name, option_value FROM wp_options WHERE option_name IN ('siteurl','home');"
```

Update them only when the ALB phase is reached.

---

### 4. Do Not Import the Dump Into Every PXC Node

PXC is one cluster.

The dump should be imported once into the cluster.

Do not manually import the same dump into every PXC Pod.

When the cluster is scaled later, the new nodes synchronize from the cluster.

---

## References

Official references:

- [MySQL mysqldump documentation](https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html)
- [Percona XtraDB Cluster 8.4 Quickstart Overview](https://docs.percona.com/percona-xtradb-cluster/8.4/quickstart-overview.html)
- [Percona Operator for MySQL — Design and architecture](https://docs.percona.com/percona-operator-for-mysql/pxc/architecture.html)
- [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes exec command reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/)

Project notes:

- The real SQL dump file was used locally for migration only and should not be committed.
- The migration workflow is documented in `migration/README.md`.
