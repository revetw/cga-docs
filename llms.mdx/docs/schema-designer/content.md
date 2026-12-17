# 設計資料表

- URL: https://revetw.github.io/cga-docs/docs/schema-designer
- Summary: 用 Schema 設計器 在畫布上畫資料表與關聯，不寫 SQL。這張圖是之後所有 API 的唯一來源。
- Product: CodeGenApps (CGA)

## 功能 [#功能]

Schema 設計器 是設計資料庫結構的視覺化畫布。你可以在畫布上新增資料表、設定欄位並拉出關聯線，不需要撰寫 SQL。本章說明畫布的操作方式、設計時必須遵守的規則，以及存檔前的檢查。

畫布上的設計是後續所有 API 的依據：CGA 會讀取其中的欄位、型別、主鍵、外鍵與 `COMMENT` 註解，產生 REST、GraphQL、WebSocket 與 Swagger 文件。因此資料表一旦調整，重新部署後 API 也會隨之改變。

<Note title="與註解系統的分工">
  本章專注在資料表本身的設計。欄位的行為、驗證與權限規則，則在下一章的[註解系統](/docs/annotations)中說明。
</Note>

## 畫布介面一覽 [#畫布介面一覽]

在側邊欄選「Schema 設計器」（路徑 `/designer`）進入。畫布右側的面板（PostgreSQL）有五個分頁：

| 分頁 | 用途 |
| --- | --- |
| 資料表（Tables） | 新增資料表、編輯欄位、索引、聯合唯一約束、欄位註解與權限 |
| 關聯（Relationships） | 檢視與編輯關聯：基數、更新時／刪除時的行為 |
| 區域（Areas） | 畫一塊色塊把相關的資料表圈起來，只影響版面 |
| 註解（Notes） | 在畫布上貼便條，只影響版面；畫面上也叫「註解」，但和資料表的 `COMMENT` 註解（`@type` 等）不同 |
| 型別（Types） | 自訂複合型別（見下方說明） |

<Note title="Areas 與 Notes 只影響版面">
  區域與畫布上的註解便條只是整理工具，不會產生任何資料庫結構。
</Note>

<Important title="PostgreSQL 沒有「列舉」分頁，也請勿使用「型別」分頁">
  - 列舉（ENUM）：直接在欄位上設定，沒有獨立的列舉分頁。見[欄位型別](/docs/schema-designer/field-types)。
  - 自訂型別：「型別」分頁雖然存在，但 CGA 的型別清單與儲存驗證**不包含自訂型別**，欄位使用它會得到 `TYPE_UNSUPPORTED` 而無法儲存。
</Important>

<Mermaid
  chart={`flowchart LR
  subgraph C[畫布：拖拉資料表與關聯線]
    T1[資料表 users]
    T2[資料表 posts]
    T2 -.外鍵.-> T1
  end
  subgraph P[右側面板分頁]
    direction TB
    A1[資料表] --- A2[關聯] --- A3[區域] --- A4[註解便條] --- A5[型別]
  end
  C --- P`}
/>

### 工具列 [#工具列]

畫布上方的工具列：

