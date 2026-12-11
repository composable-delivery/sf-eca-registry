<!-- summary:start -->
# Service Integration with JWT

`composable-delivery/service-jwt` version 0.0.1

Template published by MuseLab (@composable-delivery), included in the official registry reviewed by its maintainers and shipped with this plugin version.

## What this template deploys with its default values

### What is deployed

- App: ServiceJwtIntegration
- Sign-in flow: JWT bearer: nobody signs in. The app proves itself with a private key and names the user it acts as.
- Distribution: Local: the app exists in this org only

### Who can use the app

- Users: Only users who hold the app's permission set can use it. The deploy creates that permission set, unless it is given another name or told not to.
- Login: None. Whoever holds the app's private key can act as any pre-authorized user without a password, a second factor or a login screen.
- Session level: Standard: no second factor is required by the app.

### What the app is allowed to do

- Api: Read and change the org's data through the REST, SOAP and Bulk APIs, with the user's own permissions.
- RefreshToken: Keep access after the user has left: the app can get new access tokens without the user being present.

### Where authorization codes are sent

- login.salesforce.com: https://login.salesforce.com/services/oauth2/success (site salesforce.com)
- Use: This flow does not redirect anyone, but the org stores these URLs as the app's redirect targets.

### Client, tokens and network

- Client type: No consumer secret is used. The private key identifies the app.
- Certificate: A 2048-bit key pair and a self-signed certificate valid 365 days are generated on this machine, unless a key for this app already exists here.
- How long access lasts: Refresh tokens expire 30 days after they are issued.
- IP restrictions: Enforced: the login IP ranges on users' profiles apply to this app

### Certificate

- Common name (CN): ServiceJwtIntegration (default)
- Organization (O): ServiceJwtIntegration (default)
- Key: RSA 2048-bit (default)
- Valid for: 365 days (default)
- Signature: SHA-256 with RSA (default)

### Shown to users in the org

- Label: Service JWT Integration
- Description: Used by a server-side program to call Salesforce APIs with a JWT.
- Contact email: ${ECA_CONTACT_EMAIL__SERVICEJWTINTEGRATION}

## Parameters

- NAME (string, required), default: ServiceJwtIntegration
- ADMIN_EMAIL (email)

## Risks

### In a scratch org

- note: The private key is enough to act as a user (jwt-key-holder-acts-as-users). Whoever holds the private key of ServiceJwtIntegration can get a token as a pre-authorized user without a password, a second factor or a login screen. Any user an admin later pre-authorizes in a scratch org can be impersonated this way.

### In a sandbox

- note: The private key is enough to act as a user (jwt-key-holder-acts-as-users). Whoever holds the private key of ServiceJwtIntegration can get a token as a pre-authorized user without a password, a second factor or a login screen. Any user an admin later pre-authorizes in a sandbox can be impersonated this way.

### In a production org

- warning: The private key is enough to act as a user (jwt-key-holder-acts-as-users). Whoever holds the private key of ServiceJwtIntegration can get a token as a pre-authorized user without a password, a second factor or a login screen. Any user an admin later pre-authorizes in a production org can be impersonated this way.

## Description from MuseLab

- Name: Service Integration with JWT
- Version: 0.0.1
- Says it is for: OAuth 2.0 JWT bearer flow client
- Category: Custom
- Summary: For a server-side program that calls Salesforce APIs as a user it names, with no person present.
- Description: Connects a backend job or service to Salesforce APIs. It signs in with a JWT, so no person has to be present.
- Documentation link: https://help.salesforce.com/s/articleView?id=xcloud.remoteaccess_oauth_jwt_flow.htm
- Tags: integration, service, jwt
- Parameter NAME: App API Name: API name for the External Client App in your org, for example EventsService.
- Parameter ADMIN_EMAIL: Administrator Contact Email: Email address of the person responsible for this app.
<!-- summary:end -->
