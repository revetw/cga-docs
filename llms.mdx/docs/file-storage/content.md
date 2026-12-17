# 檔案儲存

- URL: https://revetw.github.io/cga-docs/docs/file-storage
- Summary: 上傳與管理商品圖等檔案，取得公開連結與縮圖網址，以及用 API 程式化存取。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

專案中的商品圖、封面圖等靜態檔案，可以在後台的「File Storage」上傳與整理，並取得可直接引用的公開連結。本頁說明檔案存放的位置、容量限制、後台的操作方式，以及如何透過 API 在應用程式中上傳檔案。檔案存放在 S3，每個專案、每個環境都有各自獨立的目錄。

| 項目 | 說明 |
| --- | --- |
| 目錄 | `public/{專案ID}/{環境}/`，dev 與 prod 分開 |
| 容量 | 依方案，**開發與線上環境合計**：Free 1GB、Hobby 5GB、Pro 10GB、Business 不限（以方案頁為準）；後台頁面會顯示已用容量與上限，達上限後上傳會被拒絕（`403`） |
| 公開連結 | 每個檔案都有可直接引用的網址 |

## 運作方式 [#運作方式]

- 後台會向平台取得有效期限為 1 小時的臨時憑證。這份憑證只能讀取、寫入與刪除你專案自己的目錄，因此不會碰到其他專案的檔案。
- 瀏覽器直接把檔案傳到 S3，不經過你的專案 API。
- 公開網址的格式是 `{檔案網域}/public/{專案ID}/{環境}/{路徑}`，經 CloudFront 提供。

<Note title="後台上傳目前只接受圖片">
  後台的上傳按鈕只接受**圖片**檔案（`image/*`），選了其他類型會被忽略並提示。需要上傳其他類型的檔案，請用[ Presigned URL 整合](/docs/integrations)的端點。
</Note>

## 後台功能 [#後台功能]

| 功能 | 說明 |
| --- | --- |
| 上傳 | 可一次選多張，顯示上傳進度；**保留原檔名**，遇到同名檔案時可選「覆蓋」（會清除舊檔的 CDN 快取）、「自動改名」（`photo-1.jpg`…）或「取消」 |
| 資料夾 | 建立資料夾，用名稱規劃（避免特殊字元） |
| 搜尋 | 依名稱搜尋 |
| 預覽 | 縮圖預覽，顯示類型、大小、最後修改時間 |
| 複製連結 | 複製該檔案的公開網址 |
| 下載 | 下載到本機 |
| 重新命名 | 修改名稱 |
| 移動 | 把選取的檔案或資料夾移到別的資料夾（不能移進自己內部） |
| 刪除 | 單一或批次刪除，需二次確認，**無法復原** |
| 載入更多 | 每頁 50 筆，往下載入更多 |

<Note title="檢視者只能看">
  專案角色為檢視者（viewer）時，後台會隱藏上傳、建立資料夾、重新命名、刪除與移動。
</Note>

## 圖片即時處理 [#圖片即時處理]

公開網址支援在路徑前加上處理參數，由 CloudFront 的圖片處理服務即時產生，**不需要事先製作多種尺寸**（語法與 Thumbor 相同）：

| 目的 | 寫法 |
| --- | --- |
| 縮放（等比例塞進框內） | `{檔案網域}/fit-in/300x400/public/{專案ID}/{環境}/test.png` |
| 調整品質 | `{檔案網域}/filters:quality(40)/public/{專案ID}/{環境}/test.png` |
| 裁切 | `{檔案網域}/10x10:100x100/public/{專案ID}/{環境}/test.png` |
| 組合 | `{檔案網域}/fit-in/300x400/filters:quality(40)/10x10:100x100/public/{專案ID}/{環境}/test.png` |

<Tip>
  商品列表用縮小品質的縮圖，商品頁才載入原圖，可以明顯加快頁面速度。更多濾鏡見 [Thumbor filters](https://thumbor.readthedocs.io/en/latest/filters.html)。
</Tip>

## 程序 [#程序]

### 上傳商品圖並寫入欄位 [#上傳商品圖並寫入欄位]

<Steps>
<Step>

### 上傳 [#上傳]

在「File Storage」上傳圖片，必要時先建立資料夾（例如 `products/`）。

</Step>
<Step>

### 複製連結 [#複製連結]

在檔案的選單選「複製連結」。

</Step>
<Step>

### 寫進資料表 [#寫進資料表]

把網址貼到資料表的文字欄位，例如 `products.image_url`（`TEXT`），在[資料維護](/docs/data-management)編輯，或由你的應用程式寫入。

</Step>
<Step>

### 前端引用 [#前端引用]

前端用該欄位的網址顯示圖片，需要縮圖時加上處理參數。

</Step>
</Steps>

<Important title="資料表裡存網址，不要存檔案">
  不要把檔案存成 `BYTEA`。檔案放 S3，資料表只存網址（`TEXT`）。
</Important>

### 用 API 程式化存取 [#用-api-程式化存取]

[Presigned URL 整合](/docs/integrations)提供 `POST /api/presignedurl`（建立上傳連結）、`/presignedurl/download`、`/presignedurl/delete`、`/presignedurl/list`，操作同樣**限定在你專案的目錄內**；上傳到已存在的同名檔案時預設回 `409`，請求帶 `overwrite: true` 才會覆蓋；列出與刪除檔案只有 `admin` 角色能呼叫，適合讓使用者從你的應用程式上傳檔案：先取得上傳連結，前端直接把檔案傳到該連結，再把網址寫進資料表。

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="顯示「AWS 驗證失敗」或無法載入檔案？">

臨時憑證取得失敗。確認已選擇專案、你有該專案的權限，重新整理後再試。

</Accordion>
<Accordion title="上傳時部分檔案被忽略？">

後台只接受圖片。非圖片檔案會被濾掉。

</Accordion>
<Accordion title="複製的連結打不開？">

確認檔案屬於目前環境（dev 與 prod 的目錄不同），且路徑沒有被改名或移動。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [第三方服務整合](/docs/integrations)
- [資料維護](/docs/data-management)
- [設計資料表：欄位型別](/docs/schema-designer/field-types)
