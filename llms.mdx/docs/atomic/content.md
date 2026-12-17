# 原子操作與防超賣

- URL: https://revetw.github.io/cga-docs/docs/atomic
- Summary: 用 @type=atomic 在高併發下安全地增減數字（庫存、點數），下限為 0，不足時回 409。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

在搶購活動中，大量使用者可能同時扣減同一筆庫存。如果流程是先讀取庫存、再寫回新的數字，兩個請求就可能讀到相同的值，最後造成超賣。本頁介紹的 `@type=atomic` 就是為了解決這類併發問題。

在 `INT` 或 `BIGINT` 欄位標上 `@type=atomic`，CGA 會為該欄位產生專用的 `adjust` 端點。這個端點以單一的原子操作增減數字，並設有下限 0，數值不會被扣成負數。adjust 端點只在需要登入的路由中產生；如果資料表的 `PATCH` 是公開的，就不會產生 adjust 端點。

```sql
COMMENT ON COLUMN products.stock IS '庫存數量 @type=atomic';
```

<Note title="一般更新與 adjust 的差別">
  一般的 `Create`、`Update` 與 `PATCH` 是直接設定絕對值，適合管理員補貨或初始化資料。`adjust` 則是相對增減，並保證操作的原子性。凡是可能同時發生的加減，都應該使用 `adjust`。
</Note>

## 運作方式 [#運作方式]

### 端點 [#端點]

| 協定 | 呼叫方式 |
| --- | --- |
| REST | `POST /api/{table}/{id}/{column}/adjust`，主體 `{"delta": -1}`（正數增加、負數扣減） |
| GraphQL | mutation `adjust{Struct}{Column}(id, delta)` |
| WebSocket | 經內部橋接，自動打到上述 REST 端點 |

- 需要認證；授權等同該資源的 **`update`** 權限（見[權限](/docs/annotations/permissions)）。

### 批次增減 [#批次增減]

一次要扣多個品項（例如一張訂單有多件商品）時，用批次端點：

```text
POST /api/{table}/batch/{column}/adjust
```

```json
[ { "id": 1, "delta": -2 }, { "id": 5, "delta": -1 } ]
```

- 一次最多 100 筆，**全部成功或全部不變**（同一個交易）。
- 任何一筆會低於 0 回 `409`，任何一筆找不到回 `404`，整批都不會寫入。
- 授權與單筆 `adjust` 相同。
- `uuid` 主鍵的路徑參數是 `{uuid}`。

### 回應 [#回應]

| 狀態碼 | 說明 |
| --- | --- |
| `200` | 成功，回傳更新後的資料 |
| `404` | 找不到該筆資料 |
| `409` | 扣減後會低於 0（庫存不足），資料不變 |
| `403` | 沒有 `update` 權限 |

### 兩種執行路徑 [#兩種執行路徑]

<Mermaid
  chart={`flowchart TD
  R{有 Redis?} -->|有| L[Redis Lua 閘門<br/>庫存空→直接擋] --> D[DB 原子 SQL<br/>權威落庫]
  R -->|沒有| D
  D --> Z[下限 0 · 不足回 409]`}
/>

| 模式 | 做法 |
| --- | --- |
| 無 Redis | 單條原子 SQL：`SET col = col + :delta WHERE id = ? AND col + :delta >= 0`，靠 PostgreSQL 的列級鎖序列化併發請求，天然防超賣 |
| 有 Redis（模型 X） | 以 Redis Lua 作為快速閘門：庫存已空的請求在 Redis 就被擋下，**不碰資料庫**（防洪）；通過的請求再執行權威的原子 SQL。**資料庫永遠是最終準則**，一定一致 |

Redis 故障時會無痛降級為純 SQL 模式。

## 先決條件 [#先決條件]

- 欄位型別是 `INTEGER`／`BIGINT`。
- 資料表有 [`@oso`](/docs/annotations/permissions) 規則，讓呼叫者具備 `update` 權限。

## 程序 [#程序]

<Steps>
<Step>

### 標記欄位 [#標記欄位]

在 `products.stock` 的註解加上 `@type=atomic`（可與 `@type=admin_only` 疊加，讓一般使用者不能直接改庫存）。

</Step>
<Step>

### 儲存並部署 [#儲存並部署]

部署後會生成 `/api/products/{id}/stock/adjust` 端點。

</Step>
<Step>

### 呼叫 adjust [#呼叫-adjust]

用 Swagger 或指令扣庫存。

</Step>
</Steps>

```bash
# 扣 1 件庫存
curl -X POST http://localhost:8080/api/products/1/stock/adjust \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"delta": -1}'

# 補貨 100 件
curl -X POST http://localhost:8080/api/products/1/stock/adjust \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"delta": 100}'
```

## 範例：搶購 [#範例搶購]

庫存 20，50 個使用者同時送出 `{"delta": -1}`：

- 剛好 **20 個**成功（`200`）；
- 其餘 **30 個**得到 `409`；
- 庫存最後是 0，沒有超賣。

## 配套寫法 [#配套寫法]

| 需求 | 做法 |
| --- | --- |
| 庫存不能被使用者直接改 | `@type=atomic @type=admin_only` |
| 扣庫存與建立訂單要一起成功 | 在[工作流的 transactionNode](/docs/workflow/data-and-transactions) 中先 `adjust` 再建立訂單，任一步失敗整段回滾 |
| 用 SQL Builder 自訂更新 | 對 `atomic` 欄位只能寫 `col = col ± :n`，且 `WHERE` 要有 `col >= :n` 或 `col + :n >= 0`，見[進階 API 能力](/docs/advanced-api) |

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="沒有生成 adjust 端點？">

確認欄位是整數型別，註解寫的是 `@type=atomic`（不加引號），並已儲存、部署。

</Accordion>
<Accordion title="呼叫 adjust 回 403？">

呼叫者的角色在 `@oso` 規則中沒有 `update` 權限。`adjust` 的授權等同 `update`。

</Accordion>
<Accordion title="庫存變成負數？">

用 `adjust` 不會。若是用一般的 `PUT`／`PATCH` 直接寫入負值，那是設定絕對值，不受下限保護；請把庫存欄位同時標 `admin_only`。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [特殊欄位 @type](/docs/annotations/column-types)
- [工作流引擎](/docs/workflow)
- [非同步與效能](/docs/async-performance)
