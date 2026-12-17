# 欄位型別

- URL: https://revetw.github.io/cga-docs/docs/schema-designer/field-types
- Summary: Designer 提供的 PostgreSQL 型別，以及它們在後端與 API 的對應。
- Product: CodeGenApps (CGA)

## Designer 可選的型別 [#designer-可選的型別]

欄位型別決定資料如何儲存，也決定 API 如何序列化。本頁列出 Designer 可選用的型別、它們在後端與 JSON 中的對應，以及使用上的注意事項。

選 PostgreSQL 時，欄位型別下拉選單提供以下型別（共 23 種，含 ENUM）。這份清單與儲存時伺服器驗證用的規則一致：

| 分類 | 型別 |
| --- | --- |
| 整數 | `SMALLINT` `INTEGER` `BIGINT` |
| 精確小數 | `DECIMAL` `NUMERIC` |
| 浮點數 | `REAL` |
| 字串 | `VARCHAR` `TEXT` |
| 二進位 | `BYTEA` |
| 時間 | `DATE` `TIMESTAMP` `TIMESTAMPTZ` |
| 布林 | `BOOLEAN` |
| 網路位址 | `CIDR` `INET` `MACADDR` |
| 幾何 | `POINT` |
| 搜尋與向量 | `TSVECTOR` `VECTOR` |
| 結構化 | `JSON` `JSONB` `UUID`（可當一般欄位，不可當主鍵） |
| 列舉 | `ENUM`（可選的值直接設定在欄位上） |

## 型別對照表 [#型別對照表]

資料庫型別如何對應到後端（Go）型別。API 的 JSON 欄位就是依此序列化。

| PostgreSQL 型別 | 後端型別 | JSON 長相 |
| --- | --- | --- |
| `varchar` `char` `text` | `string` | 字串 |
| `smallint` `integer` | `int` | 數字 |
| `bigint` | `int64` | 數字 |
| `numeric` `decimal` | `decimal.Decimal` | 精確小數 |
| `real` `double precision` | `float64` | 數字 |
| `boolean` | `bool` | `true` / `false` |
| `timestamp` `timestamptz` `date` | `time.Time` | ISO 時間字串；時間點建議一律用 `TIMESTAMPTZ` |
| `json` `jsonb` | `json.RawMessage` | 原樣的 JSON |
| `uuid` | `uuid.UUID` | 字串 |
| `bytea` | `[]byte` | 二進位；檔案請存 S3、欄位存網址（`TEXT`），不要存 `BYTEA` |
| `tsvector` `inet` `cidr` `macaddr` | `string` | 字串 |
| `point` | `Point` | 座標物件 `{"x":1.2,"y":3.4}` |
| `vector` | `pgvector.Vector` | 數字陣列 |
| `halfvec` | `pgvector.HalfVector` | 數字陣列 |
| `sparsevec` | `SparseVector` | 稀疏向量 |
| 列舉 | 依列舉名稱產生的 Go 型別 | 字串（限定的值） |

### 陣列 [#陣列]

`text[]`、`varchar[]`、`int[]`、`bigint[]`、`boolean[]`、`float[]` 都支援，在 API 中是 JSON 陣列。其他元素型別的陣列會退化成字串陣列。

<Note title="halfvec、sparsevec">
  Designer 的型別清單只有 `VECTOR`，選了 `VECTOR` 之後，可以在欄位的「儲存格式」選 `vector`、`halfvec` 或 `sparsevec`。
</Note>

<Note title="金額請用 numeric">
  金額一律用 `NUMERIC` / `DECIMAL`，API 會以精確小數處理。不要用 `REAL` 或浮點數存錢，會有精度誤差。
</Note>

## 不支援的型別 [#不支援的型別]

<Important title="不支援的型別在儲存時會被擋下">
  用了型別清單以外的型別（例如 `TIME`），儲存時會得到 `TYPE_UNSUPPORTED` 錯誤，**不會儲存**。先改成下表的替代方案。
</Important>

