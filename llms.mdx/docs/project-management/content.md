# 專案與環境

- URL: https://revetw.github.io/cga-docs/docs/project-management
- Summary: 建立專案、dev 與 prod 兩個環境、選擇專案，以及專案的角色如何對應到 API 的身分。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

專案（Project）是 CGA 管理資源的基本單位。每個專案都擁有獨立的資料庫、API、工作流、檔案、成員與安全金鑰，專案之間完全隔離。本章說明如何登入後台、建立專案、在開發與正式環境之間切換，以及後台角色與專案 API 角色之間的對應。

| 概念 | 說明 |
| --- | --- |
| 專案 | 擁有成員、設定、API Key 與獨立的 JWT 密鑰 |
| 環境 | 每個專案有 **dev（開發）** 與 **prod（正式）** 兩個環境，資料與設定分開；dev 專案的 ID 以 `dev-` 開頭 |
| 擁有者 | 建立專案的人，擁有最高權限 |

## 登入後台 [#登入後台]

後台使用 Google 或 GitHub 帳號登入。登入後會進入「選擇專案」頁：

- 專案列表顯示專案名稱與最後修改時間，部署中會顯示「部署中」。
- 「邀請列表」顯示別人邀請你加入的專案，可接受或拒絕。
- 選擇專案後，系統會自動以你在該專案的角色登入管理介面。

<Note title="權限不足">
  如果提示沒有取得該專案 API Key 的權限，請聯絡專案擁有者為你開啟權限。
</Note>

## 建立專案 [#建立專案]

按「新增專案」，依三個步驟完成：

<Steps>
<Step>

### 專案資訊 [#專案資訊]

| 欄位 | 說明 |
| --- | --- |
| 專案名稱 | 例如「我的線上商店」 |
| 伺服器建立區域 | 目前只開放 `us-east-1`（N. Virginia） |

</Step>
<Step>

### 管理員設定 [#管理員設定]

設定 **Admin Panel 密碼**（至少 8 個字元，需輸入兩次確認）。可以按「一鍵產生」產生 16 碼的強密碼，產生後請立刻保存，之後看不到。

</Step>
<Step>

### 建立進度 [#建立進度]

平台初始化專案的基礎設施，**有預備資源時通常 30 秒內完成，沒有時大約需要 5 分鐘**。進度會依實際階段顯示；失敗或等太久時會提示原因，卡住的專案可以刪除。完成後會直接進入「MCP 與 Skill」頁，顯示歡迎與下一步。

</Step>
</Steps>

專案建立後，可以到 [市集](/docs/marketplace) 套用資料庫範本或「完整方案」（例如電商加綠界付款、預約系統）快速開始。

<Important title="先選區域">
  伺服器區域在建立時決定，之後不能更改。目前可選的區域只有 `us-east-1`。
</Important>

## dev 與 prod 環境 [#dev-與-prod-環境]

| 方案 | 環境 |
| --- | --- |
| Free | 沒有線上環境，只有開發環境 |
| Hobby、Pro、Business | 開發與線上環境**分開** |

在頂部切換「開發環境／線上環境」：

- 開發環境用於設計與測試；
- 線上環境（prod）在後台是**唯讀**的（資料維護的 SQL Console 不顯示），要透過 API 與部署流程變更；
- 第一次部署正式環境時，系統會提示「建立並部署生產環境」，依目前的 dev 內容建立。

之後的變更用[正式環境部署計畫](/docs/schema-designer/save-and-checks)，先看清楚會改什麼、會刪什麼資料。

頂部的「API 文件」選單可開啟目前專案與環境的 RESTful API（Swagger，`https://{API 網域}/swagger/index.html`）、GraphQL Playground，以及 WebSocket 說明與測試視窗。

<Note title="腳手架更新提醒">
  CGA 平台會持續改進產生的程式碼（腳手架）。如果專案（開發或線上）部署的不是最新版，頁首會顯示「立即更新」的提示；有權限的成員（檢視者除外）按下後，平台會先重新部署開發環境，成功後線上環境用同一個版本。沒有權限的成員會看到「請聯絡專案擁有者或管理員更新」。
</Note>

## 角色如何對應到 API 的身分 [#角色如何對應到-api-的身分]

後台的資料維護等功能，是以**你的專案角色**去呼叫專案 API，所以 [`@oso`](/docs/annotations/permissions) 規則同樣適用：

| 專案角色 | 在專案 API 中的角色（`actor`） |
| --- | --- |
| 擁有者（owner） | `admin` |
| 管理員（admin） | `admin` |
| 編輯者（editor） | `admin` |
| 檢視者（viewer） | 唯讀角色 `cga_console_viewer`（可讀取所有資料，不能寫入） |

這與你應用程式的終端使用者（`user` 等）是**兩套不同的身分**，見[角色與權限](/docs/auth/roles)。後台成員只管理後台的存取，不會在專案的 `users` 資料表建立帳號。

## 刪除專案 [#刪除專案]

在專案列表可以刪除專案，需二次確認，**無法復原**。**只有專案擁有者**能刪除專案。

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="專案一直在「部署中」？">

建立專案或部署需要幾分鐘。部署（含建置）完成前不能再次部署；如果長時間沒有變化，請查看[監控與紀錄](/docs/project-management/monitoring)或聯絡支援。

</Accordion>
<Accordion title="找不到專案？">

確認登入的是正確的帳號；被邀請的專案要先在「邀請列表」接受。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [成員與角色](/docs/project-management/members)
- [專案設定](/docs/project-management/settings)
- [方案與帳單](/docs/project-management/plans-and-billing)
