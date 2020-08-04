1. Scale KC deployment to 1 replica
2. Add the following environment variables to the deployment config:
   * `DEBUG=true`
   * `DEBUG_PORT=0.0.0.0:8787`
3. Setup port forward from the running pod using `oc port-forward`