# 特殊欄位（@type）

- URL: https://revetw.github.io/cga-docs/docs/annotations/column-types
- Summary: 用 @type 讓欄位自動加密、填入時間或使用者 id，並限制只有 admin 能修改。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

`@type` 標籤用在欄位上，決定資料寫入時平台如何自動處理該欄位的值，例如加密密碼、填入建立時間，或限制只有管理員能修改。本頁依序說明每一種類型的用途與行為；多個 `@type` 可以疊加在同一個欄位上，但 `auto_createdtime` 與 `auto_updatedtime` 只能擇一，`atomic` 也不能與 `admin_only` 以外的類型放在同一欄。

| `@type` | 作用 | 發生時機 |
| --- | --- | --- |
| `encode` | 以 bcrypt 加密 | 建立與更新 |
| `auto_createdtime` | 填入目前時間 | 建立 |
| `auto_updatedtime` | 填入目前時間 | 只在更新時 |
| `auto_set_user_id` | 填入目前登入者的 id | 建立 |
| `admin_only` | 只有 admin 能寫入，其他角色的值被剝除 | 寫入 |
| `@owner_can_set` | 搭配 `admin_only`：資料擁有者可把欄位改成指定的值 | 更新 |
| `atomic` | 生成原子增減端點 | 見[原子操作](/docs/atomic) |

<Important title="語法">
  `@type` 的值不加引號，可以疊加：`@type=encode @type=admin_only`。`auto_createdtime` 與 `auto_updatedtime` 同欄擇一。
</Important>

## encode：密碼加密 [#encode密碼加密]

```sql
COMMENT ON COLUMN users.password_hash IS '密碼雜湊 @type=encode @rule=hide';
```

- 建立或更新時，Service 層會對傳入的明文做 bcrypt 加密後才寫入資料庫。
- 搭配 [`@rule=hide`](/docs/annotations/validation-and-output)，回應就不會包含這個欄位，避免雜湊外洩。
- 若想讓前端用 `password` 這個名稱傳值，再加 `@alias=password`。

## auto_createdtime 與 auto_updatedtime：自動時間戳 [#auto_createdtime-與-auto_updatedtime自動時間戳]

```sql
COMMENT ON COLUMN posts.created_at IS '建立時間 @type=auto_createdtime';
COMMENT ON COLUMN posts.updated_at IS '更新時間 @type=auto_updatedtime';
```

- `auto_createdtime`：建立時設為目前時間。這是靠資料庫的預設值填入，所以欄位要設預設值 `CURRENT_TIMESTAMP`（或 `now()`），沒設的話儲存時會出現 `AUTO_CREATED_NO_DEFAULT` 警告，新增的資料時間會是空的。
- `auto_updatedtime`：只在**更新**時設為目前時間（建立時不會填值，需要建立時的值請另外設定欄位預設值，例如 `DEFAULT now()`）。
- 標了 `auto_createdtime`、`auto_updatedtime` 的欄位，以及自動遞增的 id，會自動從建立／更新的 REST 請求 Input 中排除，即使資料庫是 `NOT NULL`，客戶端也不必提供。GraphQL 另外會依欄位名稱（`created_at`、`updated_at`、`create_time`、`update_time`）排除。

## auto_set_user_id：自動綁定目前使用者 [#auto_set_user_id自動綁定目前使用者]

```sql
COMMENT ON COLUMN posts.user_id IS '作者 @type=auto_set_user_id';
```

- 建立資料時，伺服器從 JWT 取出登入者的 id 填入這個欄位。
- 一般使用者**無法指定或竄改**這個欄位：就算請求裡帶了值，也會被改成登入者自己的 id，防止冒用他人身分建立資料。
- admin 新增資料時可以明確指定這個欄位的值（例如替會員建立資料）；沒帶時填 admin 自己的 id。
- 這是做出「每個人只看得到自己的資料」的基礎，搭配 [`@oso`](/docs/annotations/permissions) 的 `user_id = actor.id` 條件。
- WebSocket 也一樣：連線建立時解析的身分會帶入後續每個動作。

## admin_only：只有 admin 能寫 [#admin_only只有-admin-能寫]

```sql
COMMENT ON COLUMN users.is_active IS '是否啟用 @type=admin_only';
```

