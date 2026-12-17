# Glossary

- URL: https://revetw.github.io/cga-docs/en/docs/glossary
- Summary: Definitions of terms used throughout the CGA documentation, and a quick reference for annotation tags.
- Product: CodeGenApps (CGA)

## Terms [#terms]

| Term | Definition |
| --- | --- |
| CGA | Short for CodeGenApps |
| Schema | The structure of the database: tables, columns, types, relationships and annotations |
| Schema Designer | The editor for designing tables and relationships visually on a canvas, at the path `/designer` |
| Annotation | A tag that starts with `@`, written in a database `COMMENT`, which drives the behavior, validation and permissions of the API |
| scaffold | The code generator that reads PostgreSQL and generates the project API |
| Project | The core resource of CGA, containing the database, API, members and settings |
| API Key | A project's public key, used for endpoints that need no token (such as `login` and `register`). It is not a secret |
| access / refresh token | The JWTs obtained after signing in. The access token is used to call private endpoints, and the refresh token is used to obtain a new token |
| Oso / ABAC | Attribute-Based Access Control. The `@oso` annotation defines the rules, shared by REST, GraphQL and WebSocket |
| owner-scoped | Data that only its owner can access. The system automatically adds `WHERE user_id = <the caller>` |
| expand | A parameter of list and single-record queries that returns related objects in one request |
| Composite primary key | A primary key made of several columns, common in join tables for many-to-many relationships |
| Atomic operation (atomic) | Adds to or subtracts from a number with a single atomic SQL statement. The lower bound is 0, and an insufficient amount returns 409. Used to prevent overselling |
| Workflow | A business process that chains APIs as a directed graph. It is stored in the cloud and can be triggered by an HTTP request or a schedule (Cron) |
| transactionNode | A workflow node. The steps inside `txBody` are committed only if all of them succeed, and any failure rolls everything back |
| Project role | A role of the development team in the console: owner, admin, editor or viewer. It is a different identity from the roles of end users (the `roles` table) |
| Site | A frontend website deployed by cga-mcp to Cloudflare, either static (Pages) or SSR (Workers) |
| cga-mcp | CGA's MCP server and command-line tool, which lets AI tools operate a project |
| presigned URL | A signed URL with a time limit, used to upload or download S3 files directly |
| CSR / SSR | Client-Side Rendering (static sites, deployed to Cloudflare Pages) / Server-Side Rendering (deployed to Cloudflare Workers). Both kinds of site are supported, and the type is fixed after creation |

## Annotation tag reference [#annotation-tag-reference]

| Tag | Applies to | Purpose | See |
| --- | --- | --- | --- |
| `@type=encode` | Column | bcrypt encryption | [Annotations](/docs/annotations/column-types) |
| `@type=auto_createdtime` | Column | Fills in the time automatically on creation | [Annotations](/docs/annotations/column-types) |
| `@type=auto_updatedtime` | Column | Fills in the time automatically on update | [Annotations](/docs/annotations/column-types) |
| `@type=auto_set_user_id` | Column | Fills in the current user's id from the JWT | [Annotations](/docs/annotations/column-types) |
| `@type=admin_only` | Column | Writes by non-admins are silently stripped | [Annotations](/docs/annotations/column-types) |
| `@owner_can_set` | Column | Used with `admin_only`, lets the data owner change the column to specified values | [Annotations](/docs/annotations/column-types) |
| `@type=atomic` | Column | Generates the `adjust` endpoint | [Atomic operations](/docs/atomic) |
| `@oso` | Table / column | ABAC permission rules | [Permissions](/docs/annotations/permissions) |
| `@validate` | Column | Column validation | [Annotations](/docs/annotations/validation-and-output) |
| `@alias` | Column | Renames the column in the API JSON | [Annotations](/docs/annotations/validation-and-output) |
| `@rule=hide` | Column | Hides the column from responses | [Annotations](/docs/annotations/validation-and-output) |
| `@default_filter` | Column | Forces a filter on lists that cannot be overridden | [Annotations](/docs/annotations/validation-and-output) |
| `@public_methods` | Table | Specifies actions that need no token | [Annotations](/docs/annotations/permissions) |
| `@webhooks` | Table | Triggers a webhook when data changes | [Advanced API](/docs/advanced-api) |
| `@vector_searchable` | Column | Vector similarity search | [Advanced API](/docs/advanced-api) |

## HTTP status codes mentioned in this documentation [#http-status-codes-mentioned-in-this-documentation]

| Status code | Typical situation |
| --- | --- |
| 409 | Insufficient stock on `adjust` |
| 429 | The plan's API rate limit was exceeded |
