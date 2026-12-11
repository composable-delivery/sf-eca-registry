<!-- summary:start -->
# Sign In with Salesforce

`composable-delivery/oidc-sign-in` version 0.0.1

Template published by MuseLab (@composable-delivery), included in the official registry reviewed by its maintainers and shipped with this plugin version.

## What this template deploys with its default values

### What is deployed

- App: SignInWithSalesforce
- Sign-in flow: Authorization code (web server): a user signs in through a browser and approves the app.
- Distribution: Local: the app exists in this org only

### Who can use the app

- Users: Decided when the app is deployed, by the admin who deploys it. The plugin recommends admin-approved access: only users who hold a permission set made for the app can use it.
- Session level: Standard: no second factor is required by the app.

### What the app is allowed to do

- OpenID: Learn the user's unique identifier through OpenID Connect and receive an ID token.
- Profile: Read who the user is from the identity service: user id, name, email, address and phone. The org stores it as Basic.
- Email: Read who the user is from the identity service: user id, name, email, address and phone. The org stores it as Basic.

### Where authorization codes are sent

- Host not known yet: ${CALLBACK_URL} (the host depends on a value that has not been supplied)

### Client, tokens and network

- Client type: Holds a secret: the consumer secret is needed to turn an authorization code into a token.
- PKCE: Required: an intercepted authorization code cannot be redeemed on its own
- How long access lasts: Until the access token expires. No refresh token scope is granted, so the app cannot renew it.
- IP restrictions: Enforced: the login IP ranges on users' profiles apply to this app

### Shown to users in the org

- Label: Sign In with Salesforce
- Description: Used by a web application to sign people in with their Salesforce identity.
- Contact email: ${ADMIN_EMAIL}

## Parameters

- NAME (string, required), default: SignInWithSalesforce
- ADMIN_EMAIL (email)
- CALLBACK_URL (string, required)

## Risks

### In a scratch org

- note: The org grants the whole identity service (identity-scope-stored-as-basic). The org stores Profile, Email as Basic, which grants the whole identity service (id, profile, email, address and phone), not only the claims named.

### In a sandbox

- note: The org grants the whole identity service (identity-scope-stored-as-basic). The org stores Profile, Email as Basic, which grants the whole identity service (id, profile, email, address and phone), not only the claims named.

### In a production org

- note: The org grants the whole identity service (identity-scope-stored-as-basic). The org stores Profile, Email as Basic, which grants the whole identity service (id, profile, email, address and phone), not only the claims named.

## Description from MuseLab

- Name: Sign In with Salesforce
- Version: 0.0.1
- Says it is for: OpenID Connect sign-in with Salesforce
- Category: Custom
- Summary: For a web application that lets people sign in with their Salesforce identity and reads nothing else.
- Description: Lets a web application sign people in with Salesforce through OpenID Connect and learn who they are. It does not call Salesforce data APIs.
- Documentation link: https://help.salesforce.com/s/articleView?id=xcloud.remoteaccess_oauth_web_server_flow.htm
- Tags: openid-connect, sign-in, identity
- Parameter NAME: App API Name: API name for the External Client App in your org, for example SignInWithSalesforce.
- Parameter ADMIN_EMAIL: Administrator Contact Email: Email address of the person responsible for this app.
- Parameter CALLBACK_URL: Callback URL: Address on your web application that receives the sign-in response from Salesforce, for example https://app.example.com/oauth/callback. An http://localhost address can be used while developing.
<!-- summary:end -->
