# 非同步與效能

- URL: https://revetw.github.io/cga-docs/docs/async-performance
- Summary: Redis 快取、非同步寫入 Worker、排程與 Serverless 部署：何時用、怎麼開、有什麼取捨。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

當專案的流量或資料量成長，單靠預設的設定可能不足以應付。本頁介紹 CGA 在效能與擴展性上提供的幾項機制，說明各自解決的問題、開啟方式與使用時的注意事項。這些都屬於平台層的設定，不會改變你的資料表結構與註解。

| 能力 | 解決什麼 | 開啟方式 |
| --- | --- | --- |
| Redis 快取 | 重複讀取拖慢資料庫 | `scaffold gencode --redis` |
| 非同步寫入 Worker | 大量寫入壓垮資料庫 | `--redis --queue-provider=redis\|sqs` |
| 排程 | 定時執行流程 | 建立[工作流](/docs/workflow)時設定 Cron |
| Serverless 部署 | 避免閒置時仍須負擔運算費用 | 雲端部署的預設形態 |

這些是**平台層**的設定，不改變你的 schema 與註解。

## Redis 快取 [#redis-快取]

使用 `--redis` 時啟用**雙層快取**：

| 層 | 內容 |
| --- | --- |
| 模型快取 | Repository 層的 `GetByID`／`GetByPK`、`ListByIDs`／`ListByPKs` 等高頻讀取（單一與複合主鍵都支援），以 `CachedRepository` 包裝 |
| 回應快取 | 列表 API 以**完整請求網址**（含所有查詢參數）為鍵，快取 **15 秒**（鍵帶有資料版本，每次寫入成功後立即失效） |

- 寫入（含批次與非同步 Worker 的寫入）成功後，會自動清除對應的快取鍵。
- GraphQL 的 Dataloader 與快取整合，巢狀查詢優先從 Redis 取。
- 回應快取用於防止短時間內相同查詢（分頁、排序、過濾）反覆打到資料庫。
- Redis 有**斷路器**：執行中 Redis 沒有回應時，API 會暫時略過快取、直接讀資料庫，不會讓每個請求都卡在等 Redis。

<Note title="列表有 15 秒的短時快取">
  列表回應有 15 秒的短時快取，但每次寫入成功後會立即失效，所以寫完馬上查列表、查單筆都會讀到新資料。
</Note>

<Important title="有 @rule=hide 欄位的資料表不使用模型快取">
  模型快取以 JSON 序列化，`@rule=hide` 欄位不會被存進 Redis。如果仍使用模型快取，更新流程「先讀（命中快取、隱藏欄位為空）再整筆寫回」會把隱藏欄位清空，例如 admin 更新使用者時清掉 `password_hash`。因此這類資料表（如 `users`）會**直接讀資料庫**，不走模型快取。
</Important>

## 非同步寫入 Worker [#非同步寫入-worker]

大量寫入時，API 把寫入操作推進佇列，由獨立的 Worker 批次寫入資料庫，平滑尖峰。

### 開啟 [#開啟]

```bash
scaffold gencode --project_id=<id> --env=<env> --redis --queue-provider=redis
scaffold build
scaffold build-worker   # 編譯 Worker
scaffold run-worker     # 執行 Worker
```

`--queue-provider` 支援 `redis`（Redis Stream）與 `sqs`；必須搭配 `--redis`。

### API 行為的變化 [#api-行為的變化]

啟用後，建立、更新與批次寫入**不會等資料庫完成**，而是回 **`202 Accepted`**（沒有回應主體），代表請求已被接受、排入佇列。刪除不走非同步，仍是同步回 `204`。

<Important title="非同步寫入不會立即反映">
  回 `202` 時資料還沒寫進資料庫，讀取可能暫時看不到。需要「寫完立刻讀到」或「寫入結果要拿來做後續步驟」的流程（例如結帳、庫存扣減），不要使用非同步寫入。
</Important>

### Worker 的運作 [#worker-的運作]

| 機制 | 說明 |
| --- | --- |
| 雙重觸發的緩衝區 | 每隔 `WORKER_FLUSH_INTERVAL`（預設 5 秒）寫入一次；或某資料表的待寫入數量達到 `WORKER_BATCH_SIZE`（預設 100）就立即寫入 |
| 批次合併 | 依欄位結構分組，多筆 `INSERT` 合併成一個多行 `INSERT`、多筆 `UPDATE` 合併成一個 `UPDATE ... CASE`，缺值的欄位仍會觸發資料庫預設值 |
| 連線池 | 啟動時設定優化的連線池（最大連線 100、閒置 25） |
| 快取失效 | 批次更新、刪除成功後，主動清除 Redis 中對應的快取鍵，避免讀到舊資料 |
| 可靠確認 | 資料庫交易成功**且**快取清除後才向 Redis Stream 送出 `XAck`；Worker 中途崩潰時，訊息不會遺失，會由其他 Worker 重新處理 |
| 水平擴展 | 利用 Redis Stream 消費者組，啟動多個 Worker 實例即可線性提高處理能力，不會重複處理 |

## 排程 [#排程]

在建立[工作流](/docs/workflow)時設定 Cron 排程，由雲端排程服務在指定時間呼叫該工作流。這補上了工作流「只能 HTTP 觸發」的限制，例如每天凌晨結算、每小時同步資料。

詳見[工作流引擎的排程](/docs/workflow)。

## Serverless 部署 [#serverless-部署]

雲端部署時，`scaffold build` 會編譯出：

| 執行檔 | 用途 |
| --- | --- |
| 主 API 執行檔 | 對接 API Gateway，處理 HTTP／REST／GraphQL，以 Lambda 執行 |
| `ws_main` | 開啟 `--ws` 時另外編譯，對接 API Gateway WebSocket（`$connect`、`$disconnect`、`$default`） |

- 以 Lambda 執行，**閒置時不產生運算費用**（pay-as-you-go），流量增加時自動擴展。
- 專案的設定、工作流與 WebSocket 的連線狀態都存放在雲端的託管資料庫，不依賴常駐的伺服器記憶體。

<Note title="與常駐資料庫比較">
  常駐的 PostgreSQL 與應用伺服器即使沒有流量也要持續付費。Serverless 的運算部分按使用量計費，適合流量起伏大或早期的專案。
</Note>

## 方案的 API 速率上限 [#方案的-api-速率上限]

| 方案 | API 速率上限 |
| --- | --- |
| Free | 10 RPS／Burst 30 |
| Hobby | 30 RPS／Burst 60 |
| Pro | 100 RPS／Burst 200 |
| Business | 10000 RPS／Burst 5000 |

超過上限的請求回 `429`。目前沒有每月請求額度與超額計費。

數字以產品「方案」頁為準。

## 疑難排解 [#疑難排解]

<Accordions>
<Accordion title="寫入回 202，但查不到資料？">

這是非同步寫入的正常行為，資料在佇列裡等 Worker 寫入（最多約 `WORKER_FLUSH_INTERVAL`）。確認 Worker 有在執行。需要立即一致的流程請關閉非同步寫入。

</Accordion>
<Accordion title="啟用 Redis 後某些欄位被清空？">

請重新部署 API 後再試；專案頁首出現「立即更新」提示時，請先更新。

</Accordion>
<Accordion title="排程沒有執行？">

確認工作流建立時有設定 Cron，且 Cron 表達式合法；刪除工作流會一併移除排程。

</Accordion>
</Accordions>

## 相關資源 [#相關資源]

- [工作流引擎](/docs/workflow)
- [原子操作](/docs/atomic)
- [運作原理](/docs/architecture)
