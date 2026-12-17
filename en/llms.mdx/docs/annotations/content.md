# Annotations

- URL: https://revetw.github.io/cga-docs/en/docs/annotations
- Summary: Control the behavior, validation and security of the API with @ tags in the database COMMENT. Includes the syntax rules and a quick reference of all tags.
- Product: CodeGenApps (CGA)

## Overview [#overview]

Annotations are how CGA expresses rules: the behavior of columns, input validation and access permissions are all written in the database `COMMENT` instead of being written as code. You add tags starting with `@` to the comment of a table or column, and after you deploy again, the generated API adjusts its behavior according to the tags. This page first introduces the syntax and an overview of the tags, and the details of each kind of tag are in the sub-pages that follow.

```sql
COMMENT ON COLUMN users.password_hash IS 'Password hash @type=encode @alias=password @rule=hide';
```

The effect of this one line:

- The value is encrypted with bcrypt on write (`@type=encode`).
- The JSON column name in the API is `password`, not `password_hash` (`@alias=password`).
- No response contains this column (`@rule=hide`).

<Note title="You do not have to write tags by hand">
  The column editor of Schema Designer turns these tags into drop-downs and check boxes, and permissions have a dedicated editor. Writing SQL directly gives the same result, so you can choose either way according to your preference.
</Note>

## How it works [#how-it-works]

1. You write annotations into the comment of a table (`COMMENT ON TABLE`) or a column (`COMMENT ON COLUMN`).
2. At deployment, the generator reads the comments and parses the tags (see [How it works](/docs/architecture)).
3. The generator adjusts the DTOs, services, handlers, routes and permission rules according to the tags.

A comment can contain ordinary descriptive text together with several tags, separated by spaces. The descriptive text becomes the description in Swagger.

## Syntax rules [#syntax-rules]

<Important title="Points to note when writing tags">
  - The value of `@type` has no quotes, and it can be stacked, for example `@type=encode @type=admin_only`.
  - `auto_createdtime` and `auto_updatedtime` conflict in meaning, so a column can use only one of them.
  - The value of `@oso` is a piece of JSON (`{"rules":[...]}`), which must be valid JSON. If the format is wrong or the brackets do not match, the platform does not stop processing but falls back to the safe default "only admin can access". The `ANNOTATION_INVALID` warning on save appears only when the braces are balanced but the content is not valid JSON; with a missing `=` or `{`, or unclosed braces, there is no warning on save, and the table simply becomes admin-only at runtime.
  - `@rule`, `@alias` and `@validate` accept both quoted and unquoted forms. `@type` accepts only the unquoted form, and `@type="encode"` does not take effect.
</Important>

| Tag | How to write the value | Example |
| --- | --- | --- |
| `@type` | No quotes, can be stacked | `@type=encode` |
| `@rule` | A single value | `@rule=hide` |
| `@alias` | The alias | `@alias=fullName` |
| `@validate` | Rules wrapped in double quotes | `@validate="required,email"` |
| `@default_filter` | Double quotes: `operator,value` | `@default_filter="eq,true"` |
| `@public_methods` | A JSON array | `@public_methods=["GET"]` |
| `@oso` | A JSON object | `@oso={"rules":[...]}` |
| `@webhooks` | A JSON object | `@webhooks={"after":{"C":"https://..."}}` |
| `@vector_searchable` | Double quotes: `index type,distance metric` | `@vector_searchable="hnsw,cosine_distance"` |

## Tag reference [#tag-reference]

| Tag | Applies to | Purpose | See |
| --- | --- | --- | --- |
| `@type=encode` | Column | bcrypt encryption on write | [Special columns](/docs/annotations/column-types) |
| `@type=auto_createdtime` | Column | Fills in the time automatically on creation | [Special columns](/docs/annotations/column-types) |
| `@type=auto_updatedtime` | Column | Fills in the time automatically on creation and update | [Special columns](/docs/annotations/column-types) |
| `@type=auto_set_user_id` | Column | Fills in the id of the signed-in user on creation | [Special columns](/docs/annotations/column-types) |
| `@type=admin_only` | Column | Only admin can write; values from other roles are silently stripped | [Special columns](/docs/annotations/column-types) |
| `@owner_can_set` | Column | Used with `admin_only`: the data owner can change the column to specified values | [Special columns](/docs/annotations/column-types) |
| `@type=atomic` | Column | Generates the atomic increment / decrement endpoint | [Atomic operations](/docs/atomic) |
| `@validate` | Column | Column validation | [Validation and output](/docs/annotations/validation-and-output) |
| `@alias` | Column | Renames the column in the API JSON | [Validation and output](/docs/annotations/validation-and-output) |
| `@rule=hide` | Column | Hidden from responses | [Validation and output](/docs/annotations/validation-and-output) |
| `@default_filter` | Column | Forces a filter on lists | [Validation and output](/docs/annotations/validation-and-output) |
| `@oso` | Table | Permission rules (ABAC) | [Permissions](/docs/annotations/permissions) |
| `@public_methods` | Table | Specifies actions that need no token | [Permissions](/docs/annotations/permissions) |
| `@webhooks` | Table | Triggers a webhook when data changes | [Advanced API](/docs/advanced-api) |
| `@vector_searchable` | Column | Vector similarity search | [Advanced API](/docs/advanced-api) |

## How to use [#how-to-use]

In Schema Designer:

<Steps>
<Step>Expand the column you want to configure, and choose tags in the "Annotation" area (or type text directly).</Step>
<Step>Table-level tags (`@oso`, `@public_methods`, `@webhooks`) are set in the table information or the permission editor.</Step>
<Step>Save, then press "Deploy" to apply it.</Step>
</Steps>

Column annotations are set in the "Annotation" area after you expand the column in the "Tables" tab. Table-level permissions (`@oso`) are set in the permission editor of the table information.

## Related resources [#related-resources]

- [Special columns @type](/docs/annotations/column-types)
- [Validation and output](/docs/annotations/validation-and-output)
- [Permissions @oso](/docs/annotations/permissions)
- [Designing tables](/docs/schema-designer)
