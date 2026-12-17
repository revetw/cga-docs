# 認證、角色與 2FA

- URL: https://revetw.github.io/cga-docs/docs/auth
- Summary: 專案 API 的登入、註冊、token 換發、API Key 與第三方登入流程。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

本章說明專案 API 內建的會員認證機制：使用者如何註冊與登入、token 如何使用與換發，以及角色與權限如何決定使用者能做什麼。如果你正在串接前端的登入流程，本章是主要的參考資料。

認證機制由下列部分組成：

- 以 JWT 作為存取憑證，分為 access token 與 refresh token。
- 以 API Key 保護尚未取得 token 的端點，例如登入與註冊。
- 角色與權限由資料庫的 `users`、`roles`、`user_roles` 資料表，搭配 [`@oso` 註解](/docs/annotations/permissions)決定。
- 可選的兩步驟驗證（TOTP），詳見[兩步驟驗證](/docs/auth/two-factor)。

<Note title="API Key 屬於公開金鑰">
  API Key 的作用是擋下完全沒有身分的請求，例如大量的自動註冊，因此不是機密，可以放在前端程式碼中。真正需要妥善保護的是使用者的 access token 與 refresh token。
</Note>

## 運作方式 [#運作方式]

<Mermaid
  chart={`sequenceDiagram
  participant C as 前端
  participant A as 專案 API
  C->>A: POST /api/auth/register（X-API-KEY）
  A-->>C: 201 使用者
  C->>A: POST /api/auth/login（X-API-KEY）
  A-->>C: access_token + refresh_token
  C->>A: GET /api/posts（Authorization: Bearer access）
  A-->>C: 資料
  C->>A: POST /api/auth/refresh（refresh_token）
  A-->>C: 新的 access_token`}
/>

### 端點 [#端點]

| 端點 | 認證 | 說明 |
| --- | --- | --- |
| `POST /api/auth/register` | `X-API-KEY` | 註冊 |
| `POST /api/auth/login` | `X-API-KEY` | 登入，取得 token |
| `POST /api/auth/refresh` | refresh token | 以 refresh token 換發新的 access token |
| `POST /api/auth/logout` | `X-API-KEY` | 登出 |
| `GET /api/users/me` | Bearer token | 目前登入者的資料，另含 `two_factor_enabled`（是否已啟用兩步驟驗證） |
| `POST /api/auth/forgot-password` | — | 發起重設密碼（寄送驗證碼） |
| `GET /api/auth/{provider}/login` | — | 第三方登入入口（OAuth） |
| `GET`／`POST /api/auth/{provider}/callback` | — | 第三方登入回呼（Apple 使用 `POST`） |
| `POST /api/auth/{provider}/token` | `X-API-KEY` | 以授權碼換取第三方的 access token（例如 LINE） |
| `POST /api/auth/2fa/*` | 依端點而異 | 見[兩步驟驗證](/docs/auth/two-factor) |

### 註冊 [#註冊]

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "X-API-KEY: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"account": "new@example.com", "password": "password123"}'
```

| 欄位 | 規則 |
| --- | --- |
| `account` | 必填；Email 或 E.164 國際電話格式（例如 `+886912345678`） |
| `password` | 必填；至少 8 個字元 |

- 成功回 `201`；帳號已存在回 `409`。
- 新使用者會自動獲得 `user` 角色（角色 id 4）。

### 登入 [#登入]

```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "X-API-KEY: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"account": "new@example.com", "password": "password123"}'
```

```json
{
  "code": 200,
  "message": "OK",
  "data": {
    "access_token": "eyJhbGciOi...",
    "refresh_token": "eyJhbGciOi..."
  }
}
```

- 帳號或密碼錯誤回 `401`。
- 同時會設定一個 `access_token` Cookie（`HttpOnly`、`Secure`），供瀏覽器直接使用。
- 已啟用 2FA 的使用者不會直接拿到 token，見[兩步驟驗證](/docs/auth/two-factor)。

### 使用 access token [#使用-access-token]

私有端點在 `Authorization` 標頭帶 Bearer token：

```bash
curl http://localhost:8080/api/users/me \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

