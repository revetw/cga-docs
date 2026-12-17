# 儲存、檢查與部署

- URL: https://revetw.github.io/cga-docs/docs/schema-designer/save-and-checks
- Summary: 儲存時伺服器會驗證哪些規則（錯誤與警告）、儲存與部署的差別、開發與正式環境的部署計畫，以及方案限制。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

本頁說明資料表設計完成之後，如何儲存、通過平台的檢查，並部署到開發與正式環境。內容涵蓋儲存時的錯誤與警告代碼、部署流程、正式環境的部署計畫，以及修改既有資料表時的注意事項。

在 Schema 設計器 修改資料表後，要經過兩個動作才會生效：

| 動作 | 做什麼 | 資料庫有變嗎 |
| --- | --- | --- |
| **儲存** | 伺服器驗證你的 ER 圖，通過後保存，並計算與上一版的 schema 差異 | 否 |
| **部署** | 把差異套用到資料庫，並重新產生、建置專案 API | 是 |

<Important title="儲存之後還要部署">
  儲存只是保存設計。要讓資料庫與 API 真正變更，必須再按「部署」。部署只會使用**最後一次儲存**的版本，畫面上尚未儲存的變更不會被部署。
</Important>

## 儲存時的驗證 [#儲存時的驗證]

按下儲存，伺服器會依一份共用的規則集驗證整張圖（`POST /api/projects/{id}/diagram/save`）。同一份規則也提供給 MCP 工具與 AI 使用。

- **錯誤（error）**：不會儲存，Designer 會顯示錯誤數量與前三項。
- **警告（warning）**：仍會儲存，但提示你注意。

### 錯誤 [#錯誤]

