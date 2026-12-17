# Project settings

- URL: https://revetw.github.io/cga-docs/en/docs/project-management/settings
- Summary: The Public API Key and CORS, the JWT secret and lifetimes, third-party (OAuth) sign-in settings, and API custom domains.
- Product: CodeGenApps (CGA)

## Overview [#overview]

Project settings gather the settings that concern the whole project, including the public API Key, cross-origin requests (CORS), JWT, social sign-in and custom domains. Many of these settings affect applications that are already live, so check their impact before changing them. The settings page has the following tabs:

| Tab | Content |
| --- | --- |
| General | Enterprise name, tax ID, display language |
| Member management | See [Members and roles](/docs/project-management/members) |
| API Key | The Public API Key and CORS allowed origins, the JWT secret and lifetimes, the webhook signing secret |
| Authentication | Third-party (OAuth) sign-in |
| API custom domains | Connect your own domain to the API |
| Subscription and billing | See [Plans and billing](/docs/project-management/plans-and-billing) |

## Public API Key [#public-api-key]

Used by the frontend or clients to call endpoints that "have no token yet" (`login`, `register`).

- On first use, press "Generate Public API Key".
- For safety, the key is hidden again after you refresh the page.
- The API Key is a public key and can be placed in the frontend. See the [overview](/docs).

<Important title="Regenerating invalidates the old key immediately">
  After you regenerate the Public API Key, **the old key is invalid immediately**, and every application that uses it will break. First make sure each application is ready to be updated.
</Important>

## CORS allowed origins [#cors-allowed-origins]

This controls which frontend domains may call your API carrying cookies.

- Enter one domain per line, or separate them with commas.
- Each must be a full URL, and only `http` or `https` is accepted (for example `https://your-frontend.com`, `http://localhost:3000`). **Empty values are not allowed** (for example an extra comma), and **the wildcard `*` cannot be used**, otherwise saving returns `400`.
- Sites deployed on `*.pages.dev` are allowed by default. When you bind a custom domain to a site, it is added automatically; see [Deploying a frontend website](/docs/deploy-frontend).

## JWT settings [#jwt-settings]

| Setting | Description |
| --- | --- |
| JWT Secret Key, Refresh Secret Key | The secrets used to issue and refresh tokens |
| JWT Expiration (minutes) | The lifetime of the access token, for example `120` |
| JWT Refresh Expiration (hours) | The lifetime of the refresh token, for example `168` |

<Important title="Regenerating the secret signs all users out">
  After you regenerate the JWT Secret, all existing tokens are invalid immediately, and **all end users must sign in again**. Do it only when necessary, for example when the secret has leaked.
</Important>

Lifetimes must be numbers greater than 0. See the [authentication flow](/docs/auth).

The JWT secret is masked by default and is not displayed on screen, and the page also warns about the risk of leakage: once the secret leaks, anyone can forge sign-in tokens.

## Webhook signing secret [#webhook-signing-secret]

In the "API Key" tab you can generate a webhook signing secret (starting with `whsec_`). After it is set, requests sent by [`@webhooks`](/docs/advanced-api#webhooks) carry the `X-CGA-Signature` header, so the receiver can verify that a request really came from your project. Only the owner and admins can view and generate it. For an existing project the secret is generated the first time you view it, and it takes effect after the next deployment (until then it shows as "Pending").

## Third-party (OAuth) sign-in [#third-party-oauth-sign-in]

In "Authentication" you turn on the sign-in methods for end users:

| Method | Description |
| --- | --- |
| Email | Allows signing in with email and password (the default) |
| Google, GitHub, LINE, Apple, Facebook | Allows signing in with the corresponding account |

To configure an OAuth method:

<Steps>
<Step>

### Get credentials [#get-credentials]

Create an application in that service's developer console and obtain the Client ID and Client Secret (the settings dialog has a "How do I get credentials?" guide).

</Step>
<Step>

### Fill them in [#fill-them-in]

In the settings dialog, enter the Client ID, the Client Secret and the Scope (the permission scope, separated by commas). Apple needs the Team ID, Key ID and Private Key (the content of the P8 file) instead.

</Step>
<Step>

### Save and wait [#save-and-wait]

After saving, the project API is **redeployed and takes effect in about 1–3 minutes**. Deleting a setting works the same way.

</Step>
</Steps>

- Changing sign-in settings is limited to the owner and admins.
- Responses and the interface mask the Client Secret.
- After a sign-in method is deleted, users can no longer sign in with it.

For the token flow after sign-in and the OAuth endpoints, see [Authentication, roles and 2FA](/docs/auth).

## API custom domains [#api-custom-domains]

Connect your own domain to the project API (for example `api.example.com`):

<Steps>
<Step>

### Request a certificate [#request-a-certificate]

Enter the domain and press "Request certificate", and the platform issues an SSL certificate.

</Step>
<Step>

### Set up DNS [#set-up-dns]

Add the CNAME record shown on screen at your DNS provider. The name and content must match the table exactly.

</Step>
<Step>

### Verify [#verify]

DNS may take a few minutes to take effect. Press "Verify DNS", and after success the domain is bound to the API and listed under "Active API domains".

</Step>
</Steps>

A plan that supports custom domains is needed. This is a different thing from custom domains for sites: site domains are set in the "Sites" page, see [Deploying a frontend website](/docs/deploy-frontend).

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="OAuth sign-in settings were saved but did not take effect?">

After saving it takes about 1–3 minutes to redeploy. Check that the Client ID, Secret and callback settings are correct, and that you are the owner or an admin.

</Accordion>
<Accordion title="Saving CORS failed?">

Each origin must be a full URL (including `https://` or `http://`), and cannot contain empty values (such as an extra comma) or the wildcard `*`.

</Accordion>
<Accordion title="The frontend broke after replacing the Public API Key?">

The old key is invalid immediately. Update the new key in every frontend and in the Skill files of AI tools that use it.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Authentication, roles and 2FA](/docs/auth)
- [Deploying a frontend website](/docs/deploy-frontend)
- [Members and roles](/docs/project-management/members)
