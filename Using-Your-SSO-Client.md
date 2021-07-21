# Using Your SSO Client

You will have a Pathfinder SSO client in each of the DEV, TEST and PROD servers. Assuming you have a DEV, TEST, and PROD environments for your application, this should give you the decoupling you need to set up each environment up with its own login context. For IDIR and GitHub, your users will use "real" credentials in all three environments. For BCeID, the DEV and TEST environments will point to the "TEST" BCeID context, so "real" BCeID credentials will not work there.
If you want to point other instances of your application to your clients (such as ephemeral instances that are spun up for pull request validation or something), feel free to use DEV and TEST (but you will have to have valid redirect URIs configured for those instances).

## Technical Details
All clients of Pathfinder SSO will use *Authorization Code Flow*. This is the modern, recommended OIDC setup for web applications and mobile applications.
When requesting a new client you can specify whether you want it set up as a *Confidential* client or you want it set up as a *Public Client with PKCE*.  With a confidential client, the back-end component securely stores an application secret that allows it to communicate with the KeyCloak server to facilitate the OIDC authentication process. A public client with PKCE is slightly less secure because there is no secret, but this configuration is required by some architectures and is supported as well.

## Setting Up Your KeyCloak Client
You will receive a JSON config file for each of your clients. The information in this file can be used to set up your application.
It is highly recommended to use one of [KeyCloak client adapters](https://www.keycloak.org/docs/latest/securing_apps/) such as the [Node.js Adapter](https://www.keycloak.org/docs/latest/securing_apps/#_nodejs_adapter). 

If you are using Python, an adapter that has been developed by our own community is available and being used by multiple server-side components is [Flask JWT OIDC](https://github.com/thorwolpert/flask-jwt-oidc). *Note: please stay away from [Flask-OIDC](https://flask-oidc.readthedocs.io/en/latest/) as it has caused problems on the platform in the past.*

The KeyCloak adapter for a Confidential client is configured in your **server-side component** because it requires a client ID and client secret that must be kept securely on the server and never provided to the user's browser. You can specify in your application logic which routes are secure and which are not. Use the adapter for this unless you really want to code your own OIDC logic. Your secure routes should invoke the adapter on each request to make sure the user is authenticated.

If you have an insecure "Home" page, the URI to load that page should not be secured and should not invoke authentication. If you create a "Login" button that makes an http request to a secure resource, that should kick off an authentication process. Any non-public API calls to your server-side component should be secured with the KeyCloak adapter.

## Dos and Don'ts

### Do Not Call the KeyCloak API on Every Request
This can potentially bring down the shared service for all clients. This was the issue we saw with [Flask-OIDC](https://flask-oidc.readthedocs.io/en/latest/) with some teams. The adapter was making a call to the [Token Introspection Endpoint](https://www.oauth.com/oauth2-servers/token-introspection-endpoint/) with every request and it was a high-volume service. Most adapters don't do this as the token information is available within the token itself, but this one adapter seems to have a defect. 

### Do Not Load Test in Production
Please let the SSO team in advance when you want to do load testing in DEV and TEST so we can plan ahead and coordinate with other teams. These are shared environments that many teams are actively using. A failed load test can affect many other teams.

### Do Protect the Client Secret
It stays on the server. Use OCP *secrets* if you are on OpenShift. Don't put it in your public JavaScript or in your GitHub repository. Don't build it into your Docker image.

### Do Carefully Manage Your List of Valid Redirect URIs
Your redirect URIs should only be resources that you control. Most of the time you will only need one URI (the one that you want the client to return to after a login event).


