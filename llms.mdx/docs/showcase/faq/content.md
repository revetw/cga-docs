# 附錄：常見問題

- URL: https://revetw.github.io/cga-docs/docs/showcase/faq
- Summary: 使用 CGA 時最常踩到的地方、注意事項與下一步。
- Product: CodeGenApps (CGA)

## 設計與部署 [#設計與部署]

<Accordions>
<Accordion title="我改了 schema，為什麼 API 沒變？">

儲存只是保存設計，還要**部署**才會套用到資料庫並重新產生 API。儲存後約需 20 秒計算差異，之後才能部署。見[儲存、檢查與部署](/docs/schema-designer/save-and-checks)。

</Accordion>
<Accordion title="為什麼存檔被擋下？">

常見原因：缺少 `id`、`INTEGER`、自增的主鍵；用了不支援的型別（例如 `TIME`）；名稱不合法或表名以 `_test` 結尾。完整清單見[儲存、檢查與部署](/docs/schema-designer/save-and-checks)。

</Accordion>
<Accordion title="為什麼不能用複合主鍵或 UUID 主鍵？">

Designer 儲存時要求每張表是單一 `id INTEGER` 主鍵。多對多請用有自己 `id` 的中介表。`UUID` 可當一般欄位。

</Accordion>
<Accordion title="dev 與 prod 是什麼關係？">

兩個環境分開。先在 dev 部署與驗證，再部署到 prod；正式環境的部署計畫會列出變更並備份受影響的資料表。

</Accordion>
</Accordions>

## 安全 [#安全]

<Accordions>
<Accordion title="沒有 @oso 的資料表任何人都能讀寫？">

是。沒有 `@oso` 的表，全部端點公開在 `/api/public/` 下，不需登入。儲存時會有 `TABLE_PUBLIC` 警告。見[權限](/docs/annotations/permissions)。

</Accordion>
<Accordion title="API Key 要藏起來嗎？">

不用。它是 public key，只用來擋「完全沒有身分」的請求。要保護的是使用者的 access／refresh token，以及**第三方服務的金鑰**（它們由伺服器持有，不要放前端）。

</Accordion>
<Accordion title="工作流會檢查 @oso 嗎？">

看工作流的**權限模式**。新工作流預設是「呼叫者權限」，`apiNode` 以呼叫者的身分執行，會套用 `@oso` 與 `admin_only`；「系統權限」的工作流則直接呼叫服務層，不檢查 `@oso`，是有特權的程序，誰能呼叫它，就能做它裡面的事，所以端點要設為需要 token，並在流程內自行檢查。見[工作流的權限模型](/docs/workflow#工作流的權限模型)。

</Accordion>
<Accordion title="使用者能改自己的 is_active 嗎？">

標了 `@type=admin_only` 就不行：非 admin 傳入的值會被靜默剝除。見[特殊欄位](/docs/annotations/column-types)。

</Accordion>
</Accordions>

## 資料與檔案 [#資料與檔案]

<Accordions>
<Accordion title="金額要用什麼型別？">

`NUMERIC`。不要用 `REAL`，避免精度誤差。

</Accordion>
<Accordion title="檔案要存在哪裡？">

放 S3（File Storage 或 Presigned URL 端點），資料表只存網址（`TEXT`）。不要存 `BYTEA`。

</Accordion>
<Accordion title="SQL Console 為什麼在線上環境看不到？">

線上環境是唯讀的。切回開發環境才會顯示，且需要 `admin` 角色。

</Accordion>
</Accordions>

## 前端與網域 [#前端與網域]

<Accordions>
<Accordion title="前端呼叫 API 被 CORS 擋下？">

`*.pages.dev` 預設已允許。為網站綁定自訂網域時會自動加入 CORS 允許來源。見[部署前端網站](/docs/deploy-frontend)。

</Accordion>
<Accordion title="前端程式更新後要重新部署嗎？">

網站分 dev 與 prod 兩個環境，由 AI 透過 cga-mcp 各自部署。每次部署都有專屬網址，可以回滾到先前的版本。見[部署前端網站](/docs/deploy-frontend)。

</Accordion>
</Accordions>

## 下一步 [#下一步]

- 回到[總覽](/docs)，從頭走一遍學習地圖。
- 想讓 AI 助理協助開發：見[給 AI 與工具的整合指引](/docs/ai-reference)。
- 看看[運作原理](/docs/architecture)，了解 schema 如何變成 API。
