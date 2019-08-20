# PostgreSQL

## Check number of connections
```
SELECT datname, numbackends FROM pg_stat_database;

select count(*) used from pg_stat_activity WHERE datname = 'rhsso';

```

## Check `max_connections`
```
select setting::int max_conn from pg_settings where name=$$max_connections$$;
# or 
SHOW max_connections;
```

## Find iddling connections
```
SELECT * FROM pg_stat_activity WHERE datname = 'rhsso';
SELECT state, query_start, client_addr, client_hostname, application_name, usename, DATE_TRUNC('second',NOW()-query_start) AS age FROM pg_stat_activity WHERE datname = 'rhsso';

#count by client/IP
SELECT client_addr, count(1) FROM pg_stat_activity WHERE datname = 'rhsso' GROUP BY client_addr, state;

#count by client/IP + state
SELECT client_addr, state, count(1) FROM pg_stat_activity WHERE datname = 'rhsso' GROUP BY client_addr, state;

```

# JBoss

## Connect to jbosscli:
```
/opt/eap/bin/jboss-cli.sh -c
```
## DataSource
```
#enable all statistics
/subsystem=datasources/xa-data-source=sso_postgresql-DB:write-attribute(name=statistics-enabled, value=true)

# Enable only connection pool statistics
/subsystem=datasources/xa-data-source=sso_postgresql-DB/statistics=pool:write-attribute(name=statistics-enabled,value=true)

#reload
/:reload

# read statistics of the pool
/subsystem=datasources/xa-data-source=sso_postgresql-DB/statistics=pool:read-resource(include-runtime=true)

# read statistic of the jdbc/drive
/subsystem=datasources/xa-data-source=sso_postgresql-DB/statistics=jdbc:read-resource(include-runtime=true)

# read all statistics
/subsystem=datasources/xa-data-source=sso_postgresql-DB:read-resource(include-runtime=true,recursive=true)


#Change the max-pool-size :
#/subsystem=datasources/xa-data-source=sso_postgresql-DB:write-attribute(name=max-pool-size,value=20)

```

# flush connection pool
```
oc -n devops-sso-prod rsh sso-prod-8-nkv46 /opt/eap/bin/jboss-cli.sh -c '--command=/subsystem=datasources/xa-data-source=db_postgresql-DB:flush-all-connection-in-pool()'
```

# flush connection pool for all pods of a deployment config
```
oc -n devops-sso-dev get pod -l 'deploymentConfig=sso-dev' -o custom-columns=NAME:.metadata.name --no-headers=true | xargs -I {} oc -n devops-sso-dev rsh {} /opt/eap/bin/jboss-cli.sh -c '--command=/subsystem=datasources/xa-data-source=db_postgresql-DB:flush-all-connection-in-pool()'
```
# Configuration Files
- /opt/eap/standalone/configuration/standalone-openshift.xml


## Monitor liveness
```
watch --interval 2 curl -sI https://sso-dev.pathfinder.gov.bc.ca/auth/
```