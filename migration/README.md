# Migration Artifacts

The real SQL dump file (`wordpress-before-pxc.sql`) is intentionally not committed to the public repository because it may contain application data, users, emails, password hashes, and environment-specific URLs.

Recommended local dump command used during the project:

```bash
kubectl exec -n wordpress mysql-0 -- sh -c   'mysqldump -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" --no-tablespaces --skip-add-locks wordpress'   > wordpress-before-pxc.sql
```

Import into PXC:

```bash
ROOT_PASSWORD=$(kubectl -n pxc get secret wordpress-pxc-pxc-db-secrets -o jsonpath='{.data.root}' | base64 --decode)

kubectl -n pxc exec -i wordpress-pxc-pxc-db-pxc-0 -c pxc -- mysql   -uroot -p"$ROOT_PASSWORD" wordpress < wordpress-before-pxc.sql
```
