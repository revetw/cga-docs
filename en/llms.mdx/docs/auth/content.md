# Authentication, roles and 2FA

- URL: https://revetw.github.io/cga-docs/en/docs/auth
- Summary: Sign-in, registration, token refresh, the API Key and third-party sign-in flows of the project API.
- Product: CodeGenApps (CGA)

## Overview [#overview]

This chapter explains the member authentication built into the project API: how users register and sign in, how tokens are used and refreshed, and how roles and permissions decide what a user can do. If you are connecting a frontend sign-in flow, this chapter is the main reference.

Authentication consists of the following parts:

- JWTs are used as the access credential, split into an access token and a refresh token.
- An API Key protects endpoints that are called before a token exists, such as sign-in and registration.
- Roles and permissions are decided by the `users`, `roles` and `user_roles` tables, together with the [`@oso` annotation](/docs/annotations/permissions).
- Optional two-factor authentication (TOTP). See [Two-factor authentication](/docs/auth/two-factor).

<Note title="The API Key is a public key">
  The purpose of the API Key is to block requests that have no identity at all, for example mass automated registration, so it is not a secret and can be placed in frontend code. What really needs to be protected carefully are the user's access token and refresh token.
</Note>

## How it works [#how-it-works]

<Mermaid
  chart={`sequenceDiagram
  participant C as Frontend
  participant A as Project API
  C->>A: POST /api/auth/register (X-API-KEY)
  A-->>C: 201 user
  C->>A: POST /api/auth/login (X-API-KEY)
  A-->>C: access_token + refresh_token
  C->>A: GET /api/posts (Authorization: Bearer access)
  A-->>C: data
  C->>A: POST /api/auth/refresh (refresh_token)
  A-->>C: new access_token`}
/>

### Endpoints [#endpoints]

| Endpoint | Authentication | Description |
| --- | --- | --- |
| `POST /api/auth/register` | `X-API-KEY` | Register |
| `POST /api/auth/login` | `X-API-KEY` | Sign in and get tokens |
| `POST /api/auth/refresh` | refresh token | Exchange a refresh token for a new access token |
| `POST /api/auth/logout` | `X-API-KEY` | Sign out |
| `GET /api/users/me` | Bearer token | The signed-in user's data, plus `two_factor_enabled` (whether two-factor authentication is on) |
| `POST /api/auth/forgot-password` | — | Start a password reset (sends a verification code) |
| `GET /api/auth/{provider}/login` | — | The entry point of third-party sign-in (OAuth) |
| `GET` / `POST /api/auth/{provider}/callback` | — | The third-party sign-in callback (Apple uses `POST`) |
| `POST /api/auth/{provider}/token` | `X-API-KEY` | Exchange an authorization code for the third party's access token (for example LINE) |
| `POST /api/auth/2fa/*` | Varies by endpoint | See [Two-factor authentication](/docs/auth/two-factor) |

### Registration [#registration]

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "X-API-KEY: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"account": "new@example.com", "password": "password123"}'
```

| Column | Rule |
| --- | --- |
| `account` | Required; an email or an E.164 international phone number (for example `+886912345678`) |
| `password` | Required; at least 8 characters |

- Success returns `201`; an existing account returns `409`.
- A new user automatically gets the `user` role (role id 4).

### Sign-in [#sign-in]

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "X-API-KEY: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"account": "new@example.com", "password": "password123"}'
```

```json
{
  "code": 200,
  "message": "OK",
  "data": {
    "access_token": "eyJhbGciOi...",
    "refresh_token": "eyJhbGciOi..."
  }
}
```

- A wrong account or password returns `401`.
- An `access_token` cookie (`HttpOnly`, `Secure`) is also set, for browsers to use directly.
- A user with 2FA enabled does not get tokens directly. See [Two-factor authentication](/docs/auth/two-factor).

### Using the access token [#using-the-access-token]

Private endpoints take a Bearer token in the `Authorization` header:

