# Showcase A — 小型電商

- URL: https://revetw.github.io/cga-docs/docs/showcase/ecommerce
- Summary: 旗艦範例：原子扣庫存、結帳交易、綠界金流、商品圖與前端，把「原子 + 工作流 + 金流」串成完整的買賣流程。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

本範例實作一間單品結帳的小店，是最完整的綜合練習。流程為：買家選擇商品與數量，系統扣庫存並建立訂單（兩個動作必須同時成功，否則都不發生），接著導向綠界付款，付款成功後訂單自動更新為「已付款」。範例會串接原子操作、工作流交易、第三方金流、檔案儲存與前端部署。

**用到的章節：** [設計資料表](/docs/schema-designer) · [註解](/docs/annotations) · [認證](/docs/auth) · [原子操作](/docs/atomic) · [工作流與交易](/docs/workflow) · [第三方整合（綠界）](/docs/integrations) · [檔案儲存](/docs/file-storage) · [前端與網域](/docs/deploy-frontend)

<Mermaid
  chart={`sequenceDiagram
  participant B as 買家（前端）
  participant A as 專案 API
  participant E as 綠界
  B->>A: POST /api/workflow/{checkout}/execute
  Note over A: transactionNode：扣庫存 → 建立訂單
  A->>E: /ecpay/checkout
  A-->>B: payment_url
  B->>A: 導向 payment_url（/api/ecpay/pay）
  A->>E: 付款表單
  E-->>A: 背景通知（callback 工作流）
  Note over A: 驗章 → 訂單改為 paid
  A-->>E: 1|OK`}
/>

## 先決條件 [#先決條件]

- 一個專案（開發環境），已有預設的認證資料表。
- 綠界的測試特店（測試環境可用 `2000132`）。
- 已在市集設定好 ECPay，環境選 `stage`，並開啟「接收 webhook 事件」（見[第三方整合](/docs/integrations)）。

## 步驟 1：設計資料表 [#步驟-1設計資料表]

### `products` [#products]

| 欄位 | 型別 | 設定 |
| --- | --- | --- |
| `id` | `INTEGER` | 主鍵、自動遞增 |
| `name` | `VARCHAR(255)` | 不允許空值 |
| `description` | `TEXT` | |
| `price` | `NUMERIC(12,2)` | 不允許空值（金額用 `NUMERIC`） |
| `stock` | `INTEGER` | 不允許空值，預設 `0` |
| `image_url` | `TEXT` | 商品圖網址 |
| `is_active` | `BOOLEAN` | 不允許空值，預設 `true` |
| `created_at` | `TIMESTAMPTZ` | 不允許空值，預設 `now()` |

### `orders` [#orders]

| 欄位 | 型別 | 設定 |
| --- | --- | --- |
| `id` | `INTEGER` | 主鍵、自動遞增 |
| `user_id` | `INTEGER` | 不允許空值；連到 `users.id` |
| `product_id` | `INTEGER` | 不允許空值；連到 `products.id`，刪除時選 `Restrict` |
| `quantity` | `INTEGER` | 不允許空值 |
| `total_amount` | `NUMERIC(12,2)` | 不允許空值 |
| `merchant_trade_no` | `VARCHAR(20)` | 不允許空值、**唯一值**（綠界訂單編號） |
| `status` | `VARCHAR(20)` | 不允許空值，預設 `pending` |
| `created_at` | `TIMESTAMPTZ` | 不允許空值，預設 `now()` |

把 `orders.user_id` 拖到 `users.id`、`orders.product_id` 拖到 `products.id` 建立關聯。`merchant_trade_no` 設為唯一值後，會自動多出 `GET /api/orders/by_merchant_trade_no/{merchant_trade_no}` 端點，下面付款回呼會用到。

## 步驟 2：註解與權限 [#步驟-2註解與權限]

```sql
-- 商品
COMMENT ON COLUMN products.stock IS '庫存 @type=atomic @type=admin_only';
COMMENT ON COLUMN products.price IS '價格 @validate="gte=0"';
COMMENT ON TABLE products IS '商品 @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["read"],"condition":null}
]} @public_methods=["GET"]';

-- 訂單
COMMENT ON COLUMN orders.user_id IS '買家 @type=auto_set_user_id';
COMMENT ON COLUMN orders.quantity IS '數量 @validate="required,gte=1"';
COMMENT ON COLUMN orders.status IS '狀態 @validate="oneof=pending paid cancelled"';
COMMENT ON COLUMN orders.created_at IS '建立時間 @type=auto_createdtime';
COMMENT ON TABLE orders IS '訂單 @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["read"],
    "condition":{"field":"user_id","operator":"eq","target":"actor.id"}}
]}';
```

