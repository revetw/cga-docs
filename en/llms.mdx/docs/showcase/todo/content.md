# Showcase B — Multi-user to-do / expenses

- URL: https://revetw.github.io/cga-docs/en/docs/showcase/todo
- Summary: Use the owner-scoped rules of @oso so each user can see and change only their own data, without writing any permission code.
- Product: CodeGenApps (CGA)

## Overview [#overview]

This example builds a to-do list shared by many users: each user can see and change only their own to-dos, while admins can view all of them. It uses only annotations and authentication and no code, which makes it a good first exercise for understanding how to "define the backend specification with tables and annotations".

**Chapters used:** [Designing tables](/docs/schema-designer) · [Special columns @type](/docs/annotations/column-types) · [Permissions @oso](/docs/annotations/permissions) · [Authentication](/docs/auth)

| Requirement | How |
| --- | --- |
| Record whose it is automatically on creation | Mark `user_id` with `@type=auto_set_user_id` |
| Can only see and change your own | The `user_id eq actor.id` condition in `@oso` |
| Admins see everything | An `admin` rule with `condition` set to `null` |
| Cannot read without signing in | Having `@oso` → all endpoints are private |

## Prerequisites [#prerequisites]

- The project already has the default `users` table. Newly registered users automatically get the `user` role.

## Steps [#steps]

### 1. Create the table [#1-create-the-table]

In the Schema Designer, add `todos`:

| Column | Type | Settings |
| --- | --- | --- |
| `id` | `INTEGER` | Primary key, auto-increment |
| `user_id` | `INTEGER` | Not null |
| `title` | `VARCHAR(200)` | Not null |
| `done` | `BOOLEAN` | Not null, default `false` |
| `due_date` | `DATE` | Nullable |
| `created_at` | `TIMESTAMPTZ` | Not null, default `now()` |

Drag the dot of `todos.user_id` to `users.id` to create the relationship (choose `Cascade` for deletion, so that to-dos are removed together when a user is deleted).

### 2. Write the annotations [#2-write-the-annotations]

Column annotations:

```sql
COMMENT ON COLUMN todos.user_id    IS 'Owner @type=auto_set_user_id';
COMMENT ON COLUMN todos.title      IS 'Title @validate="required,min=1,max=200"';
COMMENT ON COLUMN todos.created_at IS 'Created at @type=auto_createdtime';
```

Table annotation (permissions):

```sql
COMMENT ON TABLE todos IS 'To-dos @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["create"],"condition":null},
  {"actor":"user","actions":["read","update","delete"],
    "condition":{"field":"user_id","operator":"eq","target":"actor.id"}}
]}';
```

<Note title="Why the create rule has no condition">
  If `create` is placed in a rule that has a condition, it only takes effect when `condition.field` is an `auto_set_user_id` column. So `create` is split into its own rule with `condition: null`, and the condition is added only to read, update and delete.
</Note>

### 3. Save and deploy [#3-save-and-deploy]

Save, wait for the diff to finish, then deploy. In Swagger you should see the CRUD endpoints of `/api/todos`. `user_id` does not appear in the create request.

### 4. Register two users and sign in [#4-register-two-users-and-sign-in]

```bash
# Register (needs the API Key)
for u in alice@example.com bob@example.com; do
  curl -s -X POST $API/api/auth/register \
    -H "X-API-KEY: $API_KEY" -H "Content-Type: application/json" \
    -d "{\"account\":\"$u\",\"password\":\"password123\"}"
done

# Sign in to get the tokens
ALICE=$(curl -s -X POST $API/api/auth/login -H "X-API-KEY: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"account":"alice@example.com","password":"password123"}' | jq -r .data.access_token)
BOB=$(curl -s -X POST $API/api/auth/login -H "X-API-KEY: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"account":"bob@example.com","password":"password123"}' | jq -r .data.access_token)
```

### 5. Verify the isolation [#5-verify-the-isolation]

```bash
# Alice creates two; no need to send user_id
curl -s -X POST $API/api/todos -H "Authorization: Bearer $ALICE" \
  -H "Content-Type: application/json" -d '{"title":"Buy milk"}'
curl -s -X POST $API/api/todos -H "Authorization: Bearer $ALICE" \
  -H "Content-Type: application/json" -d '{"title":"Write docs"}'

# Bob creates one
curl -s -X POST $API/api/todos -H "Authorization: Bearer $BOB" \
  -H "Content-Type: application/json" -d '{"title":"Go running"}'

# Each lists their own: Alice sees only her 2, Bob only 1
curl -s "$API/api/todos" -H "Authorization: Bearer $ALICE"
curl -s "$API/api/todos" -H "Authorization: Bearer $BOB"
```

Expected results:

| Action | Result |
| --- | --- |
| Alice lists | Only Alice's 2 (the system adds `WHERE user_id = Alice's id` automatically) |
| Bob lists | Only Bob's 1 |
| Bob reads, changes or deletes one of Alice's (`/api/todos/{Alice's id}`) | Rejected (`403`) |
| No token | `401` |
| Alice forces `"user_id": 999` when creating | Ignored; the recorded id is still Alice's |

## Extension: expenses [#extension-expenses]

Replace `todos` with `expenses`, and the same annotations and permissions become a personal expense tracker:

| Column | Type | Description |
| --- | --- | --- |
| `amount` | `NUMERIC(12,2)` | Always use `NUMERIC` for money |
| `category` | `VARCHAR(50)` | Category |
| `spent_at` | `DATE` | Date of spending |

Use `meta` and `groupBy` from [list queries](/docs/generated-api/list-queries) for statistics, for example the total of each category:

```text
GET /api/expenses?groupBy=category&meta=sum(amount)
```

<Tip>
  Compare the statistics using two accounts to confirm each one counts only their own data.
</Tip>

## Using it in the frontend [#using-it-in-the-frontend]

After sign-in, put the `access_token` in the `Authorization: Bearer` header of every request. The frontend does not need to (and should not) send `user_id` or filter by itself. AI tools can use `api_endpoint_schema` of the [MCP tools](/docs/ai-reference) to look up the structure of each endpoint.

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="Creating a to-do returns 403?">

The user's role may not be `user` (for example `user_roles` was edited by hand), or `@oso` has no `create` rule for `user`. Check [Roles and permissions](/docs/auth/roles).

</Accordion>
<Accordion title="Everyone can see all the data?">

Check whether the `read` rule of `user` has a `condition` (instead of `null`), and whether that user was also assigned `admin`.

</Accordion>
<Accordion title="The whole table can be read without signing in?">

When a table's annotation has no `@oso`, all its endpoints are public. See [Permissions](/docs/annotations/permissions).

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Permissions @oso](/docs/annotations/permissions)
- [Roles and permissions](/docs/auth/roles)
- [Showcase C: Flash sale](/docs/showcase/flash-sale)