| 想用的型別 | 狀態 | 建議改用 |
| --- | --- | --- |
| `TIME` | 不支援：回傳格式錯誤（`0000-01-01T14:30:00Z`） | 時間點用 `TIMESTAMPTZ`；只要時分用 `VARCHAR(5)`（`HH:MM`） |
| `money` | 不在清單內 | `NUMERIC(12,2)`，另外一個欄位存幣別 |
| `interval` | 不在清單內 | `INTEGER`（秒或分鐘數）或 `BIGINT` |
| `bit` | 不在清單內 | `BOOLEAN`，或 `INTEGER` 當位元遮罩 |
| `range` | 不在清單內 | 兩個欄位：起點與終點 |
| `hstore` | 不在清單內 | `JSONB` |

<Note title="直接在資料庫建立的欄位">
  如果型別是繞過 Designer、直接在資料庫建立的，`scaffold` 讀取時會把不認識的型別退化成字串並在日誌留下警告（`interval` 會明確以字串處理）。建議一律透過 Designer 管理 schema，讓驗證生效。
</Note>

## 特殊型別的設定 [#特殊型別的設定]

### 列舉（ENUM） [#列舉enum]

PostgreSQL 的 Designer **沒有獨立的列舉分頁**，ENUM 的可選值直接設定在欄位上：

1. 欄位型別選 `ENUM`。
2. 在欄位的詳細設定，於「值」輸入可選的值；可以用逗號一次輸入多個（例如 `pending,paid,shipped`）。

儲存後，系統為這個欄位建立一個名為 `{資料表}_{欄位}_enum` 的列舉型別。API 會把可選的值當作限定字串。

- 沒有任何值的 `ENUM` 欄位會被檢查擋下，無法儲存。
- 設計建議會提醒「看起來是狀態或類型的文字欄位」改成 `ENUM`（例如 `status`、`type`），避免拼錯或出現未定義的狀態。

### 向量（VECTOR） [#向量vector]

向量欄位用於相似度搜尋（AI／RAG 應用）。設定項目：

| 設定 | 選項 |
| --- | --- |
| 大小 | 向量維度，例如 `1536` |
| 索引類型 | `ivfflat`、`hnsw` |
| 距離度量 | `l2_distance`、`cosine_distance`、`inner_product` |

<Note title="介面上還有其他距離度量">
  設定視窗另外列出 `hamming_distance`、`jaccard_distance`，但平台目前只支援上表三種；選了其他值，儲存時會得到 `ANNOTATION_INVALID` 警告並被忽略。
</Note>

這些設定會寫成欄位的 `@vector_searchable` 註解，並自動生成 `/{table}/search/vector` 端點。若資料表有 `vector` 欄位但沒設定註解，系統會**預設啟用向量搜尋**，使用第一個 `vector` 欄位與 `cosine_distance`。見[進階 API 能力](/docs/advanced-api)。

<Important>
  `vector` 需要指定維度，例如 `VECTOR(1536)`。超過 2000 維（`halfvec` 超過 4000 維）又建立了 HNSW／IVFFlat 索引時，會被檢查擋下；請降低維度，或不建立索引。
</Important>

### 全文檢索（TSVECTOR） [#全文檢索tsvector]

建立一個名為 `search_vector` 的 `TSVECTOR` 欄位並建索引，列表 API 的 `q` 參數就會自動啟用全文檢索。見[進階 API 能力](/docs/advanced-api)。

### JSON 與陣列 [#json-與陣列]

陣列在欄位詳細設定用「宣告陣列」開啟。結構彈性的資料優先使用 `JSONB`，API 會原樣傳回，不會解析或驗證其內容。

## 選型別的速查 [#選型別的速查]

| 想存什麼 | 用什麼 |
| --- | --- |
| 名稱、標題 | `VARCHAR`（記得設長度） |
| 長文章 | `TEXT` |
| 數量、庫存 | `INTEGER` / `BIGINT`（庫存加扣見[原子操作](/docs/atomic)） |
| 金額 | `NUMERIC(12,2)` |
| 開關 | `BOOLEAN` |
| 建立／更新時間 | `TIMESTAMPTZ`（搭配 `auto_createdtime` 等註解） |
| 彈性欄位 | `JSONB` |
| 對外公開的識別碼 | `UUID` |
| 嵌入向量 | `VECTOR` |

## 相關資源 [#相關資源]

- [設計資料表](/docs/schema-designer)
- [註解系統](/docs/annotations)
- [進階 API 能力](/docs/advanced-api)
