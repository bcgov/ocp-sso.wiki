Using jboss-cli
```
/opt/eap/bin/jboss-cli.sh
```
```
connect
```
1. Add Handler
```
/subsystem=logging/logger=org.keycloak:add(level=DEBUG)
```
1. Set Log Level
```
/subsystem=logging/logger=org.keycloak:add(level=TRACE)
/subsystem=logging/logger=org.keycloak:write-attribute(name="level", value="DEBUG")

/subsystem=logging/root-logger=ROOT:write-attribute(name="level", value="DEBUG")
```

```
/subsystem=logging/console-handler=CONSOLE:change-log-level(level=ALL)
/subsystem=logging/root-logger=ROOT/:write-attribute(name=level,value=DEBUG)
```


* https://access.redhat.com/documentation/en-us/red_hat_jboss_enterprise_application_platform/6.4/html/administration_and_configuration_guide/sect-logging_configuration_in_the_cli