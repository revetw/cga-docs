# Showcase A — Small online shop

- URL: https://revetw.github.io/cga-docs/en/docs/showcase/ecommerce
- Summary: The flagship example: atomic stock deduction, checkout transactions, ECPay payments, product images and a frontend, tied into a complete buying flow of atomic operations + workflows + payments.
- Product: CodeGenApps (CGA)

## Overview [#overview]

This example builds a small single-product checkout shop, and is the most complete exercise. The flow: the buyer chooses a product and quantity, the system deducts the stock and creates an order (both must succeed together, or neither happens), then redirects to ECPay for payment, and after a successful payment the order is automatically updated to "paid". The example combines atomic operations, workflow transactions, a third-party payment service, file storage and frontend deployment.

**Chapters used:** [Designing tables](/docs/schema-designer) · [Annotations](/docs/annotations) · [Authentication](/docs/auth) · [Atomic operations](/docs/atomic) · [Workflows and transactions](/docs/workflow) · [Third-party integrations (ECPay)](/docs/integrations) · [File storage](/docs/file-storage) · [Frontend and domains](/docs/deploy-frontend)

<Mermaid
  chart={`sequenceDiagram
  participant B as Buyer (frontend)
  participant A as Project API
  participant E as ECPay
  B->>A: POST /api/workflow/{checkout}/execute
  Note over A: transactionNode: deduct stock → create order
  A->>E: /ecpay/checkout
  A-->>B: payment_url
  B->>A: Redirect to payment_url (/api/ecpay/pay)
  A->>E: Payment form
  E-->>A: Background notification (callback workflow)
  Note over A: Verify signature → order becomes paid
  A-->>E: 1|OK`}
/>

## Prerequisites [#prerequisites]

- A project (development environment) with the default authentication tables.
- An ECPay test merchant (the test environment can use `2000132`).
- ECPay set up in the Marketplace, with the environment set to `stage` and "receive webhook events" turned on (see [Third-party integrations](/docs/integrations)).

## Step 1: Design the tables [#step-1-design-the-tables]

### `products` [#products]

| Column | Type | Settings |
| --- | --- | --- |
| `id` | `INTEGER` | Primary key, auto-increment |
| `name` | `VARCHAR(255)` | Not null |
| `description` | `TEXT` | |
| `price` | `NUMERIC(12,2)` | Not null (use `NUMERIC` for money) |
| `stock` | `INTEGER` | Not null, default `0` |
| `image_url` | `TEXT` | Product image URL |
| `is_active` | `BOOLEAN` | Not null, default `true` |
| `created_at` | `TIMESTAMPTZ` | Not null, default `now()` |

### `orders` [#orders]

| Column | Type | Settings |
| --- | --- | --- |
| `id` | `INTEGER` | Primary key, auto-increment |
| `user_id` | `INTEGER` | Not null; linked to `users.id` |
| `product_id` | `INTEGER` | Not null; linked to `products.id`, choose `Restrict` for deletion |
| `quantity` | `INTEGER` | Not null |
| `total_amount` | `NUMERIC(12,2)` | Not null |
| `merchant_trade_no` | `VARCHAR(20)` | Not null, **unique** (the ECPay order number) |
| `status` | `VARCHAR(20)` | Not null, default `pending` |
| `created_at` | `TIMESTAMPTZ` | Not null, default `now()` |

Drag `orders.user_id` to `users.id` and `orders.product_id` to `products.id` to create the relationships. Once `merchant_trade_no` is unique, a `GET /api/orders/by_merchant_trade_no/{merchant_trade_no}` endpoint is added automatically, which the payment callback below uses.

## Step 2: Annotations and permissions [#step-2-annotations-and-permissions]

```sql
-- Products
COMMENT ON COLUMN products.stock IS 'Stock @type=atomic @type=admin_only';
COMMENT ON COLUMN products.price IS 'Price @validate="gte=0"';
COMMENT ON TABLE products IS 'Products @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["read"],"condition":null}
]} @public_methods=["GET"]';

-- Orders
COMMENT ON COLUMN orders.user_id IS 'Buyer @type=auto_set_user_id';
COMMENT ON COLUMN orders.quantity IS 'Quantity @validate="required,gte=1"';
COMMENT ON COLUMN orders.status IS 'Status @validate="oneof=pending paid cancelled"';
COMMENT ON COLUMN orders.created_at IS 'Created at @type=auto_createdtime';
COMMENT ON TABLE orders IS 'Orders @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["read"],
    "condition":{"field":"user_id","operator":"eq","target":"actor.id"}}
]}';
```

