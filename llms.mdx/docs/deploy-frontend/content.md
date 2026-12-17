# 部署前端網站

- URL: https://revetw.github.io/cga-docs/docs/deploy-frontend
- Summary: 用 AI 工具搭配 cga-mcp 做網站並部署到 Cloudflare（靜態或 SSR）：流程、限制、版本與回滾，以及自訂網域。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

本頁說明如何把前端網站發佈到網路上。CGA 的做法分成兩步：先在你自己的電腦上建置（build）網站，再由 cga-mcp 部署到 Cloudflare。後台的「網站」頁則用來查看部署紀錄、綁定自訂網域或刪除網站。

| 項目 | 說明 |
| --- | --- |
| 做網站 | 用 AI 工具（Claude Code、Cursor 等）搭配 cga-mcp，串接專案的 API |
| 部署 | 由 AI 透過 cga-mcp 發佈；平台不執行任何 build，也不經手你的檔案 |
| 管理 | 後台側邊欄「網站」：部署紀錄、自訂網域、刪除 |

<Note title="Web Builder 已停用">
  先前的 Web Builder（視覺化編輯網頁）已經停用，舊網址會導到「網站」頁（`/sites`）。請改用本頁介紹的流程建立與部署網站。
</Note>

## 網站類型 [#網站類型]

| 類型 | 部署到 | 適合 |
| --- | --- | --- |
| 靜態網站（`csr`） | Cloudflare Pages | 純前端（例如 Vite + React build 出來的檔案） |
| 伺服器端渲染（`ssr`） | Cloudflare Workers | 需要在伺服器端產生頁面的網站 |

網站建立後，**類型就固定**，之後不能改。預設網址由 Cloudflare 提供（靜態網站是 `*.pages.dev`）。新網站的網址用專案短代號加網站名稱組成（測試站會加 `t-` 前綴，例如 `t-xwgxt23u-salon.pages.dev`），不再是完整的專案 ID。

## 運作方式 [#運作方式]

<Mermaid
  chart={`sequenceDiagram
  participant A as AI 工具（cga-mcp）
  participant P as CGA 平台
  participant C as Cloudflare
  A->>A: 在本機 build 網站
  A->>P: deploy/init（網站名稱、檔案數量與大小）
  P-->>A: 只能上傳到這個網站的短時效憑證
  A->>C: 直接上傳檔案
  A->>P: deploy/commit（檔案清單、標頭與轉址）
  P->>C: 建立部署
  P-->>A: 這次部署的專屬網址`}
/>

- 平台的 Cloudflare 金鑰**不會**交給你；你拿到的憑證只能上傳到那個網站，且有時效。
- 每次部署都有專屬網址，不會被之後的部署覆蓋；正式網址指向「目前版本」。
- 可以回滾到先前的某次部署。
- 網站內容分 dev 與 prod 兩個環境，各自計算數量。

<Important title="網站的檔案全部公開">
  build 出來的檔案任何人都看得到，**不要放任何密鑰**。專案的 API Key 是公開金鑰，可以放；使用者的 token 與第三方服務的金鑰不行（第三方金鑰由伺服器持有，見[第三方服務整合](/docs/integrations)）。
</Important>

## 限制 [#限制]

| 項目 | 上限 |
| --- | --- |
| 每個專案的網站數量 | 不限 |
| 網站名稱 | 小寫英文字母、數字與連字號，最長 20 字，開頭與結尾必須是英數 |
| 單次部署的檔案數 | 20,000 個 |
| 單一檔案大小 | 25 MB |
| 單次部署的總大小 | 500 MB |
| `_headers`、`_redirects` | 各 64 KB |
| 部署頻率 | 每個網站每小時最多 30 次 |
| 刪除網站、回滾 | 刪除限專案擁有者或管理員 |

SSR 網站另外有 Worker 程式壓縮後的大小上限：10 MB。SSR 的伺服器端程式從 `env.CGA_API_BASE_URL` 取得 API 網址（這個值**已經包含 `/api`**，不要再自己加一次）。

## 先決條件 [#先決條件]

- 已安裝 cga-mcp 並登入，見[給 AI 與工具的整合指引](/docs/ai-reference)。
- 專案已部署 API（網站要呼叫它）。
- 你的 AI 工具已連到 cga-mcp。

## 程序 [#程序]

<Steps>
<Step>

### 安裝並連接 cga-mcp [#安裝並連接-cga-mcp]

後台「MCP 與 Skill」頁有可直接複製的指令。見[給 AI 與工具的整合指引](/docs/ai-reference)。

</Step>
<Step>

### 請 AI 做網站 [#請-ai-做網站]

對 AI 說明需求並指定專案，例如：「用 Vite + React 做一個網站，串接專案 `<專案 ID>` 的 API，build 完部署到 dev。」AI 會讀取專案的 Swagger 來串接。

</Step>
<Step>

### 部署到 dev 並驗證 [#部署到-dev-並驗證]

部署完成後，網站會出現在後台「網站」頁。用預設網址在瀏覽器測試。

