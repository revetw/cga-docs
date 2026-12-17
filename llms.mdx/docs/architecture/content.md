# 運作原理

- URL: https://revetw.github.io/cga-docs/docs/architecture
- Summary: schema 如何變成 API：資料庫是唯一的真實來源，平台從資料表結構與 COMMENT 註解產生 REST、GraphQL、WebSocket 與 Swagger。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

本頁說明 CGA 如何把一份資料庫結構變成可呼叫的 API，以及各個元件之間的分工。閱讀後你會知道修改資料表或註解之後，平台實際做了哪些事，這對排查部署與權限問題特別有幫助。

CGA 由三個部分協作：

| 部分 | 做什麼 |
| --- | --- |
| 後台主控台 | 你操作的介面：Schema 設計器、資料維護、工作流、檔案儲存、網站、MCP 與 Skill |
| 平台服務 | 帳號、專案與成員、設計驗證、部署、方案與帳單 |
| 程式碼產生器 | 讀取你的 PostgreSQL 結構，產生專案專屬的 API |

<Note title="平台服務與專案 API 是兩個不同的後端">
  平台服務負責 CGA 主控台本身的運作；專案 API 則是由程式碼產生器依你的資料表產生，也就是你的應用程式實際呼叫的對象。兩者的網域、認證與權限互不相通，閱讀本手冊時請留意區分。
</Note>

## 從 schema 到 API [#從-schema-到-api]

<Mermaid
  chart={`flowchart LR
  A[Schema 設計器<br/>畫表·關聯·註解] --> B[(PostgreSQL<br/>結構 + COMMENT)]
  B --> C[解析<br/>欄位·型別·主鍵·外鍵·註解]
  C --> D[轉換<br/>決定型別與必填欄位]
  D --> E[套用範本<br/>產生程式碼]
  E --> F[專案 API<br/>REST·GraphQL·WS·Swagger]`}
/>

1. **設計**：在 Schema 設計器 畫資料表、關聯，並以欄位或資料表的 `COMMENT` 寫入註解。儲存時平台驗證[設計規則](/docs/schema-designer)並算出與上一版的差異；按「部署」才會套用到資料庫（見[儲存、檢查與部署](/docs/schema-designer/save-and-checks)）。
2. **解析**：產生器查詢 PostgreSQL 的欄位、型別、主鍵、唯一約束、外鍵與 `COMMENT`，並解析 `@validate`、`@alias`、`@rule`、`@oso`、`@vector_searchable` 等[註解](/docs/annotations)。
3. **轉換**：把資料表結構轉成產生用的模型，例如決定欄位的型別、哪些欄位在建立時選填。
4. **產生**：套用範本，輸出 `Repository → Service → Handler` 分層的專案 API。

### 設計原則 [#設計原則]

下列三個原則解釋了 CGA 為什麼這樣設計，也有助於預測平台的行為。

| 原則 | 說明 |
| --- | --- |
| 資料庫即真實來源 | 行為、驗證、權限都定義在 `COMMENT`；修改註解，API 隨之更新 |
| 約定優於配置 | 被處理的資料表必須有主鍵；重複性工作由產生器處理 |
| 一份規格，多種協定 | REST、GraphQL、WebSocket 共用同一套資料規則與權限 |

## 一個專案的組成 [#一個專案的組成]

- **專案（Project）**：多租戶系統的核心資源，擁有成員、設定與獨立的安全金鑰。
- **環境**：`dev` 與 `prod` 的基礎設施分開管理。
- **安全**：每個專案有自己的 API Key、JWT 密鑰與 refresh 密鑰及時效，彼此隔離。
- **子網域前綴**：建立專案時自動產生唯一的 8 碼字串，用於專案網址。

## 相關資源 [#相關資源]

- [設計資料表](/docs/schema-designer)
- [註解系統](/docs/annotations)
- [自動生成的 API](/docs/generated-api)
- [術語表](/docs/glossary)