| 功能 | 說明 |
| --- | --- |
| 縮放、符合視窗 | 放大、縮小，或讓整張圖符合視窗 |
| 搜尋並定位資料表 | 輸入名稱，自動捲動並放大到該資料表 |
| 復原、重做 | 還原或重做編輯 |
| 新增資料表、區域、註解便條 | 在畫布上新增 |
| 儲存 | 儲存目前的圖，旁邊顯示最後儲存時間 |
| 從來源匯入 | 見[其他建立方式](#其他建立方式) |
| 版本 | 「記錄版本」把目前的圖存成一個版本，之後可以查看與還原 |
| 活動記錄 | 查看這張圖的編輯活動 |

右側面板上方可以切換三種檢視：資料表分頁、SQL 檢視與 DBML 檢視。SQL 與 DBML 檢視是**唯讀**的，顯示目前這張圖對應的內容並提供複製按鈕，**不能在這裡編輯**；要修改請回到分頁介面。畫面也可以顯示「問題」面板，列出目前偵測到的問題。

### 資料表層級的設定 [#資料表層級的設定]

雙擊資料表，或在資料表上按右鍵：

| 項目 | 說明 |
| --- | --- |
| 編輯 | 名稱、顏色、描述、欄位、索引與聯合唯一約束 |
| 權限設定 | 以介面設定 [`@oso`](/docs/annotations/permissions)：選角色、操作（新增、讀取、更新、刪除），並可加上「當前使用者 ID」的條件。系統核心資料表（`users`、`roles`、`user_roles`）的權限已鎖定 |
| 設定 Webhooks | 設定資料表建立（C）、更新（U）、刪除（D）的**前置**與**後置** Webhook 網址，見[進階 API 能力](/docs/advanced-api) |
| 設定預設過濾條件 | 為列表 API 強制加上不可覆蓋的條件，對應 [`@default_filter`](/docs/annotations/validation-and-output) |
| 設定為 Public | 選擇要對未登入者開放的方法（`GET`、`POST`、`PUT`、`DELETE`），對應 [`@public_methods`](/docs/annotations/permissions) |

<Important title="設定為 Public 的限制">
  - **系統核心資料表不能設為 Public。**
  - 資料表只要有欄位標了 `@type=auto_set_user_id`（需要登入者身分），就**不能設為 Public**，要先移除該欄位的設定。
  - 設定公開的方法等於讓任何人免登入就能呼叫，介面也會提示這點。
</Important>

修改資料表名稱時，Designer 會提醒這會影響該表的 API 路徑，且對已有資料的表是**破壞性變更**。

## 技術：畫布如何變成資料庫 [#技術畫布如何變成資料庫]

- 每張資料表對應 PostgreSQL 的一張表。
- 按儲存時，伺服器驗證你的圖、與上一版比對產生遷移 SQL；再按「部署」才會套用到資料庫並重新產生 API（見[儲存、檢查與部署](/docs/schema-designer/save-and-checks)）。
- 部署後，產生器從資料庫反向讀取結構（欄位、型別、主鍵、外鍵、`COMMENT`），產生專案的 API（見[運作原理](/docs/architecture)）。
- 資料表、欄位、關聯、註解全都以資料庫為準，所以資料庫即真實來源。

### 設計規則 [#設計規則]

儲存時，伺服器會依以下規則驗證（完整清單見[儲存、檢查與部署](/docs/schema-designer/save-and-checks)）：

| 規則 | 說明 |
| --- | --- |
| 主鍵 | **每張表都必須有名為 `id`、型別 `INTEGER`、自增的單一主鍵**。`UUID` 與 `TEXT` 不可當主鍵（`UUID` 可當一般欄位） |
| 命名 | 表名與欄位名只能用英文字母、數字、底線，不能以數字開頭，最長 63 字；建議一律小寫 snake_case |
| 避免的名稱 | SQL 保留字與 Go 關鍵字（例如 `user`、`order`、`type`）可能造成產生或查詢失敗 |
| 表名後綴 | 表名不可以 `_test` 結尾 |
| 系統表 | `users`、`roles`、`user_roles` 不可修改、刪除或重建；要擴充使用者資料請新增表（例如 `user_profiles`），以 `user_id` 關聯 `users.id` |
| 存取控制 | 沒有 `@oso` 的表，全部端點公開、不需登入 |

<Important title="只支援單一 id 主鍵">
  `scaffold` 的程式碼產生器本身能處理複合主鍵，但 Designer 儲存時的驗證要求每張表都是單一 `id INTEGER` 主鍵，使用複合主鍵會被擋下（`PK_INVALID`）。多對多關係請用有自己 `id` 的中介表，再用兩個外鍵欄位連到兩邊。
</Important>

### 欄位選項 [#欄位選項]

欄位列上有名稱、型別、「可為空」與「主鍵」；展開該欄位的詳細設定還可以設定：

| 選項 | 說明 |
| --- | --- |
| 主鍵 | 設為主鍵（必須是 `id`） |
| 可為空 / 不允許空值 | 對應 `NOT NULL` |
| 唯一值 | 對應 `UNIQUE`；多個欄位的組合唯一用「聯合唯一約束」 |
| 自動遞增 | 序號欄位 |
| 預設值 | 對應 `DEFAULT`，必須符合欄位型別 |
| 檢查條件 | 對應 `CHECK` |
| 宣告陣列 | 讓欄位成為該型別的陣列（PostgreSQL） |
| 大小 | 例如 `VARCHAR` 長度、`VECTOR` 維度 |
| 精確度 | `DECIMAL`／`NUMERIC` 以「大小, 位數」設定 |
| 值 | `ENUM` 欄位的可選值，可用逗號批次輸入 |
| 向量搜尋設定 | `VECTOR` 欄位的索引類型與距離度量 |
| 註解 | 見下方 |

資料表層級另外有索引與聯合唯一約束。

### 欄位註解編輯器 [#欄位註解編輯器]

欄位的註解不需要手寫：註解編輯器把 [`@` 標籤](/docs/annotations)包成選項：

| 區塊 | 設定 |
| --- | --- |
| 欄位描述 | 一般說明文字 |
| 別名（`@alias`） | API 的 JSON 欄位名稱 |
| 規則（`@rule`） | 顯示或不顯示（`hide`） |
| 特殊類型（`@type`） | `encode`、自動建立時間、自動更新時間、由 token 帶入使用者 id（`auto_set_user_id`）、僅管理員可寫入（`admin_only`，可搭配 `@owner_can_set`）、原子增減（`atomic`） |
| 驗證規則（`@validate`） | 新增驗證規則並填入參數 |

### 選填欄位：NULL 與 DEFAULT [#選填欄位null-與-default]

API 的「建立」請求哪些欄位必填，是由資料表結構自動決定的：

- 允許 `NULL` 的欄位 → 選填。
- **非主鍵、且有 `DEFAULT` 的欄位 → 選填**（即使標了 `NOT NULL`）。
- 其餘 → 必填。

例如 `is_active BOOLEAN NOT NULL DEFAULT true`：建立使用者時不傳這個欄位也可以，資料庫會自動帶入 `true`。當你沒有傳值時，CGA 會把這個欄位從 `INSERT` 中完全省略，讓資料庫預設值生效，不會被零值（`false`、`0`、空字串）蓋掉；批次建立也一樣。

<Important title="要把欄位設成「預設為 false／0」，請用 DEFAULT，不要靠前端補值">
  只有「真的沒有傳」才會觸發預設值。如果前端自己送出 `false`，那就是寫入 `false`。
</Important>

## 先決條件 [#先決條件]

- 已有 CGA 帳號，並建立或選擇一個專案。
- 知道目前要編輯的是 `dev` 還是 `prod` 環境。

## 程序 [#程序]

<Steps>
<Step>

### 進入 Schema 設計器 [#進入-schema-設計器]

在側邊欄選「Schema 設計器」，並確認右上角選對了專案（儲存時會寫入該專案）。

</Step>
<Step>

### 新增資料表並命名 [#新增資料表並命名]

按「新增資料表」，替它取名。表名不可重複，也不可空白。

</Step>
<Step>

### 加欄位、選型別 [#加欄位選型別]

按「新增欄位」，輸入欄位名稱，從下拉選單選型別。可用型別見[欄位型別](/docs/schema-designer/field-types)。

</Step>
<Step>

### 設定主鍵 [#設定主鍵]

勾選「主鍵」：`id`、`INTEGER`、自動遞增。

</Step>
<Step>

### 拉外鍵關聯線 [#拉外鍵關聯線]

把一個欄位左側的藍色小圓點，拖到另一張表的欄位上放開。細節見[關聯](/docs/schema-designer/relationships)。

</Step>
<Step>

### 存檔 [#存檔]

按儲存，伺服器驗證並保存；等約 20 秒差異計算完成後，按「部署」讓變更生效。見[儲存、檢查與部署](/docs/schema-designer/save-and-checks)。

</Step>
</Steps>

完成後的圖大致是這樣（「拉關聯線」那一步產生 `posts.user_id → users.id`）：

<Mermaid
  chart={`erDiagram
  users ||--o{ posts : "user_id"
  users {
    int id PK
    string account
  }
  posts {
    int id PK
    string title
    string content
    int user_id FK
    timestamptz created_at
  }`}
/>

### 其他建立方式 [#其他建立方式]

除了手動畫，Designer 還能從現有內容開始（工具列的「從來源匯入」）：

| 方式 | 說明 |
| --- | --- |
| 貼上 SQL | 貼上建表的 DDL，解析成畫布 |
| 上傳 `.sql` 檔 | 拖放或選擇 SQL 檔案 |
| 從檔案匯入 | 匯入 CSV／Excel 並推導成資料表。預設啟用「AI 智慧翻譯與型別推斷」：把中文欄名自動翻成英文欄位，並保留中文當註解 |
| AI 生成 Schema | 由 AI 助手產生 schema，再開啟 `/designer/:aiHistoryID` 加到目前畫布 |
| 市集範本 | 到 [市集](/docs/marketplace) 選擇資料庫結構範本，加到目前的圖 |
| AI／MCP 的設計器連結 | AI 工具（cga-mcp）會給你一條連結，打開後把設計的資料表加到目前的畫布；資料表名稱與現有的重複時會中止匯入 |

<Note title="AI 的設計預覽">
  AI 在儲存前可以給你一條預覽連結。打開後，整份草稿以**唯讀**方式顯示，不會存檔，也沒有部署按鈕，只用來讓你確認 AI 設計的內容。
</Note>

匯入的內容一律會再經過[儲存時的驗證](/docs/schema-designer/save-and-checks)，所以主鍵、型別與命名都要符合規則。

<Note title="沒有「匯出」選單">
  目前沒有下載 SQL 或 DBML 的匯出功能。需要時，從右側面板的「SQL 檢視」或「DBML 檢視」複製內容。
</Note>

### 版本與唯讀 [#版本與唯讀]

- 版本：用「記錄版本」手動保存目前的圖，之後可查看與還原。
- **線上環境是唯讀的**：切到線上環境（prod）時，畫布不能拖曳、編輯，也不能部署。請在開發環境修改，再用部署計畫上線。
- **未儲存的變更**：ER 圖有未儲存的變更時，離開頁面會跳出提醒。部署到開發環境會被擋下（只會用最後儲存的版本）；部署到正式環境則會提示未儲存的變更不會包含在內。
- **多人同時編輯**：如果你開啟圖之後，別人（其他分頁、其他成員，或 AI／MCP）已經儲存了新版本，你的儲存會被**擋下而不會覆蓋**，並提示「重新載入最新版本」。請重新載入後再套用你的修改。

## 範例：users + posts [#範例users--posts]

要做一個「文章帶作者」的部落格，作者就是預設的 `users` 系統表：

1. 新增 `posts` 資料表。
2. 加入欄位：`id`（`INTEGER`、主鍵、自動遞增）、`title`（`VARCHAR`、不允許空值）、`content`（`TEXT`）、`user_id`（`INTEGER`，型別要與 `users.id` 一致）、`created_at`（`TIMESTAMPTZ`、預設 `now()`）。
3. 把 `posts.user_id` 的圓點拖到 `users.id`，確認關聯。
4. 在資料表註解加上 [`@oso`](/docs/annotations/permissions)，否則 `posts` 的 API 會是公開的。
5. 儲存，等差異計算完成後部署。

之後打 `GET /api/posts?expand=users`，每篇文章就會帶出它的作者；反過來 `GET /api/users/1?expand=posts` 會列出該使用者的文章。詳見[自動生成的 API](/docs/generated-api)。

<Note>
  下一步：[欄位型別](/docs/schema-designer/field-types)，了解每種型別在 API 裡長什麼樣子。
</Note>

## 相關資源 [#相關資源]

- [欄位型別](/docs/schema-designer/field-types)
- [關聯](/docs/schema-designer/relationships)
- [儲存、檢查與部署](/docs/schema-designer/save-and-checks)
- [註解系統](/docs/annotations)
- [運作原理](/docs/architecture)
