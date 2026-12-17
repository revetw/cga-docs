# Node reference

- URL: https://revetw.github.io/cga-docs/en/docs/workflow/nodes
- Summary: The 10 node types available in workflows: trigger, API, external request, condition, branch, loop, code, transaction and response.
- Product: CodeGenApps (CGA)

## Overview [#overview]

A workflow is made of nodes of different types, and each type does one job, such as receiving a request, calling an API, evaluating a condition or returning a result. This page explains the purpose and configuration of each node in turn.

| Node | Purpose |
| --- | --- |
| `triggerNode` | The entry point, which injects the request's `headers` and `body` |
| `apiNode` | Calls the **project's own API** (the core building block) |
| `httpRequestNode` | Calls an external API |
| `conditionNode` | An if / else decision |
| `switchNode` | A multi-way branch |
| `forEachNode` | Iterates over an array |
| `paginatedLoopNode` | A loop that pages automatically |
| `codeNode` | Processes data with JavaScript |
| `transactionNode` | An atomic transaction |
| `responseNode` | A custom response |

## triggerNode [#triggernode]

The entry point of a workflow. Every workflow **must have exactly one**. The data sent by the caller is placed in these locations:

| Path | Content |
| --- | --- |
| `{{triggerNode.headers.X}}` | A request header (names are case-insensitive, so `X-API-KEY` is resolved correctly) |
| `{{triggerNode.body.x}}` | The request body |
| `{{triggerNode.query.x}}` | A URL query parameter (a string for a single value, an array for several) |

The CGA platform sign-in cookie is removed from the headers and is not passed into the workflow.

## apiNode [#apinode]

Calls the project's own API, for example `GET /api/products` or `POST /api/orders`. Validation with `@validate` and `@type=encode`, `@type=auto_set_user_id` and automatic timestamps apply as usual. Whether `@oso` is checked depends on the workflow's **permission mode** (caller permissions check it, system permissions do not); see [Workflow permission model](/docs/workflow#workflow-permission-model).

- The response is placed in `{{node.response.body}}`. The response of a third-party service endpoint is "unwrapped from its double wrapping" and becomes `response.body` directly.
- It can be used inside the `txBody` of a [transaction](/docs/workflow/data-and-transactions), sharing one database transaction with the other nodes.
- For requests whose columns are not fixed, such as `PATCH`, the body is entered as a **JSON object**, or you can pass the whole JSON in one go.
- A path parameter can also use the unique-index endpoint of a table, for example `GET /points/by_owner_id/{owner_id}`.
- Nodes after an `apiNode` get the result with `{{node ID.response.body…}}` (the node ID is the ID of the node, such as `apiNode_1`, not the name shown on the canvas), while the output of a `codeNode` is in `{{node ID.result…}}`.

## httpRequestNode [#httprequestnode]

Calls an external API. The status code is in **`status`** (not `statusCode`): `{{httpRequestNode-1.response.status}}`.

<Important title="SSRF protection">
  When the server makes a request, connections to non-public addresses are blocked: loopback, private ranges, link-local (including the cloud metadata address `169.254.169.254`), ULA, unspecified addresses and CGNAT (`100.64.0.0/10`). The check is made at connection time (after DNS resolution) and also covers every redirect, which defends against DNS rebinding. Normal requests to the public internet are not affected.
</Important>

## conditionNode [#conditionnode]

An if / else decision. You can combine several conditions, joined with **AND** or **OR**. 16 operators are supported:

| Type | Operators |
| --- | --- |
| Comparison | `equals`, `not_equals`, `greater_than`, `greater_than_or_equals`, `less_than`, `less_than_or_equals` |
| String | `contains`, `not_contains`, `starts_with`, `ends_with` |
| Existence | `is_defined`, `is_undefined`, `is_null`, `is_not_null` |
| Boolean | `is_true`, `is_false` |

The existence and boolean operators need no value on the right. Numbers are compared as numbers, and everything else as strings.

## switchNode [#switchnode]

A multi-way branch: it compares the input value with each `Case` (**case-insensitive**) and follows the matching branch. When nothing matches, it follows `default`.

## forEachNode [#foreachnode]

Iterates over an array and runs the "loop body" for each element.

- Inside the loop body, use `{{loop.item}}` or `{{loop.item.column}}` to get the current element.
- After all iterations succeed, it follows the **`afterLoop`** handle onward and hands the accumulated result array to the downstream nodes.

## paginatedLoopNode [#paginatedloopnode]

Automatic paging: it calls a paginated API repeatedly until there is no more data, "processing while fetching".

- The loop body must be connected to an **API node**.
- It likewise follows the `afterLoop` handle onward and outputs the accumulated result array.

## codeNode [#codenode]

<Note title="Execution time limit">
  A `codeNode` runs for at most 10 seconds. After that it is interrupted and counted as a failure.
</Note>

Uses JavaScript for data transformation, generating dynamic parameters or complex decisions, for example generating a random verification code.

```javascript
// Read upstream data
const phone = input.triggerNode.body.phoneNumber;
const code = Math.floor(100000 + Math.random() * 900000);
console.log("generated", code);

// You must return an object that can be serialized to JSON, as the output of this node
return { phone, code };
```

| Item | Description |
| --- | --- |
| Runtime | The backend uses the `goja` engine and runs plain ECMAScript (ES5 / ES6) |
| Data source | The global `input` object, which contains the results of all upstream nodes, for example `input.triggerNode.body.x` and `input.apiNode_1.response.body.data`. There is also a global `env` (the workflow's own `environment` settings) |
| Logging | `console.log()` writes to the backend console, which helps with debugging |
| Return value | You must `return` an object that can be serialized to JSON |

<Important title="Unsupported syntax">
  You cannot use `async` / `await`, `import`, `export` or `require()`, and there are no browser APIs (`window`, `fetch`) or Node.js APIs (`fs`).
</Important>

<Tip title="AI assistance">
  In the editor you can describe what you need in one sentence and have AI generate the JavaScript. A "trial run" executes immediately in the browser and shows the return value and the `console.log` output. It only runs on the backend during real execution.
</Tip>

## transactionNode [#transactionnode]

Makes a group of steps a **single database transaction**: it commits only if all succeed, and any failure rolls everything back. See [Data flow and transactions](/docs/workflow/data-and-transactions).

## responseNode [#responsenode]

A custom API response.

| Setting | Description |
| --- | --- |
| Status Code | The response status code; variables can be used |
| Headers | Custom headers |
| Body | JSON, or **plain text** |

Responding with plain text matters. For example, the background notification from ECPay must be answered with the exact string `1|OK`. See [Third-party integrations](/docs/integrations).

## Related resources [#related-resources]

- [Workflow engine](/docs/workflow)
- [Data flow and transactions](/docs/workflow/data-and-transactions)
