## Onboarding to the BC Government Single Sign-On (SSO) Service

The BC Government Single Sign-On (SSO) service is currently using the open source Keycloak product (based on Red Hat's SSO solution). This SSO solution provides an industry standard (i.e. OIDC) and enterprise policy compliant means of implementing authentication and authorization within applications that is also simple for development teams to provision, utilize and manage.

### What to Expect from this SSO service?

Review the SSO [Service Definition](https://developer.gov.bc.ca/BC-Government-SSO-Service-Definition) page for details on the following:
- What will be provided to your team when requesting for Keycloak resources.
- How to stay current with service changes and improvements.
- When encountering problems, how to get help/support.

### Using the SSO Service

Setup of realms requested comply to standard Keycloak configurations. Please refer to the [Realm Administration Guide](https://access.redhat.com/documentation/en-us/red_hat_single_sign-on/7.3/html/server_administration_guide/index) for instructions on how to configure SSO functions like **realms, clients, users and groups**.

### SSO Service Customizations

To better serve development teams, we have introduced some customizations:
- Realms include one or more of the following identity providers:
  - BC Government IDIR
  - GitHub
  - BCeID (Business and Basic, Business, Basic)
  - BC Services Card (regarding [Personal Information](https://github.com/bcgov/ocp-sso/wiki/3.3-BC-Service-Card-Integration))
- A default group named **Realm Administrator** has been created with a combined realm administration role. *Please note that at least one IDIR user (BC Government employee) should be in that group.*
- Realm login themes should comply with BC Government design standards. For production usage without a local user login, please use the **bcgov theme**.


### SSO Community

Most development teams have gone through similar processes in exploring SSO integration with their applications. When you have questions or issues, it is highly likely that someone in the community has had a similar experience previously. These issues may already have a solution or are actively resolving. Here are some ways to get SSO help:
- FAQ's - The SSO team are tracking some frequently asked questions and with answers are made available through the following link: [FAQ's](https://github.com/bcgov/ocp-sso/issues?q=is%3Aopen+is%3Aissue+label%3AFAQ).
- We encourage you to join the SSO community on [RocketChat](https://chat.developer.gov.bc.ca/home) and post questions there. Be specific and clear when raising questions or issues and include your user case and expected results.
- If you find a problem, issue or a bug, please create a GitHub issue [here](https://github.com/bcgov/ocp-sso/issues) first, and let the team know by posting in RocketChat.

Within RocketChat if you see someone asking questions or have issues for which you may have a solution, please feel free to help out and contribute in RocketChat. We very much appreciate your contributions.
