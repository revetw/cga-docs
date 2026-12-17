# Data management

- URL: https://revetw.github.io/cga-docs/en/docs/data-management
- Summary: Browse, filter, edit, import and export data in the console, generate fake data, turn SQL into an API, and use the SQL Console.
- Product: CodeGenApps (CGA)

## Overview [#overview]

Data Manage is the console interface for managing a project's data. You use it to browse and maintain data, turn SQL into APIs, and run SQL directly when necessary. This page explains the features and limits of the three tabs in turn, and especially marks the operations that change data directly. The interface has three tabs:

| Tab | Purpose | Notes |
| --- | --- | --- |
| Data | Browse, filter, edit, batch operate, import and export in a table | Everyday use |
| SQL | Write SQL and turn it into an API endpoint (SQL Builder) | See [Advanced API](/docs/advanced-api) |
| SQL Console | Run SQL directly | It changes data directly. admin can write, a viewer can only read. Not shown in the production environment |

<Important title="The production environment (prod) is read-only">
  When you switch to the production environment, Data Manage enters read-only mode: the SQL Console tab is not shown, and the SQL tab can only be viewed. To change production data, go through your application or the project API.
</Important>

## How it works [#how-it-works]

- The interface is generated dynamically from the project API's Swagger: it reads `/swagger/doc.json` of that environment's API to learn which tables, columns, required fields and types exist. So when a table changes and you redeploy, the tables and forms here change with it.
- All data operations go through the project's own API, so they follow the same validation and annotation rules as ordinary calls.
- The console calls the API with your role in the project: owner, admin and editor act as `admin`, and a viewer uses a read-only role (which can read all tables but not write). See [Projects and environments](/docs/project-management). When a viewer is in data management, write operations such as add, edit, delete and import are hidden.
- A project that has never been deployed has no API, and therefore no data to look at. First complete a deployment as described in [Saving, checks and deployment](/docs/schema-designer/save-and-checks).

## Data [#data]

### Browsing and filtering [#browsing-and-filtering]

1. Choose the target table. After you choose it, the maintenance interface for that table is shown.
2. The table supports paging, sorting and searching by column.
3. Add a filter: choose a column, an operator and a value. The operators match the API's [list queries](/docs/generated-api/list-queries):

| Operator | Description |
| --- | --- |
| `eq` / `neq` | Equal, not equal |
| `gt` / `gte` / `lt` / `lte` | Greater than, greater than or equal, less than, less than or equal |
| `like` | Fuzzy search |
| `in` | In a set |

4. Grouping and aggregation: set the "group by" and aggregate calculations (such as `count`), and look at the statistics in the aggregation result panel. When you use grouping, there must be at least one aggregate function.
5. "Reset" clears all filter, sort and aggregation conditions, and "Refresh" fetches the data again with the current conditions.

### Related data and composite primary keys [#related-data-and-composite-primary-keys]

- A row that has foreign key relationships can be expanded to see that record's related data and the total count.
- For a table with a composite primary key, use the "Look up by composite primary key" form, and enter each primary key column and then query.

### Vector search [#vector-search]

When a table has a vector column, you can test [vector similarity search](/docs/advanced-api) directly: paste a feature vector array precomputed by your AI model (OpenAI, HuggingFace, CLIP and others), for example `[0.15, -0.23, 0.45]`, to find similar data. The format must be a JSON array of numbers.

### Adding, editing and deleting [#adding-editing-and-deleting]

| Action | Description |
| --- | --- |
| Add an item | Opens a form whose columns are generated from the schema, and required columns are marked |
| Edit | Opens the same form. When nothing changed, it says "No changes detected" |
| Set to NULL | A column can be set to `NULL` |
| JSON columns | Viewed and edited in a dedicated editor |
| Delete | Needs a second confirmation, and the operation cannot be undone |
| Disable 2FA | On a row of the `users` table, you can **disable two-factor authentication** for that user (clearing their `totp_secret`), with a second confirmation |
| Batch delete | Select several rows and press "Batch delete", with a second confirmation |

If a creation conflicts with existing data (for example a duplicate unique value), it tells you an identical record may already exist.

<Note title="Hidden or automatically handled columns">
  Columns with `@rule=hide` do not appear in API responses, so they cannot be read here. Automatic columns such as `@type=auto_createdtime` are filled in by the server. See [Annotations](/docs/annotations).
</Note>

### Import and export [#import-and-export]

- Export: export a whole table as CSV or JSON.
- Import: choose a CSV or JSON file, and after parsing you enter "Import column mapping": map the file's columns to the database columns (required columns are marked with a red asterisk and must all be mapped), and choose "Ignore" for columns you do not need. After success, the number of imported rows is shown.

<Tip>
  Use import for large amounts of data, and do not add records one by one. For programmatic bulk writes, use the [batch endpoints](/docs/generated-api).
</Tip>

### Generating fake data [#generating-fake-data]

