# Showcase C — Flash sale

- URL: https://revetw.github.io/cga-docs/en/docs/showcase/flash-sale
- Summary: 50 people compete for 20 items at once. Use @type=atomic to prevent overselling, and a workflow transaction to show "roll back everything on failure".
- Product: CodeGenApps (CGA)

## Overview [#overview]

This example simulates a limited flash sale of 20 items, with 50 people ordering at the same time. The expected result is exactly 20 successes and 30 "sold out" responses, with stock never going negative. In addition, each person may buy only one, a repeat purchase must be blocked, and the stock must stay correct. It shows how to prevent overselling with atomic increments and decrements, and how to use a workflow transaction so that the whole flow rolls back on failure.

**Chapters used:** [Special columns @type](/docs/annotations/column-types) · [Atomic operations](/docs/atomic) · [Workflow transactions](/docs/workflow/data-and-transactions) · [Async and performance](/docs/async-performance)

## Prerequisites [#prerequisites]

- The project is deployed and has the default authentication tables.

## Step 1: Design the tables [#step-1-design-the-tables]

### `flash_items` [#flash_items]

| Column | Type | Settings |
| --- | --- | --- |
| `id` | `INTEGER` | Primary key, auto-increment |
| `name` | `VARCHAR(255)` | Not null |
| `stock` | `INTEGER` | Not null, default `0` |

### `claims` (records of who got one) [#claims-records-of-who-got-one]

| Column | Type | Settings |
| --- | --- | --- |
| `id` | `INTEGER` | Primary key, auto-increment |
| `user_id` | `INTEGER` | Not null; linked to `users.id` |
| `item_id` | `INTEGER` | Not null; linked to `flash_items.id` |
| `created_at` | `TIMESTAMPTZ` | Not null, default `now()` |

On `claims`, create a **multi-column unique constraint** `(user_id, item_id)`, so each person can claim each item only once.

```sql
COMMENT ON COLUMN flash_items.stock IS 'Remaining quantity @type=atomic @type=admin_only';
COMMENT ON TABLE flash_items IS 'Limited items @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["read"],"condition":null}
]}';

COMMENT ON COLUMN claims.user_id IS 'Claimer @type=auto_set_user_id';
COMMENT ON COLUMN claims.created_at IS 'Time @type=auto_createdtime';
COMMENT ON TABLE claims IS 'Claim records @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["read"],
    "condition":{"field":"user_id","operator":"eq","target":"actor.id"}}
]}';
```

Save and deploy. Add one `flash_items` row with stock `20` (add it as admin in Data Manage).

## Step 2: Test atomic stock deduction first [#step-2-test-atomic-stock-deduction-first]

Ignore the workflow for now, and call `adjust` concurrently with the admin token to confirm overselling is prevented:

```bash
ADMIN=<admin's access_token>
ITEM=1

# Send 50 requests of -1 at the same time
seq 50 | xargs -P 50 -I{} curl -s -o /dev/null -w "%{http_code}\n" \
  -X POST $API/api/flash_items/$ITEM/stock/adjust \
  -H "Authorization: Bearer $ADMIN" -H "Content-Type: application/json" \
  -d '{"delta": -1}' | sort | uniq -c
```

Expected output:

```text
  20 200
  30 409
```

Finally `stock` in `GET /api/flash_items/1` is `0`. **No overselling and no negative numbers**, because `adjust` runs as a single atomic SQL statement in the database (`stock + delta >= 0`), and row-level locks serialize the concurrent requests.

<Note title="Restock before each retest">
  Use `PUT` to set `stock` back to `20` (only admins can set an absolute value directly), or call `adjust` with `+20`.
</Note>

## Step 3: The claim workflow [#step-3-the-claim-workflow]