```bash
curl http://localhost:8080/api/users/me \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

The server first reads the token from the `Authorization` header, and if it is absent, from the `access_token` cookie.

### Refreshing tokens [#refreshing-tokens]

After the access token expires, exchange the refresh token for a new one:

```bash
curl -X POST http://localhost:8080/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "eyJhbGciOi..."}'
```

A new `access_token` is returned. An invalid or expired refresh token returns `401`, and the user must sign in again.

### Revoking refresh tokens [#revoking-refresh-tokens]

In the following cases, an old sign-in is invalidated and its refresh token can no longer be exchanged for a new access token:

- After the user **changes their password**, all sign-ins issued before the change (including refresh tokens) are invalidated.
- The account is **disabled or deleted**.

An access token that has already been issued is stateless and only becomes invalid when it expires (120 minutes by default, adjustable in [Project settings](/docs/project-management/settings)). Revocation only affects exchanging a refresh token for a new access token. An old refresh token that was issued before this feature went live and has no state stamp keeps working until it expires naturally (at most 7 days).

### Token contents and lifetime [#token-contents-and-lifetime]

- The JWT contains the user id and the `roles`, and permission decisions are based on these roles.
- The access token and refresh token use separate secrets, and their lifetimes are decided by the project settings (`JWTExpiration`, `JWTRefreshExpiration`).

### Other sign-in methods [#other-sign-in-methods]

| Method | Description |
| --- | --- |
| OAuth | `GET /api/auth/{provider}/login`, supporting Google, GitHub, Facebook, LINE and Apple. When it completes, the user is redirected to the redirect URL you configured, with `access_token` and `refresh_token` in the URL **`#fragment`** (`#access_token=...&refresh_token=...`), **not** in the query. The frontend must read `location.hash` and clear the URL immediately afterwards. Apple's callback uses `POST`. For users with 2FA enabled, see [Two-factor authentication](/docs/auth/two-factor) |
| Forgot password | `POST /api/auth/forgot-password` with `account` (email or phone). The system generates a **verification code** and sends it to the user; when the user signs in with that code as the `password`, it becomes the new password |

## Prerequisites [#prerequisites]

- The project's schema has a `users` table (the default schema already includes `users`, `roles` and `user_roles`).
- You have the project's API Key. See the [overview](/docs).

## Procedure [#procedure]

<Steps>
<Step>

### Create users [#create-users]

Use the default schema, or create your own. The `password_hash` column must be marked `@type=encode @rule=hide`, and permissions are set with `@oso`.

</Step>
<Step>

### Register and sign in [#register-and-sign-in]

Call `register` to create a user, then `login` to get tokens.

</Step>
<Step>

### Call a private endpoint [#call-a-private-endpoint]

Send `Authorization: Bearer <access_token>`.

</Step>
<Step>

### Set permission rules [#set-permission-rules]

Add [`@oso`](/docs/annotations/permissions) to a table and check how different roles behave.

</Step>
<Step>

### (Optional) Enable 2FA [#optional-enable-2fa]

See [Two-factor authentication](/docs/auth/two-factor).

</Step>
</Steps>

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title='Calling login / register returns 401 "api key is required"?'>

These two endpoints must carry the `X-API-KEY` header, and its value must match the project's API Key. A missing one returns `api key is required`, and a mismatching one returns `invalid api key`.

</Accordion>
<Accordion title="You sent a token but still get 401?">

Check that the format is `Authorization: Bearer <token>` (a space after Bearer) and that the token has not expired. If it has expired, exchange it with `refresh`.

</Accordion>
<Accordion title="403?">

The token is valid but the role is not allowed by the table's `@oso` rules. Check the [permission rules](/docs/annotations/permissions).

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Roles and permissions](/docs/auth/roles)
- [Two-factor authentication](/docs/auth/two-factor)
- [Permissions @oso](/docs/annotations/permissions)
- [Generated API](/docs/generated-api)
