# 術語表

- URL: https://revetw.github.io/cga-docs/docs/glossary
- Summary: CGA 文件中常見名詞的定義，以及註解標籤的速查。
- Product: CodeGenApps (CGA)

## 名詞 [#名詞]

| 術語 | 定義 |
| --- | --- |
| CGA | CodeGenApps 的縮寫 |
| Schema | 資料庫結構：資料表、欄位、型別、關聯與註解 |
| Schema 設計器 | 在畫布上視覺化設計資料表與關聯的編輯器，路徑 `/designer` |
| 註解（annotation） | 寫在資料庫 `COMMENT` 裡、以 `@` 開頭的標籤，驅動 API 的行為、驗證與權限 |
| scaffold | 讀取 PostgreSQL 並產生專案 API 的程式碼產生器 |
| 專案（Project） | CGA 的核心資源，包含資料庫、API、成員與設定 |
| API Key | 專案的 public key，用於沒有 token 的端點（如 `login`、`register`）；不是機密 |
| access / refresh token | 登入後取得的 JWT；前者用於呼叫私有端點，後者用於換發新 token |
| Oso / ABAC | 屬性式存取控制（Attribute-Based Access Control）；`@oso` 註解定義規則，REST、GraphQL、WebSocket 共用 |
| owner-scoped | 資料只有擁有者能存取；系統自動加上 `WHERE user_id = 自己` |
| expand | 列表與單筆查詢的參數，一次取回關聯物件 |
| 複合主鍵 | 由多個欄位組成的主鍵，常見於多對多的中介表 |
| 原子操作（atomic） | 以單一原子 SQL 增減數字，下限 0，不足回 409，用於防超賣 |
| 工作流（Workflow） | 以有向圖串接 API 的業務流程，存放於雲端，可由 HTTP 請求或排程（Cron）觸發 |
| transactionNode | 工作流節點；`txBody` 內的步驟全部成功才 commit，任一失敗即 rollback |
| 專案角色 | 開發團隊在後台的角色：owner、admin、editor、viewer；與終端使用者的角色（`roles` 資料表）是兩套身分 |
| 網站（Site） | 由 cga-mcp 部署到 Cloudflare 的前端網站，靜態（Pages）或 SSR（Workers） |
| cga-mcp | CGA 的 MCP 伺服器與命令列工具，讓 AI 工具操作專案 |
| presigned URL | 有時效的簽名網址，用於直接上傳或下載 S3 檔案 |
| CSR／SSR | Client-Side Rendering（靜態網站，部署到 Cloudflare Pages）／Server-Side Rendering（部署到 Cloudflare Workers）；兩種網站都支援，建立後類型固定 |

## 註解標籤速查 [#註解標籤速查]

| 標籤 | 套用位置 | 作用 | 詳見 |
| --- | --- | --- | --- |
| `@type=encode` | 欄位 | bcrypt 加密 | [註解系統](/docs/annotations/column-types) |
| `@type=auto_createdtime` | 欄位 | 建立時自動填入時間 | [註解系統](/docs/annotations/column-types) |
| `@type=auto_updatedtime` | 欄位 | 更新時自動填入時間 | [註解系統](/docs/annotations/column-types) |
| `@type=auto_set_user_id` | 欄位 | 由 JWT 自動填入目前使用者 id | [註解系統](/docs/annotations/column-types) |
| `@type=admin_only` | 欄位 | 非 admin 的寫入被靜默剝除 | [註解系統](/docs/annotations/column-types) |
| `@owner_can_set` | 欄位 | 搭配 `admin_only`，讓資料擁有者把欄位改成指定的值 | [註解系統](/docs/annotations/column-types) |
| `@type=atomic` | 欄位 | 生成 `adjust` 端點 | [原子操作](/docs/atomic) |
| `@oso` | 資料表／欄位 | ABAC 權限規則 | [權限](/docs/annotations/permissions) |
| `@validate` | 欄位 | 欄位驗證 | [註解系統](/docs/annotations/validation-and-output) |
| `@alias` | 欄位 | API JSON 欄位改名 | [註解系統](/docs/annotations/validation-and-output) |
| `@rule=hide` | 欄位 | 回應隱藏欄位 | [註解系統](/docs/annotations/validation-and-output) |
| `@default_filter` | 欄位 | 列表強制過濾，不可覆蓋 | [註解系統](/docs/annotations/validation-and-output) |
| `@public_methods` | 資料表 | 指定動作免 token | [註解系統](/docs/annotations/permissions) |
| `@webhooks` | 資料表 | 資料變動時觸發 webhook | [進階 API](/docs/advanced-api) |
| `@vector_searchable` | 欄位 | 向量相似度搜尋 | [進階 API](/docs/advanced-api) |

## 本文件提到的 HTTP 狀態碼 [#本文件提到的-http-狀態碼]

| 狀態碼 | 常見情境 |
| --- | --- |
| 409 | `adjust` 時庫存不足 |
| 429 | 超過方案的 API Rate Limit |
