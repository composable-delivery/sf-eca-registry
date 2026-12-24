<!-- summary:start -->
# Service Integration with Client Credentials

`composable-delivery/service-client-credentials` version 0.0.1

Template published by MuseLab (@composable-delivery), included in the official registry reviewed by its maintainers and shipped with this plugin version.

## What this template deploys with its default values

### What is deployed

- App: ServiceIntegration
- Kind: A service with nobody present: client secret, no key
- Template use: For any app of this kind
- Sign-in flow: Client credentials: nobody signs in. The app proves itself with its client id and client secret and every token acts as one run-as user.
- Distribution: Local: the app exists in this org only

### Who can use the app

- Users: Only users assigned the app's permission set can use it. The deploy creates that permission set, unless it is given another name or told not to.
- Run-as user: the deploying user. Every access token of the app acts as this user, with this user's permissions.
- Login: None. Nobody signs in: the app gets its tokens with its client id and client secret. Salesforce warns: "With this flow enabled, any person or app that has access to your external client app's client id and client secret can get an access token."
- Assigned to the run-as user: No. No user is assigned these permission sets yet
- Session level: Standard: no second factor is required by the app.

### What the app is allowed to do

- Api: Read and change the org's data through the REST, SOAP and Bulk APIs, with the user's own permissions.

### Where authorization codes are sent

- localhost:1717: http://localhost:1717/OauthRedirect (this machine: a program listening on that port receives the code)
- Use: This flow does not redirect anyone, but the org stores these URLs as the app's redirect targets.

### Client, tokens and network

- Client type: Has a secret: the client id and client secret are the whole credential. Whoever has both can get a token as the run-as user.
- Token request: A POST to the org's My Domain URL at /services/oauth2/token with grant_type=client_credentials. The org does not accept the request at login.salesforce.com or test.salesforce.com.
- How long access lasts: Until the access token expires. No refresh token scope is given, so the app cannot renew it.
- IP restrictions: Enforced: the login IP ranges on users' profiles apply to this app

### Shown to users in the org

- Label: Service Integration
- Description: Used by a server-side program to call Salesforce APIs as one integration user.

## Parameters

None.

## Risks

### In a scratch org

- note: The client id and client secret are enough to act as a user (client-credentials-secret-acts-as-user). Nobody signs in to ServiceIntegration. Whoever has its client id and client secret can get an access token as the deploying user in a scratch org, with no password, second factor or login screen. Salesforce says: "With this flow enabled, any person or app that has access to your external client app's client id and client secret can get an access token."

### In a sandbox

- warning: The client id and client secret are enough to act as a user (client-credentials-secret-acts-as-user). Nobody signs in to ServiceIntegration. Whoever has its client id and client secret can get an access token as the deploying user in a sandbox, with no password, second factor or login screen. Salesforce says: "With this flow enabled, any person or app that has access to your external client app's client id and client secret can get an access token." A sandbox often has a copy of production data.

### In a production org

- high: The client id and client secret are enough to act as a user (client-credentials-secret-acts-as-user). Nobody signs in to ServiceIntegration. Whoever has its client id and client secret can get an access token as the deploying user in a production org, with no password, second factor or login screen. Salesforce says: "With this flow enabled, any person or app that has access to your external client app's client id and client secret can get an access token."

## Description from MuseLab

- Name: Service Integration with Client Credentials
- Version: 0.0.1
- Says it is for: OAuth 2.0 client credentials flow client
- Summary: For a server-side program that calls Salesforce APIs as one integration user, with no person present.
- Description: Connects a backend service to Salesforce APIs. Nobody signs in. The run-as user is chosen in the org that receives the app.
- Documentation link: https://help.salesforce.com/s/articleView?id=xcloud.remoteaccess_oauth_client_credentials_flow.htm
- Tags: integration, service, client-credentials
<!-- summary:end -->
