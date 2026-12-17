# Saving, checks and deployment

- URL: https://revetw.github.io/cga-docs/en/docs/schema-designer/save-and-checks
- Summary: Which rules the server validates on save (errors and warnings), how saving differs from deploying, deployment plans for development and production, and plan limits.
- Product: CodeGenApps (CGA)

## Overview [#overview]

This page explains what happens after you finish designing tables: how to save, pass the platform's checks, and deploy to the development and production environments. It covers the error and warning codes on save, the deployment flow, the production deployment plan, and what to watch when changing existing tables.

After you change tables in Schema Designer, two actions are needed before the change takes effect:

| Action | What it does | Does the database change? |
| --- | --- | --- |
| **Save** | The server validates your ER diagram, stores it if it passes, and calculates the schema difference from the previous version | No |
| **Deploy** | Applies the difference to the database, then regenerates and builds the project API | Yes |

<Important title="You still need to deploy after saving">
  Saving only stores the design. For the database and the API to actually change, you must press "Deploy" as well. A deployment only uses the **last saved** version, and changes on screen that have not been saved are not deployed.
</Important>

## Validation on save [#validation-on-save]

When you press Save, the server validates the whole diagram against a shared rule set (`POST /api/projects/{id}/diagram/save`). The same rules are also provided to MCP tools and AI.

- **Errors**: nothing is saved, and Designer shows the number of errors and the first three.
- **Warnings**: the diagram is still saved, but you are asked to take note.

### Errors [#errors]

