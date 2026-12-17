# 進階 API 能力

- URL: https://revetw.github.io/cga-docs/docs/advanced-api
- Summary: 向量相似度搜尋、全文檢索、用 SQL Builder 自訂 SQL 端點，以及資料變動時觸發的 Webhooks。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

除了標準的 CRUD 端點，CGA 還提供幾項進階能力，適用於 AI 應用、報表查詢與系統整合等情境。本頁依序介紹這些能力的設定方式與限制，可依需求直接跳到對應的段落閱讀：

| 能力 | 用途 |
| --- | --- |
| [向量相似度搜尋](#向量相似度搜尋) | 支援 AI 應用與檢索增強生成（RAG） |
| [全文檢索](#全文檢索) | 以 `q` 參數搜尋文字 |
| [自訂 SQL 端點](#自訂-sql-端點sql-builder) | 以 SQL 定義報表與複雜查詢，不需撰寫後端程式 |
| [Webhooks](#webhooks) | 資料變動時自動通知外部系統 |

## 向量相似度搜尋 [#向量相似度搜尋]

使用 pgvector，為含 `VECTOR` 欄位的資料表自動生成：

```text
POST /api/{table}/search/vector
```

### 設定 [#設定]

在**欄位**註解加上 `@vector_searchable`（沒寫時，只要有 `VECTOR` 欄位就自動啟用，預設使用第一個向量欄位與 `cosine_distance`）：

```sql
COMMENT ON COLUMN documents.embedding IS '嵌入向量 @vector_searchable="hnsw,cosine_distance"';
```

| 設定 | 選項 |
| --- | --- |
| 索引類型 | `hnsw`（預設）、`ivfflat` |
| 距離度量 | `cosine_distance`（預設）、`l2_distance`、`inner_product` |

- 每張資料表只支援一個向量搜尋欄位。
- 欄位型別要指定維度，例如 `VECTOR(1536)`；`vector` 超過 2000 維又建索引會被擋下（見[欄位型別](/docs/schema-designer/field-types)）。

### 請求 [#請求]

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `vector` | 數字陣列 | 必填，要查詢的向量，維度須與欄位一致 |
| `limit` | 整數 | 選填，回傳筆數，1–100 |

```bash
curl -X POST http://localhost:8080/api/documents/search/vector \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"vector": [0.12, -0.03, 0.88], "limit": 5}'
```

結果依相似度排序，仍受[權限](/docs/annotations/permissions)保護。

## 全文檢索 [#全文檢索]

資料表有名為 `search_vector` 的 `TSVECTOR` 欄位時，列表端點自動支援 `q`：

```text
GET /api/articles?q=search+term
```

建議為 `search_vector` 建立索引。其他列表參數見[列表查詢](/docs/generated-api/list-queries)。

## 自訂 SQL 端點（SQL Builder） [#自訂-sql-端點sql-builder]

不寫後端程式碼，用一段 SQL 定義一個 API 端點。適合報表與複雜查詢。新增或修改端點後，需要重新產生並部署 API 才會生效。

### 定義 [#定義]

每個端點的設定包含：

| 項目 | 說明 |
| --- | --- |
| `path` | 路徑，必須以 `/` 開頭；不可包含空白、引號、反引號、`\`、控制字元或 `..` |
| `method` | HTTP 方法，依 SQL 語句種類限制（見下表） |
| SQL | 使用 `:named` 命名參數，例如 `WHERE id = :id` |
| 請求與回應的 JSON Schema | 參數與回傳結構 |

| SQL 種類 | 允許的方法 |
| --- | --- |
| `SELECT` | `GET`、`POST` |
| `INSERT` | `POST` |
| `UPDATE` | `PUT` |
| `DELETE` | `DELETE` |

參數會自動綁定到請求主體（`POST`／`PUT`）或查詢字串（`GET`）。`page`、`pageSize` 一律是選填；文字型參數也接受 JSON 數字。

```bash
# SQL: SELECT id, account, provider FROM users WHERE id = :id AND account = :account
curl -X POST http://localhost:8080/api/users/twobind \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"id": 1, "account": "admin@admin.com"}'

# SQL: SELECT id, account FROM users ORDER BY id（分頁由系統自動套用，不要自己寫 OFFSET／LIMIT）
curl "http://localhost:8080/api/me?page=1&pageSize=10" \
  -H "Authorization: Bearer $TOKEN"
```

### 安全規則 [#安全規則]

儲存時就會用與產生器相同的規則檢查 SQL，不符合會直接回 `400` 並說明原因（`POST /projects/:id/sql-builders/validate` 可以只檢查、不存檔）；產生 API 時會再檢查一次，**任一不合格，該端點就不會產生**，部署結果（MCP 的 `deploy_status`）會回報沒有產生的端點與原因。

<Important title="只允許單一語句，禁止 DDL">
  SQL 必須是單一語句；禁止 DDL（`CREATE`、`DROP`、`ALTER` 等）、`SELECT ... INTO`，以及危險函式（如 `set_config`、`pg_terminate_backend`、`dblink*`）。`SELECT` 另外禁止會修改資料的 CTE 與 `FOR UPDATE`。
</Important>

**寫入型 SQL（`INSERT`／`UPDATE`／`DELETE`）有更嚴格的規則**，原則是「不改寫你的 SQL，只檢查有沒有照欄位標記規則寫」：

| 規則 | 說明 |
| --- | --- |
| 單一資料表 | 不支援 `WITH`、`UPDATE ... FROM`、`DELETE ... USING`、`INSERT ... SELECT`、多筆 `VALUES`、`ON CONFLICT` |
| `INSERT` | 必須列出欄位 |
| `UPDATE`／`DELETE` | 必須有 `WHERE`，且 `WHERE` 至少用一個 `:參數` |
| `auto_createdtime` | `INSERT` 要寫 `NOW()`；`UPDATE` 不可修改 |
| `auto_updatedtime` | 要寫 `NOW()` |
| `auto_set_user_id` | `INSERT` 要寫 `:current_user_id`；`UPDATE` 不可修改 |
| `encode` | 值只能是 `:參數`，不可用於 `WHERE` |
| `atomic` | `UPDATE` 只能 `col = col ± :n`，且 `WHERE` 要有 `col >= :n` 或 `col + :n >= 0` |
| `admin_only` | 寫入只允許 admin；例外：欄位有 [`@owner_can_set`](/docs/annotations/column-types#owner_can_set擁有者可改成特定值) 時，`UPDATE` 以固定字串值寫入清單裡的值、且 `WHERE` 含 `<擁有者欄位> = :current_user_id`，一般會員也能呼叫（只改得到自己的資料，仍需登入） |
| 需要驗證 | 使用 `:current_user_id`、寫入 `admin_only` 欄位，或 `UPDATE`／`DELETE`，端點都**必須要求 token**，儲存時也會檢查這條規則 |
| 預設需要登入 | 產生 SQL API 時預設要求 token；改成公開時，介面會提示公開與 `@oso` 的風險 |
| 限定角色 | 端點可設定「僅限 admin 角色呼叫」（`allowedRoles`，例如 `["admin"]`）；沒設定時，需要登入的端點登入即可呼叫 |

<Important title="@rule=hide 欄位只能寫入，不能讀取">
  有 `@rule=hide` 欄位的資料表，隱藏欄位的名稱只能出現在 `INSERT` 欄位清單與 `SET` 左邊；不可用 `*`／`t.*`（`count(*)` 除外），也不可整列引用資料表或別名。這是為了避免 `SELECT password_hash FROM users` 或 `RETURNING *` 洩漏密碼雜湊。
</Important>

### SQL Console 與試跑 [#sql-console-與試跑]

管理者可以在後台用 SQL Console 執行單一的 `SELECT`／`WITH`／`INSERT`／`UPDATE`／`DELETE`，不能執行 DDL。`admin` 角色可讀寫；專案角色是檢視者（viewer）時為唯讀交易，不能異動資料。SQL Console 與 SQL 預覽**不能讀寫隱藏或加密的欄位**（`@rule=hide`、`@type=encode`）：

- 在獨立交易中執行，逾時 30 秒、鎖等待逾時 5 秒；
- 每次執行都會寫入稽核日誌（含使用者 id 與 SQL）；
- 支援 `dry_run`：照常執行後回滾，不寫入資料，用來試跑寫入型 SQL。

<Note title="Console 不經過權限層">
  SQL Console 的資料修改**不經過** `@type=admin_only` 與 `@oso` 的表級權限（寫入後仍會清除 Redis 快取）。這是管理工具，不是給一般使用者的 API。SQL Builder 轉出的 API 則不沿用這些放寬規則。
</Note>

## Webhooks [#webhooks]

用 `@webhooks` 註解，在資料表的建立（`C`）、更新（`U`）、刪除（`D`）前後，通知外部網址：

```sql
COMMENT ON TABLE orders IS '訂單 @webhooks={
  "before": {"C": "https://example.com/hooks/order-before"},
  "after":  {"C": "https://example.com/hooks/order-created",
             "U": "https://example.com/hooks/order-updated",
             "D": "https://example.com/hooks/order-deleted"}
}';
```

| 階段 | 送出的內容 |
| --- | --- |
| `before` | 請求的 DTO |
| `after` | 請求的 DTO 與回應的資料模型 |

- Webhook 在 API **回應之前同步送出**（`after` 階段在資料庫交易提交成功之後才送）。原因是雲端的 Lambda 在回應後會被凍結，背景送不出去。所以對方回應太慢會稍微拖慢 API，但整體有上限。
- 重試：失敗時最多重試，一次投遞共嘗試 3 次，每次逾時 3 秒、整體上限 9 秒。最後仍失敗只會在日誌留下警告，**不會讓你的 API 請求失敗**。
- 簽章：在企業設定（API Key 分頁）產生 webhook 簽章密鑰後，每次送出會附上標頭 `X-CGA-Signature: t=<unix 秒>,v1=<hex>`，其中 `v1` 是用密鑰對 `"<t>.<請求內容>"` 做 HMAC-SHA256 的結果。接收端用同樣方式計算比對，並檢查 `t` 避免重送攻擊。
- 去重：每次投遞附上 `X-CGA-Delivery`，重試時值相同，可用來避免重複處理。
- 目標網址同樣受 SSRF 防護：不能指向內網、私有網段或雲端 metadata。

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="沒有生成向量搜尋端點？">

確認資料表有 `VECTOR` 欄位。沒有 `@vector_searchable` 時也會自動啟用，但需要重新部署。

</Accordion>
<Accordion title="自訂 SQL 端點沒有出現？">

可能是 SQL 或路徑未通過檢查，該端點會被略過。確認是單一語句、方法與語句種類相符、路徑格式正確，且寫入型 SQL 符合欄位標記規則。

</Accordion>
<Accordion title="Webhook 沒有收到？">

確認網址是公開可連線的位址（不是 `localhost` 或內網），以及 JSON 格式正確。對方回傳非 2xx 或逾時時，會重試（共 3 次）；仍失敗只會留下警告日誌。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [欄位型別](/docs/schema-designer/field-types)
- [特殊欄位 @type](/docs/annotations/column-types)
- [列表查詢](/docs/generated-api/list-queries)
- [第三方服務整合](/docs/integrations)