- **非 `admin`** 角色（或沒有有效 token）透過建立、更新、`PATCH` 或批次寫入夾帶這個欄位時，伺服器會**靜默剝除**該欄位的值：其餘欄位照常寫入，**不會回 `403`**。
- `admin` 寫入時，欄位值正常生效。
- REST、GraphQL、WebSocket 的一般 CRUD 都適用。
- 用來防止 mass assignment：使用者無法在請求中夾帶 `is_active`、`is_pinned` 這類只該由管理員改的欄位。
- 可與其他 `@type` 疊加，例如 `@type=encode @type=admin_only`；非 admin 的值先被剝除，自然不會進入加密流程。

<Note title="範例">
  使用者可以改自己的暱稱，但就算在請求裡帶了 `"is_active": true`，也不會改變 `is_active`。
</Note>

## owner_can_set：擁有者可改成特定值 [#owner_can_set擁有者可改成特定值]

`admin_only` 欄位有時需要讓資料擁有者做「特定的改變」，例如會員可以取消自己的預約（`status` 改成 `cancelled`），但不能自己改成「已確認」。在同一欄位加上 `@owner_can_set="值1,值2"`：

```sql
COMMENT ON COLUMN bookings.user_id IS '預約的會員 @type=auto_set_user_id';
COMMENT ON COLUMN bookings.status  IS '狀態 @type=admin_only @owner_can_set="cancelled"';
```

- 使用條件：只能和 `@type=admin_only` 一起使用；資料表必須有 `@type=auto_set_user_id` 欄位（用來判斷誰是擁有者）；值只能用英數與 `_ . : -`。不符合時，儲存 schema 會被擋下（錯誤代碼 `OWNER_CAN_SET_INVALID`）。
- 更新時（`PUT`／`PATCH`、批次修改 `PUT /{table}/batch`、GraphQL update）：資料擁有者把欄位改成清單裡的值 → 放行；改成其他值，或修改別人的資料 → **`403`**，整個請求都不寫入。該端點必須要求登入。
- 建立時不放行：照舊忽略這個欄位，使用欄位預設值。
- SQL Builder：`UPDATE` 以固定字串值寫入清單裡的值，且 `WHERE` 含 `<擁有者欄位> = :current_user_id` 時，不再限 admin（仍需登入）。例如 `UPDATE bookings SET status = 'cancelled' WHERE id = :id AND user_id = :current_user_id`。
- **不支援複合主鍵的資料表**：目前只有 admin 能寫入這類表。
- 沒有 `@owner_can_set` 的 `admin_only` 欄位，行為不變（非 admin 的值被靜默剝除）。

## atomic：原子增減 [#atomic原子增減]

`@type=atomic` 標在 `INT`／`BIGINT` 欄位，會自動生成 `POST /api/{table}/{id}/{column}/adjust` 端點，用於高併發的庫存、點數加扣。詳見[原子操作與防超賣](/docs/atomic)。

## 範例：users 資料表 [#範例users-資料表]

```sql
COMMENT ON COLUMN users.password_hash IS '密碼雜湊 @type=encode @alias=password @rule=hide';
COMMENT ON COLUMN users.is_active     IS '是否啟用 @type=admin_only';
COMMENT ON COLUMN users.created_at    IS '資料建立時間 @type=auto_createdtime';
COMMENT ON COLUMN users.updated_at    IS '資料更新時間 @type=auto_updatedtime';
```

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="我送出了欄位值，但資料庫沒有變？">

檢查該欄位是否標了 `auto_set_user_id`、`admin_only` 或自動時間戳。這些欄位不接受（或只接受 admin 的）客戶端值，由伺服器決定。

</Accordion>
<Accordion title="密碼沒有被加密？">

確認 `@type=encode` 寫在欄位的註解（`COMMENT ON COLUMN`），而不是資料表註解，並確認寫入是透過 API（Service 層才會加密）；直接用 SQL 寫入資料庫不會觸發。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [註解系統總覽](/docs/annotations)
- [驗證與輸出](/docs/annotations/validation-and-output)
- [權限 @oso](/docs/annotations/permissions)
- [認證、角色與 2FA](/docs/auth)