| 代碼 | 說明 |
| --- | --- |
| `TABLE_DUPLICATE` | 表名重複（不分大小寫） |
| `TABLE_FORBIDDEN_SUFFIX` | 表名不可以 `_test` 結尾 |
| `FIELD_DUPLICATE` | 同一張表的欄位名稱重複 |
| `TYPE_UNSUPPORTED` | 使用了不支援的型別（例如 `TIME`），見[欄位型別](/docs/schema-designer/field-types) |
| `PK_MISSING` | 缺少主鍵：每張表都必須有 `id`、`INTEGER`、自增的主鍵 |
| `OSO_CONDITION_UNSUPPORTED` | `@oso` 的條件不支援：目前只支援「本表的欄位 `eq` `actor.id`」（只能存取自己的資料）。條件欄位必須是本表的欄位，運算子必須是 `eq`，目標必須是 `actor.id` |
| `OWNER_CAN_SET_INVALID` | `@owner_can_set` 用法不對：必須和 `@type=admin_only` 一起使用、資料表要有 `@type=auto_set_user_id` 欄位、至少有一個值，且值只能用英數與 `_ . : -`，見[特殊欄位](/docs/annotations/column-types#owner_can_set擁有者可改成特定值) |
| `PK_INVALID` | 主鍵必須是單一欄位 `id`，型別 `INTEGER`（`UUID` 可當一般欄位，不可當主鍵） |
| `*_NAME_EMPTY` | 表名或欄位名為空 |
| `*_NAME_INVALID` | 名稱只能用英文字母、數字、底線，且不能以數字開頭 |
| `*_NAME_TOO_LONG` | 名稱超過 63 字 |
| `SYSTEM_TABLE_REMOVED` / `SYSTEM_TABLE_RENAMED` | 系統表（`users`、`roles`、`user_roles`）不可刪除或改名 |
| `SYSTEM_FIELD_REMOVED` / `SYSTEM_FIELD_CHANGED` | 系統表的欄位不可刪除、改名或改型別 |

### 警告 [#警告]

| 代碼 | 說明 |
| --- | --- |
| `TABLE_PUBLIC` | 沒有 `@oso`，這張表的 API 全部公開、不需登入。需要保護請加上 [`@oso`](/docs/annotations/permissions) |
| `PK_NOT_INCREMENT` | 主鍵建議設為自增 |
| `AUTO_CREATED_NO_DEFAULT` | 標了 `@type=auto_createdtime` 但欄位沒有預設值：建立時間是靠資料庫預設值填入，沒有預設值時新增的資料會是空的。請把預設值設成 `CURRENT_TIMESTAMP` |
| `*_NAME_STYLE` | 名稱建議用小寫 snake_case |
| `*_NAME_RESERVED` | 名稱是 SQL 保留字或 Go 關鍵字，可能造成產生或查詢失敗 |
| `ANNOTATION_INVALID` | 註解的值不合法。例如 `@type` 不在清單內會被忽略；`@oso` 的大括號成對、但內容不是合法 JSON 時，儲存會出現這個警告。`@oso` 格式更嚴重錯誤（缺少 `=` 或 `{`、大括號沒閉合）時，儲存時**不會**有警告；不論哪種情況，執行時**該資料表只剩 `admin` 能存取**，而不是被忽略 |
| `OSO_CONDITIONAL_CREATE` | 帶條件的 `create` 規則不會生效，見[權限](/docs/annotations/permissions) |
| `SYSTEM_FIELD_ADDED` | 不建議在系統表新增欄位，請改用新表並以 `user_id` 關聯 |

<Note title="公開表的提醒只會出現一次">
  你上次儲存時就已經公開的表，之後儲存不會重複提醒 `TABLE_PUBLIC`，避免刻意公開的表每次都跳出警告。
</Note>

### 設計建議 [#設計建議]

儲存後，Designer 可能顯示「設計建議（N 項，不影響存檔）」（最多列出 5 項）。這些是**不阻擋儲存**的優化提醒，每一條都附原因與建議的改法，而且**同一條建議只在第一次出現時提醒**，之後不會重複。

| 代碼 | 提醒什麼 |
| --- | --- |
| `OWNER_FIELD_NOT_AUTO` | 權限以某欄位判斷「本人」，但該欄位前端可以自己填；建議標 `@type=auto_set_user_id` |
| `PERSONAL_DATA_READABLE` | 某角色可以讀取所有資料（沒有條件），卻包含個資欄位；若只該看自己的，請加條件 |
| `PUBLIC_WRITE` | `@public_methods` 讓未登入的人也能寫入；報名表、留言才需要 |
| `MISSING_TIMESTAMPS` | 建議加 `created_at`（`auto_createdtime`）與 `updated_at`（`auto_updatedtime`） |
| `SENSITIVE_FIELD_EXPOSED` | 看起來是敏感欄位（密碼、token、金鑰、身分證、卡號等）會原樣回傳；建議 `@rule=hide`、限制讀取權限，密碼用 `@type=encode` |
| `MONEY_FLOAT` | 金額欄位用了浮點型別；建議改成 `NUMERIC(12,2)` |
| `STATUS_AS_TEXT` | 狀態或類型欄位建議改成 `ENUM` |
| `FK_NO_INDEX` | 外鍵欄位建議加索引 |
| `FK_NAME` | 外鍵欄位建議命名為 `{參照表單數}_id` |
| `MISSING_VALIDATE` | 例如 Email、網址欄位建議加格式驗證 |
| `JOIN_NO_UNIQUE` | 多對多的中介表建議在兩個外鍵上加唯一索引 |
| `REDUNDANT_INDEX` | 索引與主鍵或另一個索引重複，可以移除 |
| `TABLE_NAME_PLURALITY` | 表名單複數不一致，API 路徑會不統一 |

### Designer 本機的檢查 [#designer-本機的檢查]

編輯過程中，「問題」面板也會即時檢查一些基本問題，例如表或欄位未命名、未指定型別、列舉沒有值、預設值與型別不符、索引為空、關聯名稱重複，以及向量索引維度超出上限（`vector` 超過 2000 維、`halfvec` 超過 4000 維且建了索引）。

### 多人同時編輯 [#多人同時編輯]

儲存時會檢查你開啟這張圖之後，是否已有別人（其他分頁、其他成員，或 AI／MCP）存了新版本。有的話，你的儲存會被**擋下（`409`）而不會覆蓋**，畫面提示「重新載入最新版本」，請重新載入後再套用修改。

## 儲存時發生什麼事 [#儲存時發生什麼事]

<Steps>
<Step>

### 驗證 [#驗證]

檢查你是否為專案成員，並依上面的規則驗證。有錯誤就停止，不儲存。

</Step>
<Step>

### 產生 SQL [#產生-sql]

伺服器比對「上一次儲存的版本」與目前版本，產生**遷移 SQL**與完整 DDL。

</Step>
<Step>

### 保存 [#保存]

保存 ER 圖（同時檢查你的角色與方案的資料表數量上限）、建立快照，並上傳 SQL。

</Step>
<Step>

### 計算差異 [#計算差異]

伺服器非同步計算 schema 差異，約 20 秒。這段時間內「部署」按鈕會被鎖住；差異算完才能部署（太早部署會被拒絕，回 `409`）。

</Step>
</Steps>

## 部署 [#部署]

### 開發環境（dev） [#開發環境dev]

1. 儲存，並等待差異計算完成。
2. 按「部署」，確認。
3. 伺服器把 schema 差異套用到資料庫，再觸發 `scaffold` 重新產生並建置專案 API。

部署進行中會顯示狀態；Schema 差異計算、建置或部署尚未完成時，不能再次部署。

### 正式環境（prod） [#正式環境prod]

<Important title="Free 方案不能部署正式環境">
  Free 方案不含線上環境，部署到正式環境會回 `403`。成員部署時，看的是**專案擁有者**的方案。要上線請先升級方案，見[方案與帳單](/docs/project-management/plans-and-billing)。
</Important>

把 dev 設計部署到正式環境時，會先產生**部署計畫**：比對正式環境與 dev 已套用的 schema，並用正式環境的實際資料檢查每一項變更。計畫把變更分成三類：

| 類別 | 說明 |
| --- | --- |
| 自動 | 可直接套用的變更 |
| 需確認 | 會刪除資料的變更，**只有專案擁有者**能確認 |
| 無法執行 | 在正式環境一定會失敗或會改變既有資料；請回 dev 修正 ER 圖後重新部署 |

- 計畫會偵測「可能是改名的欄位」：若欄位其實是改名，選擇新的欄位名稱即可保留資料，否則維持刪除。
- 套用前，會自動備份受影響的資料表，**保留 90 天**。
- 計畫過期時會自動重新產生。
- 正式環境只會部署 dev **已套用**的版本。

<Important title="先在 dev 驗證">
  開發與正式環境是分開的。先在 dev 部署並驗證，再部署到 prod。
</Important>

## 修改既有資料表的注意事項 [#修改既有資料表的注意事項]

遷移 SQL 由伺服器依差異產生：

| 修改 | 遷移 SQL |
| --- | --- |
| 資料表改名 | `ALTER TABLE … RENAME TO …` |
| 欄位改名 | `ALTER TABLE … RENAME COLUMN … TO …` |
| 新增欄位 | 加入該欄位 |
| 改型別 | `ALTER COLUMN … TYPE …`，部分型別轉換可能需要手動 `USING` |
| 改預設值 | `SET DEFAULT` / `DROP DEFAULT` |
| 改成「不允許空值」 | 先把既有 `NULL` 補成預設值，再 `SET NOT NULL` |
| 改回「可為空」 | `DROP NOT NULL` |
| 新增／刪除／修改關聯 | 對應的外鍵約束指令 |

<Important title="刪除資料表或欄位要特別小心">
  刪除會造成資料遺失。正式環境的部署計畫會把刪除資料的變更列為「需確認」，並先備份。
</Important>

## 方案限制 [#方案限制]

每個專案可建立的資料表數量依方案而定（以產品「方案」頁為準）。**系統表**（`users`、`roles`、`user_roles`）不計入；超過上限回 `403`：

| 方案 | 資料表上限 |
| --- | --- |
| Free | 10 |
| Hobby | 10 |
| Pro | 20 |
| Business | 不限 |

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="按儲存卻沒有成功？">

看提示的錯誤訊息：多半是缺少 `id` 主鍵、用了不支援的型別、名稱不合法，或表名以 `_test` 結尾。錯誤清單見上方表格。

</Accordion>
<Accordion title="部署按鈕按不下去？">

儲存後伺服器約需 20 秒計算 schema 差異，期間按鈕會鎖住。若有建置或部署正在進行，也要等它完成。

</Accordion>
<Accordion title="我可以直接用 SQL 建表嗎？">

可以匯入 DDL，但儲存時一樣會經過上面的驗證，所以主鍵、型別與命名都要符合規則。

</Accordion>
<Accordion title="為什麼某個欄位在 API 裡是字串？">

`inet`、`cidr`、`macaddr`、`tsvector` 等型別在 API 中以字串表示，見[欄位型別](/docs/schema-designer/field-types)。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [設計資料表](/docs/schema-designer)
- [欄位型別](/docs/schema-designer/field-types)
- [權限](/docs/annotations/permissions)
- [運作原理](/docs/architecture)
