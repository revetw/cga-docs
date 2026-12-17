# Showcase B — 多人待辦／記帳

- URL: https://revetw.github.io/cga-docs/docs/showcase/todo
- Summary: 用 @oso 的 owner-scoped 規則，讓每個使用者只看得到、改得到自己的資料，不寫任何權限程式碼。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

本範例實作一份多人共用的待辦清單：每位使用者只能看到與修改自己的待辦，管理員則可以查看全部。整個範例只用到註解與認證，沒有撰寫任何程式碼，適合作為第一個練習，用來理解「以資料表與註解定義後端規格」的做法。

**用到的章節：** [設計資料表](/docs/schema-designer) · [特殊欄位 @type](/docs/annotations/column-types) · [權限 @oso](/docs/annotations/permissions) · [認證](/docs/auth)

| 需求 | 做法 |
| --- | --- |
| 建立時自動記錄是誰的 | `user_id` 標 `@type=auto_set_user_id` |
| 只能看、改自己的 | `@oso` 的 `user_id eq actor.id` 條件 |
| 管理員看全部 | `admin` 規則，`condition` 為 `null` |
| 不用登入就讀不到 | 有 `@oso` → 全部端點私有 |

## 先決條件 [#先決條件]

- 專案已有預設的 `users` 表。新註冊的使用者會自動獲得 `user` 角色。

## 程序 [#程序]

### 1. 建立資料表 [#1-建立資料表]

在 Schema 設計器 新增 `todos`：

| 欄位 | 型別 | 設定 |
| --- | --- | --- |
| `id` | `INTEGER` | 主鍵、自動遞增 |
| `user_id` | `INTEGER` | 不允許空值 |
| `title` | `VARCHAR(200)` | 不允許空值 |
| `done` | `BOOLEAN` | 不允許空值，預設 `false` |
| `due_date` | `DATE` | 可為空 |
| `created_at` | `TIMESTAMPTZ` | 不允許空值，預設 `now()` |

把 `todos.user_id` 的圓點拖到 `users.id` 建立關聯（刪除時選 `Cascade`，使用者刪除後待辦一起移除）。

### 2. 寫入註解 [#2-寫入註解]

欄位註解：

```sql
COMMENT ON COLUMN todos.user_id    IS '擁有者 @type=auto_set_user_id';
COMMENT ON COLUMN todos.title      IS '標題 @validate="required,min=1,max=200"';
COMMENT ON COLUMN todos.created_at IS '建立時間 @type=auto_createdtime';
```

資料表註解（權限）：

```sql
COMMENT ON TABLE todos IS '待辦 @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["create"],"condition":null},
  {"actor":"user","actions":["read","update","delete"],
    "condition":{"field":"user_id","operator":"eq","target":"actor.id"}}
]}';
```

<Note title="為什麼 create 的規則沒有條件">
  `create` 若寫在帶條件的規則裡，只有 `condition.field` 是 `auto_set_user_id` 欄位才會生效，所以這裡把 `create` 獨立成一條 `condition: null` 的規則，條件只加在讀、改、刪上。
</Note>

### 3. 儲存並部署 [#3-儲存並部署]

儲存、等差異計算完成後部署。到 Swagger 應該會看到 `/api/todos` 的 CRUD 端點。`user_id` 不會出現在建立請求中。

### 4. 註冊兩個使用者並登入 [#4-註冊兩個使用者並登入]

```bash
# 註冊（需要 API Key）
for u in alice@example.com bob@example.com; do
  curl -s -X POST $API/api/auth/register \
    -H "X-API-KEY: $API_KEY" -H "Content-Type: application/json" \
    -d "{\"account\":\"$u\",\"password\":\"password123\"}"
done

# 登入取得 token
ALICE=$(curl -s -X POST $API/api/auth/login -H "X-API-KEY: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"account":"alice@example.com","password":"password123"}' | jq -r .data.access_token)
BOB=$(curl -s -X POST $API/api/auth/login -H "X-API-KEY: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"account":"bob@example.com","password":"password123"}' | jq -r .data.access_token)
```

### 5. 驗證隔離 [#5-驗證隔離]

```bash
# Alice 建立兩筆；不用傳 user_id
curl -s -X POST $API/api/todos -H "Authorization: Bearer $ALICE" \
  -H "Content-Type: application/json" -d '{"title":"買牛奶"}'
curl -s -X POST $API/api/todos -H "Authorization: Bearer $ALICE" \
  -H "Content-Type: application/json" -d '{"title":"寫文件"}'

# Bob 建立一筆
curl -s -X POST $API/api/todos -H "Authorization: Bearer $BOB" \
  -H "Content-Type: application/json" -d '{"title":"跑步"}'

# 各自列表：Alice 只會看到自己的 2 筆，Bob 只有 1 筆
curl -s "$API/api/todos" -H "Authorization: Bearer $ALICE"
curl -s "$API/api/todos" -H "Authorization: Bearer $BOB"
```

預期結果：

| 動作 | 結果 |
| --- | --- |
| Alice 列表 | 只有 Alice 的 2 筆（系統自動加上 `WHERE user_id = Alice 的 id`） |
| Bob 列表 | 只有 Bob 的 1 筆 |
| Bob 讀取、修改或刪除 Alice 的某一筆（`/api/todos/{Alice 的 id}`） | 被拒絕（`403`） |
| 不帶 token | `401` |
| Alice 在建立時硬塞 `"user_id": 999` | 被忽略，記錄的仍是 Alice 的 id |

## 延伸：記帳 [#延伸記帳]

把 `todos` 換成 `expenses`，同樣的註解與權限就變成個人記帳：

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `amount` | `NUMERIC(12,2)` | 金額一律用 `NUMERIC` |
| `category` | `VARCHAR(50)` | 分類 |
| `spent_at` | `DATE` | 消費日 |

用[列表查詢](/docs/generated-api/list-queries)的 `meta`、`groupBy` 做統計，例如各分類的總額：

```text
GET /api/expenses?groupBy=category&meta=sum(amount)
```

<Tip>
  請用兩個帳號比對統計結果，確認各自只算到自己的資料。
</Tip>

## 在前端使用 [#在前端使用]

登入後把 `access_token` 放進每個請求的 `Authorization: Bearer` 標頭。前端不需要（也不應該）傳 `user_id` 或自行過濾。AI 工具可以用 [MCP 工具](/docs/ai-reference)的 `api_endpoint_schema` 查詢每個端點的結構。

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="建立待辦回 403？">

使用者角色可能不是 `user`（例如手動改過 `user_roles`），或 `@oso` 沒有 `user` 的 `create` 規則。檢查[角色與權限](/docs/auth/roles)。

</Accordion>
<Accordion title="每個人都看得到全部資料？">

檢查 `user` 的 `read` 規則是否帶了 `condition`（而不是 `null`），以及該使用者是否同時被指派了 `admin`。

</Accordion>
<Accordion title="整張表不用登入就能讀？">

表的註解沒有 `@oso` 時，全部端點公開。見[權限](/docs/annotations/permissions)。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [權限 @oso](/docs/annotations/permissions)
- [角色與權限](/docs/auth/roles)
- [Showcase C：搶購活動](/docs/showcase/flash-sale)
