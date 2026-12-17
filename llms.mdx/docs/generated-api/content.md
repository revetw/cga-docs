# 自動生成的 API

- URL: https://revetw.github.io/cga-docs/docs/generated-api
- Summary: 一份 schema 產生 REST、GraphQL、WebSocket 與 Swagger；說明端點、回應格式、認證與公開／私有路徑。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

本頁說明部署後專案 API 的整體樣貌，包括端點路徑、請求與回應的格式、狀態碼，以及 Swagger 文件。建議在設計好資料表與註解之後閱讀，作為串接前端或其他系統時的參考。

每一張有主鍵的資料表，CGA 都會產生下列介面：

- REST 的 CRUD 端點與批次端點；
- 對應的 GraphQL 介面（產生時開啟 `--graphql`）與 WebSocket 介面（開啟 `--ws`）；
- 附有完整說明的 Swagger 文件。

三種協定共用同一套權限規則（見[權限](/docs/annotations/permissions)），因此不需要為不同協定分別設定。

<Note title="資料表必須有主鍵">
  沒有主鍵的資料表不會產生 API。單一主鍵與複合主鍵會使用不同的範本，端點的形式也略有不同，詳見下方說明。
</Note>

## 運作方式 [#運作方式]

產生的專案是 Go（Gin）服務，所有 REST 端點掛在 `/api` 底下：

| 路徑 | 內容 |
| --- | --- |
| `/api/{table}` | 私有端點，需要 `Authorization: Bearer <access token>` |
| `/api/public/{table}` | 公開端點，不需 token（資料表沒有 `@oso`，或動作列在 `@public_methods`） |
| `/api/auth/*` | 註冊、登入、換發 token、2FA 等，見[認證](/docs/auth) |
| `/swagger/index.html` | Swagger UI |
| `/api/query` | GraphQL 端點（`--graphql`） |
| `/api/playground` | GraphQL Playground（`--graphql`） |
| `/api/schema.graphqls` | GraphQL SDL 原始檔（`--graphql`） |
| `/ws` | 本機 WebSocket 模擬閘道（`--ws`） |

## 端點一覽（單一主鍵） [#端點一覽單一主鍵]

以資料表 `posts` 為例：

| 方法 | 路徑 | 說明 |
| --- | --- | --- |
| `POST` | `/api/posts` | 建立一筆，回 `201` |
| `GET` | `/api/posts` | 列表，支援分頁、排序、過濾，見[列表查詢](/docs/generated-api/list-queries) |
| `GET` | `/api/posts/{id}` | 取得單筆 |
| `PUT` | `/api/posts/{id}` | 更新 |
| `PATCH` | `/api/posts/{id}` | 部分更新 |
| `DELETE` | `/api/posts/{id}` | 刪除 |
| `POST` | `/api/posts/batch` | 批次建立 |
| `PUT` | `/api/posts/batch` | 批次更新 |
| `DELETE` | `/api/posts/batch` | 批次刪除 |
| `GET` | `/api/posts/by_{欄位}/{值}` | 依**單一欄位的唯一索引**查詢，回傳陣列；找不到時回 `200` 與 `[]` |
| `POST` | `/api/posts/{id}/{欄位}/adjust` | 原子增減（欄位標了 `@type=atomic` 時），見[原子操作](/docs/atomic) |
| `POST` | `/api/posts/search/vector` | 向量相似度搜尋（有 `vector` 欄位時） |

`uuid` 主鍵的路徑參數是 `{uuid}`。`users` 資料表另外有 `GET /api/users/me`（目前登入者）與 `GET /api/users/{id}/roles`。

### 複合主鍵 [#複合主鍵]

複合主鍵的資料表沒有 `/{id}` 路徑：

- 單筆的 `GET`／`PUT`／`DELETE` 路徑是 `/api/{table}`，**主鍵欄位以參數傳入**。
- 列表是 `GET /api/{table}/list`。
- 批次更新、批次刪除以主鍵組合識別。
- 建立時，主鍵欄位由客戶端傳入。

### 批次操作 [#批次操作]

| 操作 | 請求主體 |
| --- | --- |
| 批次建立 | 多筆資料 |
| 批次更新 | `{"items": [ { "id": 1, ... }, ... ]}` |
| 批次刪除 | `{"ids": [1, 2, 3]}` |

批次操作以**單條 SQL** 完成：批次建立組成多行 `INSERT`，批次更新用 `UPDATE ... FROM (VALUES ...)`，批次刪除用 `DELETE ... WHERE IN (...)`。比逐筆處理快得多，也不會有逐筆迴圈的往返成本。

<Tip>
  一次要寫入許多資料（匯入、同步）時用批次端點，不要在迴圈中呼叫單筆端點。
</Tip>

## 建立與更新的欄位規則 [#建立與更新的欄位規則]

請求的欄位由資料表結構與註解自動決定：

| 欄位 | 在建立請求中 |
| --- | --- |
| 單一主鍵（自動遞增） | 不出現 |
| `created_at`、`updated_at`、`@type=auto_createdtime/auto_updatedtime` | 不出現，由伺服器填入 |
| `@type=auto_set_user_id` | 由 JWT 填入登入者的 id（一般使用者帶了值也會被改掉）；admin 可以明確指定，例如替會員建立資料 |
| `@type=admin_only` | 非 admin 傳入的值被靜默剝除；admin 才能寫入 |
| 非主鍵且有 `DEFAULT` | **選填**；沒傳就用資料庫預設值 |
| 允許 `NULL` | 選填 |
| 其餘 `NOT NULL` | 必填 |
| `@rule=hide` | 回應中不出現 |

