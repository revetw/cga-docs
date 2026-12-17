# 給 AI 與工具的整合指引

- URL: https://revetw.github.io/cga-docs/docs/ai-reference
- Summary: 如何讓 AI 助理與自動化工具讀取這份文件，以及如何用 MCP 與 Swagger 對接 CGA 專案。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

這份文件的設計目標之一，是讓 AI 助理能準確理解 CGA。每個頁面都是獨立、事實導向的內容，並提供多種機器可讀的存取方式。

## 讀取文件 [#讀取文件]

| 方式 | 用途 |
| --- | --- |
| `/llms.txt` | 專案摘要加上所有頁面的標題、說明與連結，適合作為入口 |
| `/llms-full.txt` | 全部頁面的完整 Markdown，適合一次放進脈絡 |
| `/llms.mdx/docs/{頁面路徑}/content.md` | 單一頁面的 Markdown，例如 `/llms.mdx/docs/atomic/content.md`；文件首頁是 `/llms.mdx/docs/content.md` |
| 頁面上的「複製 Markdown」 | 手動貼給 AI 助理 |
| `/sitemap.xml` | 所有頁面清單 |

每份 Markdown 開頭都有 `URL` 與 `Summary`，單獨拿到一頁也能知道來源。

```bash
# 取得單頁 Markdown
curl https://<你的文件網域>/llms.mdx/docs/atomic/content.md
```

<Note title="要讓 AI 操作專案？">
  這一頁說明 AI 如何讀文件與對接 API。要讓 AI 工具直接設計 schema、部署與發佈網站，見 [MCP 與 Skill](/docs/mcp-and-skill)。
</Note>

## 對接專案 API [#對接專案-api]

文件說明概念與慣例；某個專案**實際的端點與欄位**以該專案的 live Swagger 為準：

| 項目 | 位置 |
| --- | --- |
| Swagger UI | `/swagger/index.html` |
| OpenAPI JSON | `/swagger/doc.json` |
| 公開端點 | `/api/public/*`（`@public_methods` 指定的動作，免 token） |
| 私有端點 | `/api/*`（需 `Authorization: Bearer <token>`） |
| 免 token 的認證端點 | 帶 `X-API-KEY` 標頭（API Key 是 public key） |

### 使用 MCP 伺服器 [#使用-mcp-伺服器]

CGA 提供 MCP（Model Context Protocol）伺服器（cga-mcp），讓 AI 助理直接操作平台。以 cga-mcp 1.15.0 為例，工具名稱一律是 snake_case（1.14.0 起統一並鎖定，較舊的版本有 `api_listEndpoints` 這類駝峰命名）。

為了讓工具清單保持精簡，**預設只載入「core」工具群組**，其他群組（connectors、domains、files、production、settings、site、sql、team、workflows、backups）要用 `cga_toolsets` 開啟（AI 會依任務自己開）：

