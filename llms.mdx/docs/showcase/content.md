# Showcase 綜合實戰

- URL: https://revetw.github.io/cga-docs/docs/showcase
- Summary: 把前面的功能組合成完整的小 app：小型電商、多人待辦、搶購活動，每個範例標明用到哪幾章。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

前面的章節逐項介紹各項功能，這裡則把它們組合成三個可以依步驟完成的小專案，幫助你理解各功能如何協作。每個範例都包含資料表設計、註解與權限設定、需要呼叫的 API，以及如何驗證結果是否正確。建議先閱讀相關章節，再回來照著操作。

| 範例 | 你會學到 | 用到的章節 |
| --- | --- | --- |
| [A. 小型電商](/docs/showcase/ecommerce)（旗艦） | 原子扣庫存、結帳交易、綠界金流、商品圖、前端 | [註解](/docs/annotations)、[原子操作](/docs/atomic)、[工作流](/docs/workflow)、[整合](/docs/integrations)、[檔案](/docs/file-storage)、[部署](/docs/deploy-frontend) |
| [B. 多人待辦／記帳](/docs/showcase/todo) | owner-scoped：每個人只看得到自己的資料 | [註解與權限](/docs/annotations/permissions)、[認證](/docs/auth) |
| [C. 搶購活動](/docs/showcase/flash-sale) | 高併發防超賣，以及「失敗整段回滾」 | [原子操作](/docs/atomic)、[工作流交易](/docs/workflow/data-and-transactions) |

<Cards>
  <Card title="A. 小型電商" href="/docs/showcase/ecommerce" description="原子 + 工作流 + 金流的完整買賣流程" />
  <Card title="B. 多人待辦／記帳" href="/docs/showcase/todo" description="每人只看自己的資料" />
  <Card title="C. 搶購活動" href="/docs/showcase/flash-sale" description="50 人搶 20 件，不超賣" />
  <Card title="附錄：常見問題" href="/docs/showcase/faq" description="注意事項與下一步" />
</Cards>

## 開始前 [#開始前]

三個範例都假設：

- 你已有 CGA 帳號與一個專案，使用**開發環境**。
- 專案使用預設的認證資料表（`users`、`roles`、`user_roles`）。
- 你知道專案的 **API 網址**與 **API Key**（見[總覽](/docs)）。以下範例用 `$API` 代表 API 網址、`$API_KEY` 代表 API Key。

<Important title="三個範例的共同模式">
  1. 在 Schema 設計器 畫表、寫註解 → **儲存** → 等差異計算完成 → **部署**（見[儲存、檢查與部署](/docs/schema-designer/save-and-checks)）。
  2. 到 Swagger 確認端點。
  3. 用 `curl` 或前端呼叫並驗證。

  每次修改 schema 或註解，都要再儲存並部署一次。
</Important>
