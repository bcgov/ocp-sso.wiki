# Prerequisite
- cloned repository
- `oc` command line
- `node` 8+

# Source of truth
To check out how the pipeline for our current KeyCloak instances, refer to the Jenkinsfile for the build and deployment scripts. If you need to standup your own service, follow the steps below.

# Build
- run the build script in `.pipeline`
  ```
  cd .pipeline && npmw build -- --pr=0 --dev-mode=true
  ```

# Deployment
- run the deployment script in `.pipeline`
  ```
  cd .pipeline && npmw deploy -- --pr=0 --env=<env>
  ```

# Switch Patroni/PostgreSQL cluster
- Scale SSO/Patroni app to 0
  ```
  oc -n <namespace> scale --replicas=0 dc/<dc-name>
  oc -n <namespace> scale --replicas=0 statefulset/<statefulset-name>
  ```
- Remove PVC (and let be recreated again)
  ```
  oc -n <namespace> delete pvc -l statefulset=<statefulset-name>
  ```
- Update Cluster reference
  ```
  oc -n <namespace> set env --overwrite statefulset/<statefulset-name> 'PATRONI_KUBERNETES_LABELS={application: patroni-persistent, cluster-name: patroni-persistent}' 'PATRONI_SCOPE=patroni-persistent'
  
  # manually update secrets to match existing cluster configuration
  # update statefulset.spec.template.metadata.labels
  ```
- Startup 1 replica
  ```
  oc -n <namespace> scale --replicas=1 statefulset/<statefulset-name>
  ```
- Wait fore replicate to be bootstrapped
  ```
  # check "state" = "running" . and "Lag in MB" = 0
  ```
- Stop new cluster
  ```
  oc -n <namespace> scale --replicas=0 statefulset/<statefulset-name>
  ```
- Update cluster ConfigMap to match previous cluster
  ```
  oc -n <namespace> annotate configmap/<configmap-name> 'initialize=??'
  ```
- Restore original statefulset configuration
  ```
  cd .pipeline && npmw deploy -- --pr=0 --env=<env>
  ```