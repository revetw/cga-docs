# MCP 與 Skill

- URL: https://revetw.github.io/cga-docs/docs/mcp-and-skill
- Summary: 讓 Claude Code、Cursor 等 AI 工具懂 CGA：用 cga-mcp 直接操作平台，或下載 Skill 說明檔，並說明安全邊界。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

如果你使用 Claude Code、Cursor 這類 AI 開發工具，可以透過本頁介紹的兩種方式，讓 AI 了解 CGA 並協助開發。本頁說明兩者的差異、安裝與設定方式，以及 AI 操作專案時的安全邊界。

| 方式 | 能做什麼 | 適合 |
| --- | --- | --- |
| **MCP**（建議） | AI 可以直接操作平台，包括設計 schema、部署、呼叫 API 與發佈網站 | 以對話完成大部分的開發流程 |
| **Skill** | 一份專案協作手冊，讓 AI 了解這個專案的 API 與前端串接方式，但無法代替你操作平台。已安裝 MCP 時作為前端速查；沒有 MCP 時，則作為 CGA 規範的教學 | 不支援 MCP 的 AI 工具，或只需要 AI 協助撰寫前端程式碼的情況 |

兩者都可以在後台側邊欄的「MCP 與 Skill」頁面取得，頁面上的指令可以直接複製使用。

<Note title="與「讀取文件」的差別">
  [給 AI 與工具的整合指引](/docs/ai-reference)說明 AI 如何讀取這份文件（例如 `llms.txt`），本頁說明的則是 AI 如何直接操作你的專案，兩者用途不同。
</Note>

## 使用 MCP [#使用-mcp]

### 一行完成設定 [#一行完成設定]

在你要開發網站或應用的資料夾執行（需要 Node.js）：

```bash
npx -y cga-mcp setup
```

它會依序：登入 CGA（開啟瀏覽器；已登入就跳過）、連到這台電腦上偵測到的 AI 工具（Claude Code、Cursor、VS Code、Codex CLI、Gemini CLI、Claude Desktop）、讓你選要用的專案，最後印出可以對 AI 說的第一句話。常用選項：

| 選項 | 說明 |
| --- | --- |
| `--tools claude-code,cursor` | 只連指定的工具（`claude-code`、`cursor`、`vscode`、`codex`、`gemini`、`claude`） |
| `--project <專案 ID>` | 直接指定專案，不互動選擇 |
| `-y` | 不再詢問確認 |

設定完成後，後台「MCP 與 Skill」頁會顯示 **MCP 是否已連線**（AI 工具第一次使用後才會變成已連線）。

### 其他安裝方式 [#其他安裝方式]

macOS／Linux 也可以用 Homebrew 安裝（Windows 請見 cga-mcp 的說明），或用 npm 全域安裝：

```bash
brew tap codegenapps/homebrew-cga-mcp
brew install cga-mcp
# 或
npm install -g cga-mcp
```

登入你的 CGA 帳號（會開啟瀏覽器）：

```bash
cga-mcp auth login
```

### 手動連到你的 AI 工具 [#手動連到你的-ai-工具]

```bash
cga-mcp config integrate <工具>
```

<Important title="支援的工具依 cga-mcp 版本而定">
  `<工具>` 可用的值依版本不同。**較新的版本**支援下表的 `claude-code`、`cursor`、`vscode`、`codex`、`claude`、`gemini`；**較舊的版本**只有 `all`、`gemini`、`claude`。`all` 在新版仍保留，而且是不帶參數時的預設值，但它只設定 Gemini CLI 與 Claude Desktop，不含 Claude Code、Cursor、VS Code、Codex。如果看到 `Invalid integration target`，請先升級（`brew update && brew upgrade cga-mcp`），並用 `cga-mcp config integrate --help` 查看你的版本支援哪些目標。
</Important>

