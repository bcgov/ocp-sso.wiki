The following steps show as an example on making changes to an immutable field statefulset by recreating a new instance. As an example, we will increase the capacity for database. This requires a full outage and was performed when the app had already run out of space. 

Note that this is a sample on the `test` namespace!

- Navigate to the correct project and scale down the front-end app 
```
oc project devops-sso-test
oc scale dc sso-test --replicas=0
```

- Use backup-container to make an immediate backup
```shell
oc get pods | grep bkup
oc rsh <bkup_pod>
[pod]$ ./backup.sh -1
# if needed, verify the backup by starting a new postgres pod and service
[pod]$ ./backup.sh -r <service_name>:5432/<db_name>
[pod]$ exit
```

- Scale down statefulset
```
oc patch statefulset sso-pgsql-test -p '{"spec":{"replicas": 0}}'
```

- Cover your butt..  (with appropriate privileges, set the PV to `Retain` in case we need it)
```
for n in $(oc get pv | grep postgresql-sso-pgsql-test | awk '{print $1}'); do oc patch pv $n -p '{"spec":{"persistentVolumeReclaimPolicy": "Retain"}}' ;done 
```

- Delete pvcs, configmaps, and anything that tracks the status of the statefulset
```
oc get all,configmaps,pvcs,secrets -l "cluster-name=sso-pgsql-test"

oc delete pvc postgresql-sso-pgsql-test-0
oc delete pvc postgresql-sso-pgsql-test-1
oc delete pvc postgresql-sso-pgsql-test-2

oc delete configmap sso-pgsql-test-config
oc delete configmap sso-pgsql-test-leader
```

- Increase statefulset size by removing, updating, and recreating the element
```
oc get statefulset sso-pgsql-test -o yaml --export > ss.yml
sed -i "s/storage\: 1Gi/storage\: 5Gi/g" ss.yml
oc delete statefulset sso-pgsql-test
oc apply -f ss.yml
```

- Spin up the statefulset with brand new data
```
oc patch statefulset sso-pgsql-test -p '{"spec":{"replicas": 3}}'
```

- Restore data into running pod and verify
```shell
oc rsh <bkup_pod>
# double check in the secret for var values
[pod]$ ./backup.sh -r <service_name>:5432/<db_name>
[pod]$ exit

# verify all replicas are synced up already
oc rsh sso-pgsql-test-0
[pod]$ patronictl list
```

- Spin up SSO app
```
oc scale dc sso-test --replicas=3
```

- Post Migration / Cleanup - Remove the old PV's
```
for n in $(oc get pv  | grep devops-sso-test | grep Retain  | grep Released); do oc delete pv $n ;done 
```
