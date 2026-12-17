# 錯誤與狀態碼速查

- URL: https://revetw.github.io/cga-docs/docs/errors
- Summary: 專案 API、認證、原子操作、工作流、部署與方案限制常見的 HTTP 狀態碼與錯誤訊息，以及排查方向。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

本頁彙整專案 API、認證、原子操作、工作流、部署與方案限制中常見的 HTTP 狀態碼與錯誤訊息，並說明各自可能的原因與排查方向。遇到錯誤時，建議先確認狀態碼與回應中的訊息。專案 API 的錯誤格式是統一的：

```json
{ "code": 400, "message": "具體的錯誤訊息" }
```

錯誤回應一律是 `{ "code": ..., "message": "..." }`。直接呼叫第三方服務端點成功時會透傳原始回應，不套用成功時的外層格式（自訂 SQL 端點則一樣套用）。見[自動生成的 API](/docs/generated-api)。

## 專案 API 的狀態碼 [#專案-api-的狀態碼]

| 狀態碼 | 常見情境 | 排查 |
| --- | --- | --- |
| `200` / `201` / `204` | 成功 / 建立成功 / 成功且沒有回應主體（刪除、批次更新、批次刪除） | — |
| `202` | 非同步寫入已接受，尚未寫入資料庫 | 見[非同步與效能](/docs/async-performance) |
| `400` | 請求格式錯誤、`@validate` 驗證失敗、`NOT NULL` 欄位缺值、值超出範圍或格式錯誤、`CHECK` 不成立 | 對照 Swagger 的請求結構與[驗證規則](/docs/annotations/validation-and-output) |
| `401` | 沒有 token、token 無效或過期；缺少或錯誤的 `X-API-KEY` | 見[認證](/docs/auth) |
| `403` | 已認證，但 [`@oso`](/docs/annotations/permissions) 規則不允許；工作流限定了可呼叫的角色；`@owner_can_set` 清單以外的值 | 檢查資料表的規則、工作流的角色限制與使用者的角色 |
| `404` | 找不到資料 | 確認 id 與環境 |
| `409` | 衝突：帳號已存在、`adjust` 庫存不足（含工作流裡的 `adjust`）、刪除仍被參照的紀錄、SQL API 影響筆數超過上限、2FA 已啟用、上傳到已存在的同名檔案（未帶 `overwrite`） | 依訊息處理 |
| `422` | 外鍵指向不存在的紀錄 | 先建立被參照的紀錄 |
| `429` | 超過方案的 API 速率上限；2FA 驗證碼連續錯誤被鎖定；同一個網站每小時部署超過 30 次 | 見[方案與帳單](/docs/project-management/plans-and-billing) |
| `500` | 伺服器錯誤；工作流任一節點失敗一般也是 500 | 看 `message`；見[工作流](/docs/workflow) |
| `502` | 第三方連接器的金鑰無效（對方回 `401`／`403`）、對方回 `5xx` 或連不上 | 到市集檢查該連接器的金鑰，見[第三方服務整合](/docs/integrations) |

資料庫約束的錯誤訊息**不含資料值**，避免被用來探測其他資料是否存在。

## 認證相關 [#認證相關]

| 訊息或情境 | 狀態碼 | 說明 |
| --- | --- | --- |
| `api key is required` | `401` | `login`、`register`、`logout`、`2fa/login` 沒有帶 `X-API-KEY` |
| `invalid api key` | `401` | `X-API-KEY` 與專案的 Public API Key 不符 |
| `invalid username or password` | `401` | 帳號或密碼錯誤 |
| `account already exists` | `409` | 註冊的帳號已存在 |
| `invalid account format` | `400` | 帳號必須是 Email 或 E.164 電話格式 |
| 密碼太短 | `400` | 註冊密碼至少 8 個字元 |
| 2FA `activate` 已啟用 | `409` | 先停用再重新設定 |
| 2FA 連續錯誤 5 次 | `429` | 鎖定 5 分鐘 |

## 原子操作與資料 [#原子操作與資料]

| 情境 | 狀態碼 |
| --- | --- |
| 直接呼叫 `adjust`，扣減後會低於 0 | `409` |
| 在工作流中呼叫 `adjust` 庫存不足 | `409`（與直接呼叫相同），整段回滾 |
| 建立時違反唯一約束（直接呼叫 API） | `409` |
| 外鍵不存在 | `422` |

## 工作流 [#工作流]

| 情境 | 說明 |
| --- | --- |
| 節點執行失敗 | 一般回 `500`，`message` 為錯誤內容；在 `transactionNode` 內時整段已回滾 |
| 呼叫者權限的 `apiNode` 被拒、或第三方連接器回可修正的 `4xx` | 工作流回同樣的 `4xx` |
| 系統權限查無資料 | `404` |
| webhook 來源驗證失敗（LINE／Telegram） | `401`，只回固定訊息 |
| 自訂 `responseNode` | 回傳你設定的狀態碼與主體 |
| 工作流數量達上限 | 建立時被擋下（`403`） |
| SSRF 防護 | `httpRequestNode` 連到內網或雲端 metadata 位址會被阻擋 |

## 平台後台與部署 [#平台後台與部署]

| 情境 | 說明 |
| --- | --- |
| 儲存 schema 被擋下 | 回傳問題清單：`PK_MISSING`、`TYPE_UNSUPPORTED` 等，見[儲存、檢查與部署](/docs/schema-designer/save-and-checks) |
| 部署或儲存回 `409` | 儲存後 schema 差異還在計算（約 20 秒）、已有建置或部署進行中、你開啟設計器後已有人存了新版本，或正式環境的部署計畫已過期（請重新產生部署計畫） |
| `permission denied`（`403`） | 你的專案角色是檢視者（viewer），見[成員與角色](/docs/project-management/members) |
| `reaching the max ... count`（`403`） | 達到方案上限（資料表、工作流等） |
| 檔案上傳回 `403` | 專案的檔案容量（開發 + 線上合計）已達方案上限 |
| Free 方案部署正式環境、Free／Hobby 邀請成員（`403`） | 方案不支援，升級方案 |
| 備份還原回 `409` | 專案正在建置、部署或還原中，稍後再試 |
| 正式環境部署計畫「無法執行」 | 這些變更在正式環境一定失敗，請回 dev 修正 |
| 網站部署被拒 | 檔案數或大小上限、名稱不合規則，或每小時超過 30 次，見[部署前端網站](/docs/deploy-frontend) |
| 方案不支援自訂網域 | `403`，升級方案 |

## 排查流程 [#排查流程]

1. 看狀態碼與 `message`。
2. 在 Dashboard 的[API 呼叫紀錄](/docs/project-management/monitoring)用「只看錯誤」找到那筆請求。
3. 對照該功能頁的「疑難排解」。
4. 還是不行：到後台的支援頁建立工單。

## 相關資源 [#相關資源]

- [自動生成的 API](/docs/generated-api)
- [認證、角色與 2FA](/docs/auth)
- [安全最佳實務](/docs/security)
