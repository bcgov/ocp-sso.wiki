### Using jboss logs when debugging with the application:

jboss Version: 6.0.11.Final-redhat-00001

Reference:
* https://access.redhat.com/documentation/en-us/red_hat_jboss_enterprise_application_platform/6.4/html/administration_and_configuration_guide/sect-logging_configuration_in_the_cli

### Steps to change log level:
1. Connect to Server
```
/opt/eap/bin/jboss-cli.sh --connect
```

1. Add Logger and Set Log Level
(available levels (in order of lowest to highest): TRACE, DEBUG, INFO, WARN, ERROR and FATAL)
```
/subsystem=logging/logger=org.keycloak:add(level=DEBUG)
/subsystem=logging/logger=org.keycloak:write-attribute(name="level", value="DEBUG")

/subsystem=logging/logger=io.undertow:add(level=DEBUG)
/subsystem=logging/logger=io.undertow:write-attribute(name="level", value="DEBUG")

<!-- Set level to `TRACE` if `DEBUG` is not sufficient -->
```

1. Request Dump
```
/subsystem=undertow/configuration=filter/custom-filter=request-dumper:add(class-name="io.undertow.server.handlers.RequestDumpingHandler",  module="io.undertow.core")

/subsystem=undertow/server=default-server/host=default-host/filter-ref=request-dumper:add

```

1. Set Log Level for root logger
```
/subsystem=logging/console-handler=CONSOLE:change-log-level(level=ALL)
/subsystem=logging/root-logger=ROOT/:write-attribute(name=level,value=DEBUG)
```

1. Reset log levels back to default when debugging is done
