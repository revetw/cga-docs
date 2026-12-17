# Showcase C — 搶購活動

- URL: https://revetw.github.io/cga-docs/docs/showcase/flash-sale
- Summary: 50 個人同時搶 20 件商品：用 @type=atomic 防超賣，並用工作流交易示範「失敗整段回滾」。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

本範例模擬一場限量 20 件的搶購，由 50 個人同時下單。預期的結果是剛好 20 人成功、30 人收到「已售完」的回應，庫存不會變成負數；此外每人限購一件，重複購買要被擋下，且庫存必須維持正確。範例會示範如何用原子增減防止超賣，並用工作流交易確保失敗時整個流程回滾。

**用到的章節：** [特殊欄位 @type](/docs/annotations/column-types) · [原子操作](/docs/atomic) · [工作流交易](/docs/workflow/data-and-transactions) · [非同步與效能](/docs/async-performance)

## 先決條件 [#先決條件]

- 專案已部署，並有預設的認證資料表。

## 步驟 1：設計資料表 [#步驟-1設計資料表]

### `flash_items` [#flash_items]

| 欄位 | 型別 | 設定 |
| --- | --- | --- |
| `id` | `INTEGER` | 主鍵、自動遞增 |
| `name` | `VARCHAR(255)` | 不允許空值 |
| `stock` | `INTEGER` | 不允許空值，預設 `0` |

### `claims`（搶到的紀錄） [#claims搶到的紀錄]

| 欄位 | 型別 | 設定 |
| --- | --- | --- |
| `id` | `INTEGER` | 主鍵、自動遞增 |
| `user_id` | `INTEGER` | 不允許空值；連到 `users.id` |
| `item_id` | `INTEGER` | 不允許空值；連到 `flash_items.id` |
| `created_at` | `TIMESTAMPTZ` | 不允許空值，預設 `now()` |

在 `claims` 建立**多欄位唯一約束** `(user_id, item_id)`，讓每人對每個商品只能搶一次。

```sql
COMMENT ON COLUMN flash_items.stock IS '剩餘數量 @type=atomic @type=admin_only';
COMMENT ON TABLE flash_items IS '限量商品 @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["read"],"condition":null}
]}';

COMMENT ON COLUMN claims.user_id IS '搶購者 @type=auto_set_user_id';
COMMENT ON COLUMN claims.created_at IS '時間 @type=auto_createdtime';
COMMENT ON TABLE claims IS '搶購紀錄 @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["read"],
    "condition":{"field":"user_id","operator":"eq","target":"actor.id"}}
]}';
```

儲存並部署。新增一筆 `flash_items`：庫存 `20`（用 admin 在 Data Manage 新增）。

## 步驟 2：先測原子扣庫存 [#步驟-2先測原子扣庫存]

先不管工作流，用 admin token 直接併發呼叫 `adjust`，確認防超賣：

```bash
ADMIN=<admin 的 access_token>
ITEM=1

# 同時送出 50 個 -1
seq 50 | xargs -P 50 -I{} curl -s -o /dev/null -w "%{http_code}\n" \
  -X POST $API/api/flash_items/$ITEM/stock/adjust \
  -H "Authorization: Bearer $ADMIN" -H "Content-Type: application/json" \
  -d '{"delta": -1}' | sort | uniq -c
```

預期輸出：

```text
  20 200
  30 409
```

最後 `GET /api/flash_items/1` 的 `stock` 是 `0`。**沒有超賣，也沒有負數**，因為 `adjust` 在資料庫以單條原子 SQL（`stock + delta >= 0`）執行，靠列級鎖序列化併發請求。

<Note title="每次重測前先補貨">
  用 `PUT` 把 `stock` 設回 `20`（admin 才能直接設定絕對值），或呼叫 `adjust` 補 `+20`。
</Note>

## 步驟 3：搶購工作流 [#步驟-3搶購工作流]

讓一般使用者也能搶購，同時不開放他們直接修改庫存。新增工作流「搶購」，**需要 token**，**權限模式選「系統權限」**（預設的呼叫者權限會套用使用者自己的 `@oso`，使用者沒有 `flash_items` 的 `update` 權限，扣庫存會被拒絕），預設端點：

<Mermaid
  chart={`flowchart LR
  T([triggerNode<br/>item_id]) --> TX[[transactionNode]]
  TX -->|txBody| D[apiNode<br/>adjust 扣 1] --> C[apiNode<br/>建立 claims]
  TX -->|afterTx| R([responseNode<br/>搶購成功])`}
/>

