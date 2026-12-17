# GraphQL 與 WebSocket

- URL: https://revetw.github.io/cga-docs/docs/generated-api/graphql-and-websocket
- Summary: 與 REST 共用權限的 GraphQL 與 WebSocket 介面：端點、操作與訊息動作。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

除了 REST，CGA 也能從同一份 schema 產生 GraphQL 與 WebSocket 介面，適合需要彈性查詢或即時更新的應用。三種協定共用同一套 [`@oso` 權限](/docs/annotations/permissions)，同一個角色在不同協定下的權限完全一致，不需要分別設定。

| 協定 | 啟用方式 | 適合 |
| --- | --- | --- |
| GraphQL | `scaffold gencode --graphql` | 前端彈性取用巢狀資料 |
| WebSocket | `scaffold gencode --ws` | 即時雙向資料流、訂閱廣播 |

## GraphQL [#graphql]

### 端點 [#端點]

| 路徑 | 說明 |
| --- | --- |
| `POST /api/query` | GraphQL 查詢與變更 |
| `GET /api/playground` | 互動式 Playground，支援文件與自動補全 |
| `GET /api/schema.graphqls` | SDL 原始檔，免下載即可閱讀 |

### 自動產生的操作 [#自動產生的操作]

每張有主鍵的資料表（以 `Posts` 為例）會產生：

| 類型 | 操作 |
| --- | --- |
| Query | `getPosts(id: ID!)`、`listPostss(filter, sort, page, pageSize)` |
| Mutation | `createPosts(input)`、`updatePosts(id, input)`、`deletePosts(id)`、`batchCreatePosts(input: [...])` |

操作名稱由資料表的結構名稱（Go 結構名）組成，確切名稱請看 Playground 或 `schema.graphqls`。複合主鍵的資料表，`id` 會換成各個主鍵欄位。

### 欄位與輸入規則 [#欄位與輸入規則]

- 輸出型別會包含資料表的欄位，並依 `@alias` 改名；`@rule=hide` 的欄位不會出現。
- 外鍵會成為巢狀關聯欄位（欄位名稱是被參照資料表的名稱），可在查詢中直接取回，例如文章帶出作者。
- 建立與更新的 Input 會排除自動欄位（時間戳、`@type=auto_set_user_id`、自動遞增的 id）。
- 非主鍵且有 `DEFAULT` 的欄位，在建立 Input 中是選填。
- `listXxx` 的 `filter`、`sort` 沿用 REST 的[格式](/docs/generated-api/list-queries)。

### 範例 [#範例]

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

### 巢狀查詢的效能與安全 [#巢狀查詢的效能與安全]

- 巢狀關聯以 Dataloader 批次載入，多層查詢也維持固定的查詢次數。
- 每個巢狀子物件都會執行 Oso 權限檢查；無權讀取的子物件回 `null`，不會越權。

## WebSocket [#websocket]

### 連線 [#連線]

本機模擬閘道在 `ws://localhost:8080/ws`。雲端部署時會另外編譯一個 `ws_main` 執行檔，對接 API Gateway WebSocket API 的 `$connect`、`$disconnect`、`$default` 事件。所有方案都提供 WebSocket。

<Important title="握手階段驗證">
  本機連線升級時，帶了 **API Key** 就只驗證 API Key，沒帶 API Key 才驗證 **JWT**，無效回 `401`；兩者都沒帶時以**匿名**身分連線（訂閱與廣播需要已登入）。雲端共用閘道的 `$connect` 只記錄專案與 token，**每則訊息**再以該專案的 JWT 金鑰驗證。驗證通過後，使用者身分（含角色）會帶入之後的每個動作，因此 `@type=auto_set_user_id` 與 `@oso` 規則在 WebSocket 同樣有效。
</Important>

### 呼叫 REST 端點（RPC 橋接） [#呼叫-rest-端點rpc-橋接]

WebSocket **沒有** `{table}/create` 這類資料表專屬的動作。要讀寫資料，把 `action` 寫成 `"<HTTP 方法> /api/<路徑>"`，就能呼叫任何 REST 端點：

```json
{ "action": "POST /api/products", "request_id": "r1", "payload": { "name": "杯子", "price": 120 } }
{ "action": "POST /api/products/1/stock/adjust", "request_id": "r2", "payload": { "delta": -1 } }
```

- 路徑一定要以 `/api/` 開頭；其他格式的動作回 `501`。
- 權限與驗證和直接呼叫 REST 完全相同（`@validate`、`@oso`、角色）。

### Pub/Sub 動作 [#pubsub-動作]

訂閱的訊息格式：`{ "action": "topic/subscribe", "request_id": "s1", "payload": { "topic": "lobby" } }`。

| 動作 | 說明 |
| --- | --- |
| `topic/subscribe` | 訂閱主題 |
| `topic/unsubscribe` | 取消訂閱 |
| `topic/broadcast` | 對主題廣播 |

- 主題名稱可由前端在執行期自訂。
- 訂閱、取消、廣播都需要有效的 access token，否則回 `401`。
- 主題**以專案隔離**：不同專案的同名主題互不相通。

### 資料變動自動推送（`db:<資料表>`） [#資料變動自動推送db資料表]

訂閱主題 `db:<資料表名>`（例如 `db:orders`），該資料表有資料被 REST 寫入成功時，就會收到通知：

```json
{
  "action": "record/changed",
  "data": { "project_id": "...", "table": "orders", "op": "update", "id": 12 }
}
```

| 項目 | 說明 |
| --- | --- |
| `op` | `create`、`update` 或 `delete` |
| 內容 | **只推表名、動作與 id，不推資料內容**；前端收到後用自己的身分重新查詢，`@oso` 權限照常生效 |
| 會推送 | REST 寫入成功（2xx），含批次寫入、`/adjust`、以及經 WebSocket 橋接的寫入；批次寫入的通知沒有 `id` |
| 不會推送 | 讀取、失敗的請求、GraphQL mutation，以及 `users` 資料表 |

<Note title="伺服器端主動推播">
  服務程式碼裡的 `ws.SendToUser`、`ws.BroadcastToTopic` 目前沒有被產生的程式碼使用，也不建議在自己的程式碼中依賴；需要即時更新請用上面的 `db:<資料表>`。
</Note>

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="WebSocket 連線一直失敗？">

確認握手時帶了有效的 JWT 或 API Key。若 token 取自 JavaScript 變數，要避免傳出字串 `"undefined"` 或 `"null"`；伺服器會把這兩個值視為空值，結果是以匿名身分連線（不是被拒絕），之後訂閱與廣播會因為尚未登入而失敗。

</Accordion>
<Accordion title="GraphQL 查到的巢狀物件是 null？">

可能是該角色沒有讀取關聯資料表的權限，或外鍵值本身為空。檢查被參照資料表的 `@oso`。

</Accordion>
<Accordion title="GraphQL 端點不存在？">

需要在產生程式碼時加上 `--graphql`；WebSocket 需要 `--ws`。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [自動生成的 API](/docs/generated-api)
- [列表查詢](/docs/generated-api/list-queries)
- [權限](/docs/annotations/permissions)
- [運作原理](/docs/architecture)
