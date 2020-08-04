1. Scale KC deployment to 1 replica
2. Add the following environment variables to the deployment config `oc set env dc/<dc_name> "DEBUG=true" "DEBUG_PORT=0.0.0.0:8787"`
3. Setup port forward from the running pod using `oc port-forward <pod_name> 8787:8787`
4. Start Eclipse and attach to the local forwarded port
    - On Eclipse, import existing Maven project
    - Create a new Debug Configuration, with `Connection - localhost:8787`. Check in the `Source` for Java source path (if not exists, build path from the Java source)
    - Cnce done, set breakpoints and start debugging session (test with a random breakpoint)
    - Update route's timeout period with `oc annotate route <route_name> --overwrite haproxy.router.openshift.io/timeout=10m`
5. Close remote debug
    - Disconnect from Eclipse
    - Stop port forwading
    - Reset route and dc env vars