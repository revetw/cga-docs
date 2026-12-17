# Workflow engine

- URL: https://revetw.github.io/cga-docs/en/docs/workflow
- Summary: Chain APIs into business processes visually: triggers, endpoints and schedules, validation rules, and what you can and cannot do.
- Product: CodeGenApps (CGA)

## Overview [#overview]

When a business operation needs several steps in a row, for example checking stock, then deducting it, and finally creating an order, the CRUD endpoints generated from the tables are not enough on their own. The workflow engine lets you combine API calls, conditions, loops and code into one process, and trigger it with a single endpoint. It is positioned like an n8n built into the backend. This chapter explains the structure of a workflow, how it is triggered, the permission model, and common design considerations.

| Feature | Description |
| --- | --- |
| Designed on a canvas | Place nodes, connect them and set variables on the canvas, without writing code |
| Edits take effect immediately | The definition is stored in the cloud and read at execution time, so no redeployment is needed after an edit |
| Reuses the project's data rules | Annotations such as `@validate`, `@type=encode` and `@type=auto_set_user_id` apply as usual. Whether `@oso` is checked depends on the permission mode (caller permissions check it, system permissions do not). See "Workflow permission model" below |
| Atomic transactions | `transactionNode` commits a group of steps only if all of them succeed |

<Note title="Further reading">
  - [Node reference](/docs/workflow/nodes): the purpose and configuration of each node.
  - [Data flow and transactions](/docs/workflow/data-and-transactions): variable syntax and the use of `transactionNode`.
</Note>

## How it works [#how-it-works]

A workflow is essentially a JSON document of a directed graph, containing the nodes (`nodes`), the connections (`edges`) and the configuration of each node (`nodeConfigs`).

- The definition is stored in the cloud, with a separate copy for the development and production environments.
- On each execution, the service reads the definition by `workflow_id` right then and runs it in the order of the connections. So adding or changing a workflow does not need a backend redeployment. The only exception is custom endpoints, described under "Custom endpoints" below.

<Mermaid
  chart={`flowchart LR
  T([HTTP trigger]) --> G[Walk the nodes of the directed graph]
  G --> N1[apiNode / condition / loop / code]
  N1 --> TX[[transactionNode<br/>atomic transaction]]
  TX --> RESP([responseNode<br/>custom response])`}
/>

## Triggers [#triggers]

### The default endpoint [#the-default-endpoint]

```text
POST /api/workflow/{workflow_id}/execute
```

- A valid JWT is required (`Authorization: Bearer <token>`).
- The request's `headers` and `body` are injected into `triggerNode`, so later nodes can use them with `{{triggerNode.body.x}}`.
- Even without a body, use `POST` and you can send `{}`.

