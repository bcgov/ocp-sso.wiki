<br>
<details>
<summary><b>IF YOUR PROJECT REQUIRES ONLY IDIR</b></summary>
<br>

Use the [Common hosted Single Sign on
(CSS)](https://bcgov.github.io/sso-requests/). If you are looking for integration for IDIR login the process is completely self-serve and takes only minutes. You will need an IDIR to log in and you _should_ be a product owner, product admin, or team lead for a project. Once the automated provisioning is complete, your client details will be available securely through the web app.

The new tool is swiftly adding support for the BCeID request process. The GitHub-based process described below will be deprecated in Fall 2021.
</details>

<details>
<summary><b>IF YOUR PROJECT REQUIRES ONLY BCeID</b></summary>


####  Make a DevOps request <a name="devopsreq"></a>
Go to the [DevOps Requests Page](https://github.com/BCDevOps/devops-requests/issues) and create a "New Issue" of type "Request for a Pathfinder SSO > > Client in a standard realm". You will have to fill in a bunch of information and send an email to our team (see details in the issue template).

#### Meet the Pathfinder SSO team <a name="meetpathfinder"></a>
The Pathfinder SSO team will book a meeting with your product owner to make sure we are all on the same page. 

#### Receive client details <a name="getdetails"></a>
The Pathfinder SSO team will provision your DEV and TEST clients right away. You will be provided the client name and secret for each environment via a secure channel. The PROD client will be provisioned upon approval from the IDIM team.

#### Get approval from IDIM for BCeID <a name="idim"></a>
The IDIM team will review this information in your request and will be in touch with you at the email provided in the GitHub request. When the approval process is complete, the Pathfinder SSO team will provision the PROD client and provide the client name and secret via a secure channel.
</details>

<details>
<summary><b>START USING OIDC CLIENT CONFIGURATION</b></summary>
<br>

Once you have your client details, you can configure your application to use the service for your application login. For helpful advice on integration see [Using Your SSO Client](https://github.com/bcgov/ocp-sso/wiki/Using-Your-SSO-Client) or **if you are eager**, check out our [sample application for keycloak](https://github.com/bcgov/keycloak-example-apps)
</details>
<br>

<br>

![Group 1491](https://user-images.githubusercontent.com/87393930/134225781-e899275c-781e-4979-8884-03ebb4fc7f51.png)

----------------------------------


