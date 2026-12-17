# Special columns (@type)

- URL: https://revetw.github.io/cga-docs/en/docs/annotations/column-types
- Summary: Use @type to encrypt a column automatically, fill in a time or user id, and restrict changes to admin.
- Product: CodeGenApps (CGA)

## Overview [#overview]

The `@type` tag is used on columns and decides how the platform handles a column's value automatically when data is written, for example encrypting a password, filling in the created time, or restricting changes to administrators. This page explains the purpose and behavior of each type in turn. Several `@type` tags can be stacked on one column, except that `auto_createdtime` and `auto_updatedtime` are mutually exclusive, and `atomic` cannot share a column with any type other than `admin_only`.

| `@type` | Purpose | When it happens |
| --- | --- | --- |
| `encode` | Encrypts with bcrypt | Create and update |
| `auto_createdtime` | Fills in the current time | Create |
| `auto_updatedtime` | Fills in the current time | Update only |
| `auto_set_user_id` | Fills in the id of the signed-in user | Create |
| `admin_only` | Only admin can write; values from other roles are stripped | Write |
| `@owner_can_set` | Used with `admin_only`: the data owner can change the column to specified values | Update |
| `atomic` | Generates the atomic increment / decrement endpoint | See [Atomic operations](/docs/atomic) |

<Important title="Syntax">
  The value of `@type` has no quotes and can be stacked: `@type=encode @type=admin_only`. `auto_createdtime` and `auto_updatedtime` are mutually exclusive on one column.
</Important>

## encode: password encryption [#encode-password-encryption]

```sql
COMMENT ON COLUMN users.password_hash IS 'Password hash @type=encode @rule=hide';
```

- On create or update, the service layer encrypts the plaintext it receives with bcrypt before writing it to the database.
- Combined with [`@rule=hide`](/docs/annotations/validation-and-output), responses do not contain the column, so the hash cannot leak.
- If you want the frontend to send the value under the name `password`, add `@alias=password`.

## auto_createdtime and auto_updatedtime: automatic timestamps [#auto_createdtime-and-auto_updatedtime-automatic-timestamps]

```sql
COMMENT ON COLUMN posts.created_at IS 'Created time @type=auto_createdtime';
COMMENT ON COLUMN posts.updated_at IS 'Updated time @type=auto_updatedtime';
```

- `auto_createdtime`: set to the current time on creation. This is filled in by the database **default value**, so the column needs the default `CURRENT_TIMESTAMP` (or `now()`). Without it, saving shows an `AUTO_CREATED_NO_DEFAULT` warning, and the time of new rows will be empty.
- `auto_updatedtime`: set to the current time on **update** only (nothing is filled in on creation; if you need a value on creation, set a column default such as `DEFAULT now()`).
- Columns marked `auto_createdtime` or `auto_updatedtime`, and auto-increment ids, are excluded automatically from the input of REST create / update requests, so the client does not have to provide them even if the database says `NOT NULL`. GraphQL additionally excludes columns by name (`created_at`, `updated_at`, `create_time`, `update_time`).

## auto_set_user_id: bind to the current user automatically [#auto_set_user_id-bind-to-the-current-user-automatically]

```sql
COMMENT ON COLUMN posts.user_id IS 'Author @type=auto_set_user_id';
```

- When data is created, the server takes the signed-in user's id from the JWT and fills it into this column.
- An ordinary user **cannot specify or tamper with** this column: even if the request carries a value, it is replaced with the signed-in user's own id, which prevents creating data in someone else's name.
- When admin creates data, it may specify this column explicitly (for example to create data on behalf of a member). If it is not given, admin's own id is used.
- This is the basis for "everyone sees only their own data", combined with the `user_id = actor.id` condition of [`@oso`](/docs/annotations/permissions).
- WebSocket works the same way: the identity resolved when the connection is established is carried into every later action.

## admin_only: only admin can write [#admin_only-only-admin-can-write]

