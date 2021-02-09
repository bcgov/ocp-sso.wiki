Please note that all changes should go through pipeline. For any reason that you do need to introduce hot fix changes to a specific SSO instance and its statefulset database, here are some steps to follow.

- backup sso route
- delete sso route (to stop traffic from coming in)
- scale down sso dc (if there is PDB and HPA, take a backup and delete)
- backup-container backup, and verify!
- scale down DB statefulset
- delete statefulset configmaps (-leader and -config)
- apply resource updates for statefulset (better to take a backup)
- scale up statefulset
- `patronictl list` to verify all sync up
- (if you are also updating sso dc, better to take a backup as well then apply changes)
- scale up sso dc to 1 pod, wait till ready
- create a fake route to test if sso console is accessible
- once all good, delete fake route, scale up to normal replica amount
- wait till all ready, create the sso route from the backup taken earlier
- testing!

