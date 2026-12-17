# 兩步驟驗證（2FA）

- URL: https://revetw.github.io/cga-docs/docs/auth/two-factor
- Summary: 與 Google Authenticator 相容的 TOTP 兩步驟驗證：啟用條件、端點、登入流程與防護機制。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

CGA 內建兩步驟驗證（TOTP），與 Google Authenticator 等驗證器 App 相容。使用者啟用後，登入時除了密碼，還需要輸入 App 上顯示的 6 位數驗證碼。本頁說明啟用條件、相關端點與登入流程，以及遺失裝置時的處理方式；建議至少為具有管理權限的帳號啟用。

## 啟用條件 [#啟用條件]

只要 `users` 資料表有 `totp_secret` 欄位，產生 API 時就會自動產生 2FA 端點與兩步驟登入流程。預設 schema 已包含此欄位。

```sql
"totp_secret" VARCHAR(255),
COMMENT ON COLUMN "users"."totp_secret" IS 'TOTP 金鑰（空=未啟用、有值=已啟用）@rule=hide @type=admin_only';
```

<Important title="舊專案需要補欄位">
  如果你的 `users` 資料表沒有 `totp_secret`，系統偵測不到，**完全不會產生 2FA 相關程式碼**。請先加上這個欄位與註解，再儲存並部署。
</Important>

| 欄位語意 | 說明 |
| --- | --- |
| 空值 | 該使用者未啟用 2FA |
| 有值 | 已啟用 2FA |
| `@rule=hide` | 金鑰不會出現在任何 API 回應 |
| `@type=admin_only` | 非 `admin` 經一般 CRUD（REST、GraphQL、WebSocket）寫入的值會被靜默剝除。一般使用者只能透過下面的 2FA 專屬端點變更 |

## 端點 [#端點]

Swagger 的標籤是 `2fa`。

| 端點 | 認證 | 說明 |
| --- | --- | --- |
| `POST /api/auth/2fa/setup` | Bearer | 產生新金鑰，回傳 `secret` 與 `otpauth_url`（前端用來畫 QR Code）。**此步尚未啟用**。驗證器 App 顯示的發行者（issuer）是**專案名稱**，沒有名稱時才用 API 網域 |
| `POST /api/auth/2fa/activate` | Bearer | 帶 `secret` 與驗證器 6 碼；驗證成功才寫入並正式啟用。已啟用時回 `409`，需先停用 |
| `POST /api/auth/2fa/disable` | Bearer | 帶目前的 6 碼確認本人，成功後清空金鑰、停用 |
| `POST /api/auth/2fa/login` | `X-API-KEY` | 兩步驟登入的第二步 |

驗證碼欄位 `code` 必須是 6 位數字。

## 兩步驟登入流程 [#兩步驟登入流程]

<Mermaid
  chart={`sequenceDiagram
  participant C as 前端
  participant A as 專案 API
  C->>A: POST /api/auth/login（帳號 + 密碼）
  A-->>C: mfa_required: true + mfa_token（短效）
  C->>A: POST /api/auth/2fa/login（mfa_token + 6 碼）
  A-->>C: access_token + refresh_token`}
/>

啟用 2FA 的使用者，`POST /api/auth/login` 密碼正確時**不再直接發 token**，改回：

```json
{
  "code": 200,
  "message": "OK",
  "data": {
    "mfa_required": true,
    "mfa_token": "eyJhbGciOi..."
  }
}
```

前端再帶 `mfa_token` 與驗證器 App 上的 6 碼，呼叫第二步：

```bash
curl -X POST http://localhost:8080/api/auth/2fa/login \
  -H "X-API-KEY: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"mfa_token": "eyJhbGciOi...", "code": "123456"}'
```

成功後回傳正式的 `access_token` 與 `refresh_token`。

- `mfa_token` 是短效 token（簽發時效 5 分鐘）。
- 沒有啟用 2FA 的使用者，行為完全不變：一次登入就拿到 token。
- **OAuth 登入**與工作流中的 `UsersService.Login` 也一律走 `mfa_token` 兩步流程。OAuth 的 redirect 會在網址的 `#fragment` 帶 `mfa_required=true&mfa_token=...`（與 token 一樣放在 `#` 後面，不是 query）；前端讀到 `mfa_required` 時，改走第二步 `2fa/login`。

## 防護機制 [#防護機制]

`disable` 與 `login` 的驗證碼檢查有以下防護：

| 機制 | 說明 |
| --- | --- |
| 錯誤鎖定 | 同一使用者**連續錯誤 5 次**，鎖定 5 分鐘，回 `429` |
| 防重放 | 已使用過的驗證碼，在有效期內不可再次使用 |

<Note title="多副本部署">
  錯誤計數與防重放的狀態存放在單一行程的記憶體。多個副本部署時，各副本各自計數。
</Note>

## 使用方法 [#使用方法]

### 使用者啟用 2FA [#使用者啟用-2fa]

<Steps>
<Step>

### 登入並呼叫 setup [#登入並呼叫-setup]

用 access token 呼叫 `POST /api/auth/2fa/setup`，取得 `secret` 與 `otpauth_url`。

</Step>
<Step>

### 掃描 QR Code [#掃描-qr-code]

前端把 `otpauth_url` 畫成 QR Code，使用者用 Google Authenticator 掃描。

</Step>
<Step>

### 呼叫 activate [#呼叫-activate]

使用者輸入 App 顯示的 6 碼，前端送 `secret` 與 `code` 到 `POST /api/auth/2fa/activate`。成功後 2FA 即啟用。

</Step>
</Steps>

### 後台強制停用 [#後台強制停用]

使用者無法登入（例如遺失手機）時，admin 可以在 [Data Manage](/docs/data-management) 的 `users` 資料表，對該使用者使用「**停用 2FA**」（清空其 `totp_secret`）強制停用。

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="沒有產生 /auth/2fa 端點？">

確認 `users` 資料表有 `totp_secret` 欄位，並在加欄位後儲存並部署。

</Accordion>
<Accordion title="activate 回 409？">

該使用者已啟用 2FA。需要先以 `disable` 停用，再重新 `setup`。

</Accordion>
<Accordion title="輸入正確的驗證碼卻失敗？">

檢查手機時間是否準確（TOTP 依賴時間），以及同一個驗證碼是否已經用過。連續錯誤 5 次會鎖定 5 分鐘（`429`）。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [認證、角色與 2FA](/docs/auth)
- [角色與權限](/docs/auth/roles)
- [特殊欄位 @type](/docs/annotations/column-types)
