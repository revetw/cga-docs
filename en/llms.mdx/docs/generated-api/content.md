# Generated API

- URL: https://revetw.github.io/cga-docs/en/docs/generated-api
- Summary: One schema produces REST, GraphQL, WebSocket and Swagger. Covers endpoints, response format, authentication, and public and private paths.
- Product: CodeGenApps (CGA)

## Overview [#overview]

This page describes the overall shape of the project API after deployment, including endpoint paths, the format of requests and responses, status codes, and the Swagger documentation. We suggest reading it after you have designed your tables and annotations, as a reference when connecting a frontend or other systems.

For every table that has a primary key, CGA generates the following interfaces:

- REST CRUD endpoints and batch endpoints.
- A matching GraphQL interface (enabled with `--graphql` at generation) and WebSocket interface (enabled with `--ws`).
- Swagger documentation with complete descriptions.

The three protocols share the same permission rules (see [Permissions](/docs/annotations/permissions)), so there is no need to configure them separately for each protocol.

<Note title="A table must have a primary key">
  A table without a primary key produces no API. Single and composite primary keys use different templates, and the form of the endpoints differs slightly, as described below.
</Note>

## How it works [#how-it-works]

The generated project is a Go (Gin) service, and all REST endpoints are mounted under `/api`:

| Path | Content |
| --- | --- |
| `/api/{table}` | Private endpoints, which need `Authorization: Bearer <access token>` |
| `/api/public/{table}` | Public endpoints, no token needed (the table has no `@oso`, or the action is listed in `@public_methods`) |
| `/api/auth/*` | Registration, sign-in, token refresh, 2FA and so on. See [Authentication](/docs/auth) |
| `/swagger/index.html` | Swagger UI |
| `/api/query` | GraphQL endpoint (`--graphql`) |
| `/api/playground` | GraphQL Playground (`--graphql`) |
| `/api/schema.graphqls` | The GraphQL SDL source file (`--graphql`) |
| `/ws` | The local WebSocket simulation gateway (`--ws`) |

## Endpoints (single primary key) [#endpoints-single-primary-key]

