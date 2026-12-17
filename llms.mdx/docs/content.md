# 總覽

- URL: https://revetw.github.io/cga-docs/docs
- Summary: 建立心智模型與全書地圖，是後面所有章節的地基。
- Product: CodeGenApps (CGA)

## 本手冊的內容 [#本手冊的內容]

CodeGenApps（以下簡稱 CGA）是一個後端平台：你在資料庫中定義資料表與註解，平台依此產生完整的後端 API。本手冊說明如何設計資料表、用註解表達規則、部署，以及串接前端與 AI 工具，適合第一次接觸 CGA 的開發者、產品負責人，以及需要了解平台行為細節的維護者。

## 運作方式 [#運作方式]

CGA 的核心概念是：**後端的規格就是資料庫的結構**。使用上分為三步：

1. 在 Schema 設計器 設計資料表與關聯。
2. 在資料表與欄位的 `COMMENT` 中，以註解標籤描述行為、驗證與權限。
3. 部署後，平台產生對應的 REST、GraphQL 與 WebSocket API，並附上 Swagger 文件。

因此修改資料表或註解之後重新部署，API 的行為就會跟著改變。路由、驗證與權限都不需要另外撰寫程式碼，也是 CGA 與一般後端即服務（BaaS）產品最主要的差別。後續章節都圍繞這個概念展開。

## 建議的閱讀順序 [#建議的閱讀順序]

下圖是建議的閱讀順序，每一步都建立在前一步之上。已熟悉某個環節的讀者，可以直接跳到需要的章節。

<Mermaid
  chart={`flowchart LR
  A[設計資料表] --> B[註解<br/>行為·安全]
  B --> C[生成 API<br/>REST·GraphQL·WS]
  C --> D[認證·角色·2FA]
  D --> E[原子·工作流]
  E --> F[資料維護·檔案]
  F --> G[部署前端]
  G --> H[Showcase 實戰]`}
/>

## 開始之前 [#開始之前]

開始閱讀前，請先準備好：

- 一個 CGA 帳號，以及至少一個專案。
- 了解每個專案有 **dev（開發）** 與 **prod（正式）** 兩個環境，資料與設定彼此獨立。建議先在 dev 驗證，再部署到 prod。
- 專案的公開 API Key，可在企業設定中取得。

<Note title="API Key 不是機密">
  API Key 屬於公開金鑰，用來辨識呼叫端，並擋下完全沒有身分的請求（例如 `login`、`register` 這類尚未取得 token 的端點），可以放在前端程式碼中。真正需要保護的是使用者的 access token 與 refresh token，詳見[認證、角色與 2FA](/docs/auth)。
</Note>

## 後台模組速覽 [#後台模組速覽]

後台側邊欄的主要模組：

| 模組 | 管什麼 | 詳見 |
| --- | --- | --- |
| Dashboard | 方案用量、API 指標、API 呼叫與工作流程失敗紀錄 | [監控與紀錄](/docs/project-management/monitoring) |
| Schema 設計器 | 視覺化設計資料表與關聯 | [設計資料表](/docs/schema-designer) |
| Data Manage | 後台瀏覽、編輯、匯入匯出資料；SQL 轉 API | [資料維護](/docs/data-management) |
| File Storage | 上傳與管理檔案 | [檔案儲存](/docs/file-storage) |
| Workflow | 視覺化串接 API 成業務流程 | [工作流引擎](/docs/workflow) |
| 網站 | 管理 AI 透過 cga-mcp 部署的網站與自訂網域 | [部署前端網站](/docs/deploy-frontend) |
| 市集 | 資料庫結構範本與第三方服務連接器 | [市集](/docs/marketplace) |
| 備份與還原 | 資料庫的自動快照、手動備份與還原 | [備份與還原](/docs/project-management/backups) |
| MCP 與 Skill | 讓 AI 工具操作專案或理解專案 | [MCP 與 Skill](/docs/mcp-and-skill) |

企業設定（成員、API Key、登入方式、方案與帳單）見[專案管理](/docs/project-management)。

## 接下來 [#接下來]

<Cards>
  <Card title="設計資料表" href="/docs/schema-designer" description="從第一張表開始" />
  <Card title="註解系統" href="/docs/annotations" description="CGA 的靈魂" />
  <Card title="Showcase 實戰" href="/docs/showcase" description="看功能如何協作" />
</Cards>
