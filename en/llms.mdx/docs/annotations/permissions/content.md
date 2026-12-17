# Permissions (@oso and @public_methods)

- URL: https://revetw.github.io/cga-docs/en/docs/annotations/permissions
- Summary: Define roles and attribute-based access control (ABAC) with @oso, and let specific actions skip the token with @public_methods.
- Product: CodeGenApps (CGA)

## Overview [#overview]

Permissions decide who can do what to which data. CGA implements attribute-based access control (ABAC) with [Oso](https://www.osohq.com/). The rules are written directly in the `@oso` annotation of a table, can be as fine as a single record, and are shared by REST, GraphQL and WebSocket. This is the part that most needs careful checking when you design tables, and we recommend reading it together with [Security best practices](/docs/security).

<Important title="A table without @oso is public">
  When a table comment has **no** `@oso` tag, all endpoints of that table are registered under `/api/public/` and **need no sign-in**.
  As soon as you add `@oso`, all endpoints become private by default and require a JWT. Make sure every table that needs protection has `@oso`.
</Important>

## Rule structure [#rule-structure]

The value of `@oso` is `{"rules":[ ... ]}`, and each rule has three fields:

| Field | Type | Description |
| --- | --- | --- |
| `actor` | String | The role the rule applies to, for example `admin`, `user`, `viewer` |
| `actions` | Array of strings | The allowed operations: `create`, `read`, `update`, `delete`, and `"*"` means all |
| `condition` | Object or `null` | The condition under which the rule takes effect. `null` means unconditional |

The structure of `condition`:

| Field | Description |
| --- | --- |
| `field` | The **resource** column to compare, for example `user_id` |
| `operator` | The comparison operator. Currently `eq` is supported |
| `target` | The **actor** attribute to compare with. Currently `actor.id` is supported |

### A complete example [#a-complete-example]

```sql
COMMENT ON TABLE posts IS 'Posts @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["create"],"condition":null},
  {"actor":"user","actions":["update","delete"],
    "condition":{"field":"user_id","operator":"eq","target":"actor.id"}},
  {"actor":"viewer","actions":["read"],"condition":null}
]}';
```

| Role | Effect |
| --- | --- |
| `admin` | All operations |
| `user` | Can create posts; can only update or delete posts whose `user_id` equals their own id |
| `viewer` | Read only |

### Only one kind of condition is supported [#only-one-kind-of-condition-is-supported]

`condition` currently supports only "**a column of this table `eq` `actor.id`**", that is, "access to your own data only":

| Field | Must be |
| --- | --- |
| `field` | A column name of this table |
| `operator` | `eq` |
| `target` | `actor.id` |

<Important title="Unsupported conditions are rejected">
  If the condition column does not exist, the operator is not `eq` or the target is not `actor.id`, saving gives an `OSO_CONDITION_UNSUPPORTED` error and **nothing is saved**. When code is generated, a rule with an incomplete or unsupported condition is **dropped** (which means it grants nothing) rather than allowing access, so that a list never returns the whole table. If all rules are dropped, the table falls back to "only `admin` can read and write" (sign-in is still required, so it does not become public).
</Important>

### A create with a condition [#a-create-with-a-condition]

<Important title="A create with a condition must be combined with auto_set_user_id">
  Within a rule that has a `condition`, `create` only takes effect if the `condition.field` column is marked [`@type=auto_set_user_id`](/docs/annotations/column-types) (filled in from the JWT on creation, so it is always the caller). Otherwise creation always returns `403`, and an `OSO_CONDITIONAL_CREATE` warning appears on save. The fix is to mark that column `auto_set_user_id`, or to write a separate `create` rule whose `condition` is `null`.
</Important>

### owner-scoped: see only your own data [#owner-scoped-see-only-your-own-data]

When a rule has a `condition` (for example `user_id eq actor.id`), the list query `GET /api/posts` **automatically** adds `WHERE user_id = <own id>` for that role. Users cannot see other people's data, and the frontend needs no extra filtering.

Combine it with [`@type=auto_set_user_id`](/docs/annotations/column-types) so that `user_id` is filled in on creation, and you get "everyone manages only their own data".

<Note title="Fault tolerance: fail closed">
  When the JSON of `@oso` is malformed (cannot be parsed, brackets do not match, `=` is missing), CGA does not allow access but applies the default rule "only `admin` can read and write". If a table suddenly can only be accessed by admin, check the JSON of the comment first.
</Note>

## Where roles come from [#where-roles-come-from]

When a user signs in, the system looks up the user's roles from the `roles` and `user_roles` tables and puts them in the `roles` of the JWT. The roles built into the default schema:

| id | name | Description |
| --- | --- | --- |
| 1 | `admin` | Super administrator with all permissions |
| 2 | `editor` | Can view and edit |
| 3 | `viewer` | Can only view |
| 4 | `user` | An ordinary user who can read and write their own data |
| 5 | `manager` | Product manager who can read and write product data |

A newly registered user gets the `user` (id 4) role by default. See [Authentication and roles](/docs/auth) for details.

## Public and private APIs [#public-and-private-apis]

Access control has two levels:

| Level | Rule |
| --- | --- |
| Whole table | With `@oso` → all endpoints are private (JWT required). Without `@oso` → all endpoints are under `/api/public/`, with no authentication |
| Action | `@public_methods` makes the **specified actions** of the table public |

### @public_methods: mixed mode [#public_methods-mixed-mode]

Use it when a table has `@oso` (private) but you want to loosen certain actions. The listed methods are routed to `/api/public/` and need no token, while the other actions are still protected by Oso, and Swagger automatically hides the lock icon of those endpoints.

```sql
-- Anyone can read, only admin can change
COMMENT ON TABLE dropdown_options IS 'Drop-down options
  @oso={"rules":[{"actor":"admin","actions":["*"]}]}
  @public_methods=["GET"]';
```

Typical case: a public form needs to read drop-down options, but only administrators can change the options.

## Which entry points check @oso [#which-entry-points-check-oso]

| Entry point | Does it check `@oso`? |
| --- | --- |
| REST (`/api/...`) | Yes |
| GraphQL | Yes |
| WebSocket | Yes |
| `apiNode` of a workflow | Depends on the workflow's **permission mode**: caller permissions **do** check, system permissions **do not**. See [Workflow permission model](/docs/workflow#workflow-permission-model) |
| SQL Console | **No** (an administrator tool; viewers can only read) |

## Nested expansion is protected too [#nested-expansion-is-protected-too]

For related objects expanded with `?expand=`, and for GraphQL nested queries, every child object goes through the Oso check again. A child object the caller is not allowed to read is filtered to `null`, so data does not leak through expansion.

## Example [#example]

### Multi-user to-do list: everyone sees only their own [#multi-user-to-do-list-everyone-sees-only-their-own]

```sql
CREATE TABLE todos (
  id        INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  user_id   INTEGER NOT NULL,
  title     VARCHAR(200) NOT NULL,
  done      BOOLEAN NOT NULL DEFAULT FALSE
);

COMMENT ON TABLE todos IS 'To-dos @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["create"],"condition":null},
  {"actor":"user","actions":["read","update","delete"],
    "condition":{"field":"user_id","operator":"eq","target":"actor.id"}}
]}';
COMMENT ON COLUMN todos.user_id IS 'Owner @type=auto_set_user_id';
```

The `user` role does not need to send `user_id` when creating a to-do. A list returns only their own to-dos, and modifying someone else's is rejected.

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="Only admin can access the whole table?">

Most likely the JSON of `@oso` failed to parse and the default rule was applied. Check it with a JSON validator, and make sure `{` follows `=` immediately.

</Accordion>
<Accordion title="Data can be read without signing in?">

The table may have no `@oso` (the whole table is public), or `@public_methods` lets that action through.

</Accordion>
<Accordion title="A user can see other people's data?">

Check that the `read` rule of `user` has a `condition` (`user_id eq actor.id`) and not `condition: null`.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Annotations overview](/docs/annotations)
- [Special columns @type](/docs/annotations/column-types)
- [Authentication, roles and 2FA](/docs/auth)
- [Generated API](/docs/generated-api)
