1. Scale KC deployment to 1 replica
2. Add the following environment variables to the deployment config:
```shell
oc set env dc/<dc_name> DEBUG=true
oc set env dc/<dc_name> DEBUG_PORT=0.0.0.0:8787

```

3. Setup port forward from the running pod using `oc port-forward`
4. Start Eclipse and attach to the local forwarded port