# PostgreSQL

## Check number of connections
```
SELECT datname, numbackends FROM pg_stat_database;

select count(*) used from pg_stat_activity WHERE datname = 'rhsso';

```

## Check `max_connections`
```
select setting::int max_conn from pg_settings where name=$$max_connections$$

```

## Find iddling connections
```
SELECT state, query_start, client_addr, client_hostname FROM pg_stat_activity WHERE datname = 'rhsso';

#count by client/IP
SELECT client_addr, count(1) FROM pg_stat_activity WHERE datname = 'rhsso' GROUP BY client_addr, state;

#count by client/IP + state
SELECT client_addr, state, count(1) FROM pg_stat_activity WHERE datname = 'rhsso' GROUP BY client_addr, state;


```