| Design | Reason |
| --- | --- |
| `stock` is marked both `atomic` and `admin_only` | Stock can only be changed with the atomic `adjust`; in ordinary CRUD only admin can set it directly |
| `products` has `@public_methods=["GET"]` | Visitors who have not signed in can also browse products (through `/api/public/products`) |
| `user` has only `read` on `orders` (limited to their own) | Orders are **created only by the checkout workflow**, so buyers cannot forge orders themselves |

<Note title="Why buyers do not need update permission to deduct stock">
  The checkout workflow uses system permissions and calls the service layer directly inside the server, without the `@oso` check (see the [workflow permission model](/docs/workflow#workflow-permission-model)). So buyers do not need, and should not have, `update` permission on `products`; stock can be deducted only through the checkout flow you designed.
</Note>

Save, wait for the diff to finish, then deploy.

## Step 3: List a product [#step-3-list-a-product]

1. Upload the product image in File Storage, and choose "Copy link" in the file menu.
2. In Data Manage → Data maintenance, choose `products`, press "Add item", and enter the name, price, stock (as admin) and the image URL.

When a list page needs a thumbnail, add a processing parameter after the domain of the image URL, such as `fit-in/300x300/` (see [File storage](/docs/file-storage)).

## Step 4: The checkout workflow [#step-4-the-checkout-workflow]

In Workflow, add a workflow with the description "Checkout", keep "Requires token" checked, and use the default endpoint `POST /api/workflow/{workflow_id}/execute` (no rebuild needed). **Set the permission mode to "System permissions"** (a new workflow defaults to caller permissions, which apply the buyer's `@oso`; buyers have no `update` permission on `products`, so the stock deduction would be rejected).

<Mermaid
  chart={`flowchart LR
  T([triggerNode<br/>product_id, quantity]) --> TX[[transactionNode]]
  TX -->|txBody| G[apiNode<br/>get product] --> C[codeNode<br/>total · order number] --> K{conditionNode<br/>can buy?}
  K -->|if| D[apiNode<br/>adjust deduct stock] --> O[apiNode<br/>create order]
  TX -->|afterTx| Q{conditionNode<br/>can buy?}
  Q -->|if| P[apiNode<br/>/ecpay/checkout] --> R([responseNode<br/>return payment_url])
  Q -->|else| E([responseNode<br/>400 cannot buy])`}
/>

| Node | Settings |
| --- | --- |
| `triggerNode` | Request body: `product_id` (integer), `quantity` (integer) |
| `transactionNode` | `txBody` connects to "get product", `afterTx` connects to "ECPay checkout" |
| `apiNode` get product | `GET /products/{id}`, `id` set to `{{triggerNode.body.product_id}}` |
| `codeNode` calculate | See the code below |
| `conditionNode` (inside `txBody`) | `{{calc.result.ok}}` `is_true`; `else` connects to nothing (the transaction commits with no writes, but **`afterTx` still runs afterwards**, so it is checked again below) |
| `apiNode` deduct stock | `POST /products/{id}/stock/adjust`, `id` set to `{{triggerNode.body.product_id}}`, `delta` set to `{{calc.result.negQty}}` |
| `apiNode` create order | `POST /orders`: `product_id`, `quantity`, `total_amount` (`{{calc.result.total}}`), `merchant_trade_no` (`{{calc.result.tradeNo}}`), `status` (`pending`); `user_id` is filled in from the JWT automatically |
| `conditionNode` (start of `afterTx`) | `{{calc.result.ok}}` `is_true`; `if` connects to "ECPay checkout", `else` connects to a `responseNode` (status code `400`, message "cannot buy") |
| `apiNode` ECPay checkout | `POST /ecpay/checkout`, see below |
| `responseNode` | JSON, returns `payment_url` |

### codeNode: calculate [#codenode-calculate]

```javascript
// Column names are always snake_case (price, is_active); you can confirm the actual keys in the "Execution result" panel
const p = input.getProduct.response.body;
const price = Number(p.price);
const active = p.is_active !== false;
const qty = Number(input.triggerNode.body.quantity);

const ok = active && Number.isInteger(qty) && qty >= 1;
const total = Math.round(price * qty);   // ECPay amounts are integers (NT dollars)
const tradeNo = "O" + Date.now();        // Order number (ECPay limits its length and characters)

return { ok, total, tradeNo, qty, negQty: -qty };
```

### apiNode: ECPay checkout [#apinode-ecpay-checkout]

The main fields of `POST /ecpay/checkout`:

| Field | Value |
| --- | --- |
| `merchant_trade_no` | `{{calc.result.tradeNo}}` |
| `type` | `once` |
| `payment_type` | The payment method, per the ECPay specification (see Swagger for the values) |
| `total_amount` | `{{calc.result.total}}` |
| `item_name`, `trade_desc` | The product name and the transaction description |
| `return_url` | Optional: the full URL of the payment notification workflow (`/api/workflow/ecpay-webhook`). When it is left empty, generating the code fills in this project's URL for that environment automatically |
| `client_back_url` | The frontend page to return to after payment |

`responseNode` returns `{{ecpayCheckout.response.body.payment_url}}` (`payment_url` is at the top level of the response, with no `data` layer; you can confirm the actual path in the execution result panel).

### Why it is arranged this way [#why-it-is-arranged-this-way]

- **Only database steps go inside `txBody`**: get the product, check, deduct stock, create the order. If any step fails, everything rolls back: when stock is insufficient `adjust` fails and no order is created; if creating the order fails, the stock is restored. When stock is insufficient the workflow returns `409` with an error message, and the frontend can read `message` to show "Out of stock".
- **Check `ok` again at the start of `afterTx`**: when the item cannot be bought, nothing is written inside `txBody` and the transaction commits straight away, and `afterTx` still runs afterwards; without the check, a payment link would be created with no order.
- **ECPay checkout goes in `afterTx`**: the external service is called after the transaction has committed, so a slow third-party call does not hold a database connection (see [Data flow and transactions](/docs/workflow/data-and-transactions)).
- For now an order has one product: loop nodes are not supported inside `txBody`, so this example is a single-product checkout.

## Step 5: The payment callback workflow [#step-5-the-payment-callback-workflow]

After ECPay payment completes, it notifies your server in the background. **You do not need to create this workflow yourself**: when you turn on "receive webhook events" for ECPay in the Marketplace, the platform creates the public payment notification workflow `POST /api/workflow/ecpay-webhook` automatically (system permissions, no token needed). Its flow is "trigger → `/ecpay/callback` (verify the signature, check whether the payment succeeded) → reply with `ack` (`1|OK`) in plain text". When the code is generated, this URL is filled into the checkout's `return_url` automatically (and switched to that environment's API domain), so `return_url` of the checkout workflow can be left empty.

What you need to do is add "update the order" to this workflow:

<Steps>
<Step>

### Check whether the payment succeeded [#check-whether-the-payment-succeeded]

Add a `conditionNode` between the `/ecpay/callback` node and the "reply to ECPay" node: `{{ecpayCallback.response.body.paid}}` `is_true`. Both `if` and `else` must finally connect back to "reply to ECPay", so ECPay receives `1|OK` whether or not the payment succeeded.

</Step>
<Step>

### Chain the order update [#chain-the-order-update]

Each exit of a condition node **follows only the first connection**, so do not draw a second line from `if`. Instead, reconnect the line that went to "reply to ECPay" to the first `apiNode`, chain them into one line, and connect the last one back to "reply to ECPay":

1. `GET /orders/by_merchant_trade_no/{merchant_trade_no}`, with the value `{{ecpayCallback.response.body.merchant_trade_no}}` (an array is returned, so take the id of the first entry);
2. `PATCH /orders/{id}`, with `id` set to the order id obtained in the previous step and `status` set to `paid`.

</Step>
<Step>

### Keep it public [#keep-it-public]

The workflow that was created automatically is already a public endpoint (no token needed) with system permissions. Do not change it to require a token, because ECPay cannot carry a sign-in token.

</Step>
</Steps>

<Important title="A public callback relies on signature verification">
  This endpoint is public, so the order is updated only when the `/ecpay/callback` signature verification passes (`paid` is `true`); a request that fails verification goes down `else`, which only replies and changes no data. This workflow uses system permissions and does not check `@oso`, so **do not add write steps that are not needed**.
</Important>

When ECPay does not receive `1|OK`, it resends the notification, and updating the order is idempotent (marking it `paid` again has no side effects).

## Step 6: The frontend [#step-6-the-frontend]

The frontend can use any framework. The quickest way is to ask an AI with cga-mcp to build the website and deploy it (see [Deploying a frontend website](/docs/deploy-frontend)). The core API calls are:

```javascript
const API = "https://<your API domain>";

// 1. Product list (no sign-in needed)
const res = await fetch(`${API}/api/public/products?filter=is_active,eq,true`);
const { data: products } = await res.json();

// 2. Sign in (needs the API Key)
const login = await fetch(`${API}/api/auth/login`, {
  method: "POST",
  headers: { "Content-Type": "application/json", "X-API-KEY": API_KEY },
  body: JSON.stringify({ account, password }),
});
const { data: { access_token } } = await login.json();

// 3. Checkout: run the workflow, get the payment link and redirect
const buy = await fetch(`${API}/api/workflow/${CHECKOUT_WORKFLOW_ID}/execute`, {
  method: "POST",
  headers: { "Content-Type": "application/json", Authorization: `Bearer ${access_token}` },
  body: JSON.stringify({ product_id: 1, quantity: 2 }),
});
const result = await buy.json();
window.location.href = API + result.payment_url; // payment_url is a relative link
```

- `payment_url` is a relative link like `/api/ecpay/pay?d=...`, and the frontend just redirects the buyer to it.
- The calling domain must be in the project API's CORS allowed origins: `*.pages.dev` is allowed by default, and a custom domain is added automatically when it is bound (see [Deploying a frontend website](/docs/deploy-frontend)).

## Step 7: Verify [#step-7-verify]

| Check | Expected |
| --- | --- |
| Stock 5, buy 2 | Stock becomes 3, and `orders` gets one `pending` row |
| Stock 5, buy 10 | The stock deduction fails, the workflow returns `409` (insufficient stock message), and everything rolls back: stock is still 5 and there is **no** new order |
| Pay with an ECPay test card | ECPay notifies the callback → the order becomes `paid` |
| Buyer A queries `GET /api/orders` | Sees only their own orders |
| A buyer calls `POST /api/orders` directly | Rejected (`user` has no `create` permission) |
| A buyer calls `PUT /api/products/1` directly | Rejected |

You can check the stock in `products` and `orders` in Data Manage.

## Step 8: Go live [#step-8-go-live]

1. Test thoroughly in the development environment.
2. Deploy to the production environment: the [production deployment plan](/docs/schema-designer/save-and-checks) lists the changes first.
3. "Save to production" for the workflows, and ask the AI to deploy the website to prod.
4. Change the ECPay environment to `production` and enter the real merchant details.

## Extensions and limits [#extensions-and-limits]

| Item | Description |
| --- | --- |
| Unpaid orders | The example deducts stock at checkout, so orders whose payment times out need handling: you can add a **scheduled workflow** that periodically changes timed-out `pending` orders to `cancelled` and uses `adjust` to put the stock back (see [Scheduling](/docs/workflow)) |
| Multi-product carts | Loops are not supported in `txBody`; you can switch the multiple line items to a batch endpoint, or split them into several orders |
| E-invoices | Add `payment_invoice` to `checkout` (see [Third-party integrations](/docs/integrations)) |
| With Redis | For heavy traffic use `--redis`, and `adjust` goes through a Redis gate first, see [Async and performance](/docs/async-performance) |

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="Checkout returns 409 with a message about insufficient stock?">

This is expected: when stock is insufficient everything rolls back. Check `products.stock` and the purchase quantity.

</Accordion>
<Accordion title="The order stays pending?">

The callback did not succeed. Check that `return_url` points to the public callback endpoint, the endpoint has finished building, the ECPay environment (`stage` / `production`) and merchant details are correct, and that the callback workflow replied `1|OK`.

</Accordion>
<Accordion title="The code node cannot get the product price?">

Column names are snake_case (for example `price`, `is_active`). First confirm the actual keys in the "Execution result" panel.

</Accordion>
<Accordion title="A buyer can see other people's orders?">

Check that the `user` rule of `orders` has the `user_id eq actor.id` condition, and that the user was not also assigned `admin`.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Atomic operations and preventing overselling](/docs/atomic)
- [The workflow engine](/docs/workflow)
- [Third-party service integrations](/docs/integrations)
- [Showcase C: Flash sale](/docs/showcase/flash-sale)
