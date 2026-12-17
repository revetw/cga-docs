# 第三方服務整合

- URL: https://revetw.github.io/cga-docs/docs/integrations
- Summary: 內建的第三方服務（LINE、Telegram、Stripe、綠界金流、Twilio、AI 模型、Google Sheets、檔案上傳等）：設定方式、自動生成的端點與用法。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

專案經常需要串接第三方服務，例如寄送簡訊、收款或呼叫 AI 模型。CGA 在 市集 提供常見服務的連接器：你在後台填入該服務的金鑰，平台就會產生專屬的 API 端點，前端與[工作流](/docs/workflow)都可以直接呼叫。串接的程式碼由平台產生，金鑰則由伺服器保管，不會出現在前端。本頁列出支援的服務、各端點的請求格式，並以綠界金流為例說明完整的串接流程。

| 類別 | 服務 |
| --- | --- |
| 訊息通知 | LINE Messaging API、Telegram、Twilio（簡訊）、SendGrid、Gmail、FCM（推播） |
| 金流 | Stripe、ECPay 綠界金流 |
| AI | OpenAI、Gemini、Claude、KlingAI |
| 檔案與資料 | Presigned URL（S3 檔案管理）、Google Sheets |
| 影像分析 | AWS Rekognition（標籤、不當內容、文字、人臉） |

<Note title="在 市集 設定">
  連接器在 [市集](/docs/marketplace) 設定；市集 也提供資料庫結構範本與「完整方案」（會員集點、電商加綠界付款、活動報名、預約系統等，含工作流程與範例資料），可以一鍵加到 Schema 設計器 當起點。
</Note>

## 運作方式 [#運作方式]

<Mermaid
  chart={`flowchart LR
  A[市集<br/>設定服務金鑰] --> B[(企業設定)]
  B --> C[部署時自動生成<br/>DTO·Service·Handler·路由]
  C --> D[POST /api/服務名稱]
  D --> E[中介層 API]
  E --> F[第三方服務]`}
/>

- 每種服務**獨立**產生自己的 DTO、Service 與 Handler，互不影響。
- 專案 API 呼叫一個「中介層 API」，由它再與第三方服務溝通。你的金鑰由伺服器持有，呼叫時才組成標頭送出。
- **回應透傳**：第三方服務的原始 JSON 會完整回傳（包含 `code`、`message`、`data` 等結構），不套用 CGA 一般 API 的外層格式。這是**直接呼叫端點**時的行為；在工作流中呼叫時，外層（`code`、`message`、`data`）會被拆掉，節點的 `response.body` 直接就是裡面的內容（例如 ECPay `checkout` 的 `response.body.payment_url`）。
- 端點需要登入（`Authorization: Bearer <token>`），**而且預設只有 `admin` 角色能直接呼叫**（Presigned URL 的上傳與下載例外，開放所有登入的會員）。因為這些端點用的是你專案的金鑰：刷退、群發、寄信都會動到你的第三方帳號。要開放給其他角色，到 市集 的連接器設定「誰可以直接呼叫」。會員要用的功能（付款、預約通知）請經過[工作流](/docs/workflow)，工作流不受這個設定限制。

## 端點 [#端點]

預設每種服務一個端點：

```text
POST /api/{服務名稱}
```

服務名稱是小寫 snake_case，例如 `telegram`、`twilio`、`sendgrid`、`stripe`、`gemini`、`openai`、`claude`。

| 服務 | 端點 | 主要請求欄位 |
| --- | --- | --- |
| Telegram | `POST /api/telegram` | `chat_id`、`message` |
| Twilio | `POST /api/twilio` | `to`（E.164）、`from`（選填）、`body` |
| SendGrid | `POST /api/sendgrid` | `to`、`from`（選填）、`subject`、`text_content`、`html_content`（選填） |
| Stripe | `POST /api/stripe` | `success_url`、`cancel_url`、`line_items`（`price_id`、`quantity`） |
| Gemini | `POST /api/gemini` | `prompt`、`max_tokens`、`temperature`、`top_p`、`top_k` |
| OpenAI | `POST /api/openai` | `model`、`prompt`、`max_tokens`、`temperature`、`top_p`、`n` |
| Claude | `POST /api/claude` | `model`（選填）、`prompt`、`max_tokens` |

其他服務的確切請求欄位，請看專案的 Swagger。

