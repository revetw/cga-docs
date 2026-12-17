# 列表查詢

- URL: https://revetw.github.io/cga-docs/docs/generated-api/list-queries
- Summary: 列表 API 的分頁、排序、過濾、全文檢索、聚合、分組與關聯展開參數速查。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

列表端點適用於資料表格、搜尋與報表等情境。本頁整理分頁、排序、過濾、全文檢索、聚合、分組與關聯展開的參數與用法，可作為前端查詢資料時的速查表。每個資料表的列表端點（`GET /api/{table}`）都支援同一組查詢參數：

| 參數 | 說明 | 範例 |
| --- | --- | --- |
| `page` | 頁碼，預設 `1` | `page=2` |
| `pageSize` | 每頁筆數，預設 `10`，上限 `100` | `pageSize=50` |
| `sort` | 排序，逗號分隔，欄位後加 `_asc` 或 `_desc` | `sort=price_desc,id_asc` |
| `filter` | 過濾，格式 `欄位,運算子,值`，可重複 | `filter=status,eq,active` |
| `q` | 全文檢索（需要 `search_vector` 欄位） | `q=laptop` |
| `meta` | 聚合，`函式(欄位)` | `meta=count(id),sum(price)` |
| `groupBy` | 分組，逗號分隔欄位 | `groupBy=status` |
| `expand` | 展開關聯物件 | `expand=users` |

列表回應包含 `pagination`（`total`、`page`、`pageSize`）與 `meta`（一律有，至少含 `total`；使用 `meta` 參數時會再加上你要的聚合結果）。只用 `groupBy` 時沒有 `meta`。見[回應格式](/docs/generated-api)。

<Note title="可用欄位以 Swagger 為準">
  每個列表端點的 Swagger 說明都會列出該資料表可用於 `filter` 與 `sort` 的欄位。被 `@rule=hide` 隱藏的欄位不可用。
</Note>

## 分頁 [#分頁]

```text
GET /api/posts?page=2&pageSize=20
```

`page` 小於 1 時視為 1；`pageSize` 小於 1 時用預設 10，超過 100 時改為 100。

## 排序 [#排序]

在欄位名後加 `_asc`（升冪）或 `_desc`（降冪），多個欄位以逗號分隔，依序優先：

```text
GET /api/products?sort=price_desc,name_asc
```

## 過濾 [#過濾]

格式為 `filter=欄位,運算子,值`。

| 運算子 | 說明 |
| --- | --- |
| `eq` | 等於 |
| `neq` | 不等於 |
| `gt` | 大於 |
| `gte` | 大於或等於 |
| `lt` | 小於 |
| `lte` | 小於或等於 |
| `like` | 模糊查詢（子字串，**區分大小寫**） |
| `in` | 包含於，值為逗號分隔的列表，例如 `1,2,3` |

### AND：重複 `filter` [#and重複-filter]

```text
GET /api/products?filter=status,eq,active&filter=price,gt,100
```

`status = active` **且** `price > 100`。

### OR：用 `|` 分隔 [#or用--分隔]

在同一個 `filter` 內以 `|` 分隔多個條件，可以跨欄位：

```text
GET /api/products?filter=name,like,laptop|description,like,laptop
```

名稱**或**描述包含 `laptop`。

<Important title="預設過濾不可被覆蓋">
  欄位上若有 [`@default_filter`](/docs/annotations/validation-and-output)，該條件一定會被加上，使用者的 `filter` 無法覆蓋。若啟用了 [`@oso` owner-scoped 規則](/docs/annotations/permissions)，也會自動加上 `WHERE user_id = 自己`。
</Important>

## 全文檢索 [#全文檢索]

資料表有名為 `search_vector` 的 `tsvector` 欄位時，列表端點自動支援 `q`：

```text
GET /api/articles?q=search+term
```

## 聚合與分組 [#聚合與分組]

用 `meta` 取得整個結果集的統計，函式有 `count`、`sum`、`avg`、`max`、`min`：

```text
GET /api/orders?meta=count(id),sum(total)
```

搭配 `groupBy` 做分組統計，回應只包含分組欄位與要求的聚合值：

```text
GET /api/orders?groupBy=status&meta=count(id)
```

適合儀表板與報表類的列表頁。

## 關聯展開 [#關聯展開]

`expand` 一次取回關聯物件，不用多次請求：

| 寫法 | 效果 |
| --- | --- |
| `?expand=users` | 展開外鍵指向的物件 |
| `?expand=posts` | 反向一對多：使用者帶出名下文章 |
| `?expand=posts.users.profiles` | 多層展開，沒有層數限制 |
| `?expand=users(id,account)` | 只回傳指定欄位，其餘欄位完全不出現在 JSON |

- 以批次載入（Dataloader）實作，不會有 N+1 問題。
- 展開的子物件同樣受[權限](/docs/annotations/permissions)保護；無權讀取的會變成 `null`。
- 單一與複合主鍵都支援。
- 多個關聯可以用逗號（`expand=users,roles`），也可以重複參數（`expand=users&expand=roles`，瀏覽器 `URLSearchParams` 的預設寫法），兩者效果相同，每個關聯都會展開。
- 如果被展開的資料表是**公開可讀**的（沒有 `@oso`，或 `@public_methods` 含 `GET`），一般會員與未登入者也能展開它；不是公開的表，仍依 `@oso` 判斷。

可用的關聯名稱列在每個端點的 Swagger 說明中。外鍵的設定見[關聯](/docs/schema-designer/relationships)。

## 範例 [#範例]

```bash
# 最新 20 筆已上架且價格大於 100 的商品，並附上總數與平均價
curl "http://localhost:8080/api/products?filter=status,eq,active&filter=price,gt,100&sort=id_desc&pageSize=20&meta=count(id),avg(price)" \
  -H "Authorization: Bearer $TOKEN"

# 文章列表，帶出作者的 id 與帳號
curl "http://localhost:8080/api/posts?expand=users(id,account)" \
  -H "Authorization: Bearer $TOKEN"
```

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="filter 沒有效果？">

`filter` 寫錯**不會回 `400`**：格式不符、欄位不在該端點的可用清單內、運算子不認得時，該條件會被靜默忽略，回傳的是**沒有過濾的資料**，請務必確認結果。確認格式是 `欄位,運算子,值`，欄位在該端點的可用清單內，且運算子拼寫正確。`in` 的值要用逗號分隔，OR 條件要放在同一個 `filter` 內。

</Accordion>
<Accordion title="為什麼拿不到某些資料？">

可能是 `@default_filter` 或 `@oso` 的 owner-scoped 規則自動加了條件。這些條件無法從查詢參數移除。

</Accordion>
<Accordion title="剛更新的資料列表沒變？">

列表 API 以完整 URL 為鍵做 15 秒的短時快取，寫入成功後立即失效。見[非同步與效能](/docs/async-performance)。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [自動生成的 API](/docs/generated-api)
- [GraphQL 與 WebSocket](/docs/generated-api/graphql-and-websocket)
- [驗證與輸出](/docs/annotations/validation-and-output)