Let ordinary users claim items too, without letting them change the stock directly. Add a workflow "Claim" that **requires a token**, with the **permission mode set to "System permissions"** (the default caller permissions apply the user's own `@oso`; users have no `update` permission on `flash_items`, so the stock deduction would be rejected), and the default endpoint:

<Mermaid
  chart={`flowchart LR
  T([triggerNode<br/>item_id]) --> TX[[transactionNode]]
  TX -->|txBody| D[apiNode<br/>adjust deduct 1] --> C[apiNode<br/>create claims]
  TX -->|afterTx| R([responseNode<br/>claim succeeded])`}
/>

| Node | Settings |
| --- | --- |
| `triggerNode` | Request body `item_id` (integer) |
| `transactionNode` | `txBody` → deduct stock; `afterTx` → respond |
| `apiNode` deduct stock | `POST /flash_items/{id}/stock/adjust`, `id` set to `{{triggerNode.body.item_id}}`, `delta` set to `-1` |
| `apiNode` create record | `POST /claims`: `item_id` set to `{{triggerNode.body.item_id}}`; `user_id` is filled in from the JWT automatically |
| `responseNode` | JSON: `{"result": "success"}` |

<Note title="Needs a newer version of the project code">
  For a system-permission workflow to call `adjust`, you need a scaffold from 2026-12-10 or later to deduct correctly; earlier versions treat the item id as the quantity to add or subtract. When the "Update now" prompt appears at the top of the project page, update first.
</Note>

Why use a workflow instead of letting users call `adjust` directly: the authorization of `adjust` is equivalent to `update`, so opening it to ordinary users means giving them the `update` permission on `flash_items`, and then they could change the name and other columns as well. A system-permission workflow runs inside the server and does not check the table's `@oso`, so users can do only this one thing that you designed.

## Step 4: Verify the transaction [#step-4-verify-the-transaction]

Sign in with two accounts, `alice` and `bob`, to get tokens (see [Showcase B](/docs/showcase/todo)), and set the stock to `20` first:

```bash
curl -s -X POST $API/api/workflow/$WF/execute \
  -H "Authorization: Bearer $ALICE" -H "Content-Type: application/json" \
  -d '{"item_id": 1}'
```

| Scenario | Expected |
| --- | --- |
| Alice claims for the first time | Succeeds; stock `19`; `claims` gets one record for Alice |
| Alice claims **again** | Fails (the workflow returns `409` with a unique constraint conflict message): `(user_id, item_id)` in `claims` is duplicated, **everything rolls back**, and stock is **still `19`** (not deducted twice) |
| Bob claims | Succeeds; stock `18` |
| Anyone claims when stock is `0` | The stock deduction fails (the workflow returns `409` with an insufficient stock message), everything rolls back, and no `claims` row is created |
| Alice queries `GET /api/claims` | Sees only her own records |
| Alice calls `POST /api/flash_items/1/stock/adjust` directly | Rejected (no `update` permission) |

<Important title="This is the value of a transaction">
  On the second claim, `adjust` had already deducted one, but creating the `claims` row then failed. Without the `transactionNode`, the stock would be deducted for nothing; with the transaction, both steps roll back together, and the stock and the records are always consistent.
</Important>

## Step 5: 50 people at once [#step-5-50-people-at-once]

To simulate with real users, register 50 accounts, one token each, and call the workflow endpoint concurrently. Expected:

- The number of successful requests = the stock (20);
- The rest fail for insufficient stock (the workflow returns `409`);
- `claims` has exactly 20 rows, and `stock` is `0`.

## Further optimization [#further-optimization]

| Need | How |
| --- | --- |
| Block the many "sold out" requests before they reach the database | Regenerate the API with `--redis`: `adjust` first goes through a Redis Lua gate, and requests for empty stock are stopped in Redis; the database is still the final authority (see [Atomic operations](/docs/atomic)) |
| Traffic spikes | Deploy as Lambda, which scales automatically (see [Async and performance](/docs/async-performance)) |
| Show the claim status in real time | Use the WebSocket `topic/broadcast` to push the remaining quantity to everyone (see [GraphQL and WebSocket](/docs/generated-api/graphql-and-websocket)) |

<Important title="Do not use async writes for flash sales">
  Async writes with `--queue-provider` return `202` and the result is stored later, so you cannot tell the user right away whether they got one, and it does not suit writes such as stock that need immediate consistency. See [Async and performance](/docs/async-performance).
</Important>

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="Everything succeeds instead of 20 successes and 30 failures?">

Check that the `stock` column is marked `@type=atomic`, and that you deduct through the `adjust` endpoint rather than setting an absolute value with `PUT`.

</Accordion>
<Accordion title="Repeat claims are not blocked?">

Check that `claims` has the **multi-column unique constraint** on `(user_id, item_id)` and that it has been deployed to the database.

</Accordion>
<Accordion title="The workflow succeeds but the stock was deducted too much?">

Check that both `apiNode`s, "deduct stock" and "create record", are connected after `txBody` of the `transactionNode`, and not in `afterTx` or outside the transaction.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Atomic operations and preventing overselling](/docs/atomic)
- [Data flow and transactions](/docs/workflow/data-and-transactions)
- [Showcase A: Small online shop](/docs/showcase/ecommerce)