| Code | Description |
| --- | --- |
| `TABLE_DUPLICATE` | Duplicate table name (case-insensitive) |
| `TABLE_FORBIDDEN_SUFFIX` | A table name cannot end with `_test` |
| `FIELD_DUPLICATE` | Duplicate column name in the same table |
| `TYPE_UNSUPPORTED` | An unsupported type was used (for example `TIME`). See [Column types](/docs/schema-designer/field-types) |
| `PK_MISSING` | Missing primary key: every table must have an `id`, `INTEGER`, auto-incrementing primary key |
| `OSO_CONDITION_UNSUPPORTED` | The `@oso` condition is not supported: currently only "a column of this table `eq` `actor.id`" is supported (access to your own data only). The condition column must be a column of this table, the operator must be `eq`, and the target must be `actor.id` |
| `OWNER_CAN_SET_INVALID` | `@owner_can_set` is used incorrectly: it must be used together with `@type=admin_only`, the table must have an `@type=auto_set_user_id` column, there must be at least one value, and values may only use letters, digits and `_ . : -`. See [Special columns](/docs/annotations/column-types#owner_can_set-let-owners-set-specific-values) |
| `PK_INVALID` | The primary key must be a single column `id` of type `INTEGER` (`UUID` can be an ordinary column, not a primary key) |
| `*_NAME_EMPTY` | The table or column name is empty |
| `*_NAME_INVALID` | Names may only use letters, digits and underscores, and cannot start with a digit |
| `*_NAME_TOO_LONG` | The name is longer than 63 characters |
| `SYSTEM_TABLE_REMOVED` / `SYSTEM_TABLE_RENAMED` | System tables (`users`, `roles`, `user_roles`) cannot be deleted or renamed |
| `SYSTEM_FIELD_REMOVED` / `SYSTEM_FIELD_CHANGED` | Columns of system tables cannot be deleted, renamed or have their type changed |

### Warnings [#warnings]

| Code | Description |
| --- | --- |
| `TABLE_PUBLIC` | There is no `@oso`, so the API of this table is entirely public with no sign-in required. To protect it, add [`@oso`](/docs/annotations/permissions) |
| `PK_NOT_INCREMENT` | The primary key should be auto-incrementing |
| `AUTO_CREATED_NO_DEFAULT` | `@type=auto_createdtime` is set but the column has no default value. The created time is filled in by the database default, so without one new rows will have an empty value. Set the default to `CURRENT_TIMESTAMP` |
| `*_NAME_STYLE` | Names should use lowercase snake_case |
| `*_NAME_RESERVED` | The name is an SQL reserved word or a Go keyword, which can cause generation or query failures |
| `ANNOTATION_INVALID` | An annotation value is not valid. For example a `@type` that is not in the list is ignored; when `@oso` has balanced braces but its content is not valid JSON, this warning appears on save. For more serious malformations (a missing `=` or `{`, unclosed braces) there is **no** warning on save; in every case, at runtime **only `admin` can access that table** instead of the annotation being ignored |
| `OSO_CONDITIONAL_CREATE` | A `create` rule with a condition does not take effect. See [Permissions](/docs/annotations/permissions) |
| `SYSTEM_FIELD_ADDED` | Adding columns to a system table is discouraged. Use a new table linked with `user_id` instead |

<Note title="The reminder about public tables appears only once">
  A table that was already public the last time you saved does not trigger the `TABLE_PUBLIC` reminder again, so that tables made public on purpose do not raise a warning every time.
</Note>

### Design suggestions [#design-suggestions]

After saving, Designer may show "Design suggestions (N items, not blocking the save)" (at most 5 are listed). These are optimization reminders that **do not block saving**. Each comes with a reason and a suggested fix, and **the same suggestion is only shown the first time it appears** and does not repeat.

| Code | What it reminds you of |
| --- | --- |
| `OWNER_FIELD_NOT_AUTO` | A permission uses a column to decide "the owner", but the frontend can fill that column itself. Mark it `@type=auto_set_user_id` |
| `PERSONAL_DATA_READABLE` | A role can read all data (no condition) but the table contains personal data columns. If it should only see its own, add a condition |
| `PUBLIC_WRITE` | `@public_methods` lets people who are not signed in write. This is only needed for things like sign-up forms and comments |
| `MISSING_TIMESTAMPS` | Add `created_at` (`auto_createdtime`) and `updated_at` (`auto_updatedtime`) |
| `SENSITIVE_FIELD_EXPOSED` | A column that looks sensitive (password, token, key, national ID, card number and so on) will be returned as is. Use `@rule=hide`, restrict read permissions, and use `@type=encode` for passwords |
| `MONEY_FLOAT` | An amount column uses a floating-point type. Change it to `NUMERIC(12,2)` |
| `STATUS_AS_TEXT` | A status or type column should be an `ENUM` |
| `FK_NO_INDEX` | Foreign key columns should have an index |
| `FK_NAME` | Foreign key columns should be named `{referenced table in singular}_id` |
| `MISSING_VALIDATE` | For example, email and URL columns should have format validation |
| `JOIN_NO_UNIQUE` | A join table for many-to-many should have a unique index on its two foreign keys |
| `REDUNDANT_INDEX` | An index duplicates the primary key or another index, and can be removed |
| `TABLE_NAME_PLURALITY` | Table names mix singular and plural, which makes API paths inconsistent |

### Checks local to Designer [#checks-local-to-designer]

While you edit, the "Issues" panel also checks some basics immediately, for example a table or column without a name, a missing type, an enum with no values, a default value that does not match the type, an empty index, duplicate relationship names, and vector index dimensions over the limit (a `vector` over 2000 dimensions or a `halfvec` over 4000 dimensions with an index).

### Simultaneous editing [#simultaneous-editing]

When you save, the server checks whether someone else (another tab, another member, or AI / MCP) has saved a newer version since you opened the diagram. If so, your save is **blocked (`409`) and does not overwrite it**, the screen asks you to "reload the latest version", and you should reload and apply your changes again.

## What happens when you save [#what-happens-when-you-save]

<Steps>
<Step>

### Validate [#validate]

It checks that you are a member of the project and validates against the rules above. If there are errors it stops and nothing is saved.

</Step>
<Step>

### Generate SQL [#generate-sql]

The server compares "the last saved version" with the current one, and generates the **migration SQL** and the full DDL.

</Step>
<Step>

### Store [#store]

It stores the ER diagram (also checking your role and the plan's table count limit), creates a snapshot, and uploads the SQL.

</Step>
<Step>

### Calculate the difference [#calculate-the-difference]

The server calculates the schema difference asynchronously, which takes about 20 seconds. During this time the "Deploy" button is locked. You can deploy only after the difference is calculated (deploying too early is refused with `409`).

</Step>
</Steps>

## Deployment [#deployment]

### Development environment (dev) [#development-environment-dev]

1. Save, and wait for the difference calculation to finish.
2. Press "Deploy" and confirm.
3. The server applies the schema difference to the database, then triggers `scaffold` to regenerate and build the project API.

The status is shown while deployment runs. You cannot deploy again while the schema difference calculation, a build or a deployment is not yet finished.

### Production environment (prod) [#production-environment-prod]

<Important title="The Free plan cannot deploy to production">
  The Free plan has no production environment, and deploying to production returns `403`. When a member deploys, the **project owner's** plan is what counts. To go live, upgrade the plan first. See [Plans and billing](/docs/project-management/plans-and-billing).
</Important>

When you deploy the dev design to production, a **deployment plan** is generated first. It compares the schema applied in production with the one applied in dev, and checks each change against the real data in production. The plan sorts the changes into three categories:

| Category | Description |
| --- | --- |
| Automatic | Changes that can be applied directly |
| Needs confirmation | Changes that delete data. **Only the project owner** can confirm them |
| Cannot run | Changes that would certainly fail in production or change existing data. Go back to dev, fix the ER diagram and deploy again |

- The plan detects "columns that may have been renamed": if a column was actually renamed, choose the new column name to keep the data, otherwise it stays a deletion.
- Before applying, the affected tables are backed up automatically and **kept for 90 days**.
- When a plan expires, it is regenerated automatically.
- Production only deploys the version that **has been applied** in dev.

<Important title="Validate in dev first">
  The development and production environments are separate. Deploy and validate in dev first, then deploy to prod.
</Important>

## Points to note when changing existing tables [#points-to-note-when-changing-existing-tables]

The migration SQL is generated by the server from the difference:

| Change | Migration SQL |
| --- | --- |
| Rename a table | `ALTER TABLE … RENAME TO …` |
| Rename a column | `ALTER TABLE … RENAME COLUMN … TO …` |
| Add a column | Adds the column |
| Change a type | `ALTER COLUMN … TYPE …`. Some type conversions may need a manual `USING` |
| Change a default | `SET DEFAULT` / `DROP DEFAULT` |
| Change to "not null" | Fills existing `NULL` with the default first, then `SET NOT NULL` |
| Change back to "nullable" | `DROP NOT NULL` |
| Add / delete / change a relationship | The corresponding foreign key constraint statements |

<Important title="Be especially careful when deleting a table or column">
  Deleting causes data loss. The production deployment plan lists changes that delete data as "needs confirmation", and backs up first.
</Important>

## Plan limits [#plan-limits]

The number of tables a project can have depends on the plan (the product's "Plans" page is authoritative). **System tables** (`users`, `roles`, `user_roles`) are not counted, and exceeding the limit returns `403`:

| Plan | Table limit |
| --- | --- |
| Free | 10 |
| Hobby | 10 |
| Pro | 20 |
| Business | Unlimited |

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="You pressed Save but it did not succeed?">

Read the error message. Most often there is no `id` primary key, an unsupported type was used, a name is not valid, or a table name ends with `_test`. See the table above for the list of errors.

</Accordion>
<Accordion title="The Deploy button cannot be pressed?">

After saving, the server needs about 20 seconds to calculate the schema difference, and the button is locked meanwhile. If a build or deployment is running, you also have to wait for it to finish.

</Accordion>
<Accordion title="Can I create tables directly with SQL?">

You can import DDL, but it goes through the same validation on save, so primary keys, types and naming must follow the rules.

</Accordion>
<Accordion title="Why is a column a string in the API?">

Types such as `inet`, `cidr`, `macaddr` and `tsvector` are represented as strings in the API. See [Column types](/docs/schema-designer/field-types).

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Designing tables](/docs/schema-designer)
- [Column types](/docs/schema-designer/field-types)
- [Permissions](/docs/annotations/permissions)
- [How it works](/docs/architecture)
