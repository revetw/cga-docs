# 關聯

- URL: https://revetw.github.io/cga-docs/docs/schema-designer/relationships
- Summary: 拉關聯線建立外鍵，並了解它如何變成 API 的巢狀展開。
- Product: CodeGenApps (CGA)

## 建立關聯 [#建立關聯]

關聯描述資料表之間的參照關係，會在資料庫中建立外鍵約束，並讓 API 支援關聯展開（`expand`）。本頁說明如何在畫布上建立一對一、一對多與多對多關聯，以及各項屬性的意義。

每個欄位左側都有一顆藍色小圓點，用來拖曳建立關聯。

<Steps>
<Step>

### 按住圓點 [#按住圓點]

按住起點欄位左邊的藍色圓點，拖出一條線。

</Step>
<Step>

### 放到目標欄位 [#放到目標欄位]

在另一張表的欄位上放開。

</Step>
<Step>

### 確認提案 [#確認提案]

Designer 會跳出關聯提案視窗，確認後才真正建立。

</Step>
</Steps>

拖拉的結果是一條從「外鍵欄位」指向「主鍵欄位」的關聯：

<Mermaid
  chart={`erDiagram
  users ||--o{ posts : "posts.user_id → users.id"
  users {
    int id PK
    string account
  }
  posts {
    int id PK
    string title
    int user_id FK
  }`}
/>

### Designer 會幫你判斷方向 [#designer-會幫你判斷方向]

通常你會從「普通欄位」（例如 `posts.user_id`）拉到「主鍵／唯一欄位」（例如 `users.id`）。Designer 依兩端的性質自動處理：

| 你拉的方向 | 結果 |
| --- | --- |
| 普通欄位 → 主鍵／唯一欄位 | 直接提案（最常見的正確操作） |
| 主鍵／唯一欄位 → 普通欄位 | 方向反了，**自動修正**後再提案 |
| 主鍵／唯一欄位 ↔ 主鍵／唯一欄位 | 請你選擇關係類型 |
| 普通欄位 ↔ 普通欄位 | 無法自動建立，因為目標欄位不是唯一鍵 |

<Important title="目標欄位必須是主鍵或唯一值">
  外鍵必須指向主鍵或有唯一值約束的欄位。如果目標是一個普通欄位，請先把它設為「唯一值」，或改拉到主鍵。
</Important>

同樣的兩個欄位之間已存在關聯時，不會重複建立；也不能把欄位連回自己。

### 多對多 [#多對多]

多對多關係需要一張**中介表**。在提案視窗選擇「多對多」，Designer 會自動建立：

| 項目 | 內容 |
| --- | --- |
| 資料表 | 名為 `{表A}_{表B}`，例如 `students` 與 `courses` 會得到 `students_courses` |
| 主鍵 | 自己的 `id`（`INTEGER`、自動遞增），符合[設計規則](/docs/schema-designer) |
| 外鍵欄位 | `{表A}_id`、`{表B}_id`，不允許空值，型別跟隨兩張表的主鍵 |
| 時間欄位 | `created_at`、`updated_at` |
| 聯合唯一約束 | `({表A}_id, {表B}_id)`，同一組關聯不會重複 |
| 關聯 | 兩條多對一關聯，刪除時為 `Cascade`（任一邊刪除，中介表的紀錄一併移除） |
| 權限 | 預設只有 `admin` 能存取（`@oso`）；要讓一般使用者使用，請自行修改權限 |

## 關聯的屬性 [#關聯的屬性]

在「關聯」分頁（或點畫布上的關聯線）可以編輯：

| 屬性 | 說明 |
| --- | --- |
| 名稱 | 關聯（外鍵約束）名稱，不可重複 |
| 起點／終點 | 哪個資料表的哪個欄位；可按「交換」對調 |
| 基數 | 一對一、一對多、多對一 |
| 多方標籤 | 純標示用 |
| 更新時（ON UPDATE） | 被參照的值變動時的行為 |
| 刪除時（ON DELETE） | 被參照的資料被刪除時的行為 |

`ON UPDATE` / `ON DELETE` 可選：

| 選項 | 行為 |
| --- | --- |
| 不採取動作（No action） | 預設；違反約束時拒絕 |
| 限制（Restrict） | 有子資料就禁止 |
| 連鎖（Cascade） | 子資料一起更新／刪除 |
| 設為空值（Set null） | 子資料的外鍵設為 `NULL`（該欄位需允許空值） |
| 設為預設值（Set default） | 子資料的外鍵設為預設值 |

<Note title="怎麼選刪除行為">
  文章屬於使用者、使用者刪除後文章也應消失 → `Cascade`。訂單參照商品、商品不該被隨意刪掉 → `Restrict`。
</Note>

## 關聯如何影響 API [#關聯如何影響-api]

資料庫的外鍵會讓生成的 API 多出**巢狀展開**能力，用 `expand` 查詢參數一次取回關聯資料：

| 寫法 | 效果 |
| --- | --- |
| `?expand=users` | 展開外鍵指向的物件（文章帶出作者） |
| `?expand=posts` | **反向一對多**：使用者帶出名下所有文章（即使資料庫沒有對應的物理外鍵也能偵測） |
| `?expand=posts.users.profiles` | 多層展開，無層數限制 |
| `?expand=users(id,account)` | 限定回傳欄位，其餘欄位完全不出現在 JSON 中 |

批次載入（Dataloader）讓這些展開以固定次數的查詢完成，不會有 N+1 問題。單一主鍵與複合主鍵都支援。

<Note title="展開不會越權">
  展開的每一個子物件都會再經過[權限（`@oso`）](/docs/annotations/permissions)檢查。呼叫者無權讀取的子物件，會被安全地過濾為 `null`；GraphQL 的巢狀查詢也一樣。
</Note>

REST 與 GraphQL 共用同一套關聯與權限，所以在 Designer 畫一條線，兩種協定都會得到對應的巢狀查詢。

## 相關資源 [#相關資源]

- [設計資料表](/docs/schema-designer)
- [自動生成的 API](/docs/generated-api)
- [認證、角色與 2FA](/docs/auth)