```bash
curl -X POST http://localhost:8080/api/workflow/user-posts-flow/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Custom endpoints [#custom-endpoints]

When you create a workflow, you can specify your own HTTP method and path:

| Setting | Description |
| --- | --- |
| Method | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Path | Always prefixed with `/workflow/`. Press "Check" to confirm the path is not already taken |
| Requires token | When checked, a JWT is required. When unchecked, it is a **public endpoint** that can be called without signing in |

<Important title="Custom endpoints need a rebuild">
  A custom endpoint is registered as a route when code is generated, so after you create such a workflow, the system triggers an API rebuild once. A workflow that only uses the default `/api/workflow/{id}/execute` does not need it.
</Important>

<Important title="The risk of public endpoints">
  A workflow with "Requires token" turned off can be called by anyone. If the workflow has no endpoint and no schedule configured, the system **requires token authentication to be on**. For endpoints that must be public, such as payment callbacks, verify the source inside the flow yourself.
</Important>

### Schedules [#schedules]

When you create a workflow, you can set a Cron schedule (every minute, every hour, every day, or a custom Cron expression):

- The schedule is run by a cloud scheduling service, which calls the workflow's endpoint (the default endpoint or your custom endpoint) at the due time.
- A scheduled call carries the project's API Key and a token with an administrator identity that is **bound to this workflow**. So the workflow runs internally with admin permission, and this token cannot be used to run any other workflow.
- When a workflow is deleted, its schedule is removed as well.

## Results and errors [#results-and-errors]

| Situation | Response |
| --- | --- |
| There is a `responseNode` | Returned as is with the status code and body it sets (JSON or plain text) |
| There is no `responseNode` | The standard format `{code, message, data}` is returned, and `data` is the complete execution content |
| A node fails | Usually **`500`**, with `message` holding the error. If it was inside a `transactionNode`, the whole block has been rolled back. Exceptions: when caller permissions are denied, or a third-party connector returns a correctable `4xx`, the same status code is returned. With system permissions, a record that is not found returns `404` |
| A database constraint error | A record that a foreign key cannot find returns `422`. A unique conflict and an insufficient `adjust` stock return `409` (the same as calling the API directly). Anything else is still `500`, with the reason in the message |

<Note title="How this differs from calling the API directly">
  Calling the `adjust` endpoint directly returns `409` when stock is insufficient. Calling it inside a workflow now also returns `409` (earlier versions of the scaffold turned it into a `500` for the whole workflow; update when the "Update now" prompt appears at the top of the project page). The frontend can use the status code `409` to tell "insufficient stock or duplicate", then read the response's `message` for the reason. You can also check first with a `conditionNode` inside the flow and return a custom status code with a `responseNode`.
</Note>

Workflow endpoints also accept `application/x-www-form-urlencoded` and `multipart/form-data` (the background notification from ECPay is a form), and the columns go into `{{triggerNode.body.x}}`.

Workflows that fail are recorded, and you can see them in the "Workflow failures" tab of the Dashboard (only failures are recorded; see [Monitoring and logs](/docs/project-management/monitoring)).

## Workflow permission model [#workflow-permission-model]

Each workflow has a permission mode, which decides whose identity `apiNode` uses to call the project API. Only the project's owner and admin can switch it in the console. A newly created workflow defaults to "caller permissions".

| Mode | Identity of `apiNode` | Table permissions |
| --- | --- | --- |
| **Caller permissions** (`caller`, the default for new workflows) | The person who called this workflow, running through the same route as calling that API directly | The same `@oso`, `@type=admin_only`, row filtering and public-method rules as a direct call are applied. When denied, the workflow returns the same `4xx` |
| **System permissions** (`system`; older workflows with no mode set are also this) | The server itself, calling the service layer directly | `@oso` is **not checked**, owner-scoped `WHERE` is not added automatically, and `admin_only` stripping does not happen either |

<Important title="System permissions are a privileged server-side process">
  A workflow with system permissions can do everything inside it, and **whoever can call this workflow can do the same things**. It suits cases where "users cannot change this directly, but can change it through a flow", for example deducting points: users cannot edit their points directly, but can call a workflow that checks the balance first and then deducts. Choose system permissions only when you need this privilege, and do the necessary checks inside the flow yourself.
</Important>

| Still in effect in both modes |
| --- |
| Authentication of the call to the workflow endpoint itself (the default endpoint needs a JWT; a custom endpoint depends on "Requires token") |
| DTO validation such as `@validate` |
| `@type=encode` (encryption), `@type=auto_set_user_id` (the caller's id from the JWT), automatic timestamps |
| Database constraints (foreign keys, unique values, `NOT NULL`) |

When designing a workflow:

- Make the workflow endpoint require a token, unless it really must be public (for example a payment or LINE / Telegram webhook).
- Use "caller permissions" by default, and change to system permissions only when you really need the privilege.
- With system permissions, when you need "only a certain role may do this" or "only your own data may be touched", check it yourself inside the flow (compare the input with the data using `conditionNode`), and do not assume `@oso` will block it.
- Do not attach steps that modify sensitive data to a public workflow, or verify the source right at the start.

## Webhook source verification [#webhook-source-verification]

When receiving webhooks from LINE or Telegram, you can configure source verification on `triggerNode`, and the later nodes run only if verification passes:

| Source | Check |
| --- | --- |
| LINE | `X-Line-Signature` (HMAC-SHA256 over the raw request content) |
| Telegram | `X-Telegram-Bot-Api-Secret-Token` |
| Stripe | `Stripe-Signature` (HMAC-SHA256, also checking that the time is within 5 minutes) |
| SendGrid | The Event Webhook signature (`X-Twilio-Email-Event-Webhook-Signature` and the timestamp) |
| Twilio | `X-Twilio-Signature` (signed over the full URL and form parameters with the Auth Token) |

- The secret used for verification is stored in the connector settings of that environment (the `webhook_secret` of LINE / Telegram / Stripe / SendGrid; Twilio uses its Auth Token). Development and production are configured separately, and it is not written into the workflow.
- A verification failure, an unrecognized source or a missing secret always returns `401` (with a fixed message only).
- When you set up ECPay payment notifications in the Marketplace, a ready-to-use workflow is created automatically (it verifies the signature and replies `1|OK` to ECPay). See [Third-party integrations](/docs/integrations).

## Limiting which roles can call [#limiting-which-roles-can-call]

Each workflow can restrict which roles may call it (`allowed_roles`):

- With no role checked = all signed-in members can call it. If you only check "admin only", only `admin` can call it. `admin` can always call it.
- A role that is not checked gets `403` when it calls. A change takes effect **immediately** and needs no redeployment.
- Schedules (the schedule token bound to this workflow) are not restricted. When you "trial run" on the canvas, it is checked as the running identity.
- A public endpoint (no sign-in) can be called by anyone by nature. For workflows with system permissions, we recommend opening them only to the roles that need them.

Set it with "Limit roles" in the workflow list of the console.

## Getting the caller's identity [#getting-the-callers-identity]

The caller's identity is available in the flow as `{{triggerNode.user.id}}` and `{{triggerNode.user.roles}}`. The value comes from the validated token and **cannot be forged from the request content**, so when you need to decide "is this the person themselves" in a workflow with system permissions, use it and do not use a user id passed in the request content.

## Changing settings, copying to production and the version check [#changing-settings-copying-to-production-and-the-version-check]

- After a workflow is created, you can change its **name (description), custom endpoint, schedule and whether it is public** (the rules are the same in the console and in MCP).
- "Copy to production" (not available to viewers) copies the flow content, description, **custom endpoint, schedule, the requires-sign-in setting and the permission mode** together, and lists what will be copied for you to confirm before running. If you removed the endpoint or schedule in the development environment and copy again, the endpoint and schedule in production are removed as well. When a custom endpoint changes, the production API is rebuilt. If connector settings are missing in production, you are reminded before copying.
- When a workflow is updated, a version check is made: if the version you are editing is not the latest on the server (it was changed elsewhere), the update is blocked so that someone else's changes are not overwritten. Reload and edit again.
- The token used by a schedule can only run the workflow it is **bound to**.
- You can trial run (debug run) a draft on the canvas without saving it first, and simulate the trigger's headers, body and query. But **writes are real**.

## Validation rules [#validation-rules]

Before saving or deploying, the editor checks whether the workflow makes sense:

| Rule | Description |
| --- | --- |
| A single trigger | There must be exactly one `triggerNode` |
| No circular dependency | There can be no cycles, to avoid infinite loops |
| All nodes reachable | Every node must be reachable from the trigger |
| The response node is reachable | If there is a `responseNode`, at least one path must reach it |
| Loop bodies must be connected | The loop body of `forEachNode` and `paginatedLoopNode` must be connected to a later node; the loop body of a paginated loop must be connected to an API node |
| API nodes are configured | Every `apiNode` must be configured |

## Boundaries [#boundaries]

<Important title="Read what it can and cannot do first">
  - Triggers: mainly HTTP, plus Cron schedules. There are currently no event triggers such as "when a table changes".
  - Nodes: only the types listed in the [node reference](/docs/workflow/nodes). There is currently no dedicated retry or error-handling node.
  - Asynchronous writes, queues and caching belong to the platform layer. See [Async and performance](/docs/async-performance).
</Important>

## Plan limits [#plan-limits]

The number of workflows a project can have depends on the plan (the product's "Plans" page is authoritative):

| Plan | Workflow limit |
| --- | --- |
| Free | 2 |
| Hobby | 2 |
| Pro | 10 |
| Business | Unlimited |

## Procedure [#procedure]

<Steps>
<Step>

### Create a workflow [#create-a-workflow]

Choose "Workflow" in the sidebar, add one and fill in the description. Set a custom endpoint and schedule if needed.

</Step>
<Step>

### Drag nodes [#drag-nodes]

Drag nodes from the left onto the canvas. The first one must be a `triggerNode`.

</Step>
<Step>

### Connect them [#connect-them]

Connect a node's output handle to the next node. `transactionNode` has two handles, `txBody` and `afterTx`.

</Step>
<Step>

### Set variables [#set-variables]

Reference upstream data in the node settings. See [Data flow and transactions](/docs/workflow/data-and-transactions).

</Step>
<Step>

### Test and save [#test-and-save]

Trial run to confirm the result, then save. The default endpoint is usable immediately.

</Step>
</Steps>

A typical workflow is made of these nodes and handles:

<Mermaid
  chart={`flowchart LR
  T([triggerNode]) --> C{conditionNode}
  C -->|if| A[apiNode]
  C -->|else| X[responseNode<br/>return an error]
  A --> L[forEachNode]
  L -->|loopBody| B[apiNode]
  L -->|afterLoop| R([responseNode])`}
/>

- A condition node has two output handles, `if` and `else`. A loop node has `loopBody` (the loop body) and `afterLoop` (after all iterations). A transaction node has `txBody` and `afterTx`.
- The output handle of a node is uniformly called `output`.

## Example: a checkout flow [#example-a-checkout-flow]

```text
trigger → transactionNode
   ├─ txBody  : get stock → check → deduct stock (adjust) → create order
   └─ afterTx : responseNode (return success)
If any step fails midway → the whole block is rolled back (it never deducts stock without creating an order)
```

For the complete walkthrough, see [Showcase: a small online shop](/docs/showcase/ecommerce).

## Related resources [#related-resources]

- [Node reference](/docs/workflow/nodes)
- [Data flow and transactions](/docs/workflow/data-and-transactions)
- [Atomic operations](/docs/atomic)
- [Third-party integrations](/docs/integrations)
