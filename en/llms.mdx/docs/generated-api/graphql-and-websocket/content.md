# GraphQL and WebSocket

- URL: https://revetw.github.io/cga-docs/en/docs/generated-api/graphql-and-websocket
- Summary: GraphQL and WebSocket interfaces that share permissions with REST: endpoints, operations and message actions.
- Product: CodeGenApps (CGA)

## Overview [#overview]

Besides REST, CGA can also generate GraphQL and WebSocket interfaces from the same schema, which suit applications that need flexible queries or real-time updates. The three protocols share the same [`@oso` permissions](/docs/annotations/permissions). The same role has exactly the same permissions under every protocol, so there is no need to configure them separately.

| Protocol | How to enable | Suited for |
| --- | --- | --- |
| GraphQL | `scaffold gencode --graphql` | Frontends that flexibly fetch nested data |
| WebSocket | `scaffold gencode --ws` | Real-time two-way data streams, subscribe and broadcast |

## GraphQL [#graphql]

### Endpoints [#endpoints]

| Path | Description |
| --- | --- |
| `POST /api/query` | GraphQL queries and mutations |
| `GET /api/playground` | An interactive Playground with documentation and auto-completion |
| `GET /api/schema.graphqls` | The SDL source file, readable without downloading |

### Generated operations [#generated-operations]

For every table with a primary key (taking `Posts` as an example), the following are generated:

| Kind | Operations |
| --- | --- |
| Query | `getPosts(id: ID!)`, `listPostss(filter, sort, page, pageSize)` |
| Mutation | `createPosts(input)`, `updatePosts(id, input)`, `deletePosts(id)`, `batchCreatePosts(input: [...])` |

Operation names are built from the table's struct name (the Go struct name). Look in the Playground or in `schema.graphqls` for the exact names. For a table with a composite primary key, `id` is replaced by each of the primary key columns.

### Column and input rules [#column-and-input-rules]

- Output types contain the table's columns, renamed according to `@alias`. Columns with `@rule=hide` do not appear.
- Foreign keys become nested relationship fields (the field name is the name of the referenced table), which you can fetch directly in a query, for example a post together with its author.
- The Input for create and update excludes automatic columns (timestamps, `@type=auto_set_user_id`, auto-increment ids).
- A column that is not a primary key and has a `DEFAULT` is optional in the create Input.
- The `filter` and `sort` of `listXxx` reuse the REST [format](/docs/generated-api/list-queries).

### Example [#example]

```graphql
query {
  listPostss(filter: "status,eq,published", sort: "id_desc", page: 1, pageSize: 10) {
    id
    title
    users {
      id
      account
    }
  }
}
```

```bash
curl -X POST http://localhost:8080/api/query \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ getPosts(id: 1) { id title } }"}'
```

### Performance and security of nested queries [#performance-and-security-of-nested-queries]

- Nested relationships are loaded in batches with Dataloader, so multi-level queries also keep a fixed number of queries.
- Every nested child object goes through the Oso permission check. A child object the caller may not read returns `null`, so permissions are not bypassed.

## WebSocket [#websocket]

### Connection [#connection]

The local simulation gateway is at `ws://localhost:8080/ws`. For cloud deployment, a separate `ws_main` executable is also built, which connects to the `$connect`, `$disconnect` and `$default` events of the API Gateway WebSocket API. WebSocket is available on all plans.

<Important title="Authentication at the handshake">
  For a local connection, when an **API Key** is sent only the API Key is validated, and only when no API Key is sent is the **JWT** validated (an invalid one returns `401`); when neither is sent the connection is **anonymous** (subscribing and broadcasting need a signed-in user). For the shared cloud gateway, `$connect` only records the project and token, and **each message** is then validated with that project's JWT secret. After validation succeeds, the user's identity (including roles) is carried into every later action, so `@type=auto_set_user_id` and the `@oso` rules apply to WebSocket as well.
</Important>

### Calling REST endpoints (RPC bridge) [#calling-rest-endpoints-rpc-bridge]

WebSocket has **no** table-specific actions such as `{table}/create`. To read or write data, write the `action` as `"<HTTP method> /api/<path>"`, and you can call any REST endpoint:

```json
{ "action": "POST /api/products", "request_id": "r1", "payload": { "name": "Cup", "price": 120 } }
{ "action": "POST /api/products/1/stock/adjust", "request_id": "r2", "payload": { "delta": -1 } }
```

- The path must start with `/api/`. An action in any other format returns `501`.
- Permissions and validation are exactly the same as calling REST directly (`@validate`, `@oso`, roles).

### Pub/Sub actions [#pubsub-actions]

The message format for subscribing: `{ "action": "topic/subscribe", "request_id": "s1", "payload": { "topic": "lobby" } }`.

| Action | Description |
| --- | --- |
| `topic/subscribe` | Subscribe to a topic |
| `topic/unsubscribe` | Unsubscribe |
| `topic/broadcast` | Broadcast to a topic |

- Topic names can be chosen freely by the frontend at runtime.
- Subscribing, unsubscribing and broadcasting all need a valid access token, otherwise `401` is returned.
- Topics are **isolated per project**: topics with the same name in different projects do not reach each other.

### Automatic push of data changes (`db:<table>`) [#automatic-push-of-data-changes-dbtable]

Subscribe to the topic `db:<table name>` (for example `db:orders`), and you are notified whenever data of that table is written successfully through REST:

```json
{
  "action": "record/changed",
  "data": { "project_id": "...", "table": "orders", "op": "update", "id": 12 }
}
```

| Item | Description |
| --- | --- |
| `op` | `create`, `update` or `delete` |
| Content | **Only the table name, the action and the id are pushed, not the data itself.** After receiving it, the frontend queries again with its own identity, and `@oso` permissions apply as usual |
| Pushed | Successful REST writes (2xx), including batch writes, `/adjust`, and writes bridged through WebSocket. The notification for a batch write has no `id` |
| Not pushed | Reads, failed requests, GraphQL mutations, and the `users` table |

<Note title="Server-side push">
  `ws.SendToUser` and `ws.BroadcastToTopic` in the service code are currently not used by generated code, and we do not recommend relying on them in your own code. For real-time updates, use the `db:<table>` above.
</Note>

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="The WebSocket connection keeps failing?">

Check that a valid JWT or API Key is sent at the handshake. If the token comes from a JavaScript variable, avoid sending the strings `"undefined"` or `"null"`. The server treats these two values as empty, so the connection is made anonymously (it is not rejected), and subscribing and broadcasting then fail because you are not signed in.

</Accordion>
<Accordion title="A nested object in GraphQL is null?">

The role may have no permission to read the related table, or the foreign key value itself may be empty. Check the `@oso` of the referenced table.

</Accordion>
<Accordion title="The GraphQL endpoint does not exist?">

`--graphql` must be added when generating code. WebSocket needs `--ws`.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Generated API](/docs/generated-api)
- [List queries](/docs/generated-api/list-queries)
- [Permissions](/docs/annotations/permissions)
- [How it works](/docs/architecture)
