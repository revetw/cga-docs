# Advanced API

- URL: https://revetw.github.io/cga-docs/en/docs/advanced-api
- Summary: Vector similarity search, full-text search, custom SQL endpoints with SQL Builder, and webhooks triggered when data changes.
- Product: CodeGenApps (CGA)

## Overview [#overview]

Besides the standard CRUD endpoints, CGA offers several advanced capabilities for AI applications, report queries and system integration. This page introduces how to configure each and what limits apply, and you can jump straight to the section you need:

| Capability | Purpose |
| --- | --- |
| [Vector similarity search](#vector-similarity-search) | Supports AI applications and retrieval-augmented generation (RAG) |
| [Full-text search](#full-text-search) | Search text with the `q` parameter |
| [Custom SQL endpoints](#custom-sql-endpoints-sql-builder) | Define reports and complex queries with SQL, without writing backend code |
| [Webhooks](#webhooks) | Notify external systems automatically when data changes |

## Vector similarity search [#vector-similarity-search]

Using pgvector, the following is generated automatically for a table that has a `VECTOR` column:

```text
POST /api/{table}/search/vector
```

### Configuration [#configuration]

Add `@vector_searchable` to the **column** comment (when it is not written, it is enabled automatically as long as there is a `VECTOR` column, using the first vector column and `cosine_distance` by default):

```sql
COMMENT ON COLUMN documents.embedding IS 'Embedding vector @vector_searchable="hnsw,cosine_distance"';
```

| Setting | Options |
| --- | --- |
| Index type | `hnsw` (default), `ivfflat` |
| Distance metric | `cosine_distance` (default), `l2_distance`, `inner_product` |

- Each table supports only one vector search column.
- The column type must specify the dimension, for example `VECTOR(1536)`. A `vector` over 2000 dimensions with an index is blocked (see [Column types](/docs/schema-designer/field-types)).

### Request [#request]

| Column | Type | Description |
| --- | --- | --- |
| `vector` | Array of numbers | Required. The vector to query, whose dimension must match the column |
| `limit` | Integer | Optional. The number of records to return, 1–100 |

```bash
curl -X POST http://localhost:8080/api/documents/search/vector \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"vector": [0.12, -0.03, 0.88], "limit": 5}'
```

Results are sorted by similarity and are still protected by [permissions](/docs/annotations/permissions).

## Full-text search [#full-text-search]

When a table has a `TSVECTOR` column named `search_vector`, the list endpoint supports `q` automatically:

```text
GET /api/articles?q=search+term
```

We recommend creating an index on `search_vector`. For the other list parameters, see [List queries](/docs/generated-api/list-queries).

## Custom SQL endpoints (SQL Builder) [#custom-sql-endpoints-sql-builder]

Define an API endpoint with a piece of SQL, without writing backend code. It suits reports and complex queries. After you add or change an endpoint, the API must be regenerated and deployed for it to take effect.

### Definition [#definition]

The configuration of each endpoint contains:

| Item | Description |
| --- | --- |
| `path` | The path, which must start with `/`. It cannot contain spaces, quotes, backticks, `\`, control characters or `..` |
| `method` | The HTTP method, restricted by the kind of SQL statement (see the table below) |
| SQL | Uses `:named` parameters, for example `WHERE id = :id` |
| JSON Schema of the request and response | The parameters and the returned structure |

| Kind of SQL | Allowed methods |
| --- | --- |
| `SELECT` | `GET`, `POST` |
| `INSERT` | `POST` |
| `UPDATE` | `PUT` |
| `DELETE` | `DELETE` |

Parameters are bound automatically to the request body (`POST` / `PUT`) or the query string (`GET`). `page` and `pageSize` are always optional, and text parameters also accept JSON numbers.

```bash
# SQL: SELECT id, account, provider FROM users WHERE id = :id AND account = :account
curl -X POST http://localhost:8080/api/users/twobind \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"id": 1, "account": "admin@admin.com"}'

# SQL: SELECT id, account FROM users ORDER BY id (paging is applied by the system, do not write OFFSET / LIMIT yourself)
curl "http://localhost:8080/api/me?page=1&pageSize=10" \
  -H "Authorization: Bearer $TOKEN"
```

### Security rules [#security-rules]

The SQL is checked on save with the same rules as the generator. If it does not comply, `400` is returned right away with the reason (`POST /projects/:id/sql-builders/validate` can check only, without saving). It is checked once more when the API is generated, and **if any check fails, that endpoint is not generated**. The deployment result (`deploy_status` in MCP) reports which endpoints were not generated and why.

<Important title="Only a single statement, and no DDL">
  The SQL must be a single statement. DDL (`CREATE`, `DROP`, `ALTER` and so on), `SELECT ... INTO`, and dangerous functions (such as `set_config`, `pg_terminate_backend`, `dblink*`) are forbidden. For `SELECT`, CTEs that modify data and `FOR UPDATE` are also forbidden.
</Important>

**Write SQL (`INSERT` / `UPDATE` / `DELETE`) has stricter rules.** The principle is "your SQL is not rewritten; it is only checked for whether it follows the column annotation rules":

| Rule | Description |
| --- | --- |
| A single table | `WITH`, `UPDATE ... FROM`, `DELETE ... USING`, `INSERT ... SELECT`, multi-row `VALUES` and `ON CONFLICT` are not supported |
| `INSERT` | The columns must be listed |
| `UPDATE` / `DELETE` | A `WHERE` is required, and the `WHERE` must use at least one `:parameter` |
| `auto_createdtime` | `INSERT` must write `NOW()`; `UPDATE` must not modify it |
| `auto_updatedtime` | Must write `NOW()` |
| `auto_set_user_id` | `INSERT` must write `:current_user_id`; `UPDATE` must not modify it |
| `encode` | The value can only be a `:parameter`, and it cannot be used in `WHERE` |
| `atomic` | `UPDATE` can only be `col = col ± :n`, and the `WHERE` needs `col >= :n` or `col + :n >= 0` |
| `admin_only` | Only admin may write. Exception: when the column has [`@owner_can_set`](/docs/annotations/column-types#owner_can_set-let-owners-set-specific-values), an `UPDATE` that writes a value from the list as a fixed string and whose `WHERE` contains `<owner column> = :current_user_id` can also be called by ordinary members (they can only change their own data, and sign-in is still required) |
| Authentication required | If it uses `:current_user_id`, writes an `admin_only` column, or is an `UPDATE` / `DELETE`, the endpoint **must require a token**, and this rule is also checked on save |
| Sign-in required by default | A SQL API requires a token by default when it is generated. When you make it public, the interface warns about the risks of public access and `@oso` |
| Limiting roles | An endpoint can be set to "admin role only" (`allowedRoles`, for example `["admin"]`). When it is not set, an endpoint that requires sign-in can be called by anyone who is signed in |

<Important title="@rule=hide columns can only be written, not read">
  For a table that has `@rule=hide` columns, the name of a hidden column may only appear in the `INSERT` column list and on the left of `SET`. `*` / `t.*` cannot be used (except `count(*)`), and the whole row of a table or alias cannot be referenced. This prevents `SELECT password_hash FROM users` or `RETURNING *` from leaking a password hash.
</Important>

### SQL Console and trial runs [#sql-console-and-trial-runs]

Administrators can use the SQL Console in the console to run a single `SELECT` / `WITH` / `INSERT` / `UPDATE` / `DELETE`, but not DDL. The `admin` role can read and write. When the project role is viewer, the console uses a read-only transaction and cannot change data. The SQL Console and the SQL preview **cannot read or write hidden or encrypted columns** (`@rule=hide`, `@type=encode`):

- It runs in a separate transaction, with a 30-second timeout and a 5-second lock wait timeout.
- Every execution is written to the audit log (including the user id and the SQL).
- `dry_run` is supported: it runs as usual and then rolls back, without writing data, to trial-run write SQL.

<Note title="The Console bypasses the permission layer">
  Data changes made in the SQL Console **bypass** `@type=admin_only` and the table-level permissions of `@oso` (the Redis cache is still cleared after a write). It is an administration tool and not an API for ordinary users. APIs produced by SQL Builder do not inherit these relaxed rules.
</Note>

## Webhooks [#webhooks]

With the `@webhooks` annotation, you notify external URLs before and after a table's create (`C`), update (`U`) and delete (`D`):

```sql
COMMENT ON TABLE orders IS 'Orders @webhooks={
  "before": {"C": "https://example.com/hooks/order-before"},
  "after":  {"C": "https://example.com/hooks/order-created",
             "U": "https://example.com/hooks/order-updated",
             "D": "https://example.com/hooks/order-deleted"}
}';
```

| Stage | What is sent |
| --- | --- |
| `before` | The request's DTO |
| `after` | The request's DTO and the response's data model |

- A webhook is **sent synchronously before the API responds** (the `after` stage is sent only after the database transaction has committed successfully). The reason is that a cloud Lambda is frozen after it responds, so it cannot send in the background. So if the other side responds too slowly, the API is slowed slightly, but there is an overall limit.
- Retries: on failure it retries, with 3 attempts in total per delivery, each with a 3-second timeout and a 9-second overall limit. If it still fails in the end, only a warning is left in the log, and it **does not make your API request fail**.
- Signature: after you generate a webhook signing secret in the project settings (the API Key tab), each delivery carries the header `X-CGA-Signature: t=<unix seconds>,v1=<hex>`, where `v1` is the HMAC-SHA256 of `"<t>.<request content>"` computed with the secret. The receiver computes and compares it the same way, and checks `t` to prevent replay attacks.
- De-duplication: each delivery carries `X-CGA-Delivery`, whose value stays the same on retries, and which can be used to avoid processing a delivery twice.
- The target URL is also protected by SSRF protection: it cannot point to an internal network, private ranges or cloud metadata.

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="The vector search endpoint was not generated?">

Check that the table has a `VECTOR` column. It is also enabled automatically when there is no `@vector_searchable`, but a redeployment is needed.

</Accordion>
<Accordion title="A custom SQL endpoint did not appear?">

The SQL or the path may have failed the check, in which case the endpoint is skipped. Check that it is a single statement, that the method matches the kind of statement, that the path format is correct, and that write SQL follows the column annotation rules.

</Accordion>
<Accordion title="A webhook was not received?">

Check that the URL is a publicly reachable address (not `localhost` or an internal network), and that the JSON format is correct. When the other side returns a non-2xx response or times out, it retries (3 attempts in total). If it still fails, only a warning is left in the log.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Column types](/docs/schema-designer/field-types)
- [Special columns @type](/docs/annotations/column-types)
- [List queries](/docs/generated-api/list-queries)
- [Third-party integrations](/docs/integrations)
