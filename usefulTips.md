# Useful configuration tips

## sas.commons.web.security

You can set these thru SASEnvironment Manager if you have admin priveleges.

   1. **CORS**
        - **allowCredentials** Set this to true
        - **Allowed Origins** - set this to meet your needs.A * will leave this wide open to all clients. Talk to your site administrator.

   2. **cookies**
        - **sameSite** Critical for browsers like Chrome. For VA-SDK you need to set this to **None**
        - To set this use the SASEnvironmentManager->Configurations->Definitons->sas.commons.web.security.cookies

   3. **CSRF**
        - **allowed URI** A sample is shown below. Use your expertise in regex to specify the allowed uris.

```script
        http(s?)[:]\/\/([^\.]+\.)*acme\.com,http(s)*[:]\/\/localhost([:])*\d*

        During testing you can set this to .*

```

## Logon allowed uris

The comma-delimited list of URIs that users can be redirected to after signing in following a time-out or logoff. SAS application URIs and registered client redirect URIs are automatically included in the list.

Use SAS Environment Manager to set this in SAS Logon Manager configuration. An example is

<http://localhost:8080/viyaapp>

### A note for @sassoftware/restaf-server users

In your Logoff handler have a code that looks as follows:

```js
  function logout() {
           let url = `${window.location.protocol}//${window.location.host}/${LOGONPAYLOAD.appName}/logout`;
           window.location.replace(url);
       }
```

This will invoke the logout route in restaf-server.
