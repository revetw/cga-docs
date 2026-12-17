# 註解系統

- URL: https://revetw.github.io/cga-docs/docs/annotations
- Summary: 用資料庫 COMMENT 中的 @ 標籤控制 API 的行為、驗證與安全；包含語法規則與全部標籤的速查表。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

註解系統是 CGA 表達規則的方式：欄位的行為、輸入驗證與存取權限，都寫在資料庫的 `COMMENT` 中，而不是寫成程式碼。你在資料表或欄位的註解加上以 `@` 開頭的標籤，重新部署後，產生的 API 就會依標籤調整行為。本頁先介紹語法與標籤總覽，各類標籤的細節則分散在後續的子頁面。

```sql
COMMENT ON COLUMN users.password_hash IS '密碼雜湊 @type=encode @alias=password @rule=hide';
```

這一行的效果：

- 寫入時自動以 bcrypt 加密（`@type=encode`）；
- API 的 JSON 欄位名稱是 `password`，而不是 `password_hash`（`@alias=password`）；
- 所有回應都不會包含這個欄位（`@rule=hide`）。

<Note title="不一定要手寫標籤">
  Schema 設計器 的欄位編輯器把這些標籤做成下拉選單與核取方塊，權限也有專屬的編輯器；直接撰寫 SQL 則得到相同的結果，兩種方式可以依個人習慣選擇。
</Note>

## 運作方式 [#運作方式]

1. 你在資料表（`COMMENT ON TABLE`）或欄位（`COMMENT ON COLUMN`）寫入註解。
2. 部署時，產生器讀取註解並解析標籤（見[運作原理](/docs/architecture)）。
3. 產生器依標籤調整 DTO、Service、Handler、路由與權限規則。

註解中可以同時有一般說明文字與多個標籤，標籤之間用空白分隔，說明文字會成為 Swagger 的描述。

## 語法規則 [#語法規則]

<Important title="撰寫標籤時的注意事項">
  - `@type` 的值不加引號，而且可以疊加，例如 `@type=encode @type=admin_only`。
  - `auto_createdtime` 與 `auto_updatedtime` 的語意互相衝突，同一個欄位只能擇一使用。
  - `@oso` 的值是一段 JSON（`{"rules":[...]}`），必須是合法的 JSON。若格式錯誤或括號不成對，平台不會中斷處理，而是退回「只有 admin 能存取」的安全預設。只有「大括號成對、但內容不是合法 JSON」時，儲存才會以 `ANNOTATION_INVALID` 警告提醒你；缺少 `=` 或 `{`、大括號沒閉合時沒有儲存時警告，只會在執行時變成只有 admin 能存取。
  - `@rule`、`@alias`、`@validate` 同時接受有引號與無引號的寫法；`@type` 只接受無引號的寫法，`@type="encode"` 不會生效。
</Important>

| 標籤 | 值的寫法 | 範例 |
| --- | --- | --- |
| `@type` | 不加引號，可疊加 | `@type=encode` |
| `@rule` | 單一值 | `@rule=hide` |
| `@alias` | 別名 | `@alias=fullName` |
| `@validate` | 雙引號包住規則 | `@validate="required,email"` |
| `@default_filter` | 雙引號：`運算子,值` | `@default_filter="eq,true"` |
| `@public_methods` | JSON 陣列 | `@public_methods=["GET"]` |
| `@oso` | JSON 物件 | `@oso={"rules":[...]}` |
| `@webhooks` | JSON 物件 | `@webhooks={"after":{"C":"https://..."}}` |
| `@vector_searchable` | 雙引號：`索引類型,距離度量` | `@vector_searchable="hnsw,cosine_distance"` |

## 標籤速查 [#標籤速查]

| 標籤 | 套用位置 | 作用 | 詳見 |
| --- | --- | --- | --- |
| `@type=encode` | 欄位 | 寫入時 bcrypt 加密 | [特殊欄位](/docs/annotations/column-types) |
| `@type=auto_createdtime` | 欄位 | 建立時自動填入時間 | [特殊欄位](/docs/annotations/column-types) |
| `@type=auto_updatedtime` | 欄位 | 建立與更新時自動填入時間 | [特殊欄位](/docs/annotations/column-types) |
| `@type=auto_set_user_id` | 欄位 | 建立時自動填入目前登入者的 id | [特殊欄位](/docs/annotations/column-types) |
| `@type=admin_only` | 欄位 | 只有 admin 能寫入，其他角色的值被靜默剝除 | [特殊欄位](/docs/annotations/column-types) |
| `@owner_can_set` | 欄位 | 搭配 `admin_only`：資料擁有者可把欄位改成指定的值 | [特殊欄位](/docs/annotations/column-types) |
| `@type=atomic` | 欄位 | 生成原子增減端點 | [原子操作](/docs/atomic) |
| `@validate` | 欄位 | 欄位驗證 | [驗證與輸出](/docs/annotations/validation-and-output) |
| `@alias` | 欄位 | API 的 JSON 欄位改名 | [驗證與輸出](/docs/annotations/validation-and-output) |
| `@rule=hide` | 欄位 | 回應中隱藏 | [驗證與輸出](/docs/annotations/validation-and-output) |
| `@default_filter` | 欄位 | 列表強制過濾 | [驗證與輸出](/docs/annotations/validation-and-output) |
| `@oso` | 資料表 | 權限規則（ABAC） | [權限](/docs/annotations/permissions) |
| `@public_methods` | 資料表 | 指定動作免 token | [權限](/docs/annotations/permissions) |
| `@webhooks` | 資料表 | 資料變動時觸發 webhook | [進階 API 能力](/docs/advanced-api) |
| `@vector_searchable` | 欄位 | 向量相似度搜尋 | [進階 API 能力](/docs/advanced-api) |

## 使用方法 [#使用方法]

在 Schema 設計器：

<Steps>
<Step>展開要設定的欄位，在「註解」區選擇標籤（或直接輸入文字）。</Step>
<Step>資料表層級的標籤（`@oso`、`@public_methods`、`@webhooks`）在資料表資訊或權限編輯器設定。</Step>
<Step>儲存，再按「部署」套用。</Step>
</Steps>

欄位的註解在「資料表」分頁展開該欄位後的「註解」區設定；資料表層級的權限（`@oso`）在資料表資訊的權限編輯器設定。

## 相關資源 [#相關資源]

- [特殊欄位 @type](/docs/annotations/column-types)
- [驗證與輸出](/docs/annotations/validation-and-output)
- [權限 @oso](/docs/annotations/permissions)
- [設計資料表](/docs/schema-designer)