For development and testing:

1. Enter the number of rows to generate (1–1000).
2. Choose a fake-data type for each column, and the system offers smart defaults according to the column.
3. After you confirm, the data is generated and written. The column types are grouped into common, number, text, date and time, name / personal information, contact, address, network, JSON, vector and other categories. The system **guesses** a suitable type from the column name automatically, and you can change them one by one.

## Turning SQL into an API [#turning-sql-into-an-api]

Write SQL in the "SQL" tab and generate an API endpoint directly, which suits reports and complex queries. For the rules and security limits, see [Advanced API: custom SQL endpoints](/docs/advanced-api). The steps:

<Steps>
<Step>

### Write and trial run [#write-and-trial-run]

Write SQL and use `:name` for parameters (for example `WHERE id = :id`). Enter test values in the "Parameters" tab and press "Run" to see the result. For write SQL, use "Trial run": it runs and then rolls back, so no data is really written.

</Step>
<Step>

### Check the rules [#check-the-rules]

The "Rules" tab shows whether the SQL passes the column annotation rules (for example `INSERT` must write `NOW()`, and `UPDATE` must have a `WHERE`), and lists the number of problems. The "Final SQL" tab previews the SQL that is actually run.

</Step>
<Step>

### Generate the API [#generate-the-api]

Press "Generate API from SQL" and fill in:

- API path: it must start with `/`. Press "Check" to confirm it is not already taken.
- Summary and description.
- Confirm the automatically generated request and response structure.
- **Requires token authentication**: on by default. It is forced on when you use `:current_user_id`, write an `admin_only` column, or run an `UPDATE` / `DELETE`. When you make it public, the risk is shown.
- **Admin role only**: when checked, only the `admin` role can call it, and other signed-in users get `403` (sign-in is always required).
- On save, the SQL is checked with the same rules as the generator, and if it does not comply, `400` is returned with the reason.
- **Maximum rows affected per call** (for write SQL): when the actual number of rows affected exceeds this value, the whole change is **undone and `409` is returned**.

</Step>
<Step>

### Deploy [#deploy]

After saving, you must deploy for it to take effect. An API that was already created can be edited in "Manage APIs created from SQL" (no duplicate API is created), deleted, or "Saved to production" (it asks for confirmation first, and then the API is redeployed).

</Step>
</Steps>

<Note>
  `SELECT *` cannot be used on a table that has hidden columns (such as `users`). List the columns you need explicitly.
</Note>

## SQL Console [#sql-console]

A tool for administrators to run SQL directly (the "SQL Console" sub-link in the sidebar opens this tab directly):

| Item | Description |
| --- | --- |
| What can be run | A **single** `SELECT` / `WITH` / `INSERT` / `UPDATE` / `DELETE` |
| Forbidden | DDL and other commands |
| Permission | `admin` can read and write. A project viewer can only run it in a **read-only transaction** and cannot change data. Other roles cannot use it |
| How to run | After typing, press "Run" or `Ctrl` / `Cmd` + `Enter`. If you select part of the text, only the selected statement is run |
| Protection | A separate transaction with a 30-second timeout. **A write statement is always trial-run first** (it shows how many rows would be affected, and is only really run after you confirm). An `UPDATE` / `DELETE` without a `WHERE` asks for confirmation again. Hidden or encrypted columns (`@rule=hide`, `@type=encode`) cannot be read or written |
| History | The recently run SQL, **stored only in this browser** |
| Result | Shows the row count. When there are too many results, only the first part is shown |

<Important title="The Console bypasses the permission layer">
  Data changes made in the SQL Console **bypass** `@type=admin_only` and the table-level permissions of `@oso` (the Redis cache is still cleared after a write). It is an administration tool, so use it only when necessary and pay attention to the `WHERE` of `UPDATE` / `DELETE`. Every execution is written to the audit log (including the user and the SQL).
</Important>

If you see "This project's API does not support the SQL Console yet", the project uses an older version of the scaffold and needs to be regenerated and deployed.

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="You cannot select a table, or the table is empty?">

The table may not have been deployed yet, or this environment (dev / prod) has not been deployed with the latest version. Check in Swagger whether the endpoint exists, and check that you chose the right environment.

</Accordion>
<Accordion title='Adding data returns "an identical record already exists"?'>

A unique constraint was violated. Check the unique columns (for example `(provider, account)` of `users`).

</Accordion>
<Accordion title="The import failed?">

Check that the file is CSV or JSON, has data, and that all required columns are mapped. The values of foreign key columns must exist in the referenced table.

</Accordion>
<Accordion title="You cannot find the SQL Console tab?">

You are in the production environment (read-only). It is shown only after you switch back to the development environment, and it needs the `admin` role.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [List queries](/docs/generated-api/list-queries)
- [Advanced API](/docs/advanced-api)
- [File storage](/docs/file-storage)
- [Authentication, roles and 2FA](/docs/auth)