### 多端點服務 [#多端點服務]

有些服務需要多個 API，會產生一組端點：

| 服務 | 端點 |
| --- | --- |
| LINE | `POST /api/line/push`（推播）、`/line/reply`（回覆 webhook 事件）、`/line/multicast`（多人，最多 500）、`/line/broadcast`（全體好友）、`/line/profile`（取得用戶資料） |
| ECPay | `POST /api/ecpay/checkout`、`GET /api/ecpay/pay`（公開）、`POST /api/ecpay/verify`、`/ecpay/callback`、`/ecpay/query`、`/ecpay/refund` |
| Google Sheets | `POST /api/googlesheets`（附加）、`/googlesheets/read`、`/googlesheets/update`、`/googlesheets/clear` |
| Presigned URL | `POST /api/presignedurl`（建立上傳連結）、`/presignedurl/download`、`/presignedurl/delete`、`/presignedurl/list`；其中 `list` 與 `delete` 會碰到整個專案的檔案，**只有 `admin` 角色**能呼叫（其他角色回 `403`） |

LINE 另有登入用的 `/line/verify`、`/line/login-profile`，以「使用者自己的」access token 驗證或取得個人資料。

### 錯誤與狀態碼 [#錯誤與狀態碼]

- 第三方服務回 `400`、`404`、`409`、`413`、`422`、`429` 時，原狀態碼會照樣回給呼叫端（可修正請求，或稍後再試），訊息帶出對方的原因（金鑰會被遮蔽）。
- 第三方回 `401`／`403`（連接器的金鑰無效）、`5xx`，或連不上時，回 **`502`**，避免前端誤以為是使用者登入失效。
- 不是對方的回應（例如專案本身的設定錯誤）維持 `500`。

## 先決條件 [#先決條件]

- 已取得第三方服務的金鑰（例如 Stripe Secret Key、LINE Channel Access Token）。
- 專案已部署，端點才會存在。

## 程序 [#程序]

<Steps>
<Step>

### 選擇服務 [#選擇服務]

在側邊欄選「[市集](/docs/marketplace)」，找到要用的服務。

</Step>
<Step>

### 填入金鑰 [#填入金鑰]

依表單填寫，例如 Twilio 需要 Account SID、Auth Token 與預設發送門號。密碼類欄位以隱藏方式輸入。

</Step>
<Step>

### 部署 [#部署]

部署後自動生成端點，在 Swagger 可以看到。

</Step>
<Step>

### 呼叫 [#呼叫]

直接以 `curl`／前端呼叫，或在工作流中用 `apiNode` 串接。

</Step>
</Steps>

```bash
curl -X POST http://localhost:8080/api/telegram \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"chat_id": "123456789", "message": "訂單已成立"}'
```

## 範例：綠界金流（ECPay） [#範例綠界金流ecpay]

綠界的金鑰由伺服器持有，不經過前端，也不需要自己處理 `CheckMacValue`。

### 設定 [#設定]

| 欄位 | 說明 |
| --- | --- |
| 特店編號（MerchantID） | 綠界廠商後台取得；測試環境可用 `2000132` |
| HashKey / HashIV | 簽章密鑰與向量 |
| 環境 | `stage`（測試）或 `production`（正式）。選正式環境才會連到綠界正式站台，其餘一律走測試站台 |

### 流程 [#流程]

<Mermaid
  chart={`sequenceDiagram
  participant B as 買家瀏覽器
  participant F as 前端
  participant A as 專案 API
  participant E as 綠界
  F->>A: POST /api/ecpay/checkout
  A-->>F: payment_url + token + merchant_trade_no
  F->>B: 導向 payment_url
  B->>A: GET /api/ecpay/pay?d=token
  A->>E: 轉送已簽章的付款表單
  E-->>A: 付款結果（背景通知）
  A->>A: workflow：/ecpay/callback 驗章並更新訂單
  A-->>E: 回覆 1|OK`}
/>

