# 專案設定

- URL: https://revetw.github.io/cga-docs/docs/project-management/settings
- Summary: Public API Key 與 CORS、JWT 密鑰與時效、第三方（OAuth）登入設定，以及 API 自訂網域。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

專案設定集中了與整個專案有關的設定（後台畫面上這個頁面叫「企業設定」），包括公開 API Key、跨來源請求（CORS）、JWT、社群登入與自訂網域。其中多項設定會影響已上線的應用，變更前請先確認影響範圍。設定頁有下列分頁：

| 分頁 | 內容 |
| --- | --- |
| 通用設定 | 企業名稱、統一編號、顯示語言 |
| 成員管理 | 見[成員與角色](/docs/project-management/members) |
| API Key | Public API Key 與 CORS 允許來源、JWT 密鑰與時效、webhook 簽章密鑰 |
| 認證設定 | 第三方（OAuth）登入 |
| API 自訂網域 | 把自己的網域連到 API |
| 訂閱與帳單 | 見[方案與帳單](/docs/project-management/plans-and-billing) |

## Public API Key [#public-api-key]

用於前端或客戶端呼叫「還沒有 token」的端點（`login`、`register`）。

- 第一次使用時按「產生 Public API Key」。
- 為了安全，重新整理頁面後金鑰會再次隱藏。
- API Key 是公開金鑰，可以放在前端；見[總覽](/docs)。

<Important title="重新產生會讓舊金鑰立即失效">
  重新產生 Public API Key 後，**舊金鑰立刻失效**，所有使用它的應用程式都會中斷。先確認每個應用程式都準備好更新。
</Important>

## CORS 允許來源 [#cors-允許來源]

控制哪些前端網域可以攜帶 Cookie 呼叫你的 API。

- 一行輸入一個網域，或以逗號分隔。
- 必須是完整網址，只接受 `http` 或 `https`（例如 `https://your-frontend.com`、`http://localhost:3000`）；**不能有空值**（例如多餘的逗號），也**不能使用萬用字元** `*`，否則儲存會回 `400`。
- 部署在 `*.pages.dev` 的網站已預設允許；為網站綁定自訂網域時會自動加入，見[部署前端網站](/docs/deploy-frontend)。

## JWT 設定 [#jwt-設定]

| 設定 | 說明 |
| --- | --- |
| JWT Secret Key、Refresh Secret Key | 簽發與刷新 token 的密鑰 |
| JWT Expiration（分鐘） | access token 的有效期限，例如 `120` |
| JWT Refresh Expiration（小時） | refresh token 的有效期限，例如 `168` |

<Important title="重新產生密鑰會讓所有使用者登出">
  重新產生 JWT Secret 後，所有現有 token 立即失效，**所有終端使用者必須重新登入**。只在密鑰外洩等必要時才做。
</Important>

時效必須是大於 0 的數字。見[認證流程](/docs/auth)。

JWT 密鑰預設以遮蔽顯示，不會直接顯示在畫面上，頁面上也有外洩風險的警告：密鑰一旦外洩，任何人都能偽造登入 token。

## Webhook 簽章密鑰 [#webhook-簽章密鑰]

在「API Key」分頁可以產生 webhook 簽章密鑰（以 `whsec_` 開頭）。設定後，[`@webhooks`](/docs/advanced-api#webhooks) 送出的請求會帶上 `X-CGA-Signature` 標頭，接收端可以驗證請求確實來自你的專案。只有 owner 與 admin 能查看與產生。既有專案第一次查看時才會產生密鑰，並在下一次部署後生效（在那之前會顯示「待生效」）。

## 第三方（OAuth）登入 [#第三方oauth登入]

在「認證設定」開啟終端使用者的登入方式：

| 方式 | 說明 |
| --- | --- |
| Email | 允許用 Email 與密碼登入（預設） |
| Google、GitHub、LINE、Apple、Facebook | 允許用對應帳戶登入 |

設定某個 OAuth 方式：

<Steps>
<Step>

### 取得憑證 [#取得憑證]

到該服務的開發者控制台建立應用程式，取得 Client ID 與 Client Secret（設定視窗有「如何取得憑證？」的說明）。

</Step>
<Step>

### 填寫 [#填寫]

在設定視窗填入 Client ID、Client Secret，以及 Scope（權限範圍，以逗號分隔）。Apple 需要改提供 Team ID、Key ID 與 Private Key（P8 檔案內容）。

</Step>
<Step>

### 儲存並等待 [#儲存並等待]

儲存後，專案 API 會**重新部署，約 1–3 分鐘後生效**。刪除設定也一樣。

</Step>
</Steps>

- 修改登入設定限 owner 與 admin。
- 回應與介面會遮罩 Client Secret。
- 刪除某個登入方式後，使用者就無法再用該方式登入。

登入後的 token 流程與 OAuth 端點見[認證、角色與 2FA](/docs/auth)。

## API 自訂網域 [#api-自訂網域]

把你自己的網域連到專案 API（例如 `api.example.com`）：

<Steps>
<Step>

### 要求憑證 [#要求憑證]

輸入網域，按「要求憑證」，平台核發 SSL 憑證。

</Step>
<Step>

### 設定 DNS [#設定-dns]

在 DNS 服務商新增畫面上顯示的 CNAME 記錄，名稱與內容必須與表格完全一致。

</Step>
<Step>

### 驗證 [#驗證]

DNS 生效可能需要幾分鐘。按「驗證 DNS」，成功後網域綁定到 API，列在「已啟用的 API 網域」。

</Step>
</Steps>

需要方案支援自訂網域。這與網站的自訂網域是兩件事：網站網域在「網站」頁設定，見[部署前端網站](/docs/deploy-frontend)。

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="OAuth 登入設定儲存了卻沒有生效？">

儲存後需要約 1–3 分鐘重新部署。確認 Client ID、Secret 與回呼設定正確，且你是 owner 或 admin。

</Accordion>
<Accordion title="CORS 儲存失敗？">

每個來源必須是完整網址（含 `https://` 或 `http://`），不能有空值（例如多餘的逗號）或萬用字元 `*`。

</Accordion>
<Accordion title="更換 Public API Key 之後前端壞了？">

舊金鑰立即失效。把新金鑰更新到所有使用它的前端與 AI 工具的 Skill 檔。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [認證、角色與 2FA](/docs/auth)
- [部署前端網站](/docs/deploy-frontend)
- [成員與角色](/docs/project-management/members)
