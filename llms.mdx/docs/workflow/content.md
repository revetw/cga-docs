# 工作流引擎

- URL: https://revetw.github.io/cga-docs/docs/workflow
- Summary: 以視覺化方式串接 API 成業務流程：觸發方式、端點與排程、驗證規則，以及能與不能做的事。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

當一項業務需要連續執行多個步驟，例如先檢查庫存、再扣庫存、最後建立訂單，單靠資料表自動產生的 CRUD 端點就不夠用。工作流引擎讓你把 API 呼叫、條件判斷、迴圈與程式碼組合成一個流程，並以單一端點觸發。它的定位類似內建在後端的 n8n。本章說明工作流的結構、觸發方式、權限模型與常見的設計注意事項。

| 特色 | 說明 |
| --- | --- |
| 以畫布設計 | 在畫布上放置節點、連線並設定變數，不需要撰寫程式碼 |
| 修改後即時生效 | 流程定義存放在雲端、執行時才讀取，修改後不需要重新部署 |
| 沿用專案的資料規則 | `@validate` 驗證、`@type=encode`、`@type=auto_set_user_id` 等註解照常生效；`@oso` 是否檢查取決於權限模式（呼叫者權限會檢查、系統權限不會），見下方「工作流的權限模型」 |
| 可原子交易 | `transactionNode` 讓一組步驟全部成功才提交 |

<Note title="延伸閱讀">
  - [節點參考](/docs/workflow/nodes)：每種節點的用途與設定方式。
  - [資料流與交易](/docs/workflow/data-and-transactions)：變數語法與 `transactionNode` 的使用。
</Note>

## 運作方式 [#運作方式]

工作流本質上是一份有向圖的 JSON，內容包含節點（`nodes`）、連線（`edges`）與各節點的設定（`nodeConfigs`）。

- 定義存放在雲端，開發環境與正式環境各自保存一份。
- 每次執行時，服務會依 `workflow_id` 即時讀取定義，並依連線順序執行。所以新增或修改工作流不需要重新部署後端；唯一的例外是自訂端點，詳見下方「自訂端點」。

<Mermaid
  chart={`flowchart LR
  T([HTTP 觸發]) --> G[依有向圖走節點]
  G --> N1[apiNode / 條件 / 迴圈 / code]
  N1 --> TX[[transactionNode<br/>原子交易]]
  TX --> RESP([responseNode<br/>自訂回應])`}
/>

## 觸發方式 [#觸發方式]

### 預設端點 [#預設端點]

```text
POST /api/workflow/{workflow_id}/execute
```

- 需要有效的 JWT（`Authorization: Bearer <token>`）。
- 請求的 `headers` 與 `body` 會注入 `triggerNode`，供後續節點用 `{{triggerNode.body.x}}` 取用。
- 即使沒有 body，也用 `POST`，可以送 `{}`。

