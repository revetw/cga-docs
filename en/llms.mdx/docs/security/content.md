# Security best practices

- URL: https://revetw.github.io/cga-docs/en/docs/security
- Summary: A pre-launch security checklist: public tables, permission rules, workflow privileges, keys, CORS, JWT and the public files of a website.
- Product: CodeGenApps (CGA)

## Overview [#overview]

CGA's security-related rules are spread across several chapters. This page gathers the items that most often go wrong into one checklist, which we suggest you work through before a project goes live. Each item links to the relevant chapter so you can look up the details.

## Tables and permissions [#tables-and-permissions]

<Important title="Tables that need protection must have @oso">
  For a table without `@oso`, all its endpoints are public under `/api/public/`, with no sign-in required, and anyone can read and write. A `TABLE_PUBLIC` warning appears on save, but it does not stop you from saving, so check yourself that every table that needs protection has been configured.
</Important>

| Check | How |
| --- | --- |
| Every table has `@oso` | Unless the data is meant to be public |
| Users can only access their own data | Give `user`'s read, update and delete the condition `user_id eq actor.id`, and fill in the owner automatically with `@type=auto_set_user_id`. See [Permissions](/docs/annotations/permissions) |
| Only some actions are public | Use `@public_methods=["GET"]`, and do not make the whole table public |
| Sensitive columns do not leak | Use `@rule=hide` for passwords, TOTP secrets and the like, and add `@type=encode` for passwords |
| Columns users must not change themselves | `@type=admin_only` (for example `is_active`, `role`) to prevent mass assignment. When owners need to make a specific change (such as cancelling a booking), add `@owner_can_set` |
| Stock and points | `@type=atomic` plus `admin_only`, and only change them with `adjust` |
| The `@oso` JSON is correct | A wrong format falls back to "admin only", and the condition only supports "a column of this table `eq` `actor.id`" |

## Workflows are privileged processes [#workflows-are-privileged-processes]

<Important title="Workflows with system permissions do not check @oso">
  A workflow has two permission modes. **Caller permissions** (the default for new workflows) apply `@oso` and `admin_only`. The `apiNode` of **system permissions** calls the service layer directly, **does not apply `@oso`**, and does not add owner-scoped conditions or `admin_only` stripping automatically. For a workflow with system permissions, whoever can call it can do everything inside it.
</Important>

- Workflow endpoints **require a token** by default. Turn that off only for those that must be public, such as payment callbacks.
- A public workflow should only do the **necessary** writes, and verify the source right at the start (for example the signature check of ECPay's `/ecpay/callback`).
- When you need "only a certain role" or "only your own data", check it yourself inside the flow with `conditionNode`. You can also use "limit which roles can call" to block callers who should not call it, and use `triggerNode.user` to get the caller's trusted identity.
- `transactionNode` guarantees data consistency and is not a permission mechanism.

## Keys and secrets [#keys-and-secrets]

| Item | Description |
| --- | --- |
| Public API Key | A public key that can go in the frontend. It only blocks requests with "no identity at all" |
| User tokens | Do not write access / refresh tokens into code or a public website |
| Third-party service keys | Held by the server (configured in the Marketplace). **Do not** put them in the frontend |
| Website files | The files of a deployed website are **entirely public**, so do not put any secret in them |
| JWT secret | Regenerating signs all users out, so only do it when it has leaked |
| Regenerating the Public API Key | The old key becomes invalid immediately, so first update every application that uses it |
| Call permissions of connectors | Connector endpoints use your project's keys, and **by default only `admin` can call them directly**. Think carefully before opening them to other roles (refunds, broadcasts and sending email all touch your third-party account), and let members use these features through workflows |
| Webhook signing secret | Used to verify the source of requests sent by `@webhooks` and the platform. The receiver must verify the signature |
| Console sign-in cookie | It is only sent back to the platform's own API, not to your project API (`*.cgapps.dev`), and is not carried into workflows |

## Network and frontend [#network-and-frontend]

- **CORS**: allow only your frontend domains (full URLs). The wildcard `*` and empty values are blocked by the check on save (`400`). Sites on `*.pages.dev` are allowed by default, and a custom domain is added automatically once bound.
- **SSRF**: `httpRequestNode` and webhooks block connections to internal networks, private ranges and cloud metadata. Do not try to get around this.
- **Public callback endpoints**: external callbacks such as payments cannot carry a token, so you must verify their signatures yourself.

## Accounts [#accounts]

- Enable [2FA](/docs/auth/two-factor) for high-privilege accounts (admin).
- Registration passwords must be at least 8 characters. Changing OAuth sign-in settings is limited to owner / admin, and secrets are masked.
- Review the [project members](/docs/project-management/members) regularly and remove people who no longer need access. A viewer cannot change the schema or deploy.

## SQL and administration tools [#sql-and-administration-tools]

- The **SQL Console** can be written to by the project roles owner, admin and editor (only a viewer is read-only), and it **bypasses** `@oso`, `admin_only` and cache invalidation. Use it only when necessary, and always add a `WHERE` to `UPDATE` / `DELETE`.
- **SQL to API** requires sign-in by default. Check the risk when you make it public. `@rule=hide` columns can only be written and not read.
- Data management calls the API with your project role: owner, admin and editor act as `admin`, and a viewer uses a read-only role and can only read.

## Production [#production]

- The production environment is **read-only** in the console, and changes go through a deployment plan.
- Changes that delete data can only be approved by the project owner, and are backed up automatically before they are applied (kept for 90 days).
- An AI tool (cga-mcp) always asks you before deploying to or changing production. Check the content of an approval link before you agree.

## Pre-launch checklist [#pre-launch-checklist]

- [ ] Every table has `@oso`, or is public on purpose and confirmed.
- [ ] There are no unresolved warnings other than `TABLE_PUBLIC`.
- [ ] Sensitive columns have `@rule=hide`, and passwords have `@type=encode`.
- [ ] Columns users must not change have `@type=admin_only`.
- [ ] Workflow endpoints require a token, and public workflows verify their source.
- [ ] CORS lists only your domains.
- [ ] There is no private key in the website or frontend code.
- [ ] 2FA is enabled for admin accounts.
- [ ] You have tested fully in dev before going to production with a deployment plan.

## Related resources [#related-resources]

- [Permissions](/docs/annotations/permissions)
- [Workflow engine](/docs/workflow)
- [Project settings](/docs/project-management/settings)
- [Errors and status codes](/docs/errors)
