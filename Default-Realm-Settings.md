After you have requested Keycloak Realms for your project, you will receive three links pointing to the `dev`, `test` and `prod` realm instances.

They are typically with the following format:
- https://sso-dev.pathfinder.gov.bc.ca/auth/realms/{realm-id}/console
- https://sso-test.pathfinder.gov.bc.ca/auth/realms/{realm-id}/console
- https://sso.pathfinder.gov.bc.ca/auth/realms/{realm-id}/console


As a realm admin user, you could login with your IDIR account (default Identity Provider for admins) to the KeyCloak console.

### Default General Realm Settings:
- Realm Name: this is the unique name for your realm, **do not change this, as it's used as the ID for all other management access**
- Display name and HTML display name: you could update this to match your product
- Login Tab: by default, `Login with email` is enabled, this will reinforce unique user email. (if not desired, modify the login configurations)
- Email Tab: Refer to BCGov Email Server configs for email service integration with KeyCloak
- Theme Tab: To use a BCGov Theme, pick `bcgov` from the dropdowns. The other theme `bcgov-with-local-login` is for KeyCloak Admin Team to use for debugging purpose, do not use it for application SSO login page. At the moment, we only support `login` and `email` themes.
- Others: make sure you have looked into all other settings, such as Tokens and Cache


### Default Identity Provider Settings:
- IDIR by default is the admin user login IDP
- Do not change the Client ID and Secret for the OIDC config, this will disable the IDP
- **Make sure you have at least one IDP + one admin account working before any Realm modification, such as updating the authentication flow**


### Notice:
- The admin user is responsible to manage the realms, this role could also be dedicated to other team members. Before any staff/project change, make sure the ownership of the realm is well transferred
- The default settings are the same for all realms in dev, test and prod. Once you've tested your custom setting in dev, remember to replicate to the other environments as well
- Please refer to the [KeyCloak documentations](https://access.redhat.com/documentation/en-us/red_hat_single_sign-on/7.3/) for details on realm configuration and usage
