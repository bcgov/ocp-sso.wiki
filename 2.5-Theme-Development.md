### Develop and test a theme on a running KeyCloak instance:

Reference:
- https://www.keycloak.org/docs/4.8/server_development/index.html#_themes

Different Theme Types:
- Account - Account management
- Admin - Admin console
- Email - Emails
- Login - Login forms (There is a BCGov theme for login page)
- Welcome - Welcome page

### Steps:
1. Scale pods for SSO to 1
2. take a copy of `/opt/eap/standalone/configuration/standalone-openshift.xml`
   ```
   oc cp {POD}:/opt/eap/standalone/configuration/standalone-openshift.xml ./standalone-openshift.xml
   ```
3. Update to enable reload, this make sure you see the updates on the app
   ```
   sed -i -e 's|<staticMaxAge>2592000</staticMaxAge>|<staticMaxAge>-1</staticMaxAge>|g' standalone-openshift.xml
   sed -i -e 's|<cacheThemes>true</cacheThemes>|<cacheThemes>false</cacheThemes>|g' standalone-openshift.xml
   sed -i -e 's|<cacheTemplates>true</cacheTemplates>|<cacheTemplates>false</cacheTemplates>|g' standalone-openshift.xml
   ```
   Note: make sure the values have been updated.

4. Send the updated file back to the pod
   ```
   oc cp ./standalone-openshift.xml {POD}:/opt/eap/standalone/configuration/standalone-openshift.xml
   ```
5. Reload Jboss
   ```
    # Connect to the running pod
    # run
    /opt/eap/bin/jboss-cli.sh -c
    # and then:
    /:reload
    # exit jboss cli:
    exit
   ```

6. Update the theme folder
   ```
    oc cp src/main/resources/theme/{theme-name} {POD}:/opt/eap/themes/
   ```
   a. You can also use `oc rsync` to listen for changes and auto-update
      ```
      oc rsync --watch --no-perms src/main/resources/theme/{theme-name} /opt/eap/themes/
      ```