| 類別 | 工具 | 用途 |
| --- | --- | --- |
| 指引 | `cga_guide`、`cga_rules`、`cga_toolsets` | CGA 的設計規則、註解規則；`cga_toolsets` 開啟或關閉工具群組。AI 開始前應先讀 `cga_guide` |
| 專案 | `projects_list`、`projects_get`、`projects_create`、`projects_update`、`projects_use`、`projects_delete`、`projects_deploy`、`projects_refresh_spec` | 管理與切換專案、重新部署、重新取得 API 規格 |
| | `projects_usage`、`projects_cors`、`projects_jwt`、`projects_auth_configs`、`projects_auth_setup`、`projects_auth_remove` | 方案用量、CORS、JWT 時效、社群登入設定（金鑰請使用者到後台填，不在對話中輸入） |
| | `projects_api_key`、`projects_regenerate_api_key` | 查看或重新產生公開 API Key |
| Schema | `schema_get`、`schema_validate`、`schema_preview`、`schema_save`、`schema_apply`、`schema_versions`、`schema_restore` | 讀取、驗證、預覽、儲存並套用資料表設計，歷史版本與還原 |
| | `schema_templates`、`schema_install_template` | 範本；`schema_install_template` 一次裝好完整方案（資料表、部署、工作流程、範例資料） |
| 部署 | `deploy_start`、`deploy_status`、`deploy_prod_plan`、`deploy_prod_apply` | 部署開發環境；產生並套用正式環境的部署計畫；查看進度 |
| API | `api_endpoints`、`api_endpoint_schema` | 列出端點、取得單一端點的請求與回應結構 |
| | `api_call`、`api_login`、`api_test_data`、`api_logs`、`api_canvas_url` | 直接呼叫 API、以測試會員登入、產生測試資料、查看請求與工作流程失敗紀錄、產生設計器的匯入連結 |
| 工作流程 | `workflows_list`、`workflows_get`、`workflows_create`、`workflows_update`、`workflows_validate`、`workflows_run`、`workflows_copy_to_prod`、`workflows_delete`、`workflows_set_permission` | 工作流程管理、試跑、複製到正式環境；權限模式只能用 `workflows_set_permission` 切換（改成系統權限要使用者確認，公開端點另需額外確認） |
| 連接器 | `connectors_catalog`、`connectors_list`、`connectors_describe`、`connectors_setup`、`connectors_set_roles`、`connectors_delete` | 連接器目錄與動作的請求格式、設定連結、誰可以直接呼叫、刪除 |
| SQL | `sql_api_list`、`sql_api_create`、`sql_api_update`、`sql_api_delete`、`sql_api_copy_to_prod` | SQL Builder 的自訂 API |
| | `sql_preview`、`sql_dry_run`、`sql_exec` | 預覽 `SELECT`、試跑寫入（回滾）、SQL Console（寫入一律先試跑，再用同一句 SQL 確認執行） |
| 資料與檔案 | `data_export`、`data_import`、`files_list`、`files_upload`、`files_delete`、`files_move` | CSV／JSON 匯入匯出、檔案管理 |
| 備份 | `backups_list`、`backups_create`、`backups_delete`、`backups_download`、`backups_restore`、`backups_restore_table`、`backups_restore_file`、`backups_file_versions` | 資料庫備份、整個還原、單表還原、檔案還原 |
| 網站 | `site_deploy`、`site_status`、`site_list`、`site_rollback`、`site_delete`、`site_domains_add`、`site_domains_remove`、`site_domains_status` | 部署與管理網站、網域 |
| 自訂 API 網域 | `domains_add`、`domains_verify`、`domains_status`、`domains_remove` | 申請憑證、驗證 DNS、連接與移除 API 網域 |
| 成員 | `members_list`、`members_invite`、`members_remove`、`members_update_role`、`invitations_list`、`invitations_accept`、`invitations_delete` | 成員、角色與邀請 |
| 認證與支援 | `auth_status`、`auth_login_command`、`auth_logout`、`support_ticket` | 登入狀態、登入指令、登出、建立客服工單 |

實際清單依你安裝的 cga-mcp 版本與已開啟的群組而定，在 AI 工具中查看。見 [MCP 與 Skill](/docs/mcp-and-skill)。

<Tip>
  建議流程：先 `cga_guide` 讀規則，用 `projects_use` 選定專案，再用 `api_endpoints` 與 `api_endpoint_schema` 探索端點，依端點的請求與回應結構直接用 `fetch` 寫前端的呼叫程式。
</Tip>

### 生成 API 的慣例 [#生成-api-的慣例]

| 項目 | 慣例 |
| --- | --- |
| 回應 | 統一的 envelope 包裝 |
| 認證 | JWT（`Authorization: Bearer`）與 `X-API-KEY` |
| 列表參數 | `page`、`pageSize`、`sort`、`filter`、`q`、`expand`、`meta`、`groupBy` |
| 批次與複合主鍵 | 有專屬路由 |
| GraphQL | 與 REST 共用權限 |

詳見[自動生成的 API](/docs/generated-api)。

## 給 AI 撰寫者的提醒 [#給-ai-撰寫者的提醒]

如果你是協助撰寫或修改這份文件的 AI 助理，請先讀專案根目錄的 `AGENTS.md`，裡面有頁面結構、用語與驗證規則。

## 相關資源 [#相關資源]

- [運作原理](/docs/architecture)
- [術語表](/docs/glossary)
- [自動生成的 API](/docs/generated-api)