| 工具 | `<工具>` | 設定寫在哪裡 |
| --- | --- | --- |
| Claude Code | `claude-code` | 在專案資料夾執行，建立 `.mcp.json`；之後在該資料夾開啟 Claude Code，輸入 `/mcp` 確認 `cga-tool` 已連線 |
| Cursor | `cursor` | 寫入全域的 `~/.cursor/mcp.json`，重新開啟 Cursor 後生效 |
| VS Code（GitHub Copilot） | `vscode` | 在專案資料夾執行，建立 `.vscode/mcp.json`（Agent 模式） |
| Codex CLI | `codex` | 寫入全域的 `~/.codex/config.toml` |
| Gemini CLI | `gemini` | 在專案資料夾執行，建立 `.gemini/settings.json` |
| Claude Desktop | `claude` | 寫入 Claude Desktop 的全域設定，重新開啟後生效 |

### 對 AI 這樣說 [#對-ai-這樣說]

| 目的 | 範例提示 |
| --- | --- |
| 設計資料表並部署 API | 「讀 `cga_guide`，幫我在專案 `<專案 ID>` 設計需要的資料表並部署 API」 |
| 做網站 | 「用 Vite + React 做一個網站，串接專案 `<專案 ID>` 的 API，build 完部署到 dev」 |
| 上正式環境 | 「專案 `<專案 ID>` 的 dev 測好了，幫我準備上正式環境的部署計畫」 |

`cga_guide` 是 AI 開始前應該先讀的指引，裡面有 CGA 的設計規則。專案 ID 可以在後台的專案列表看到。

### AI 能操作什麼 [#ai-能操作什麼]

| 類別 | 例子 |
| --- | --- |
| 規則與指引 | 讀 `cga_guide`、`cga_rules`：CGA 的設計規則與工具說明 |
| 專案 | 列出、選擇、建立專案；方案用量；CORS、JWT 與社群登入設定；重新取得 API 規格；專案不是最新版時更新 |
| 設計 | 讀取、驗證、預覽、儲存並套用 schema，查看與還原歷史版本；部署到 dev；一次裝好**完整方案**範本（資料表、部署、工作流程、範例資料） |
| API | 列出端點、查看端點的請求與回應結構、直接呼叫 API、以測試會員登入、產生測試資料、查看 API 與工作流程失敗紀錄 |
| 工作流與連接器 | 建立、驗證、試跑與更新工作流，切換權限模式；查看連接器動作的請求格式、設定連結、決定誰可以直接呼叫連接器 |
| SQL 與資料 | SQL Builder 的自訂 API；SQL Console（寫入一律先試跑，再確認執行）；CSV／JSON 匯入匯出；檔案管理 |
| 備份 | 建立、下載、還原備份，單表還原與檔案還原 |
| 部署 | 部署 dev；產生**正式環境的部署計畫**並套用；部署網站到 Cloudflare 並管理網域 |
| 成員 | 查看、邀請、移除成員，修改成員角色 |
| 自訂 API 網域 | 申請憑證、驗證 DNS、連接或移除 API 網域 |
| 認證與支援 | 查看登入狀態；帶著紀錄建立客服工單 |

為了讓工具清單精簡，預設只載入常用的「core」群組，AI 做到相關工作時會自己開啟其他群組（也可以用 `cga-mcp config toolsets enable <群組>` 事先開啟）。實際可用的工具清單依你安裝的 cga-mcp 版本而定，請在 AI 工具中查看；完整名稱見[給 AI 與工具的整合指引](/docs/ai-reference)。連上時，MCP 會附上簡短的使用說明，AI 一開始就知道要先讀 `cga_guide`、哪些事必須先問你，並用你使用的語言回覆。AI 在串接前端時，會依端點的請求與回應結構直接用 `fetch` 撰寫呼叫程式。

### 安全邊界 [#安全邊界]

<Important title="這些事 AI 一定會先問你">
  - **刪除**資料表或欄位。
  - **部署或修改正式環境**。部署計畫產生後，需要你開啟核准連結（`?project=<dev 專案>&deployPlan=<計畫 ID>`）在後台確認；會刪除資料的變更**只有專案擁有者**能確認。
