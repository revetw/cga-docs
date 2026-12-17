# 角色與權限

- URL: https://revetw.github.io/cga-docs/docs/auth/roles
- Summary: 預設的 users、roles、user_roles 資料表，角色如何進入 JWT，以及 owner-scoped 的做法。
- Product: CodeGenApps (CGA)

## 概觀 [#概觀]

本頁說明終端使用者的角色如何運作：角色存放在資料庫，登入時寫入 JWT，之後再由資料表上的 [`@oso` 規則](/docs/annotations/permissions)決定每個角色可以做什麼。這裡的角色是你應用程式的使用者角色，與後台開發團隊的專案角色是兩套不同的機制，後者請見[成員與角色](/docs/project-management/members)。

## 預設資料表 [#預設資料表]

預設 schema 包含三張認證相關的表：

| 資料表 | 用途 | 主要欄位 |
| --- | --- | --- |
| `users` | 使用者 | `id`、`account`、`provider`、`password_hash`、`is_active`、`totp_secret`、`created_at`、`updated_at` |
| `roles` | 角色定義 | `id`、`name`（唯一）、`description` |
| `user_roles` | 使用者與角色的對應 | `user_id`、`role_id` |

`users` 的 `(provider, account)` 組合唯一。`provider` 表示登入方式，例如 `email`、`phone`、`google`、`github`、`line`。

預設角色：

| id | name | 說明 |
| --- | --- | --- |
| 1 | `admin` | 超級管理員，擁有所有權限 |
| 2 | `editor` | 可以看、編輯 |
| 3 | `viewer` | 只能看 |
| 4 | `user` | 一般使用者，可讀寫自己的資料 |
| 5 | `manager` | 商品管理員，可讀寫商品資料 |

## 運作方式 [#運作方式]

1. 登入時，`GetRolesByUserID` 查詢 `user_roles` 取得該使用者的角色名稱。
2. 角色放進 access token 的 `roles`。
3. 每個請求，權限檢查以 token 中的角色與使用者 id 評估 `@oso` 規則。
4. 註冊時自動新增一筆 `user_roles`，角色為 `user`（id 4）。

要變更某個使用者的角色，編輯 `user_roles`（在 Data Manage 或透過 API，需要 admin 權限）。已簽發的 token 要到下次登入或換發後才會反映新角色。

## users 資料表的預設權限 [#users-資料表的預設權限]

預設 `users` 資料表註解已內建規則：

```sql
COMMENT ON TABLE users IS '使用者核心資料表 @oso={"rules":[
  {"actor":"admin","actions":["read","create","update","delete"],"condition":null},
  {"actor":"user","actions":["read","update"],
    "condition":{"field":"id","operator":"eq","target":"actor.id"}}
]}';
```

| 角色 | 效果 |
| --- | --- |
| `admin` | 對所有使用者讀寫 |
| `user` | 只能讀取與修改 `id` 等於自己的那一筆 |

`is_active` 與 `totp_secret` 都標了 `@type=admin_only`，一般使用者改不到。

`roles` 與 `user_roles` 的預設權限：

| 資料表 | `admin` | `user` |
| --- | --- | --- |
| `roles` | 讀寫 | 只能讀取 |
| `user_roles` | 讀寫 | 只能讀取 `user_id` 等於自己的資料 |

其他角色（`editor`、`viewer`、`manager`）在預設資料表上**沒有任何規則**，需要時自己加到 `@oso`。

## owner-scoped：只能管自己的資料 [#owner-scoped只能管自己的資料]

這是最常用的模式：使用者只能看與改自己建立的資料。

<Steps>
<Step>

### 加上擁有者欄位 [#加上擁有者欄位]

在資料表加一個 `user_id` 欄位，標 [`@type=auto_set_user_id`](/docs/annotations/column-types)，建立時自動填入目前使用者。

</Step>
<Step>

### 寫 `@oso` 規則 [#寫-oso-規則]

給 `user` 角色建立權限，並讓讀、改、刪帶上 `user_id eq actor.id` 的條件。

</Step>
</Steps>

```sql
COMMENT ON COLUMN notes.user_id IS '擁有者 @type=auto_set_user_id';
COMMENT ON TABLE notes IS '筆記 @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["create"],"condition":null},
  {"actor":"user","actions":["read","update","delete"],
    "condition":{"field":"user_id","operator":"eq","target":"actor.id"}}
]}';
```

效果：`user` 呼叫 `GET /api/notes` 時，系統自動加上 `WHERE user_id = <自己的 id>`；呼叫 `PUT /api/notes/{別人的 id}` 會被拒絕。

## 範例 [#範例]

### 目前登入者 [#目前登入者]

```bash
curl http://localhost:8080/api/users/me \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

### 查詢某使用者的角色 [#查詢某使用者的角色]

```bash
curl http://localhost:8080/api/users/1/roles \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

## 相關資源 [#相關資源]

- [認證、角色與 2FA](/docs/auth)
- [權限 @oso](/docs/annotations/permissions)
- [特殊欄位 @type](/docs/annotations/column-types)