Taking the `posts` table as an example:

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/posts` | Create one record, returns `201` |
| `GET` | `/api/posts` | List, with pagination, sorting and filtering. See [List queries](/docs/generated-api/list-queries) |
| `GET` | `/api/posts/{id}` | Get one record |
| `PUT` | `/api/posts/{id}` | Update |
| `PATCH` | `/api/posts/{id}` | Partial update |
| `DELETE` | `/api/posts/{id}` | Delete |
| `POST` | `/api/posts/batch` | Batch create |
| `PUT` | `/api/posts/batch` | Batch update |
| `DELETE` | `/api/posts/batch` | Batch delete |
| `GET` | `/api/posts/by_{column}/{value}` | Query by a **single-column unique index**; returns an array, and `200` with `[]` when nothing is found |
| `POST` | `/api/posts/{id}/{column}/adjust` | Atomic increment / decrement (when the column is marked `@type=atomic`). See [Atomic operations](/docs/atomic) |
| `POST` | `/api/posts/search/vector` | Vector similarity search (when there is a `vector` column) |

For a `uuid` primary key, the path parameter is `{uuid}`. The `users` table additionally has `GET /api/users/me` (the signed-in user) and `GET /api/users/{id}/roles`.

### Composite primary keys [#composite-primary-keys]

A table with a composite primary key has no `/{id}` path:

- The single-record `GET` / `PUT` / `DELETE` path is `/api/{table}`, and the **primary key columns are passed as parameters**.
- The list is `GET /api/{table}/list`.
- Batch update and batch delete identify records by the primary key combination.
- On creation, the primary key columns are supplied by the client.

### Batch operations [#batch-operations]

| Operation | Request body |
| --- | --- |
| Batch create | Multiple records |
| Batch update | `{"items": [ { "id": 1, ... }, ... ]}` |
| Batch delete | `{"ids": [1, 2, 3]}` |

Batch operations complete with **a single SQL statement**: batch create builds a multi-row `INSERT`, batch update uses `UPDATE ... FROM (VALUES ...)`, and batch delete uses `DELETE ... WHERE IN (...)`. This is much faster than handling records one by one, and has none of the round-trip cost of a per-record loop.

<Tip>
  When you write a lot of data at once (import, synchronization), use the batch endpoints and do not call the single-record endpoint in a loop.
</Tip>

## Column rules for create and update [#column-rules-for-create-and-update]

The columns of a request are decided automatically from the table structure and annotations:

| Column | In a create request |
| --- | --- |
| Single primary key (auto increment) | Does not appear |
| `created_at`, `updated_at`, `@type=auto_createdtime/auto_updatedtime` | Do not appear; filled in by the server |
| `@type=auto_set_user_id` | Filled in with the signed-in user's id from the JWT (a value sent by an ordinary user is replaced). Admin can specify it explicitly, for example to create data on behalf of a member |
| `@type=admin_only` | Values sent by non-admins are silently stripped; only admin can write |
| Not a primary key and has `DEFAULT` | **Optional**; the database default is used if not sent |
| Allows `NULL` | Optional |
| Everything else `NOT NULL` | Required |
| `@rule=hide` | Does not appear in responses |

## Response format [#response-format]

All responses use a uniform outer structure.

A single record or the result of an operation:

```json
{
  "code": 200,
  "message": "OK",
  "data": { "id": 1, "title": "Hello" }
}
```

A successful creation returns `201`, and `message` is `"Created"`.

A list (with pagination and the optional aggregate `meta`):

```json
{
  "code": 200,
  "message": "OK",
  "data": [ { "id": 1, "title": "Hello" } ],
  "pagination": { "total": 42, "page": 1, "pageSize": 10 },
  "meta": { "total": 120, "...": "plus the aggregates you asked for when the meta parameter is used" }
}
```

An error:

```json
{ "code": 400, "message": "A specific error message" }
```

### Status codes [#status-codes]

| Status code | Typical situation |
| --- | --- |
| `200` / `201` / `204` | Success / created successfully / success with no response body (delete, batch update and batch delete) |
| `400` | A malformed request, a column validation failure, or a database constraint violation (a missing required column, a value out of range, a wrong format, a failed `CHECK`) |
| `401` | A missing or invalid token / API Key |
| `403` | Authenticated, but the permission rules do not allow it |
| `404` | The data was not found |
| `409` | A conflict, for example the account already exists; insufficient stock for an atomic `adjust`; deleting a record that is still referenced by other data |
| `422` | The foreign key does not exist: the referenced record was not found |
| `429` | The plan's API rate limit was exceeded |
| `500` | A server error |

### Database constraint errors [#database-constraint-errors]

A database constraint error is a problem with the client's data, so the API turns it into a clear 4xx message and not a `500`:

| Situation | Status code | Message |
| --- | --- | --- |
| A foreign key points to a record that does not exist | `422` | `invalid reference: ... must refer to an existing record in ...` |
| Deleting a record that is still referenced | `409` | `this record is still referenced by ...; delete or update those records first` |
| A `NOT NULL` column is missing a value | `400` | `missing required field: ...` |
| A value is too long, out of range or in the wrong format | `400` | `invalid value: ...` |

The messages never contain data values, so they cannot be used to probe whether other data exists.

<Note title="Third-party service endpoints">
  When you call a third-party service endpoint directly, the original response content is **passed through** and the outer structure above is not used (when it is called inside a workflow the outer layer is removed, see [Third-party integrations](/docs/integrations)). Custom SQL endpoints do use the standard outer structure above (`code`, `message`, `data`, plus `pagination` for lists).
</Note>

## Swagger [#swagger]

- Swagger UI is at `/swagger/index.html`. Every endpoint has complete parameters, request body, response examples and the list of usable columns.
- The description of a list endpoint lists the **usable `filter` and `sort` columns**, the relationships that can be expanded, and the default filter.
- Public endpoints are under `/api/public/*`. Private endpoints show a lock icon and need a Bearer token.
- Every endpoint has a stable operation ID.

<Tip title="Connecting AI and frontends">
  Swagger is the authoritative description of a project API. AI assistants and frontend code can read the live Swagger `doc.json` directly, or use the [MCP tools](/docs/ai-reference) to query the request and response structure of an endpoint.
</Tip>

## How to use [#how-to-use]

<Steps>
<Step>

### Generate and start [#generate-and-start]

Generate the API in the project and start it (cloud deployment, or `scaffold run` locally, which listens on `8080` by default).

</Step>
<Step>

### Open Swagger [#open-swagger]

Browse to `/swagger/index.html` and look at the endpoints.

</Step>
<Step>

### Get a token [#get-a-token]

Call `POST /api/auth/login` to get an `access_token` (see [Authentication](/docs/auth)).

</Step>
<Step>

### Call endpoints [#call-endpoints]

Call private endpoints with `Authorization: Bearer <access_token>`.

</Step>
</Steps>

```bash
# Create a post
curl -X POST http://localhost:8080/api/posts \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "Hello", "content": "World"}'

# List posts, with the author
curl "http://localhost:8080/api/posts?expand=users&sort=id_desc" \
  -H "Authorization: Bearer $TOKEN"
```

## Other automatically generated features [#other-automatically-generated-features]

| Feature | Description | See |
| --- | --- | --- |
| Third-party service endpoints | Line, Telegram, Stripe, ECPay, Twilio and others | [Third-party integrations](/docs/integrations) |
| Custom SQL endpoints | Define SQL query endpoints with cloud settings, without changing code | [Advanced API](/docs/advanced-api) |
| Workflow endpoints | `POST /api/workflow/{id}/execute` | [Workflow engine](/docs/workflow) |
| Short-lived cache | The list API caches by full URL for 15 seconds (invalidated immediately after a write) | [Async and performance](/docs/async-performance) |

## Related resources [#related-resources]

- [List queries](/docs/generated-api/list-queries)
- [GraphQL and WebSocket](/docs/generated-api/graphql-and-websocket)
- [Permissions](/docs/annotations/permissions)
- [Authentication, roles and 2FA](/docs/auth)
