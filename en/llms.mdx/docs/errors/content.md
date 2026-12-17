# Errors and status codes

- URL: https://revetw.github.io/cga-docs/en/docs/errors
- Summary: Common HTTP status codes and error messages for the project API, authentication, atomic operations, workflows, deployment and plan limits, with where to look.
- Product: CodeGenApps (CGA)

## Overview [#overview]

This page gathers the common HTTP status codes and error messages for the project API, authentication, atomic operations, workflows, deployment and plan limits, and explains the likely causes and where to look. When you hit an error, we suggest checking the status code and the message in the response first. The error format of the project API is uniform:

```json
{ "code": 400, "message": "A specific error message" }
```

An error response is always `{ "code": ..., "message": "..." }`. When a third-party service endpoint is called directly and succeeds, the original response is passed through and the success outer format is not used (custom SQL endpoints do use it). See [Generated API](/docs/generated-api).

## Status codes of the project API [#status-codes-of-the-project-api]

| Status code | Typical situations | What to check |
| --- | --- | --- |
| `200` / `201` / `204` | Success / created successfully / success with no response body (delete, batch update, batch delete) | — |
| `202` | An asynchronous write was accepted and has not yet been written to the database | See [Async and performance](/docs/async-performance) |
| `400` | A malformed request, an `@validate` failure, a `NOT NULL` column missing a value, a value out of range or in the wrong format, a failed `CHECK` | Compare with the request structure in Swagger and the [validation rules](/docs/annotations/validation-and-output) |
| `401` | No token, or the token is invalid or expired; a missing or wrong `X-API-KEY` | See [Authentication](/docs/auth) |
| `403` | Authenticated, but the [`@oso`](/docs/annotations/permissions) rules do not allow it; the workflow limits which roles may call it; a value outside the `@owner_can_set` list | Check the table's rules, the workflow's role restriction and the user's roles |
| `404` | The data was not found | Check the id and the environment |
| `409` | A conflict: the account already exists, insufficient stock for `adjust` (including `adjust` inside a workflow), deleting a record that is still referenced, a SQL API affecting more rows than allowed, 2FA already enabled, uploading to a file that already exists (without `overwrite`) | Act on the message |
| `422` | A foreign key points to a record that does not exist | Create the referenced record first |
| `429` | The plan's API rate limit was exceeded; consecutive wrong 2FA codes locked the account; more than 30 deployments of the same site in an hour | See [Plans and billing](/docs/project-management/plans-and-billing) |
| `500` | A server error; a failing node in a workflow is also generally a 500 | Read `message`; see [Workflows](/docs/workflow) |
| `502` | A third-party connector's key is invalid (the other side returned `401` / `403`), the other side returned `5xx`, or it cannot be reached | Check the connector's key in the Marketplace; see [Third-party integrations](/docs/integrations) |

Error messages for database constraints **contain no data values**, so they cannot be used to probe whether other data exists.

## Authentication [#authentication]

| Message or situation | Status code | Description |
| --- | --- | --- |
| `api key is required` | `401` | `login`, `register`, `logout` or `2fa/login` was called without `X-API-KEY` |
| `invalid api key` | `401` | `X-API-KEY` does not match the project's Public API Key |
| `invalid username or password` | `401` | The account or password is wrong |
| `account already exists` | `409` | The account being registered already exists |
| `invalid account format` | `400` | The account must be an email or an E.164 phone number |
| Password too short | `400` | The registration password must be at least 8 characters |
| 2FA `activate` when already enabled | `409` | Disable it first, then set it up again |
| 5 consecutive 2FA errors | `429` | Locked out for 5 minutes |

## Atomic operations and data [#atomic-operations-and-data]

| Situation | Status code |
| --- | --- |
| Calling `adjust` directly, and the deduction would go below 0 | `409` |
| Calling `adjust` in a workflow with insufficient stock | `409` (the same as a direct call), and the whole block rolls back |
| Violating a unique constraint on creation (calling the API directly) | `409` |
| A foreign key does not exist | `422` |

## Workflows [#workflows]

| Situation | Description |
| --- | --- |
| A node fails | Usually `500`, with `message` holding the error. Inside a `transactionNode`, the whole block has been rolled back |
| An `apiNode` with caller permissions is denied, or a third-party connector returns a correctable `4xx` | The workflow returns the same `4xx` |
| A record is not found under system permissions | `404` |
| Webhook source verification fails (LINE / Telegram) | `401`, with a fixed message only |
| A custom `responseNode` | Returns the status code and body you set |
| The number of workflows reached the limit | Blocked on creation (`403`) |
| SSRF protection | An `httpRequestNode` that connects to an internal network or a cloud metadata address is blocked |

## Console and deployment [#console-and-deployment]

| Situation | Description |
| --- | --- |
| Saving a schema is blocked | A list of problems is returned: `PK_MISSING`, `TYPE_UNSUPPORTED` and so on. See [Saving, checks and deployment](/docs/schema-designer/save-and-checks) |
| Deployment or saving returns `409` | The schema difference is still being calculated after saving (about 20 seconds), a build or deployment is already running, someone saved a newer version after you opened the designer, or the production deployment plan is out of date (generate a new plan) |
| `permission denied` (`403`) | Your project role is viewer. See [Members and roles](/docs/project-management/members) |
| `reaching the max ... count` (`403`) | The plan limit was reached (tables, workflows and so on) |
| A file upload returns `403` | The project's file capacity (development + production combined) has reached the plan limit |
| Free plan deploying to production, or Free / Hobby inviting members (`403`) | The plan does not support it. Upgrade the plan |
| A backup restore returns `409` | The project is building, deploying or restoring. Try again later |
| The production deployment plan says "cannot run" | These changes would certainly fail in production. Go back to dev and fix them |
| A site deployment is refused | The file count or size limit, a name that does not follow the rules, or more than 30 per hour. See [Deploying a frontend website](/docs/deploy-frontend) |
| The plan does not support custom domains | `403`. Upgrade the plan |

## Troubleshooting flow [#troubleshooting-flow]

1. Look at the status code and `message`.
2. In the Dashboard's [API call logs](/docs/project-management/monitoring), use "errors only" to find that request.
3. Compare with the "Troubleshooting" section of the page for that feature.
4. Still stuck: create a ticket on the support page of the console.

## Related resources [#related-resources]

- [Generated API](/docs/generated-api)
- [Authentication, roles and 2FA](/docs/auth)
- [Security best practices](/docs/security)