```sql
COMMENT ON COLUMN users.is_active IS 'Active @type=admin_only';
```

- When a role that is **not `admin`** (or a request without a valid token) sends this column through create, update, `PATCH` or batch write, the server **silently strips** the column's value: the other columns are written as usual, and **`403` is not returned**.
- When `admin` writes, the column's value takes effect normally.
- It applies to the ordinary CRUD of REST, GraphQL and WebSocket.
- It prevents mass assignment: a user cannot slip columns such as `is_active` or `is_pinned` into a request when only administrators should change them.
- It can be stacked with other `@type` tags, for example `@type=encode @type=admin_only`. A non-admin value is stripped first, so it never enters the encryption flow.

<Note title="Example">
  A user can change their own nickname, but even if the request carries `"is_active": true`, `is_active` does not change.
</Note>

## owner_can_set: let owners set specific values [#owner_can_set-let-owners-set-specific-values]

An `admin_only` column sometimes needs to let the data owner make a "specific change". For example a member may cancel their own booking (`status` becomes `cancelled`) but must not set it to "confirmed" themselves. Add `@owner_can_set="value1,value2"` to the same column:

```sql
COMMENT ON COLUMN bookings.user_id IS 'Member who booked @type=auto_set_user_id';
COMMENT ON COLUMN bookings.status  IS 'Status @type=admin_only @owner_can_set="cancelled"';
```

- Conditions of use: it can only be used with `@type=admin_only`; the table must have an `@type=auto_set_user_id` column (used to tell who the owner is); values may only use letters, digits and `_ . : -`. If these are not met, saving the schema is blocked (error code `OWNER_CAN_SET_INVALID`).
- On update (`PUT` / `PATCH`, batch update `PUT /{table}/batch`, GraphQL update): if the data owner changes the column to a value in the list → allowed. Changing it to another value, or modifying someone else's data → **`403`**, and nothing in the whole request is written. The endpoint must require sign-in.
- It is not allowed on creation: the column is ignored as before, and the column default is used.
- SQL Builder: when an `UPDATE` writes a value from the list as a fixed string and the `WHERE` contains `<owner column> = :current_user_id`, it is no longer limited to admin (sign-in is still required). For example `UPDATE bookings SET status = 'cancelled' WHERE id = :id AND user_id = :current_user_id`.
- **Tables with a composite primary key are not supported**: currently only admin can write to such tables.
- For an `admin_only` column without `@owner_can_set`, behavior is unchanged (values from non-admins are silently stripped).

## atomic: atomic increment and decrement [#atomic-atomic-increment-and-decrement]

`@type=atomic` on an `INT` / `BIGINT` column automatically generates the endpoint `POST /api/{table}/{id}/{column}/adjust`, for adding and subtracting stock and points under high concurrency. See [Atomic operations and preventing overselling](/docs/atomic) for details.

## Example: the users table [#example-the-users-table]

```sql
COMMENT ON COLUMN users.password_hash IS 'Password hash @type=encode @alias=password @rule=hide';
COMMENT ON COLUMN users.is_active     IS 'Active @type=admin_only';
COMMENT ON COLUMN users.created_at    IS 'Row created time @type=auto_createdtime';
COMMENT ON COLUMN users.updated_at    IS 'Row updated time @type=auto_updatedtime';
```

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="You sent a column value but the database did not change?">

Check whether the column is marked `auto_set_user_id`, `admin_only` or an automatic timestamp. These columns do not accept client values (or only accept admin's), and the server decides them.

</Accordion>
<Accordion title="The password was not encrypted?">

Make sure `@type=encode` is written in the column comment (`COMMENT ON COLUMN`) and not in the table comment, and that the write goes through the API (only the service layer encrypts). Writing to the database with SQL directly does not trigger it.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Annotations overview](/docs/annotations)
- [Validation and output](/docs/annotations/validation-and-output)
- [Permissions @oso](/docs/annotations/permissions)
- [Authentication, roles and 2FA](/docs/auth)
