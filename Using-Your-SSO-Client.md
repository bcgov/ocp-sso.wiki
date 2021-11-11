<br>
You will have a Pathfinder SSO client in each of the DEV, TEST and PROD servers. Assuming you have a DEV, TEST, and PROD environments for your application, this should give you the decoupling you need to set up each environment up with its own login context. For IDIR and GitHub, your users will use "real" credentials in all three environments. For BCeID, the DEV and TEST environments will point to the "TEST" BCeID context, so "real" BCeID credentials will not work there.
If you want to point other instances of your application to your clients (such as ephemeral instances that are spun up for pull request validation or something), feel free to use DEV and TEST (but you will have to have valid redirect URIs configured for those instances).

## Table of Contents
- [Technical Details](#technical-details)
    - [OIDC Setup and Keycloak's Authentication Flow](#oidc-setup-and-keycloaks-authentication-flow)
    - [Confidential vs Private Client](#confidential-vs-private-client)
- [Setting Up Your KeyCloak Client](#setting-up-your-keycloak-client)
    - [After you receive JSON config file](#after-you-receive-json-config-file)
    - [A few notes on security ](#a-few-notes-on-security)
    - [A note on redirect URIs](#a-note-on-redirect-ur-is)
- [Dos and Don'ts](#dos-and-donts)
    - [Do Not Call the KeyCloak API on Every Request](#do-not-call-the-key-cloak-api-on-every-request)
    - [Do Not Load Test in Production](#do-not-load-test-in-production)
    - [Do Protect the Client Secret (Confidential Client Only)](#do-protect-the-client-secret-confidential-client-only)
    - [Do Carefully Manage Your List of Valid Redirect URIs](#do-carefully-manage-your-list-of-valid-redirect-ur-is)
    - [Do Skip the KeyCloak Login Page](#do-skip-the-key-cloak-login-page)
- [Do Validate the IDP in the JWT](#do-validate-the-idp-in-the-jwt)


--------------------

### Technical Details

##### OIDC Setup and Keycloak's Authentication Flow

All clients of Pathfinder SSO will use *Authorization Code Flow*. This is the modern, recommended OIDC setup for web applications and mobile applications.

##### Confidential vs Private Client

When requesting a new client you can specify whether you want it set up as a *Confidential* client or you want it set up as a *Public Client with PKCE*.  

With a confidential client, the back-end component securely stores an application secret that allows it to communicate with the KeyCloak server to facilitate the OIDC authentication process. A public client with PKCE is slightly less secure because there is no secret, but this configuration is required by some architectures and is supported as well.

### Setting Up Your KeyCloak Client

##### After you receive JSON config file

After requesting your integration, you will receive a JSON config file for each of your clients. The information in this file can be used to set up your application.

You can choose to use one of the [KeyCloak client adapters](https://www.keycloak.org/docs/latest/securing_apps/) such as the [Node.js Adapter](https://www.keycloak.org/docs/latest/securing_apps/#_nodejs_adapter). Alternatively, there are some nice examples of different ways to handle the authentication flow "from scratch" over at our [Example App Repository](https://github.com/bcgov/keycloak-example-apps) -- the code is all straight OIDC compliant.

<!---If you are using Python, an adapter that has been developed by our own community is available and being used by multiple server-side components is [Flask JWT OIDC](https://github.com/thorwolpert/flask-jwt-oidc). *Note: please stay away from [Flask-OIDC](https://flask-oidc.readthedocs.io/en/latest/) as it has caused problems on the platform in the past.*
-->
#### A few notes on security 
The KeyCloak adapter for a Confidential client is configured in your **server-side component** because it requires a client ID and client secret that must be kept securely on the server and never provided to the user's browser. You can specify in your application logic which routes are secure and which are not. Use the adapter for this unless you really want to code your own OIDC logic. Your secure routes should invoke the adapter on each request to make sure the user is authenticated.

If you have an insecure "Home" page, the URI to load that page should not be secured and should not invoke authentication. If you create a "Login" button that makes an http request to a secure resource, that should kick off an authentication process. Any non-public API calls to your server-side component should be secured with the KeyCloak adapter.

####  [A note on redirect URIs](#redirects-help)

You can use any valid URI for your redirect URIs. At least one redirect URI is required for each or DEV, TEST and PROD. If you don't know the redirect URI for one or more of these environments, you may provide any valid URI for now and change it later. We suggest something like 'http://localhost:1000'


### Dos and Don'ts

#### Do Not Call the KeyCloak API on Every Request  <a name="dosdonts1"></a>
This can potentially bring down the shared service for all clients. This was the issue we saw with [Flask-OIDC](https://flask-oidc.readthedocs.io/en/latest/) with some teams. The adapter was making a call to the [Token Introspection Endpoint](https://www.oauth.com/oauth2-servers/token-introspection-endpoint/) with every request and it was a high-volume service. Most adapters don't do this as the token information is available within the token itself, but this one adapter seems to have a defect. 

Another important technique to be aware of is that you should cache the JWT in a cookie so that you don't have to check the status of your session with every request. Keycloak has a feature that provides a cookie for you, and  libraries like keycloak-js make use of this to limit the number of round trips to the Keycloak server.


#### Do Not Load Test in Production <a name="dosdonts2"></a>
Please let the SSO team in advance when you want to do load testing in DEV and TEST so we can plan ahead and coordinate with other teams. These are shared environments that many teams are actively using. A failed load test can affect many other teams.

#### Do Protect the Client Secret (Confidential Client Only) <a name="dosdonts3"></a>
It stays on the server. Use OCP *secrets* if you are on OpenShift. Don't put it in your public JavaScript or in your GitHub repository. Don't build it into your Docker image.

#### Do Carefully Manage Your List of Valid Redirect URIs <a name="dosdonts4"></a>
Your redirect URIs should only be resources that you control. Most of the time you will only need one URI (the one that you want the client to return to after a login event).

#### Do Skip the KeyCloak Login Page <a name="dosdonts5"></a>
In KeyCloak, if the realm that contains your client has more than one IDP configured, KeyCloak shows a page that prompts the user to select which IDP they want to log in with. Almost all teams have chosen to hide this page from their users by specifying the IDP as a query string parameter in the KeyCloak Authorization URI value behind their login button. The querystring is 'kc_idp_hint'. (The IDPs available will depend on the standard realm in which your client exists.) By specifying the IDP in this way, the user will be redirected directly to the login page for the identity provider and will not see the KeyCloak login choice page at all.
* IDIR: kc_idp_hint=idir
* BCeID Basic: kc_idp_hint=bceid-basic
* BCeID Business: kc_idp_hint=bceid-business
* BCeID Basic or Business: kc_idp_hint=bceid-basic-and-business
* GitHub: kc_idp_hint=github (Available in DEV and TEST)

### Do Validate the IDP in the JWT <a name="dosdonts6"></a>
Because there are multiple IDPs available to your client in the standard realm, if your application has business logic that specifies a particular login method, you have to enforce that. For example, if your application requires BCeID to authenticate, you have to make sure that the user didn't somehow log in with IDIR instead. Your client has a mapper configured to provide the alias of the IDP that was used to log in. The name of the claim is 'identity_provider' and the possible aliases are the same as the ones that are used for the kc_idp_hint query parameter (see above).

In the standard realms that support BCeID there are multiple IDPs (both BCeID and IDIR) and it is theoretically possible for a user to change the IDP hint (see above) maliciously using scripting or other techniques. Additionally, a user that is signed into another application that shares the same realm will get single sign-on with your app, so if you want to enforce a particular IDP, that's another good reason to validate the IDP that they used to sign in. It's up to you and your business logic requirements to make sure that your users have a good user experience and that you don't leave any room for unintended login flows.

If for some reason you want to make sure that your users do NOT have a single sign-on experience, you can force them to re-authenticate according to the OIDC spec at: [3.1.2.3.  Authorization Server Authenticates End-User](https://openid.net/specs/openid-connect-core-1_0.html#Authenticates).


<p align="center">
  <img width="300" height="300" src="https://user-images.githubusercontent.com/87393930/133833777-8b99fa68-4893-4d72-b5ed-32c8e8692e7d.png">
</p>

----------------------