| 節點 | 設定 |
| --- | --- |
| `triggerNode` | 請求主體 `item_id`（整數） |
| `transactionNode` | `txBody` → 扣庫存；`afterTx` → 回應 |
| `apiNode` 扣庫存 | `POST /flash_items/{id}/stock/adjust`，`id` 填 `{{triggerNode.body.item_id}}`，`delta` 填 `-1` |
| `apiNode` 建立紀錄 | `POST /claims`：`item_id` 填 `{{triggerNode.body.item_id}}`；`user_id` 由 JWT 自動帶入 |
| `responseNode` | JSON：`{"result": "success"}` |

<Note title="需要較新版本的專案程式">
  系統權限的工作流呼叫 `adjust`，需要 2026-12-10 之後的腳手架才會正確扣減；較早的版本會把商品 id 當成要增減的數量。專案頁首出現「立即更新」提示時，請先更新。
</Note>

為什麼要用工作流而不是讓使用者直接打 `adjust`：`adjust` 的授權等同 `update`，要開放給一般使用者就得給 `flash_items` 的 `update` 權限，這樣他們也能改名稱等其他欄位。系統權限的工作流在伺服器內執行，不檢查資料表的 `@oso`，使用者只能做你設計好的這一件事。

## 步驟 4：驗證交易 [#步驟-4驗證交易]

用兩個帳號 `alice`、`bob` 登入取得 token（見[Showcase B](/docs/showcase/todo)），庫存先設為 `20`：

```bash
curl -s -X POST $API/api/workflow/$WF/execute \
  -H "Authorization: Bearer $ALICE" -H "Content-Type: application/json" \
  -d '{"item_id": 1}'
```

| 情境 | 預期 |
| --- | --- |
| Alice 第一次搶 | 成功；庫存 `19`；`claims` 多一筆 Alice 的紀錄 |
| Alice **再搶一次** | 失敗（工作流回 `409`，訊息為唯一約束衝突）：`claims` 的 `(user_id, item_id)` 重複，**整段回滾**，庫存**仍是 `19`**（沒有被多扣） |
| Bob 搶 | 成功；庫存 `18` |
| 庫存 `0` 時任何人搶 | 扣庫存失敗（工作流回 `409`，訊息為庫存不足），整段回滾，不會建立 `claims` |
| Alice 查 `GET /api/claims` | 只看到自己的紀錄 |
| Alice 直接 `POST /api/flash_items/1/stock/adjust` | 被拒絕（沒有 `update` 權限） |

<Important title="這就是交易的價值">
  第二次搶購時，`adjust` 已經成功扣了一件，但接著建立 `claims` 失敗。如果沒有 `transactionNode`，庫存就會被白白多扣；有了交易，兩個步驟一起回滾，庫存與紀錄永遠一致。
</Important>

## 步驟 5：50 人併發 [#步驟-550-人併發]

要用真實的使用者模擬，可以註冊 50 個帳號，每個帳號一個 token，併發呼叫工作流端點，預期：

- 成功的請求數 = 庫存（20）；
- 其餘因庫存不足失敗（工作流回 `409`）；
- `claims` 剛好 20 筆，`stock` 為 `0`。

## 進一步優化 [#進一步優化]

| 需求 | 做法 |
| --- | --- |
| 擋掉大量「已售完」請求，不打到資料庫 | 以 `--redis` 重新產生 API：`adjust` 先經過 Redis Lua 閘門，庫存空的請求在 Redis 就被擋下；資料庫仍是最終準則（見[原子操作](/docs/atomic)） |
| 流量尖峰 | 部署為 Lambda，自動擴展（見[非同步與效能](/docs/async-performance)） |
| 搶購狀態即時顯示 | 用 WebSocket 的 `topic/broadcast` 把剩餘數量推給所有人（見[GraphQL 與 WebSocket](/docs/generated-api/graphql-and-websocket)） |

<Important title="搶購不要使用非同步寫入">
  `--queue-provider` 的非同步寫入會回 `202`，結果稍後才落庫，無法即時告訴使用者「搶到了沒」，也不適合庫存這類需要立即一致的寫入。見[非同步與效能](/docs/async-performance)。
</Important>

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="沒有 20 成功、30 失敗，而是全部成功？">

確認 `stock` 欄位標了 `@type=atomic`，並且是透過 `adjust` 端點扣，而不是用 `PUT` 設定絕對值。

</Accordion>
<Accordion title="重複搶購沒有被擋下？">

確認 `claims` 有 `(user_id, item_id)` 的**多欄位唯一約束**，並已部署到資料庫。

</Accordion>
<Accordion title="工作流成功但庫存多扣？">

確認「扣庫存」與「建立紀錄」兩個 `apiNode` 都接在 `transactionNode` 的 `txBody` 後面，而不是 `afterTx` 或交易之外。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [原子操作與防超賣](/docs/atomic)
- [資料流與交易](/docs/workflow/data-and-transactions)
- [Showcase A：小型電商](/docs/showcase/ecommerce)