1. **建立付款**：呼叫 `POST /api/ecpay/checkout`，必填 `merchant_trade_no`（訂單編號）、`type`（`once`、`installment`、`subscription`）、`payment_type`、`total_amount`、`item_name`、`trade_desc`、`return_url`。
2. **導向買家**：回應的 `payment_url` 是你網域上的相對連結（`/api/ecpay/pay?d=<token>`），**前端只要把買家瀏覽器導向它**。公開端點 `GET /api/ecpay/pay` 會在伺服器端取回已簽章的表單並轉送綠界，中介層網域不會暴露給買家。回應也另外提供 `token`（`d` 參數的原值）與 `merchant_trade_no`，方便工作流直接引用。
3. **接收通知**：把 `return_url` 設為指向**公開的付款通知工作流**（在市集開啟 ECPay 付款通知時會自動建立）。付款通知網址會依環境（開發／正式）自動換成該環境的 API 網域，所以從開發環境複製到正式環境的工作流不會繼續指向測試網址。綠界付款完成後的背景通知打進來時，工作流呼叫 **`/ecpay/callback`**，它一次完成：驗章、判斷是否付款成功（`paid`）、整理更新訂單常用的欄位（`merchant_trade_no`、`trade_no`、`amount`、`payment_type`、`payment_date` 等），並回傳要回覆綠界的字串 `ack`（驗章通過為 `1|OK`）。
4. **回覆綠界**：工作流依 `paid` 把欄位寫進你的訂單資料表，最後用 [`responseNode`](/docs/workflow/nodes) 以**純文字**把 `ack` 原樣回覆給綠界。

另有 `/ecpay/verify`（只驗章）、`/ecpay/query`（查詢訂單）、`/ecpay/refund`（退刷／取消／關帳，`action` 為 `C`、`R`、`E`、`N`）。

<Important title="公開的回呼端點要自己把關來源">
  綠界的背景通知無法帶登入 token，所以接收的工作流端點必須是公開的。請務必用 `/ecpay/callback` 驗章，驗章失敗就不要更新訂單。
</Important>

### 電子發票 [#電子發票]

`checkout` 可選填 `payment_invoice`，付款成功後由綠界自動開立雲端發票（金流一併開立）。前提是綠界特店已開通電子發票並與此金流特店綁定。常用欄位：

| 欄位 | 說明 |
| --- | --- |
| `customer_email`、`customer_phone` | 買受人聯絡方式，**至少擇一** |
| `carrier_type`、`carrier_num` | 載具類別（`1` 綠界會員、`2` 自然人憑證、`3` 手機條碼）與編號；不帶為無載具 |
| `customer_identifier`、`customer_name` | 統一編號（8 碼）；帶了會開三聯式，需一併填名稱 |
| `donation`、`love_code` | 捐贈發票，需 3–7 碼愛心碼，不可同時列印或帶統編 |
| `tax_type` | `1` 應稅（預設）、`2` 零稅率、`3` 免稅 |
| `delay_day` | 延遲開立，0–15 天 |
| `items` | 商品明細；留空則以整筆訂單自動帶入單一項 |

此為「金流一併開立」，**不支援**事後主動作廢或查詢發票。

## 範例：LINE [#範例line]

LINE 的 Channel Access Token 由伺服器持有，呼叫時不需要在請求中帶。

```bash
curl -X POST http://localhost:8080/api/line/push \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"to": "Uxxxxxxxx", "messages": [{"type": "text", "text": "您的訂單已出貨"}]}'
```

訊息格式使用 LINE 原生的訊息物件。`/line/reply` 回覆的是 webhook 事件的 `replyToken`，不計入推播額度。

## 範例：檔案上傳（Presigned URL） [#範例檔案上傳presigned-url]

- 提供建立上傳連結、取得下載連結、刪除與列出檔案。
- 所有操作都**限定在你專案自己的目錄**內，無法跨專案存取。
- 流程：取得上傳連結 → 前端直接把檔案傳到該連結 → 把檔案網址寫進資料表欄位（例如 `products.image_url`）。

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="呼叫整合端點回 401？">

整合端點是私有端點，需要 `Authorization: Bearer <token>`。

</Accordion>
<Accordion title="端點不存在？">

設定服務後要部署，端點才會生成。到 Swagger 確認是否出現。

</Accordion>
<Accordion title="綠界一直重送通知？">

綠界收不到 `1|OK` 就會重送。確認工作流最後用 `responseNode` 以純文字回覆 `ack`，而不是 JSON。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [工作流引擎](/docs/workflow)
- [節點參考](/docs/workflow/nodes)
- [檔案儲存](/docs/file-storage)
- [Showcase：小型電商](/docs/showcase/ecommerce)
