- Create git repository to hold configuration data for cluster
- Go to master node UI and run configure job -> cluster configuration -> point git repository
- Place `.dorm_cluster.yaml` file in git repo root:

```yaml
env:
  # global cluster configuration
  # available in all services
  global:
    db_host: foo_bar
    db_name: database
    db_user: app
    db_pass: secret 
  # service specific configuration
  services:
    auth:
      port: 8080
      debug: true
    api:
      port: 443
      debug: false
```

In service auth, configuration will be available as following environment variables:

```
  DORM_CLUSTER_GLOBAL_DB_HOST
  DORM_CLUSTER_GLOBAL_DB_NAME
  DORM_CLUSTER_GLOBAL_DB_USER
  DORM_CLUSTER_GLOBAL_DB_PASS
  DORM_SERVICE_AUTH_DEBUG
```

The same logic for service api:

```
  DORM_CLUSTER_GLOBAL_DB_HOST
  DORM_CLUSTER_GLOBAL_DB_NAME
  DORM_CLUSTER_GLOBAL_DB_USER
  DORM_CLUSTER_GLOBAL_DB_PASS
  DORM_SERVICE_API_DEBUG
```



Wait till dorm sync all changes across a cluster