伺服器先從 `Authorization` 標頭取 token；沒有時，再從 `access_token` Cookie 取。

### 換發 token [#換發-token]

access token 過期後，用 refresh token 換新的：

```bash
curl -X POST http://localhost:8080/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "eyJhbGciOi..."}'
```

回傳新的 `access_token`。refresh token 無效或過期回 `401`，使用者需要重新登入。

### Refresh token 的撤銷 [#refresh-token-的撤銷]

下列情況，舊的登入會失效、不能再用 refresh token 換新的 access token：

- 使用者**修改密碼**之後，修改前簽發的登入（含 refresh token）都失效；
- 帳號被**停用或刪除**。

已簽發的 access token 是無狀態的，要等到期才失效（預設 120 分鐘，可在[專案設定](/docs/project-management/settings)調整），撤銷只影響用 refresh token 換新的 access token。功能上線前簽發、沒有狀態戳記的舊 refresh token，仍會照常使用到自然過期（最多 7 天）。

### Token 內容與時效 [#token-內容與時效]

- JWT 中包含使用者 id 與角色 `roles`，權限判斷就是依據這些角色。
- access token 與 refresh token 使用各自的密鑰，時效由企業設定（`JWTExpiration`、`JWTRefreshExpiration`）決定。

### 其他登入方式 [#其他登入方式]

| 方式 | 說明 |
| --- | --- |
| OAuth | `GET /api/auth/{provider}/login`，支援 Google、GitHub、Facebook、LINE、Apple；完成後導回你設定的 redirect 網址，並把 `access_token` 與 `refresh_token` 放在網址的 **`#fragment`**（`#access_token=...&refresh_token=...`），**不是** query。前端要讀 `location.hash`，取得後立刻清掉網址。Apple 的 callback 使用 `POST`。已啟用 2FA 的使用者見[兩步驟驗證](/docs/auth/two-factor) |
| 忘記密碼 | `POST /api/auth/forgot-password`，帶 `account`（Email 或電話），系統產生**驗證碼**並寄送給使用者；使用者用這個驗證碼當作 `password` 登入，就會被設為新密碼 |

## 先決條件 [#先決條件]

- 專案的 schema 中有 `users` 資料表（預設 schema 已包含 `users`、`roles`、`user_roles`）。
- 已取得專案的 API Key，見[總覽](/docs)。

## 程序 [#程序]

<Steps>
<Step>

### 建立 users [#建立-users]

使用預設 schema，或自行建立。`password_hash` 欄位要標 `@type=encode @rule=hide`，並用 `@oso` 設定權限。

</Step>
<Step>

### 註冊與登入 [#註冊與登入]

呼叫 `register` 建立使用者，再 `login` 取得 token。

</Step>
<Step>

### 呼叫私有端點 [#呼叫私有端點]

帶 `Authorization: Bearer <access_token>`。

</Step>
<Step>

### 設定權限規則 [#設定權限規則]

在資料表加上 [`@oso`](/docs/annotations/permissions)，驗證不同角色的行為。

</Step>
<Step>

### （選用）啟用 2FA [#選用啟用-2fa]

見[兩步驟驗證](/docs/auth/two-factor)。

</Step>
</Steps>

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="呼叫 login／register 回 401「api key is required」？">

這兩個端點必須帶 `X-API-KEY` 標頭，且值要與專案的 API Key 相符。缺少回 `api key is required`，不符回 `invalid api key`。

</Accordion>
<Accordion title="帶了 token 還是 401？">

確認格式是 `Authorization: Bearer <token>`（Bearer 後有空格），且 token 沒有過期。過期請用 `refresh` 換發。

</Accordion>
<Accordion title="403？">

token 有效但角色不被資料表的 `@oso` 規則允許。檢查[權限規則](/docs/annotations/permissions)。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [角色與權限](/docs/auth/roles)
- [兩步驟驗證](/docs/auth/two-factor)
- [權限 @oso](/docs/annotations/permissions)
- [自動生成的 API](/docs/generated-api)