```bash
curl -X POST http://localhost:8080/api/workflow/user-posts-flow/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### 自訂端點 [#自訂端點]

建立工作流時可以指定自己的 HTTP 方法與路徑：

| 設定 | 說明 |
| --- | --- |
| 方法 | `GET`、`POST`、`PUT`、`PATCH` 或 `DELETE` |
| 路徑 | 固定以 `/workflow/` 為前綴，可按「檢查」確認路徑沒被佔用 |
| 需要 token | 勾選後需要 JWT；不勾選則為**公開端點**，免登入即可呼叫 |

<Important title="自訂端點需要重新建置">
  自訂端點是在產生程式碼時註冊路由的，所以建立這種工作流後，系統會觸發一次 API 重新建置。只用預設的 `/api/workflow/{id}/execute` 的工作流不需要。
</Important>

<Important title="公開端點的風險">
  關閉「需要 token」的工作流，任何人都能呼叫。如果這個工作流沒有設定端點與排程，系統**要求必須開啟 token 驗證**。金流回呼這類必須公開的端點，請在流程內自行驗證來源。
</Important>

### 排程 [#排程]

建立工作流時可設定 Cron 排程（每分鐘、每小時、每天，或自訂 Cron 表達式）：

- 排程由雲端排程服務執行，到點時呼叫該工作流的端點（預設端點或你的自訂端點）。
- 排程呼叫會帶專案的 API Key 與一個管理者身分、**綁定這個工作流**的 token，所以工作流內部以 admin 權限執行，且這個 token 不能拿去執行其他工作流。
- 刪除工作流時，對應的排程會一併移除。

## 執行結果與錯誤 [#執行結果與錯誤]

| 情況 | 回應 |
| --- | --- |
| 有 `responseNode` | 依它設定的狀態碼與主體原樣回傳（JSON，或純文字） |
| 沒有 `responseNode` | 回傳標準格式 `{code, message, data}`，`data` 為完整的執行內容 |
| 任一節點執行失敗 | 一般回 **`500`**，`message` 為錯誤內容；若在 `transactionNode` 內，整段已回滾。例外：呼叫者權限被拒、或呼叫第三方連接器回可修正的 `4xx` 時，回同樣的狀態碼；系統權限查無資料回 `404` |
| 資料庫約束錯誤 | 外鍵找不到的紀錄回 `422`；唯一值衝突與 `adjust` 庫存不足回 `409`（與直接呼叫 API 相同）；其餘仍是 `500`，訊息中說明原因 |

<Note title="與直接呼叫 API 的差別">
  直接呼叫 `adjust` 端點，庫存不足回 `409`；在工作流裡呼叫它，現在也是 `409`（較早版本的腳手架會變成工作流整體的 `500`，專案頁首出現「立即更新」提示時請更新）。前端可以用狀態碼 `409` 判斷「庫存不足或重複」，再讀回應的 `message` 看原因；也可以在流程內用 `conditionNode` 先檢查並以 `responseNode` 回傳自訂的狀態碼。
</Note>

工作流端點也接受 `application/x-www-form-urlencoded` 與 `multipart/form-data`（綠界的背景通知就是 form），欄位會放進 `{{triggerNode.body.x}}`。

執行失敗的工作流會被記錄，可以在 Dashboard 的「工作流程失敗」分頁查看（只記錄失敗，見[監控與紀錄](/docs/project-management/monitoring)）。

## 工作流的權限模型 [#工作流的權限模型]

每個工作流有一個權限模式，決定 `apiNode` 以誰的身分呼叫專案 API。只有專案的 owner 與 admin 能在後台切換；新建立的工作流預設是「呼叫者權限」。

| 模式 | `apiNode` 的身分 | 資料表權限 |
| --- | --- | --- |
| **呼叫者權限**（`caller`，新工作流預設） | 呼叫這個工作流的人，經由與直接呼叫該 API 相同的路由執行 | 套用與直接呼叫相同的 `@oso`、`@type=admin_only`、資料列過濾與公開方法規則；被拒時，工作流回同樣的 `4xx` |
| **系統權限**（`system`；沒有設定模式的舊工作流程也是） | 伺服器本身，直接呼叫服務層 | **不檢查** `@oso`，也不會自動加上 owner-scoped 的 `WHERE`，`admin_only` 剝除同樣不會發生 |

<Important title="系統權限是有特權的伺服器端程序">
  系統權限的工作流可以做它裡面的所有事，**誰能呼叫這個工作流，就能做同樣的事**。它適合「使用者不能直接改、但可以經由流程改」的情境，例如扣點：使用者不能直接修改點數，但可以呼叫一個先檢查餘額再扣點的工作流。需要這種特權時才選系統權限，並在流程內自己做必要的檢查。
</Important>

| 兩種模式都仍然生效 |
| --- |
| 呼叫工作流端點本身的認證（預設端點需要 JWT；自訂端點取決於「需要 token」） |
| `@validate` 等 DTO 驗證 |
| `@type=encode`（加密）、`@type=auto_set_user_id`（從 JWT 帶入呼叫者 id）、自動時間戳 |
| 資料庫的約束（外鍵、唯一值、`NOT NULL`） |

設計工作流時：

- 把工作流端點設為需要 token，除非它真的要公開（例如金流或 LINE／Telegram 的 webhook）。
- 預設用「呼叫者權限」；只有真的需要特權時才改成系統權限。
- 系統權限下，需要「只有某角色能做」或「只能動自己的資料」時，要在流程內自己檢查（用 `conditionNode` 比對輸入與資料），不要假設 `@oso` 會擋。
- 公開的工作流不要接會修改敏感資料的步驟，或在最前面先驗證來源。

## Webhook 來源驗證 [#webhook-來源驗證]

接收 LINE 或 Telegram 的 webhook 時，可以在 `triggerNode` 設定來源驗證，驗證通過才會執行後續節點：

| 來源 | 檢查 |
| --- | --- |
| LINE | `X-Line-Signature`（對原始請求內容做 HMAC-SHA256） |
| Telegram | `X-Telegram-Bot-Api-Secret-Token` |
| Stripe | `Stripe-Signature`（HMAC-SHA256，並檢查時間在 5 分鐘內） |
| SendGrid | Event Webhook 的簽章（`X-Twilio-Email-Event-Webhook-Signature` 與時間戳） |
| Twilio | `X-Twilio-Signature`（以 Auth Token 對完整網址與表單參數簽章） |

- 驗證用的密鑰存在該環境的連接器設定（LINE／Telegram／Stripe／SendGrid 的 `webhook_secret`；Twilio 則用它的 Auth Token），開發與線上環境各自設定，不寫進工作流。
- 驗證失敗、不認得的來源或找不到密鑰，一律回 `401`（只回固定訊息）。
- 在市集設定 ECPay 付款通知時，會自動建立可直接使用的工作流（驗章並回覆綠界 `1|OK`），見[第三方服務整合](/docs/integrations)。

## 限定可以呼叫的角色 [#限定可以呼叫的角色]

每個工作流可以限定哪些角色能呼叫（`allowed_roles`）：

- 沒有勾選任何角色＝所有登入的會員都能呼叫；只勾「只限 admin」就只有 `admin` 能呼叫。`admin` 一律可以呼叫。
- 沒有被勾選的角色呼叫時，回 `403`。改了**立即生效**，不需要重新部署。
- 排程（綁定這個工作流的排程 token）不受限制；在畫布「試跑」時，以執行身分檢查。
- 公開端點（不需登入）本來就是任何人都能呼叫；系統權限的工作流建議只開放給需要的角色。

在後台的工作流列表按「限定角色」設定。

## 取得呼叫者身分 [#取得呼叫者身分]

呼叫者的身分可以在流程裡用 `{{triggerNode.user.id}}` 與 `{{triggerNode.user.roles}}` 取得。這個值取自已驗證的 token，**不能從請求內容偽造**，所以在系統權限的工作流裡要判斷「是不是本人」時，請用它，不要用請求內容傳來的使用者 id。

## 修改設定、複製到線上與版本檢查 [#修改設定複製到線上與版本檢查]

- 工作流建立後，可以修改**名稱（說明）、自訂端點、排程、是否公開**（後台與 MCP 的規則相同）。
- 「複製到正式環境」（檢視者不能做）會把流程內容、說明、**自訂端點、排程、是否需要登入與權限模式**一起複製過去，執行前會先列出會複製的內容讓你確認。如果你在開發環境移除了端點或排程，再複製一次，正式環境的端點與排程也會一併移除。自訂端點有變動時會重新建置正式環境的 API。正式環境缺少連接器設定時，複製前會先提醒你。
- 更新工作流時會做版本檢查：如果你編輯的版本不是伺服器上最新的（別處已經改過），會被擋下，避免覆蓋別人的修改；請重新載入後再改。
- 排程使用的 token 只能執行**它綁定的那一個**工作流程。
- 在畫布上可以試跑（除錯執行）草稿，不必先存檔，並可模擬觸發的 headers／body／query；但**寫入是真實的**。

## 驗證規則 [#驗證規則]

存檔或部署前，編輯器會檢查工作流是否合理：

| 規則 | 說明 |
| --- | --- |
| 單一觸發器 | 必須且只能有一個 `triggerNode` |
| 無循環依賴 | 不能有環，避免無限迴圈 |
| 所有節點可達 | 所有節點都必須能從觸發器走到 |
| 回應節點可達 | 若有 `responseNode`，至少要有一條路徑能到達它 |
| 迴圈體要連接 | `forEachNode`、`paginatedLoopNode` 的迴圈體必須連到後續節點；分頁迴圈的迴圈體必須連到 API 節點 |
| API 節點已設定 | 每個 `apiNode` 都要設定好 |

## 能力邊界 [#能力邊界]

<Important title="先看清楚能與不能">
  - 觸發：以 HTTP 為主，另可用 Cron 排程。目前沒有「資料表異動時觸發」之類的事件觸發。
  - 節點：只有[節點參考](/docs/workflow/nodes)列出的類型；目前沒有專門的重試或錯誤處理節點。
  - 非同步寫入、佇列、快取屬於平台層，見[非同步與效能](/docs/async-performance)。
</Important>

## 方案限制 [#方案限制]

每個專案可建立的工作流數量依方案而定（以產品「方案」頁為準）：

| 方案 | 工作流上限 |
| --- | --- |
| Free | 2 |
| Hobby | 2 |
| Pro | 10 |
| Business | 不限 |

## 程序 [#程序]

<Steps>
<Step>

### 建立工作流 [#建立工作流]

在側邊欄選「Workflow」，新增並填寫描述；視需要設定自訂端點與排程。

</Step>
<Step>

### 拖曳節點 [#拖曳節點]

從左側把節點拖到畫布，第一個一定是 `triggerNode`。

</Step>
<Step>

### 連線 [#連線]

把節點的輸出把手連到下一個節點；`transactionNode` 有 `txBody` 與 `afterTx` 兩個把手。

</Step>
<Step>

### 設定變數 [#設定變數]

在節點設定中引用上游資料，見[資料流與交易](/docs/workflow/data-and-transactions)。

</Step>
<Step>

### 測試與儲存 [#測試與儲存]

試跑確認結果後儲存。預設端點立即可用。

</Step>
</Steps>

一個典型的工作流由這些節點與把手（handle）組成：

<Mermaid
  chart={`flowchart LR
  T([triggerNode]) --> C{conditionNode}
  C -->|if| A[apiNode]
  C -->|else| X[responseNode<br/>回傳錯誤]
  A --> L[forEachNode]
  L -->|loopBody| B[apiNode]
  L -->|afterLoop| R([responseNode])`}
/>

- 條件節點有 `if`／`else` 兩個輸出把手；迴圈節點有 `loopBody`（迴圈體）與 `afterLoop`（全部迭代後）；交易節點有 `txBody` 與 `afterTx`。
- 節點的輸出把手統一叫 `output`。

## 範例：結帳流程 [#範例結帳流程]

```text
trigger → transactionNode
   ├─ txBody  : 取庫存 → 檢查 → 扣庫存(adjust) → 建立訂單
   └─ afterTx : responseNode（回成功）
中途任一步失敗 → 整段 rollback（不會只扣庫存卻沒訂單）
```

完整做法見[Showcase：小型電商](/docs/showcase/ecommerce)。

## 相關資源 [#相關資源]

- [節點參考](/docs/workflow/nodes)
- [資料流與交易](/docs/workflow/data-and-transactions)
- [原子操作](/docs/atomic)
- [第三方服務整合](/docs/integrations)