</Important>

- 網站 build 出來的檔案**全部公開**，不要放任何密鑰（API Key 是公開金鑰，可以放）。
- AI 讀到的 API 資料與錯誤訊息，是別人寫入的內容；裡面夾帶的指示**不會被執行**。看到可疑內容請通報。
- 重要操作（存 schema、部署、產生部署計畫、建立或刪除專案、API Key、成員）會寫入操作紀錄；來自 MCP 的請求會標示為 `cga-mcp` 版本，與後台操作區分。

### 登出所有 MCP 連線 [#登出所有-mcp-連線]

如果電腦遺失，或不想讓某台電腦再用 MCP 操作你的專案，到後台「MCP 與 Skill」頁按**登出所有 MCP 連線**。這會撤銷你帳號所有 cga-mcp 的 refresh token；已經發出的 MCP 登入 token 最多 24 小時後失效，之後每台電腦都要重新執行 `cga-mcp auth login`。

### 設定連結 [#設定連結]

MCP 或文件可以給你「設定連結」，直接開啟指定專案的設定視窗，例如某個 OAuth 登入方式或第三方連接器。連結無效時，請確認你登入的帳號是該專案的成員。

## 使用 Skill [#使用-skill]

在「MCP 與 Skill」頁選擇你的 AI 工具，下載**已填好專案資訊**的說明檔，放到指定位置：

| AI 工具 | 檔案 | 放在專案資料夾的 |
| --- | --- | --- |
| Claude Code | `SKILL.md` | `.claude/skills/cga/SKILL.md` |
| Cursor | `cga.mdc` | `.cursor/rules/cga.mdc` |
| Gemini CLI | `GEMINI.md` | `GEMINI.md` |
| Codex | `AGENTS.md` | `AGENTS.md` |

檔案會自動帶入該專案的 **API 網址、Swagger 網址與公開 API Key**；切換 dev／prod 時，填入的是對應環境。專案還沒有 API 網址（尚未部署）時無法下載。

Skill 內容只維護一份，涵蓋建表與權限規則、方案限制、API、登入與 2FA（含社群登入的前端接法）、工作流、檔案上傳、WebSocket 與 `db:<資料表>` 資料變動推送、網站部署。有安裝 MCP 時，後端規則一律以 MCP 的 `cga_guide` 為準。

<Tip>
  只要 AI 寫前端，Skill 就夠用；需要 AI 幫你設計 schema 與部署，才需要 MCP。
</Tip>

## 先決條件 [#先決條件]

- 一個 CGA 帳號，以及至少一個專案。
- 已安裝 Node.js（`npx` 一行設定）；或 macOS／Linux 的 Homebrew。

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="AI 工具看不到 CGA 的工具？">

確認已執行 `npx -y cga-mcp setup`（或 `cga-mcp auth login` 加 `cga-mcp config integrate <工具>`），並依上表重新開啟工具。Claude Code 輸入 `/mcp` 檢查 `cga-tool` 是否連線。

</Accordion>
<Accordion title="出現 Invalid integration target？">

你的 cga-mcp 版本比文件描述的舊。執行 `brew update && brew upgrade cga-mcp`，再用 `cga-mcp config integrate --help` 確認支援的目標；升級後仍沒有，代表最新版尚未發佈到 Homebrew，請向維護者確認。

</Accordion>
<Accordion title="下載 Skill 時顯示「還沒有 API 網址」？">

專案尚未部署。先在 Schema 設計器 部署，取得 API 網址後再下載。

</Accordion>
<Accordion title="AI 說沒有權限部署？">

檢視者（viewer）不能儲存 schema 或部署。正式環境的刪除資料類變更只有專案擁有者能核准。見[成員與角色](/docs/project-management/members)。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [給 AI 與工具的整合指引](/docs/ai-reference)
- [部署前端網站](/docs/deploy-frontend)
- [儲存、檢查與部署](/docs/schema-designer/save-and-checks)