| 設計 | 原因 |
| --- | --- |
| `stock` 同時標 `atomic` 與 `admin_only` | 庫存只能用 `adjust` 原子增減；一般 CRUD 只有 admin 能直接設定 |
| `products` 加 `@public_methods=["GET"]` | 未登入的訪客也能瀏覽商品（走 `/api/public/products`） |
| `user` 對 `orders` 只有 `read`（限自己的） | 訂單**只由結帳工作流建立**，買家無法自己偽造訂單 |

<Note title="為什麼買家不需要 update 權限就能扣庫存">
  結帳工作流使用系統權限，在伺服器內直接呼叫服務層，不經過 `@oso` 檢查（見[工作流的權限模型](/docs/workflow#工作流的權限模型)）。所以買家不需要、也不應該有 `products` 的 `update` 權限，庫存只能透過你設計好的結帳流程被扣。
</Note>

儲存、等差異計算完成後部署。

## 步驟 3：上架商品 [#步驟-3上架商品]

1. 在 File Storage 上傳商品圖，在檔案選單選「複製連結」。
2. 在 Data Manage → 資料維護 選 `products`，按「新增項目」，填入名稱、價格、庫存（用 admin 身分）與圖片網址。

列表頁需要縮圖時，在圖片網址的網域後加上處理參數，例如 `fit-in/300x300/`（見[檔案儲存](/docs/file-storage)）。

## 步驟 4：結帳工作流 [#步驟-4結帳工作流]

在 Workflow 新增工作流，描述填「結帳」，需要 token 保持勾選，使用預設端點 `POST /api/workflow/{workflow_id}/execute`（不需要重新建置）。**權限模式選「系統權限」**（新工作流預設是呼叫者權限，會套用買家的 `@oso`，買家沒有 `products` 的 `update` 權限，扣庫存會被拒絕）。

<Mermaid
  chart={`flowchart LR
  T([triggerNode<br/>product_id, quantity]) --> TX[[transactionNode]]
  TX -->|txBody| G[apiNode<br/>取商品] --> C[codeNode<br/>算總額·訂單編號] --> K{conditionNode<br/>可購買?}
  K -->|if| D[apiNode<br/>adjust 扣庫存] --> O[apiNode<br/>建立訂單]
  TX -->|afterTx| Q{conditionNode<br/>可購買?}
  Q -->|if| P[apiNode<br/>/ecpay/checkout] --> R([responseNode<br/>回 payment_url])
  Q -->|else| E([responseNode<br/>400 無法購買])`}
/>

| 節點 | 設定 |
| --- | --- |
| `triggerNode` | 請求主體：`product_id`（整數）、`quantity`（整數） |
| `transactionNode` | `txBody` 連到「取商品」，`afterTx` 連到「綠界結帳」 |
| `apiNode` 取商品 | `GET /products/{id}`，`id` 填 `{{triggerNode.body.product_id}}` |
| `codeNode` 計算 | 見下方程式碼 |
| `conditionNode`（`txBody` 內） | `{{calc.result.ok}}` `is_true`；`else` 不接後續（交易內沒有寫入就直接提交，但之後**仍會執行 `afterTx`**，所以下面還要再檢查一次） |
| `apiNode` 扣庫存 | `POST /products/{id}/stock/adjust`，`id` 填 `{{triggerNode.body.product_id}}`，`delta` 填 `{{calc.result.negQty}}` |
| `apiNode` 建立訂單 | `POST /orders`：`product_id`、`quantity`、`total_amount`（`{{calc.result.total}}`）、`merchant_trade_no`（`{{calc.result.tradeNo}}`）、`status`（`pending`）；`user_id` 由 JWT 自動帶入 |
| `conditionNode`（`afterTx` 開頭） | `{{calc.result.ok}}` `is_true`；`if` 接「綠界結帳」，`else` 接 `responseNode`（狀態碼 `400`，訊息「無法購買」） |
| `apiNode` 綠界結帳 | `POST /ecpay/checkout`，見下方 |
| `responseNode` | JSON，回傳 `payment_url` |

### codeNode：計算 [#codenode計算]

```javascript
// 欄位名稱一律是 snake_case（price、is_active），實際的 key 可在「執行結果」面板確認
const p = input.getProduct.response.body;
const price = Number(p.price);
const active = p.is_active !== false;
const qty = Number(input.triggerNode.body.quantity);

const ok = active && Number.isInteger(qty) && qty >= 1;
const total = Math.round(price * qty);   // 綠界金額為整數（新台幣元）
const tradeNo = "O" + Date.now();        // 訂單編號（綠界對長度與字元有限制）

return { ok, total, tradeNo, qty, negQty: -qty };
```

### apiNode：綠界結帳 [#apinode綠界結帳]

`POST /ecpay/checkout` 的主要欄位：

| 欄位 | 值 |
| --- | --- |
| `merchant_trade_no` | `{{calc.result.tradeNo}}` |
| `type` | `once` |
| `payment_type` | 付款方式，依綠界規格（欄位值見 Swagger） |
| `total_amount` | `{{calc.result.total}}` |
| `item_name`、`trade_desc` | 商品名稱與交易描述 |
| `return_url` | 選填：付款通知工作流的完整網址（`/api/workflow/ecpay-webhook`）。未填時，產生程式碼會自動帶入本專案該環境的網址 |
| `client_back_url` | 付款完成後導回的前端頁面 |

`responseNode` 回傳 `{{ecpayCheckout.response.body.payment_url}}`（`payment_url` 在回應的最外層，沒有 `data` 這一層；實際路徑可在執行結果面板確認）。

### 為什麼這樣排 [#為什麼這樣排]

- **`txBody` 內只放資料庫步驟**：取商品、檢查、扣庫存、建立訂單。任一步失敗整段回滾：庫存不足時 `adjust` 失敗，訂單不會被建立；訂單建立失敗，庫存也會還原。庫存不足時工作流回 `409` 與錯誤訊息，前端可讀取 `message` 顯示「庫存不足」。
- **`afterTx` 開頭要再檢查一次 `ok`**：不可購買時 `txBody` 內沒有任何寫入就直接提交，之後 `afterTx` 仍會執行；不檢查的話，會在沒有訂單的情況下產生付款連結。
- **綠界結帳放 `afterTx`**：交易已提交才呼叫外部服務，避免慢速的第三方呼叫佔住資料庫連線（見[資料流與交易](/docs/workflow/data-and-transactions)）。
- 目前一張訂單一個商品：`txBody` 內不支援迴圈節點，所以這個範例是單品結帳。

## 步驟 5：付款回呼工作流 [#步驟-5付款回呼工作流]

綠界付款完成後會在背景通知你的伺服器。**這個工作流不需要自己建立**：在市集為 ECPay 開啟「接收 webhook 事件」時，平台會自動建立公開的付款通知工作流 `POST /api/workflow/ecpay-webhook`（系統權限、不需要 token），流程是「觸發 → `/ecpay/callback`（驗章、判斷是否付款成功）→ 以純文字回覆 `ack`（`1|OK`）」。產生程式碼時，這個網址會自動帶入結帳的 `return_url`（也會換成該環境的 API 網域），所以結帳工作流的 `return_url` 可以留空。

你要做的是在這個工作流裡加上「更新訂單」：

<Steps>
<Step>

### 判斷是否付款成功 [#判斷是否付款成功]

在 `/ecpay/callback` 節點與「回覆綠界」節點之間加入 `conditionNode`：`{{ecpayCallback.response.body.paid}}` `is_true`。`if` 與 `else` 最後都要接回「回覆綠界」，這樣不論付款成功與否，綠界都會收到 `1|OK`。

</Step>
<Step>

### 串接更新訂單 [#串接更新訂單]

條件節點的每個出口**只會走第一條連線**，所以不要從 `if` 另外再拉一條線，而是把原本連到「回覆綠界」的線改接到第一個 `apiNode`，依序串成一條線，最後再接回「回覆綠界」：

1. `GET /orders/by_merchant_trade_no/{merchant_trade_no}`，值填 `{{ecpayCallback.response.body.merchant_trade_no}}`（回傳的是陣列，取第一筆的 id）；
2. `PATCH /orders/{id}`，`id` 填上一步取得的訂單 id，`status` 填 `paid`。

</Step>
<Step>

### 保持公開設定 [#保持公開設定]

自動建立的工作流已經是公開端點（不需要 token）與系統權限。請不要改成需要 token，綠界無法帶登入 token。

</Step>
</Steps>

<Important title="公開回呼要靠驗章把關">
  這個端點是公開的，所以只有 `/ecpay/callback` 驗章通過（`paid` 為 `true`）時才會更新訂單；驗章失敗的請求走 `else`，只回覆、不改資料。這個工作流使用系統權限、不檢查 `@oso`，所以**不要在裡面加入不需要的寫入步驟**。
</Important>

綠界在沒收到 `1|OK` 時會重送通知，更新訂單是冪等的（重複標為 `paid` 沒有副作用）。

## 步驟 6：前端 [#步驟-6前端]

前端可以用任何框架。最快的做法是請 AI 搭配 cga-mcp 做網站並部署（見[部署前端網站](/docs/deploy-frontend)）。核心的 API 呼叫如下：

```javascript
const API = "https://<你的 API 網域>";

// 1. 商品列表（不用登入）
const res = await fetch(`${API}/api/public/products?filter=is_active,eq,true`);
const { data: products } = await res.json();

// 2. 登入（需要 API Key）
const login = await fetch(`${API}/api/auth/login`, {
  method: "POST",
  headers: { "Content-Type": "application/json", "X-API-KEY": API_KEY },
  body: JSON.stringify({ account, password }),
});
const { data: { access_token } } = await login.json();

// 3. 結帳：執行工作流，取得付款連結並導向
const buy = await fetch(`${API}/api/workflow/${CHECKOUT_WORKFLOW_ID}/execute`, {
  method: "POST",
  headers: { "Content-Type": "application/json", Authorization: `Bearer ${access_token}` },
  body: JSON.stringify({ product_id: 1, quantity: 2 }),
});
const result = await buy.json();
window.location.href = API + result.payment_url; // payment_url 是相對連結
```

- `payment_url` 是 `/api/ecpay/pay?d=...` 這樣的相對連結，前端把買家導向它即可。
- 呼叫的網域必須在專案 API 的 CORS 允許來源中：`*.pages.dev` 預設已允許；自訂網域綁定時會自動加入（見[部署前端網站](/docs/deploy-frontend)）。

## 步驟 7：驗證 [#步驟-7驗證]

| 檢查 | 預期 |
| --- | --- |
| 庫存 5，買 2 | 庫存變 3，`orders` 多一筆 `pending` |
| 庫存 5，買 10 | 扣庫存失敗，工作流回 `409`（訊息為庫存不足），整段回滾：庫存仍是 5，**沒有**新訂單 |
| 用綠界測試卡付款 | 綠界通知回呼 → 訂單變 `paid` |
| 買家 A 查 `GET /api/orders` | 只看到自己的訂單 |
| 買家直接 `POST /api/orders` | 被拒絕（`user` 沒有 `create` 權限） |
| 買家直接 `PUT /api/products/1` | 被拒絕 |

庫存驗證可以在 Data Manage 看 `products` 與 `orders`。

## 步驟 8：上線 [#步驟-8上線]

1. 在開發環境完整測過。
2. 部署到正式環境：[正式環境部署計畫](/docs/schema-designer/save-and-checks)會先列出變更。
3. 把工作流「儲存至線上環境」，並請 AI 把網站部署到 prod。
4. 把 ECPay 的環境改為 `production` 並填入正式的特店資料。

## 延伸與限制 [#延伸與限制]

| 項目 | 說明 |
| --- | --- |
| 未付款的訂單 | 範例在結帳時就扣庫存，付款逾時的訂單需要處理：可以再建一個**有排程的工作流**，定時把逾時的 `pending` 訂單改為 `cancelled`，並用 `adjust` 把庫存補回去（見[排程](/docs/workflow)） |
| 多商品購物車 | `txBody` 不支援迴圈；可把多筆明細改用批次端點，或拆成多張訂單 |
| 電子發票 | 在 `checkout` 加上 `payment_invoice`（見[第三方整合](/docs/integrations)） |
| 搭配 Redis | 流量大時用 `--redis`，`adjust` 會先經過 Redis 閘門，見[非同步與效能](/docs/async-performance) |

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="結帳回 409，訊息提到庫存不足？">

這是預期行為：庫存不足時整段回滾。檢查 `products.stock` 與購買數量。

</Accordion>
<Accordion title="訂單一直是 pending？">

回呼沒有成功。確認 `return_url` 指向公開的回呼端點、端點已建置完成、ECPay 的環境（`stage`／`production`）與特店資料正確，並檢查回呼工作流是否回了 `1|OK`。

</Accordion>
<Accordion title="code 節點取不到商品價格？">

欄位名稱是 snake_case（例如 `price`、`is_active`）。先用「執行結果」面板確認實際的 key。

</Accordion>
<Accordion title="買家能看到別人的訂單？">

確認 `orders` 的 `user` 規則帶有 `user_id eq actor.id` 條件，且該使用者沒有同時被指派 `admin`。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [原子操作與防超賣](/docs/atomic)
- [工作流引擎](/docs/workflow)
- [第三方服務整合](/docs/integrations)
- [Showcase C：搶購活動](/docs/showcase/flash-sale)
