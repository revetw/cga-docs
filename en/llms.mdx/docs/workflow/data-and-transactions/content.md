# Data flow and transactions

- URL: https://revetw.github.io/cga-docs/en/docs/workflow/data-and-transactions
- Summary: The variable interpolation syntax of workflows, how data passes between nodes, and how to get "all succeed or all roll back" with transactionNode.
- Product: CodeGenApps (CGA)

This page explains how data is passed between the nodes of a workflow, and how to use `transactionNode` to make a group of database operations "all succeed or all roll back".

## Data flow and variables [#data-flow-and-variables]

The settings of a node can reference upstream data with the `{{ }}` interpolation syntax.

| Syntax | Gets |
| --- | --- |
| `{{triggerNode.body.x}}` | A column of the trigger request's body |
| `{{triggerNode.headers.X-API-KEY}}` | A header of the trigger request (case-insensitive) |
| `{{node ID.response.body.x}}` | The response body of a node |
| `{{node ID.response.status}}` | The status code of an `httpRequestNode` |
| `{{node ID.result.x}}` | A column of the object a `codeNode` returned |
| `{{loop.item}}`, `{{loop.item.column}}` | The current element of a loop |
| `{{env.name}}` | The workflow's own `environment` settings (not project environment variables) |

- You can **drag** a column from the JSON tree on the left into an input box to generate the variable path automatically, without typing it.
- The expression editor can edit more complex interpolations.
- When an array or nested structure is passed in, the engine converts it automatically to the type the API requires.

```text
{{apiNode_1.response.body.data}}
{{triggerNode.body.phoneNumber}}
{{loop.item.id}}
```

Data flows between nodes like this, and later nodes reference the output of earlier nodes with `{{ }}`:

<Mermaid
  chart={`flowchart LR
  T["triggerNode<br/>body: {product_id, quantity}"] -->|"triggerNode.body.product_id"| A["apiNode getProduct<br/>response.body"]
  A -->|"getProduct.response.body.price"| C["codeNode calc<br/>result: {total, tradeNo}"]
  C -->|"calc.result.total"| O["apiNode createOrder"]
  O --> R["responseNode"]`}
/>

## Atomic transactions (transactionNode) [#atomic-transactions-transactionnode]

`transactionNode` has two output handles:

| Handle | Description |
| --- | --- |
| `txBody` | The body of the transaction. The steps on this branch belong to **the same database transaction**: they `commit` only if all succeed, and any failed step `rollback`s everything |
| `afterTx` | Steps that run **after the transaction commits** (for example responding with success, or notifying) |

### How it works [#how-it-works]

1. When it enters the `transactionNode`, the engine opens a real database transaction.
2. The `apiNode`s inside `txBody` reuse this transaction, so their writes to the database are All or Nothing.
3. If `txBody` finishes successfully → commit, then `afterTx` runs.
4. If any step in `txBody` fails or panics → rollback, and the database returns to its original state.

<Note title="Why not the whole workflow in one transaction">
  Only the `txBody` of a `transactionNode` opens a transaction, and the other nodes use ordinary auto-commit. This is deliberate: calling a slow third-party API (payment, email) inside a transaction would hold a database connection for a long time, which can exhaust the connection pool or even deadlock. Put the database steps that must be atomic into `txBody`, and put external calls in `afterTx` or outside the transaction.
</Note>

### What can go inside txBody [#what-can-go-inside-txbody]

Only these nodes run inside a `txBody` branch: `apiNode`, `conditionNode`, `switchNode` and `codeNode`. **`httpRequestNode` cannot be placed inside a transaction** (it fails with an error, because an external call cannot be rolled back together with the database); a `responseNode` inside a transaction is skipped and does **not** end the flow; every other node, including `forEachNode` and `paginatedLoopNode`, is unsupported ("unsupported node type"). For condition-type nodes inside a transaction, each exit follows only its first connection. If the `else` exit is not connected to anything, the transaction still commits and `afterTx` runs as usual. When you need to handle several line items, call a batch endpoint once instead, or put the loop outside the transaction.

### Example: checkout [#example-checkout]

```text
trigger → transactionNode
   ├─ txBody  : get stock → check → deduct stock (adjust) → create order
   └─ afterTx : responseNode (return success)
```

- If stock is insufficient, `adjust` fails, the whole block rolls back, and no order is created (the workflow returns `409` and an error message).
- If creating the order fails, the stock is also restored, so it never "deducts the stock without an order".

## Related resources [#related-resources]

- [Workflow engine](/docs/workflow)
- [Node reference](/docs/workflow/nodes)
- [Atomic operations](/docs/atomic)
