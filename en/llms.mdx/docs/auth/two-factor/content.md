# Two-factor authentication (2FA)

- URL: https://revetw.github.io/cga-docs/en/docs/auth/two-factor
- Summary: TOTP two-factor authentication compatible with Google Authenticator: conditions to enable it, endpoints, the sign-in flow and protections.
- Product: CodeGenApps (CGA)

## Overview [#overview]

CGA has built-in two-factor authentication (TOTP), which is compatible with authenticator apps such as Google Authenticator. Once a user enables it, signing in requires not only the password but also the 6-digit code shown in the app. This page explains the conditions to enable it, the related endpoints and the sign-in flow, and what to do when a device is lost. We recommend enabling it at least for accounts with administrative permissions.

## Conditions to enable it [#conditions-to-enable-it]

As long as the `users` table has a `totp_secret` column, the 2FA endpoints and the two-step sign-in flow are generated automatically when the API is generated. The default schema already contains this column.

```sql
"totp_secret" VARCHAR(255),
COMMENT ON COLUMN "users"."totp_secret" IS 'TOTP secret (empty = not enabled, has a value = enabled) @rule=hide @type=admin_only';
```

<Important title="Older projects need the column added">
  If your `users` table has no `totp_secret`, the system cannot detect it and **generates no 2FA code at all**. Add this column and its annotation first, then save and deploy.
</Important>

| Column meaning | Description |
| --- | --- |
| Empty | This user has not enabled 2FA |
| Has a value | 2FA is enabled |
| `@rule=hide` | The secret does not appear in any API response |
| `@type=admin_only` | Values written by a non-`admin` through ordinary CRUD (REST, GraphQL, WebSocket) are silently stripped. An ordinary user can only change it through the dedicated 2FA endpoints below |

## Endpoints [#endpoints]

The Swagger tag is `2fa`.

| Endpoint | Authentication | Description |
| --- | --- | --- |
| `POST /api/auth/2fa/setup` | Bearer | Generates a new secret and returns `secret` and `otpauth_url` (which the frontend uses to draw a QR code). **This step does not enable it yet.** The issuer shown in the authenticator app is the **project name**, and the API domain is used only when there is no name |
| `POST /api/auth/2fa/activate` | Bearer | Takes `secret` and the 6-digit code from the authenticator. Only when verification succeeds is it stored and enabled. If it is already enabled it returns `409`, and you must disable it first |
| `POST /api/auth/2fa/disable` | Bearer | Takes the current 6-digit code to confirm the user, then clears the secret and disables it |
| `POST /api/auth/2fa/login` | `X-API-KEY` | The second step of the two-step sign-in |

The `code` column must be a 6-digit number.

## The two-step sign-in flow [#the-two-step-sign-in-flow]

<Mermaid
  chart={`sequenceDiagram
  participant C as Frontend
  participant A as Project API
  C->>A: POST /api/auth/login (account + password)
  A-->>C: mfa_required: true + mfa_token (short-lived)
  C->>A: POST /api/auth/2fa/login (mfa_token + 6-digit code)
  A-->>C: access_token + refresh_token`}
/>

For a user with 2FA enabled, when the password is correct, `POST /api/auth/login` **no longer issues tokens directly**, and returns instead:

```json
{
  "code": 200,
  "message": "OK",
  "data": {
    "mfa_required": true,
    "mfa_token": "eyJhbGciOi..."
  }
}
```

The frontend then calls the second step with the `mfa_token` and the 6-digit code from the authenticator app:

```bash
curl -X POST http://localhost:8080/api/auth/2fa/login \
  -H "X-API-KEY: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"mfa_token": "eyJhbGciOi...", "code": "123456"}'
```

On success, the real `access_token` and `refresh_token` are returned.

- The `mfa_token` is a short-lived token (valid for 5 minutes).
- For a user who has not enabled 2FA, behavior is unchanged: one sign-in gives tokens.
- **OAuth sign-in** and `UsersService.Login` inside workflows also always follow the two-step `mfa_token` flow. The OAuth redirect carries `mfa_required=true&mfa_token=...` in the URL `#fragment` (after the `#`, like the tokens, and not in the query). When the frontend sees `mfa_required`, it goes on to the second step `2fa/login`.

## Protections [#protections]

The code checks of `disable` and `login` have the following protections:

| Mechanism | Description |
| --- | --- |
| Lockout after errors | After **5 consecutive errors** for the same user, they are locked out for 5 minutes and `429` is returned |
| Replay protection | A code that has already been used cannot be used again within its validity period |

<Note title="Multi-replica deployments">
  The error counts and the replay-protection state are kept in the memory of a single process. When several replicas are deployed, each replica counts separately.
</Note>

## How to use [#how-to-use]

### A user enables 2FA [#a-user-enables-2fa]

<Steps>
<Step>

### Sign in and call setup [#sign-in-and-call-setup]

Call `POST /api/auth/2fa/setup` with the access token to get `secret` and `otpauth_url`.

</Step>
<Step>

### Scan the QR code [#scan-the-qr-code]

The frontend draws `otpauth_url` as a QR code, and the user scans it with Google Authenticator.

</Step>
<Step>

### Call activate [#call-activate]

The user enters the 6-digit code shown in the app, and the frontend sends `secret` and `code` to `POST /api/auth/2fa/activate`. After success, 2FA is enabled.

</Step>
</Steps>

### Forced disabling in the console [#forced-disabling-in-the-console]

When a user cannot sign in (for example, they lost their phone), admin can force-disable 2FA with "**Disable 2FA**" (which clears their `totp_secret`) on that user in the `users` table of [Data Manage](/docs/data-management).

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="The /auth/2fa endpoints were not generated?">

Check that the `users` table has a `totp_secret` column, and save and deploy after adding the column.

</Accordion>
<Accordion title="activate returns 409?">

The user has already enabled 2FA. Disable it with `disable` first, then run `setup` again.

</Accordion>
<Accordion title="A correct code is entered but fails?">

Check that the phone's time is accurate (TOTP depends on time), and that the same code has not already been used. After 5 consecutive errors, the user is locked out for 5 minutes (`429`).

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Authentication, roles and 2FA](/docs/auth)
- [Roles and permissions](/docs/auth/roles)
- [Special columns @type](/docs/annotations/column-types)
