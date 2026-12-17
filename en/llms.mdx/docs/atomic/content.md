# Atomic operations and preventing overselling

- URL: https://revetw.github.io/cga-docs/en/docs/atomic
- Summary: Use @type=atomic to add to and subtract from numbers (stock, points) safely under high concurrency. The lower bound is 0, and an insufficient amount returns 409.
- Product: CodeGenApps (CGA)

## Overview [#overview]

In a flash sale, many users may deduct the same stock at the same time. If the flow reads the stock first and then writes back a new number, two requests can read the same value, and in the end you oversell. The `@type=atomic` annotation introduced on this page exists to solve this kind of concurrency problem.

Mark an `INT` or `BIGINT` column with `@type=atomic`, and CGA generates a dedicated `adjust` endpoint for that column. The endpoint adds to or subtracts from the number with a single atomic operation, and has a lower bound of 0, so the value is never reduced below zero. The adjust endpoint is generated only among the routes that require login; if a table's `PATCH` is public, no adjust endpoint is generated.

```sql
COMMENT ON COLUMN products.stock IS 'Stock quantity @type=atomic';
```

<Note title="How an ordinary update differs from adjust">
  An ordinary `Create`, `Update` or `PATCH` sets an absolute value directly, which suits administrators restocking or initializing data. `adjust` is a relative increment or decrement and guarantees atomicity. Use `adjust` for every addition or subtraction that can happen at the same time.
</Note>

## How it works [#how-it-works]

### Endpoints [#endpoints]

| Protocol | How to call |
| --- | --- |
| REST | `POST /api/{table}/{id}/{column}/adjust`, with the body `{"delta": -1}` (positive adds, negative subtracts) |
| GraphQL | The mutation `adjust{Struct}{Column}(id, delta)` |
| WebSocket | Bridged internally, and automatically calls the REST endpoint above |

- Authentication is required, and authorization is the same as the **`update`** permission on the resource (see [Permissions](/docs/annotations/permissions)).

### Batch adjustment [#batch-adjustment]

When you need to deduct several items at once (for example an order with several products), use the batch endpoint:

```text
POST /api/{table}/batch/{column}/adjust
```

```json
[ { "id": 1, "delta": -2 }, { "id": 5, "delta": -1 } ]
```

- At most 100 items at a time, and **all succeed or none change** (the same transaction).
- If any item would go below 0 it returns `409`, and if any item is not found it returns `404`. Nothing in the batch is written.
- Authorization is the same as for a single `adjust`.
- For a `uuid` primary key, the path parameter is `{uuid}`.

### Responses [#responses]

| Status code | Description |
| --- | --- |
| `200` | Success, returns the updated data |
| `404` | The record was not found |
| `409` | The deduction would go below 0 (insufficient stock), and the data is unchanged |
| `403` | No `update` permission |

### Two execution paths [#two-execution-paths]

<Mermaid
  chart={`flowchart TD
  R{Redis available?} -->|yes| L[Redis Lua gate<br/>stock empty → block immediately] --> D[Atomic SQL in the DB<br/>authoritative write]
  R -->|no| D
  D --> Z[Lower bound 0 · 409 if insufficient]`}
/>

| Mode | How it works |
| --- | --- |
| Without Redis | A single atomic SQL statement: `SET col = col + :delta WHERE id = ? AND col + :delta >= 0`. It serializes concurrent requests with PostgreSQL's row-level locks, so overselling is naturally prevented |
| With Redis (model X) | A Redis Lua script serves as a fast gate: requests for stock that is already empty are blocked in Redis and **never touch the database** (flood protection). Requests that pass then run the authoritative atomic SQL. **The database is always the final authority**, so it is always consistent |

If Redis fails, it degrades gracefully to pure SQL mode.

## Prerequisites [#prerequisites]

- The column type is `INTEGER` / `BIGINT`.
- The table has [`@oso`](/docs/annotations/permissions) rules that give the caller the `update` permission.

## Procedure [#procedure]

<Steps>
<Step>

### Mark the column [#mark-the-column]

Add `@type=atomic` to the comment of `products.stock` (it can be stacked with `@type=admin_only`, so that ordinary users cannot change the stock directly).

</Step>
<Step>

### Save and deploy [#save-and-deploy]

After deployment, the `/api/products/{id}/stock/adjust` endpoint is generated.

</Step>
<Step>

### Call adjust [#call-adjust]

Use Swagger or a command to deduct stock.

</Step>
</Steps>

```bash
# Deduct 1 from the stock
curl -X POST http://localhost:8080/api/products/1/stock/adjust \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"delta": -1}'

# Restock 100
curl -X POST http://localhost:8080/api/products/1/stock/adjust \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"delta": 100}'
```

## Example: a flash sale [#example-a-flash-sale]

With a stock of 20, 50 users send `{"delta": -1}` at the same time:

- Exactly **20** succeed (`200`).
- The other **30** get `409`.
- The stock ends at 0, with no overselling.

## Supporting patterns [#supporting-patterns]

| Need | How |
| --- | --- |
| Users must not change stock directly | `@type=atomic @type=admin_only` |
| Deducting stock and creating the order must succeed together | In the [transactionNode of a workflow](/docs/workflow/data-and-transactions), `adjust` first and then create the order. If any step fails, the whole block rolls back |
| A custom update with SQL Builder | For an `atomic` column you may only write `col = col ± :n`, and the `WHERE` needs `col >= :n` or `col + :n >= 0`. See [Advanced API](/docs/advanced-api) |

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="The adjust endpoint was not generated?">

Check that the column is an integer type, that the annotation is `@type=atomic` (without quotes), and that it has been saved and deployed.

</Accordion>
<Accordion title="Calling adjust returns 403?">

The caller's role has no `update` permission in the `@oso` rules. The authorization of `adjust` is the same as `update`.

</Accordion>
<Accordion title="The stock became negative?">

It does not with `adjust`. If an ordinary `PUT` / `PATCH` wrote a negative value directly, that sets an absolute value and the lower bound does not protect it. Mark the stock column `admin_only` as well.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Special columns @type](/docs/annotations/column-types)
- [Workflow engine](/docs/workflow)
- [Async and performance](/docs/async-performance)
