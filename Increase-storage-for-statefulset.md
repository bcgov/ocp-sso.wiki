The following steps were taken to increase the capacity for the Postgres/Patroni statefulset. This requires a full outage and was performed when the app had already run out of space. 

Note that this is a sample on the `test` namespace!

- Navigate to the correct project and scale down the front-end app 
```
[local-machine]# oc project devops-sso-test
[local-machine]# oc scale dc sso-test --replicas=0
```

- Backup the entire pgdata directory 
```
[local-machine]# oc rsh sso-pgsql-test-0
$ tar -czf backup.tar.gz pgdata/
```

- Collect backup dir
```
[local-machine]# mkdir ssobackup-test
[local-machine]# cd ssobackup-test
[local-machine]# oc rsync sso-pgsql-test-0:/home/postgres/backup.tar.gz .
```

- Scale down statefulset
```
[local-machine]# oc patch statefulset sso-pgsql-test -p '{"spec":{"replicas": 0}}'
```

- Cover your butt..  (with appropriate privileges, set the PV to `Retain` in case we need it)
```
[local-machine]# for n in $(oc get pv | grep postgresql-sso-pgsql-test | awk '{print $1}'); do oc patch pv $n -p '{"spec":{"persistentVolumeReclaimPolicy": "Retain"}}' ;done 
```

- Delete pvcs 
```
[local-machine]# oc delete pvc postgresql-sso-pgsql-test-0
[local-machine]# oc delete pvc postgresql-sso-pgsql-test-1
[local-machine]# oc delete pvc postgresql-sso-pgsql-test-2
```

- Increase statefulset size by removing, updating, and recreating the element
```
[local-machine]# oc get  statefulset sso-pgsql-test -o yaml --export  > ss.yml
[local-machine]# sed -i "s/storage\: 1Gi/storage\: 5Gi/g" ss.yml
[local-machine]# oc delete statefulset sso-pgsql-test
[local-machine]# oc apply -f ss.yml

```

- Run a single instance of the database to seed the data

```
[local-machine]# oc patch statefulset sso-pgsql-test -p '{"spec":{"replicas": 1}}'
```

- Copy data into running pod
```
[local-machine]# oc cp backup.tar.gz sso-pgsql-test-0:/home/postgres/backup.tar.gz
```

- Disable cluster management and seed data
```
[local-machine]# oc rsh sso-pgsql-test-0
$ patronictl pause
$ rm -rf /home/postgres/pgdata/pgroot
$ tar --strip-components=1 -xvzf backup.tar.gz -C /home/postgres/pgdata/
```

- Deploy new pod (the last one is locking a process)
```
[local-machine]# oc delete pod sso-pgsql-test-0
[local-machine]# oc rsh sso-pgsql-test-0
$ patronictl resume
$ patronictl list
```

- Deploy replicas
```
[local-machine]# oc patch statefulset sso-pgsql-test -p '{"spec":{"replicas": 3}}'
[local-machine]# oc rsh sso-pgsql-test-0
$ patronictl list
+----------------+------------------+----------------+--------+---------+-----+-----------+
|    Cluster     |      Member      |      Host      |  Role  |  State  |  TL | Lag in MB |
+----------------+------------------+----------------+--------+---------+-----+-----------+
| sso-pgsql-test | sso-pgsql-test-0 | 172.51.109.166 | Leader | running | 106 |         0 |
| sso-pgsql-test | sso-pgsql-test-1 | 172.51.64.157  |        | running | 106 |         0 |
| sso-pgsql-test | sso-pgsql-test-2 |  172.51.3.132  |        | running | 106 |         0 |
+----------------+------------------+----------------+--------+---------+-----+-----------+
```

- Clean up backup file
```
$ rm /home/postgres/backup.tar.gz
```

- Spin up SSO app
```
[local-machine]# oc scale dc sso-test --replicas=3
```



- Post Migration / Cleanup - Remove the old PV's
```
[local-machine]# for n in $(oc get pv  | grep devops-sso-test | grep Retain  | grep Released); do oc delete pv $n ;done 
```