</Step>
<Step>

### 部署到正式環境 [#部署到正式環境]

dev 測好後，請 AI 部署到 prod。部署或修改**正式環境前，AI 一定會先請你同意**。

</Step>
<Step>

### （選用）綁定自訂網域 [#選用綁定自訂網域]

見下方。

</Step>
</Steps>

## 部署紀錄、回滾與刪除 [#部署紀錄回滾與刪除]

在「網站」頁展開某個網站可以看到：

| 資訊 | 說明 |
| --- | --- |
| 版本與最後部署時間 | 目前網站的版本 |
| 部署紀錄 | 每次部署的時間、狀態、專屬網址，並標示哪一個是「目前版本」 |
| 刪除 | 網站**立即下線**，所有部署紀錄一併刪除，**無法復原**；限專案擁有者或管理員 |

部署、回滾、刪除都會寫入操作紀錄（audit log）。

## API 的 CORS [#api-的-cors]

網站的瀏覽器程式要呼叫專案 API，網域必須在 API 的 CORS 允許來源中：

- 專案 API 預設已允許 `https://*.pages.dev`，靜態網站不需要另外設定；SSR 網站的預設網域也已預設允許。
- 你綁定的自訂網域會自動加進專案的 CORS 允許來源；解除網域時一併移除。

## 自訂網域 [#自訂網域]

在「網站」頁為某個網站綁定自己的網域：

| 項目 | 說明 |
| --- | --- |
| 方案 | 需要支援自訂網域的方案（與 API 自訂網域共用同一個開關） |
| 數量 | 每個專案（dev、prod 各自）最多 3 個網站網域 |
| 網域格式 | 只能用**子網域**（例如 `www.example.com`）；根網域（`example.com`）無法設定 `CNAME` |
| 憑證 | 自動核發 HTTPS 憑證 |

<Steps>
<Step>

### 綁定 [#綁定]

輸入子網域，按「綁定網域」。

</Step>
<Step>

### 設定 DNS [#設定-dns]

頁面會顯示要新增的 DNS 記錄（類型、名稱、值，可複製）。到你的 DNS 服務商新增這筆 `CNAME`。

</Step>
<Step>

### 等待生效 [#等待生效]

狀態會從「等待 DNS／憑證」變成「已啟用」，通常幾分鐘，最久約一小時。

</Step>
</Steps>

<Important title="DNS 在 Cloudflare 時要設為 DNS only">
  如果你的 DNS 放在 Cloudflare，那筆 `CNAME` 要設為 DNS only（灰色雲朵）。開啟代理（橘色雲朵）會一直卡在「等待」狀態。
</Important>

解除網域時，網站會立即停止回應這個網域，網域也會從 API 的 CORS 允許來源中移除，之後可以重新綁定。

## API 自訂網域 [#api-自訂網域]

要把你自己的網域連到專案的 API（例如 `api.example.com`），在企業設定的「API 自訂網域」分頁操作：

<Steps>
<Step>

### 要求憑證 [#要求憑證]

輸入網域，按「要求憑證」。平台會為你核發 SSL 憑證。

</Step>
<Step>

### 設定 DNS [#設定-dns-1]

在 DNS 服務商新增畫面上顯示的 CNAME 記錄，名稱與內容必須完全一致，用來驗證所有權。

</Step>
<Step>

### 驗證 [#驗證]

DNS 生效可能需要幾分鐘。按「驗證 DNS」，成功後網域就綁定到 API。

</Step>
</Steps>

綁定後會列在「已啟用的 API 網域」，可直接造訪。

<Note title="購買網域目前不開放">
  後台的「購買新網域」頁暫時隱藏，舊的 `/domains` 網址會導向「網站」頁。需要網域請自行向網域註冊商購買。
</Note>

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="網站頁是空的？">

網站要由 AI 透過 cga-mcp 部署後才會出現。確認 cga-mcp 已登入、已連到你的 AI 工具，並指定了正確的專案。

</Accordion>
<Accordion title="部署被拒絕？">

可能超過限制：檔案數或大小超限、名稱不合規則，或一小時內部署超過 30 次。

</Accordion>
<Accordion title="網站呼叫 API 被 CORS 擋下？">

預設的 `*.pages.dev` 已允許。如果是自訂網域，確認它已成功綁定（狀態為「已啟用」）。

</Accordion>
<Accordion title="自訂網域一直是「等待 DNS／憑證」？">

檢查 `CNAME` 的名稱與值是否與頁面顯示的完全一致；如果 DNS 在 Cloudflare，確認已設為 DNS only。

</Accordion>
<Accordion title="綁定自訂網域被擋？">

確認方案支援自訂網域、輸入的是子網域而不是根網域，且沒有超過每個專案 3 個網站網域。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [給 AI 與工具的整合指引](/docs/ai-reference)
- [檔案儲存](/docs/file-storage)
- [認證、角色與 2FA](/docs/auth)
- [Showcase：小型電商](/docs/showcase/ecommerce)
