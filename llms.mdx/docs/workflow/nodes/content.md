# 節點參考

- URL: https://revetw.github.io/cga-docs/docs/workflow/nodes
- Summary: 工作流可用的 10 種節點：觸發、API、外部請求、條件、分支、迴圈、程式碼、交易與回應。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

工作流由不同類型的節點組成，每種節點負責一項工作，例如接收請求、呼叫 API、判斷條件或回傳結果。本頁依序說明各節點的用途與設定。

| 節點 | 用途 |
| --- | --- |
| `triggerNode` | 入口，注入請求的 `headers` 與 `body` |
| `apiNode` | 呼叫**專案自己的 API**（核心積木） |
| `httpRequestNode` | 呼叫外部 API |
| `conditionNode` | if / else 判斷 |
| `switchNode` | 多路分支 |
| `forEachNode` | 遍歷陣列 |
| `paginatedLoopNode` | 自動翻頁的迴圈 |
| `codeNode` | 以 JavaScript 加工資料 |
| `transactionNode` | 原子交易 |
| `responseNode` | 自訂回應 |

## triggerNode [#triggernode]

工作流的入口，每個工作流**必須且只能有一個**。呼叫端送來的資料會放進兩個位置：

| 路徑 | 內容 |
| --- | --- |
| `{{triggerNode.headers.X}}` | 請求標頭（名稱不分大小寫，例如 `X-API-KEY` 會被正確解析） |
| `{{triggerNode.body.x}}` | 請求主體 |
| `{{triggerNode.query.x}}` | 網址查詢參數（單一值為字串，多個值為陣列） |

標頭中的 CGA 平台登入 cookie 會被移除，不會傳進工作流。

## apiNode [#apinode]

呼叫專案自己的 API，例如 `GET /api/products`、`POST /api/orders`。`@validate` 驗證與 `@type=encode`、`@type=auto_set_user_id`、自動時間戳照常生效；是否檢查 `@oso` 取決於工作流的**權限模式**（呼叫者權限會檢查，系統權限不會），見[工作流的權限模型](/docs/workflow#工作流的權限模型)。

- 回應放在 `{{節點.response.body}}`。第三方服務端點的回應會被「去雙重包裝」，直接成為 `response.body`。
- 可以在[交易](/docs/workflow/data-and-transactions)的 `txBody` 內使用，與其他節點同屬一個資料庫交易。
- `PATCH` 這類欄位不固定的請求，主體以 **JSON 物件**輸入，也可以整段傳入 JSON。
- 路徑參數也可用資料表的唯一索引端點，例如 `GET /points/by_owner_id/{owner_id}`。
- `apiNode` 之後的節點，用 `{{節點ID.response.body…}}` 取得結果（節點 ID 是節點的 ID，例如 `apiNode_1`，不是畫布上顯示的名稱）；`codeNode` 的輸出則在 `{{節點ID.result…}}`。

## httpRequestNode [#httprequestnode]

呼叫外部 API。狀態碼放在 **`status`**（不是 `statusCode`）：`{{httpRequestNode-1.response.status}}`。

<Important title="SSRF 防護">
  伺服器端發出請求時，會阻擋連到非公開位址：loopback、私有網段、link-local（包含雲端 metadata `169.254.169.254`）、ULA、未指定位址與 CGNAT（`100.64.0.0/10`）。檢查在連線時（DNS 解析之後）進行，也涵蓋每一次重新導向，可防禦 DNS rebinding。正常的對外公網請求不受影響。
</Important>

## conditionNode [#conditionnode]

if / else 判斷，可組合多個條件，用 **AND** 或 **OR** 連接。支援 16 種運算子：

| 類型 | 運算子 |
| --- | --- |
| 比較 | `equals`、`not_equals`、`greater_than`、`greater_than_or_equals`、`less_than`、`less_than_or_equals` |
| 字串 | `contains`、`not_contains`、`starts_with`、`ends_with` |
| 存在 | `is_defined`、`is_undefined`、`is_null`、`is_not_null` |
| 布林 | `is_true`、`is_false` |

存在與布林類運算子不需要右側的值。數值會以數字比較，其餘以字串比較。

## switchNode [#switchnode]

多路分支：依輸入值與各個 `Case` 比對（**不分大小寫**），走到符合的分支；沒有符合時走 `default`。

## forEachNode [#foreachnode]

遍歷陣列，對每個元素執行「迴圈體」。

- 迴圈體內用 `{{loop.item}}` 或 `{{loop.item.欄位}}` 取得目前元素。
- 全部迭代成功後，沿 **`afterLoop`** 把手往下走，並把累積的結果陣列交給下游。

## paginatedLoopNode [#paginatedloopnode]

自動翻頁：反覆呼叫一個分頁 API 直到沒有資料，「邊取邊處理」。

- 迴圈體必須連到一個 **API 節點**。
- 同樣沿 `afterLoop` 把手往下走，輸出累積的結果陣列。

## codeNode [#codenode]

<Note title="執行時間上限">
  `codeNode` 最多執行 10 秒，超過會被中斷並視為失敗。
</Note>

用 JavaScript 做資料轉換、產生動態參數或複雜判斷，例如產生隨機驗證碼。

```javascript
// 讀取上游資料
const phone = input.triggerNode.body.phoneNumber;
const code = Math.floor(100000 + Math.random() * 900000);
console.log("generated", code);

// 必須 return 可序列化為 JSON 的物件，作為此節點的輸出
return { phone, code };
```

| 項目 | 說明 |
| --- | --- |
| 執行環境 | 後端使用 `goja` 引擎，執行純 ECMAScript（ES5／ES6） |
| 資料來源 | 全域的 `input` 物件，包含所有上游節點的結果，例如 `input.triggerNode.body.x`、`input.apiNode_1.response.body.data`；另有全域 `env`（這個工作流自己的 `environment` 設定） |
| 日誌 | `console.log()` 輸出到後端主控台，方便除錯 |
| 回傳值 | 必須 `return` 一個可序列化為 JSON 的物件 |

<Important title="不支援的語法">
  不能使用 `async`／`await`、`import`、`export`、`require()`，也沒有瀏覽器 API（`window`、`fetch`）與 Node.js API（`fs`）。
</Important>

<Tip title="AI 輔助">
  編輯器內可以用一句話描述需求，由 AI 產生 JavaScript。「試跑」在瀏覽器端立即執行並顯示回傳值與 `console.log` 輸出；實際執行時才在後端執行。
</Tip>

## transactionNode [#transactionnode]

讓一組步驟成為**單一資料庫交易**：全部成功才提交，任一步失敗就全部回滾。見[資料流與交易](/docs/workflow/data-and-transactions)。

## responseNode [#responsenode]

自訂 API 的回應。

| 設定 | 說明 |
| --- | --- |
| Status Code | 回應狀態碼，可用變數 |
| Headers | 自訂標頭 |
| Body | JSON，或**純文字** |

回應純文字很重要：例如綠界（ECPay）的背景通知，必須回覆原字串 `1|OK`。見[第三方服務整合](/docs/integrations)。

## 相關資源 [#相關資源]

- [工作流引擎](/docs/workflow)
- [資料流與交易](/docs/workflow/data-and-transactions)
