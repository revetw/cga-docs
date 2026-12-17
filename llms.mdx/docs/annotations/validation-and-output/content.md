# 驗證與輸出

- URL: https://revetw.github.io/cga-docs/docs/annotations/validation-and-output
- Summary: 用 @validate 驗證欄位、@alias 改名、@rule=hide 隱藏欄位，以及 @default_filter 強制列表過濾。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

本頁介紹四個與輸入驗證和輸出格式相關的標籤：驗證請求內容、替欄位取別名、隱藏欄位，以及為列表查詢加上固定的過濾條件。

| 標籤 | 作用 |
| --- | --- |
| `@validate` | 為請求欄位加驗證規則 |
| `@alias` | API 的 JSON 欄位使用別名 |
| `@rule=hide` | 回應中隱藏欄位 |
| `@default_filter` | 列表 API 強制加上不可覆蓋的過濾條件 |

## @validate：欄位驗證 [#validate欄位驗證]

驗證由 [go-playground/validator](https://github.com/go-playground/validator) 執行，規則以逗號串接。Designer 的欄位編輯器依欄位型別只顯示適用的規則。

```sql
COMMENT ON COLUMN users.account IS '帳號 @validate="required,email|e164"';
COMMENT ON COLUMN products.name  IS '名稱 @validate="required,min=2,max=100"';
COMMENT ON COLUMN products.price IS '價格 @validate="gte=0"';
```

驗證失敗時，API 回 `400`。驗證同樣用在 REST 與 WebSocket 的請求。`@validate`、`@alias`、`@rule` 同時支援有引號與無引號的寫法。

### 可用規則（24 條） [#可用規則24-條]

| 分類 | 規則 | 說明 | 範例 |
| --- | --- | --- | --- |
| 通用 | `required` | 必填，不能是零值（空字串、0、false） | `required` |
| | `omitempty` | 值為空時跳過後續驗證 | `omitempty` |
| 字串 | `min=` | 長度至少 | `min=5` |
| | `max=` | 長度至多 | `max=255` |
| | `len=` | 固定長度 | `len=10` |
| | `alpha` | 只含英文字母 | `alpha` |
| | `alphanum` | 只含英文字母與數字 | `alphanum` |
| | `lowercase` | 必須全小寫 | `lowercase` |
| | `uppercase` | 必須全大寫 | `uppercase` |
| 數字 | `numeric` | 必須是數字 | `numeric` |
| | `gt=` | 大於 | `gt=0` |
| | `gte=` | 大於等於 | `gte=0` |
| | `lt=` | 小於 | `lt=100` |
| | `lte=` | 小於等於 | `lte=100` |
| 網路 | `email` | Email 格式 | `email` |
| | `url` | URL 格式 | `url` |
| | `ip` | IPv4 或 IPv6 | `ip` |
| | `ipv4` | IPv4 | `ipv4` |
| | `ipv6` | IPv6 | `ipv6` |
| 格式 | `uuid` | UUID 格式 | `uuid` |
| | `json` | 合法的 JSON 字串 | `json` |
| | `base64` | Base64 字串 | `base64` |
| | `datetime=` | 符合指定時間格式 | `datetime=2006-01-02` |
| 其他 | `oneof=` | 必須是列出的值之一（空白分隔） | `oneof=red green blue` |

<Tip>
  用 `|` 表示「或」，例如 `email|e164` 代表 Email 或國際電話格式。
</Tip>

## @alias：改 JSON 欄位名稱 [#alias改-json-欄位名稱]

```sql
COMMENT ON COLUMN users.full_name IS '姓名 @alias=fullName';
```

API 的請求與回應都使用 `fullName`，資料庫欄位仍是 `full_name`。

## @rule=hide：隱藏欄位 [#rulehide隱藏欄位]

```sql
COMMENT ON COLUMN users.password_hash IS '密碼雜湊 @rule=hide';
```

- 欄位**不會出現在任何 API 回應**。
- 常與 `@type=encode` 搭配保護密碼，也用於 `totp_secret` 這類內部欄位。

## @default_filter：強制過濾列表 [#default_filter強制過濾列表]

```sql
COMMENT ON COLUMN posts.is_published IS '是否公開 @default_filter="eq,true"';
```

列表 API 會**永遠**加上這個條件，使用者的 `filter` 參數無法覆蓋它。適合用來隱藏已軟刪除或未公開的資料。

| 運算子 | 說明 | 範例 |
| --- | --- | --- |
| `eq` `neq` | 等於、不等於 | `@default_filter="eq,true"` |
| `gt` `gte` `lt` `lte` | 大小比較 | `@default_filter="gte,0"` |
| `like` | 模糊比對 | `@default_filter="like,draft"` |
| `in` | 包含於（值以逗號分隔） | `@default_filter="in,1,2,3"` |

<Note>
  格式必須是 `運算子,值` 兩段，缺少值會被忽略。預設過濾條件會顯示在 Swagger 的列表端點說明中。
</Note>

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="@validate 沒有生效？">

確認規則寫在欄位註解、雙引號成對，且已重新產生程式碼。規則依欄位型別套用，例如 `min=` 用在字串長度、數值欄位請用 `gte=`。

</Accordion>
<Accordion title="前端還是拿到被隱藏的欄位？">

`@rule=hide` 只影響 API 回應。若前端是直接讀快取或其他來源，請確認是否已重新產生並部署最新的 API。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [註解系統總覽](/docs/annotations)
- [特殊欄位](/docs/annotations/column-types)
- [列表查詢](/docs/generated-api/list-queries)
