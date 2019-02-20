# Prerequisite
- cloned repository
- `oc` command line
- `node` 8+

# Build
- change current directory to `.pipeline`
  ```
  cd .pipeline
  ```
- run the build script
  ```
  npm run-script build -- --pr=0 --dev-mode=true
  ```

# Deployment
- change current directory to `.pipeline`
  ```
  cd .pipeline
  ```
- run the deployment script
  ```
  npm run-script deploy -- --pr=0 --dev-mode=true --env=dev
  ```
# Switch Patroni/PostgreSQL cluster
- Scale SSO/Patroni app to 0
  ```
  oc -n devops-sso-dev scale --replicas=0 dc/sso-dev-0
  oc -n devops-sso-dev scale --replicas=0 statefulset/sso-pgsql-dev-0
  ```
- Remove PVC (and let be recreated again)
  ```
  oc -n devops-sso-dev delete pvc -l statefulset=sso-pgsql-dev-0
  ```
- Update Cluster reference
  ```
  oc -n devops-sso-dev set env --overwrite statefulset/sso-pgsql-dev-0 'PATRONI_KUBERNETES_LABELS={application: patroni-persistent, cluster-name: patroni-persistent}' 'PATRONI_SCOPE=patroni-persistent'
  
  # manually update secrets to match existing cluster configration
  # update statefulset.spec.template.metadata.labels
  ```
- Startup 1 replica
  ```
  oc -n devops-sso-dev scale --replicas=1 statefulset/sso-pgsql-dev-0
  ```
- Wait fore replicate to be bootstrapped
  ```
  # check "state" = "running" . and "Lag in MB" = 0
  ```
- Stop new cluster
  ```
  oc -n devops-sso-dev scale --replicas=0 statefulset/sso-pgsql-dev-0
  ```
- Update cluster ConfigMap to match previous cluster
  ```
  oc -n devops-sso-dev annotate configmap/sso-pgsql-dev-0-config 'initialize=??'
  ```
- Restore original statefulset configuration
  ```
  npm run-script deploy -- --pr=0 --dev-mode=true --env=dev
  ```