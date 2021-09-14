# Table of contents
1. [If Your Project Requires only IDIR ](#idir)
2. [If Your Project Requires only BCeID](#bceid)\
&nbsp;&nbsp; a) [Make a DevOps Request](#devopsreq)\
&nbsp;&nbsp; b) [Meet Pathfinder SSO team](#meetpathfinder)\
&nbsp;&nbsp; c) [Receive client details](#getdetails)\
&nbsp;&nbsp; d) [Obtain IDIM approval](#idim)
3. [Start using your client](#startclient)
4. [Join the Community](#community)

# Onboarding to the Pathfinder SSO Service

## If Your Project Requires only IDIR <a name="idir"></a>

Use the [Pathfinder SSO Client Request Web App](https://bcgov.github.io/sso-requests/). If you are looking for integration for IDIR login the process is completely self-serve and takes only minutes. You will need an IDIR to log in and you _should_ be a product owner, product admin, or team lead for a project. Once the automated provisioning is complete, your client details will be available securely through the web app.

The new tool is swiftly adding support for the BCeID request process. The GitHub-based process described below will be deprecated in Fall 2021.

## If Your Project Requires BCeID <a name="bceid"></a>

### Make a DevOps request <a name="devopsreq"></a>
Go to the [DevOps Requests Page](https://github.com/BCDevOps/devops-requests/issues) and create a "New Issue" of type "Request for a Pathfinder SSO Client in a standard realm". You will have to fill in a bunch of information and send an email to our team (see details in the issue template).

### Meet the Pathfinder SSO team <a name="meetpathfinder"></a>
The Pathfinder SSO team will book a meeting with your product owner to make sure we are all on the same page. 

### Receive client details <a name="getdetails"></a>
The Pathfinder SSO team will provision your DEV and TEST clients right away. You will be provided the client name and secret for each environment via a secure channel. The PROD client will be provisioned upon approval from the IDIM team.

### Get approval from IDIM for BCeID <a name="idim"></a>
The IDIM team will review this information in your request and will be in touch with you at the email provided in the GitHub request. When the approval process is complete, the Pathfinder SSO team will provision the PROD client and provide the client name and secret via a secure channel.

## Start using your OIDC client configuration <a name="startclient"></a>
Once you have your client details, you can configure your application to use the service for your application login. For helpful advice on integration see [Using Your SSO Client](https://github.com/bcgov/ocp-sso/wiki/Using-Your-SSO-Client).

## Get help and advice from the Pathfinder SSO Community <a name="community"></a>

Many development teams have gone through similar processes in exploring Pathfinder SSO integration with their applications. When you have questions or issues, it is highly likely that someone in the community has had a similar experience previously. These issues may already have a solution or are actively resolving. Here are some ways to get Pathfinder SSO help:
- FAQ's - The Pathfinder SSO team tracks some frequently asked questions and with answers are made available through the following link: [FAQ's](https://github.com/bcgov/ocp-sso/issues?q=is%3Aopen+is%3Aissue+label%3AFAQ).
- We encourage you to join the Pathfinder SSO community on [RocketChat](https://chat.developer.gov.bc.ca/home) and post questions there. Be specific and clear when raising questions or issues and include your user case and expected results.
- If you find a problem, issue or a bug, please create a GitHub issue [here](https://github.com/bcgov/ocp-sso/issues) first, and let the team know by posting in RocketChat.
- The team prefers the channels described above, but if you need to send a message to the team, please email the [Product Owner](mailto:bcgov.sso@gov.bc.ca).

Within RocketChat if you see someone asking questions or have issues for which you may have a solution, please feel free to help out and contribute in RocketChat. We very much appreciate your contributions.