# 安全最佳實務

- URL: https://revetw.github.io/cga-docs/docs/security
- Summary: 上線前的安全檢查清單：公開表、權限規則、工作流特權、金鑰、CORS、JWT 與網站公開檔案。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

CGA 的安全相關規則分散在各個章節。本頁把最容易出問題的項目整理成一份檢查清單，建議在專案上線之前逐項確認；每一項都附有對應章節的連結，方便回頭查閱細節。

## 資料表與權限 [#資料表與權限]

<Important title="需要保護的資料表一定要加上 @oso">
  沒有 `@oso` 的資料表，其所有端點都會公開在 `/api/public/` 之下，不需要登入，任何人都可以讀寫。儲存時雖然會出現 `TABLE_PUBLIC` 警告，但不會阻止你儲存，所以請自行確認每一張需要保護的資料表都已設定。
</Important>

| 檢查 | 做法 |
| --- | --- |
| 每張表都有 `@oso` | 除非是刻意公開的資料 |
| 使用者只能存取自己的資料 | `user` 的讀、改、刪帶 `user_id eq actor.id` 條件，並用 `@type=auto_set_user_id` 自動填入擁有者，見[權限](/docs/annotations/permissions) |
| 只有部分動作公開 | 用 `@public_methods=["GET"]`，不要整表公開 |
| 敏感欄位不外洩 | 密碼、TOTP 金鑰等用 `@rule=hide`；密碼加 `@type=encode` |
| 使用者不能自己改的欄位 | `@type=admin_only`（例如 `is_active`、`role`），防止 mass assignment；需要讓擁有者做特定改變（如取消預約）時加 `@owner_can_set` |
| 庫存、點數 | `@type=atomic` 加 `admin_only`，只用 `adjust` 增減 |
| `@oso` JSON 寫對 | 格式錯誤會退回「只有 admin」，條件只支援「本表欄位 `eq` `actor.id`」 |

## 工作流是有特權的程序 [#工作流是有特權的程序]

<Important title="系統權限的工作流不檢查 @oso">
  工作流有兩種權限模式：**呼叫者權限**（新工作流預設）會套用 `@oso` 與 `admin_only`；**系統權限**的 `apiNode` 直接呼叫服務層，**不會套用 `@oso`**，也不會自動加上 owner-scoped 的條件與 `admin_only` 剝除。系統權限的工作流，誰能呼叫它，就能做它裡面的所有事。
</Important>

- 工作流端點預設**需要 token**；只有金流回呼這類必須公開的才關閉。
- 公開的工作流只做**必要**的寫入，並在最前面驗證來源（例如綠界的 `/ecpay/callback` 驗章）。
- 需要「只有某角色」或「只能動自己的資料」時，在流程內用 `conditionNode` 自己檢查；也可以用「限定可以呼叫的角色」直接擋掉不該呼叫的人，並用 `triggerNode.user` 取得可信的呼叫者身分。
- `transactionNode` 保證資料一致，不是權限機制。

## 金鑰與機密 [#金鑰與機密]

| 項目 | 說明 |
| --- | --- |
| Public API Key | 公開金鑰，可放前端；只擋掉「完全沒有身分」的請求 |
| 使用者 token | access／refresh token 不要寫進程式碼或公開的網站 |
| 第三方服務金鑰 | 由伺服器持有（市集 設定），**不要**放前端 |
| 網站檔案 | 部署的網站檔案**全部公開**，不要放任何密鑰 |
| JWT 密鑰 | 重新產生會讓所有使用者登出，只在外洩時做 |
| Public API Key 重新產生 | 舊金鑰立即失效，先更新所有用到它的應用程式 |
| 連接器的呼叫權限 | 連接器端點用的是你專案的金鑰，**預設只有 `admin` 能直接呼叫**；要開放給其他角色先想清楚（刷退、群發、寄信都會動到你的第三方帳號），會員要用的功能請經過工作流 |
| Webhook 簽章密鑰 | 用來驗證 `@webhooks` 與平台送出的請求來源；接收端要驗簽 |
| 後台登入 cookie | 只會送回平台自己的 API，不會送到你的專案 API（`*.cgapps.dev`），也不會帶進工作流 |

## 網路與前端 [#網路與前端]

- **CORS**：只允許你的前端網域（完整網址）；萬用字元 `*` 與空值會被儲存檢查擋下（`400`）。`*.pages.dev` 的網站已預設允許；自訂網域綁定後會自動加入。
- **SSRF**：`httpRequestNode` 與 Webhooks 會阻擋連到內網、私有網段與雲端 metadata，不要試圖繞過。
- **公開回呼端點**：金流等外部回呼無法帶 token，必須自己驗章。

## 帳號 [#帳號]

- 對高權限帳號（admin）啟用 [2FA](/docs/auth/two-factor)。
- 註冊密碼至少 8 個字元；OAuth 登入設定限 owner／admin 修改，密鑰會被遮罩。
- 定期檢視[專案成員](/docs/project-management/members)，移除不再需要的人；檢視者不能修改 schema 與部署。

## SQL 與管理工具 [#sql-與管理工具]

- **SQL Console** 專案角色 owner、admin、editor 都能寫入（只有檢視者 viewer 唯讀），**不經過** `@oso`、`admin_only` 與快取失效；只在必要時使用，`UPDATE`／`DELETE` 一定加 `WHERE`。
- **SQL 轉 API** 預設需要登入，改成公開時要確認風險；`@rule=hide` 欄位只能寫入、不能讀取。
- 資料維護以你的專案角色呼叫 API：owner、admin、editor 以 `admin` 身分，檢視者使用唯讀角色，只能讀取。

## 正式環境 [#正式環境]

- 正式環境在後台是**唯讀**的，變更用部署計畫。
- 會刪除資料的變更只有專案擁有者能核准，套用前自動備份（保留 90 天）。
- AI 工具（cga-mcp）部署或修改正式環境前一定會先問你；核准連結請確認內容再同意。

## 上線前檢查清單 [#上線前檢查清單]

- [ ] 每張表都有 `@oso`，或刻意公開並確認。
- [ ] 沒有 `TABLE_PUBLIC` 以外未處理的警告。
- [ ] 敏感欄位有 `@rule=hide`；密碼有 `@type=encode`。
- [ ] 使用者不能改的欄位有 `@type=admin_only`。
- [ ] 工作流端點需要 token；公開的工作流已驗證來源。
- [ ] CORS 只列你的網域。
- [ ] 網站與前端程式碼中沒有任何私密金鑰。
- [ ] admin 帳號啟用 2FA。
- [ ] 已在 dev 完整測過，再依部署計畫上正式環境。

## 相關資源 [#相關資源]

- [權限](/docs/annotations/permissions)
- [工作流引擎](/docs/workflow)
- [專案設定](/docs/project-management/settings)
- [錯誤與狀態碼速查](/docs/errors)
