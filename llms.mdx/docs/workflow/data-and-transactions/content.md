# 資料流與交易

- URL: https://revetw.github.io/cga-docs/docs/workflow/data-and-transactions
- Summary: 工作流的變數插值語法、節點間的資料傳遞，以及用 transactionNode 做到「全部成功或全部回滾」。
- Product: CodeGenApps (CGA)

本頁說明工作流中節點之間如何傳遞資料，以及如何用 `transactionNode` 讓一組資料庫操作「全部成功或全部回滾」。

## 資料流與變數 [#資料流與變數]

節點的設定欄位可以用 `{{ }}` 插值語法引用上游節點的資料。

| 語法 | 取得 |
| --- | --- |
| `{{triggerNode.body.x}}` | 觸發請求主體的欄位 |
| `{{triggerNode.headers.X-API-KEY}}` | 觸發請求的標頭（不分大小寫） |
| `{{節點ID.response.body.x}}` | 某個節點的回應主體 |
| `{{節點ID.response.status}}` | `httpRequestNode` 的狀態碼 |
| `{{節點ID.result.x}}` | `codeNode` 回傳物件的欄位 |
| `{{loop.item}}`、`{{loop.item.欄位}}` | 迴圈目前的元素 |
| `{{env.名稱}}` | 這個工作流自己的 `environment` 設定（不是專案環境變數） |

- 可以從左側的 JSON 樹把欄位**拖曳**到輸入框，自動產生變數路徑，不必手打。
- 表達式編輯器可以編輯較複雜的插值。
- 傳入陣列或巢狀結構時，引擎會自動轉成 API 要求的型別。

```text
{{apiNode_1.response.body.data}}
{{triggerNode.body.phoneNumber}}
{{loop.item.id}}
```

資料在節點之間這樣流動，後面的節點用 `{{ }}` 引用前面節點的輸出：

<Mermaid
  chart={`flowchart LR
  T["triggerNode<br/>body: {product_id, quantity}"] -->|"triggerNode.body.product_id"| A["apiNode getProduct<br/>response.body"]
  A -->|"getProduct.response.body.price"| C["codeNode calc<br/>result: {total, tradeNo}"]
  C -->|"calc.result.total"| O["apiNode createOrder"]
  O --> R["responseNode"]`}
/>

## 原子交易（transactionNode） [#原子交易transactionnode]

`transactionNode` 有兩個輸出把手：

| 把手 | 說明 |
| --- | --- |
| `txBody` | 交易主體。這條分支裡的步驟屬於**同一個資料庫交易**：全部成功才 `commit`，任一步失敗就全部 `rollback` |
| `afterTx` | 交易**提交之後**才執行的步驟（例如回應成功、通知） |

### 運作方式 [#運作方式]

1. 進入 `transactionNode` 時，引擎開啟一個真正的資料庫交易。
2. `txBody` 內的 `apiNode` 會重用這個交易，所以它們對資料庫的寫入是 All or Nothing。
3. `txBody` 順利跑完 → 提交，接著執行 `afterTx`。
4. `txBody` 中任何一步失敗或發生 panic → 回滾，資料庫恢復原狀。

<Note title="為什麼不是整個工作流都在一個交易裡">
  只有 `transactionNode` 的 `txBody` 會開交易，其餘節點是一般的自動提交。這是刻意的：如果在交易中呼叫慢速的第三方 API（金流、寄信），會長時間佔住資料庫連線，造成連線池耗盡甚至死鎖。請把「要原子」的資料庫步驟放進 `txBody`，把外部呼叫放在 `afterTx` 或交易之外。
</Note>

### txBody 內可以放什麼 [#txbody-內可以放什麼]

`txBody` 分支內只有這些節點會執行：`apiNode`、`conditionNode`、`switchNode`、`codeNode`。**`httpRequestNode` 不能放在交易內**（部署或執行時會報錯，因為外部呼叫無法跟著資料庫一起回滾）；`responseNode` 在交易內會被略過，**不會**結束流程；`forEachNode`、`paginatedLoopNode` 等其他節點都不支援（會回報「不支援的節點類型」）。條件類節點在交易內，每個出口只會沿著第一條連線走。若 `else` 出口沒有接任何節點，交易仍會正常提交，之後的 `afterTx` 照常執行。需要處理多筆明細時，請改用一次呼叫批次端點，或把迴圈放在交易之外。

### 範例：結帳 [#範例結帳]

```text
trigger → transactionNode
   ├─ txBody  : 取庫存 → 檢查 → 扣庫存(adjust) → 建立訂單
   └─ afterTx : responseNode（回成功）
```

- 庫存不足，`adjust` 失敗，整段回滾，不會建立訂單（工作流回 `409` 與錯誤訊息）。
- 訂單建立失敗，庫存也一併還原，不會「扣了庫存卻沒有訂單」。

## 相關資源 [#相關資源]

- [工作流引擎](/docs/workflow)
- [節點參考](/docs/workflow/nodes)
- [原子操作](/docs/atomic)