## 回應格式 [#回應格式]

所有回應使用統一的外層結構。

單筆或操作結果：

```json
{
  "code": 200,
  "message": "OK",
  "data": { "id": 1, "title": "Hello" }
}
```

建立成功回 `201`，`message` 為 `"Created"`。

列表（含分頁與選用的聚合 `meta`）：

```json
{
  "code": 200,
  "message": "OK",
  "data": [ { "id": 1, "title": "Hello" } ],
  "pagination": { "total": 42, "page": 1, "pageSize": 10 },
  "meta": { "total": 120, "...": "使用 meta 參數時另有你要的聚合結果" }
}
```

錯誤：

```json
{ "code": 400, "message": "具體的錯誤訊息" }
```

### 狀態碼 [#狀態碼]

| 狀態碼 | 常見情境 |
| --- | --- |
| `200` / `201` / `204` | 成功 / 建立成功 / 成功且沒有回應主體（刪除與批次更新、批次刪除） |
| `400` | 請求格式錯誤、欄位驗證失敗，或違反資料庫約束（缺少必填欄位、值超出範圍、格式錯誤、`CHECK` 不成立） |
| `401` | 缺少或無效的 token / API Key |
| `403` | 已認證，但權限規則不允許 |
| `404` | 找不到資料 |
| `409` | 衝突，例如帳號已存在；原子 `adjust` 庫存不足；刪除仍被其他資料參照的紀錄 |
| `422` | 外鍵不存在：參照的紀錄找不到 |
| `429` | 超過方案的 API 速率上限 |
| `500` | 伺服器錯誤 |

### 資料庫約束錯誤 [#資料庫約束錯誤]

資料庫的約束錯誤是客戶端的資料問題，API 會轉成清楚的 4xx 訊息，而不是 `500`：

| 情境 | 狀態碼 | 訊息 |
| --- | --- | --- |
| 外鍵指向不存在的紀錄 | `422` | `invalid reference: ... must refer to an existing record in ...` |
| 刪除仍被參照的紀錄 | `409` | `this record is still referenced by ...; delete or update those records first` |
| `NOT NULL` 欄位缺值 | `400` | `missing required field: ...` |
| 值太長、超出範圍、格式錯誤 | `400` | `invalid value: ...` |

訊息不會包含資料值，避免被用來探測其他資料是否存在。

<Note title="第三方服務端點">
  直接呼叫第三方服務端點時，會**透傳**原始的回應內容，不套用上面的外層結構（在工作流中呼叫時外層會被拆掉，見[第三方整合](/docs/integrations)）。自訂 SQL 端點則一樣使用上面的標準外層（`code`、`message`、`data`，列表另有 `pagination`）。
</Note>

## Swagger [#swagger]

- Swagger UI 在 `/swagger/index.html`。每個端點都有完整的參數、請求主體、回應範例與可用的欄位清單。
- 列表端點的說明會列出**可用的 `filter` 與 `sort` 欄位**、可展開的關聯，以及預設過濾條件。
- 公開端點在 `/api/public/*`，私有端點會顯示鎖頭，需要 Bearer token。
- 每個端點都有穩定的 operation ID。

<Tip title="AI 與前端對接">
  Swagger 是專案 API 的權威說明。AI 助理與前端程式可以直接讀取 live Swagger 的 `doc.json`，或用 [MCP 工具](/docs/ai-reference)查詢端點的請求與回應結構。
</Tip>

## 使用方法 [#使用方法]

<Steps>
<Step>

### 產生並啟動 [#產生並啟動]

在專案中產生 API 並啟動（雲端部署或本機 `scaffold run`，預設監聽 `8080`）。

</Step>
<Step>

### 開啟 Swagger [#開啟-swagger]

瀏覽 `/swagger/index.html`，檢視端點。

</Step>
<Step>

### 取得 token [#取得-token]

呼叫 `POST /api/auth/login`，取得 `access_token`（見[認證](/docs/auth)）。

</Step>
<Step>

### 呼叫端點 [#呼叫端點]

帶上 `Authorization: Bearer <access_token>` 呼叫私有端點。

</Step>
</Steps>

```bash
# 建立文章
curl -X POST http://localhost:8080/api/posts \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "Hello", "content": "World"}'

# 列出文章，帶出作者
curl "http://localhost:8080/api/posts?expand=users&sort=id_desc" \
  -H "Authorization: Bearer $TOKEN"
```

## 其他自動產生的功能 [#其他自動產生的功能]

| 功能 | 說明 | 詳見 |
| --- | --- | --- |
| 第三方服務端點 | Line、Telegram、Stripe、ECPay、Twilio 等 | [第三方服務整合](/docs/integrations) |
| 自訂 SQL 端點 | 用雲端設定定義 SQL 查詢端點，免改程式碼 | [進階 API 能力](/docs/advanced-api) |
| 工作流端點 | `POST /api/workflow/{id}/execute` | [工作流引擎](/docs/workflow) |
| 短時快取 | 列表 API 以完整 URL 為鍵快取 15 秒（寫入後立即失效） | [非同步與效能](/docs/async-performance) |

## 相關資源 [#相關資源]

- [列表查詢](/docs/generated-api/list-queries)
- [GraphQL 與 WebSocket](/docs/generated-api/graphql-and-websocket)
- [權限](/docs/annotations/permissions)
- [認證、角色與 2FA](/docs/auth)
