# Designing tables

- URL: https://revetw.github.io/cga-docs/en/docs/schema-designer
- Summary: Draw tables and relationships on a canvas with Schema Designer, without writing SQL. This diagram is the single source of every API that follows.
- Product: CodeGenApps (CGA)

## Features [#features]

Schema Designer is a visual canvas for designing a database structure. On the canvas you can add tables, configure columns and draw relationship lines, without writing SQL. This chapter explains how to work on the canvas, the rules you must follow when designing, and the checks that run before you save.

What you design on the canvas is the basis of every API that follows. CGA reads its columns, types, primary keys, foreign keys and `COMMENT` annotations to generate REST, GraphQL, WebSocket and Swagger documentation. So once you change a table, the API changes with it after you deploy again.

<Note title="How this relates to annotations">
  This chapter focuses on the design of the tables themselves. The behavior, validation and permission rules of columns are explained in the next chapter, [Annotations](/docs/annotations).
</Note>

## The canvas at a glance [#the-canvas-at-a-glance]

Open it by choosing "Schema Designer" in the sidebar (path `/designer`). The panel on the right of the canvas (PostgreSQL) has five tabs:

| Tab | Purpose |
| --- | --- |
| Tables | Add tables, edit columns, indexes, composite unique constraints, column annotations and permissions |
| Relationships | View and edit relationships: cardinality and the update / delete behavior |
| Areas | Draw a colored block around related tables; affects layout only |
| Notes | Stick notes on the canvas; affects layout only |
| Types | Custom composite types (see the note below) |

<Note title="Areas and Notes affect layout only">
  Areas and notes are only tools for organizing the canvas, and they produce no database structure.
</Note>

<Important title="PostgreSQL has no Enums tab, and please do not use the Types tab">
  - Enums (ENUM): set directly on a column. There is no separate Enums tab. See [Column types](/docs/schema-designer/field-types).
  - Custom types: the Types tab exists, but CGA's type list and the validation on save **do not include custom types**. Using one on a column gives `TYPE_UNSUPPORTED` and the save fails.
</Important>

<Mermaid
  chart={`flowchart LR
  subgraph C[Canvas: drag tables and relationship lines]
    T1[Table users]
    T2[Table posts]
    T2 -.foreign key.-> T1
  end
  subgraph P[Tabs of the right panel]
    direction TB
    A1[Tables] --- A2[Relationships] --- A3[Areas] --- A4[Notes] --- A5[Types]
  end
  C --- P`}
/>

### Toolbar [#toolbar]

The toolbar above the canvas:

| Function | Description |
| --- | --- |
| Zoom, fit to window | Zoom in or out, or fit the whole diagram to the window |
| Find and locate a table | Type a name, and the canvas scrolls and zooms to that table |
| Undo, redo | Undo or redo edits |
| Add table, area, note | Add to the canvas |
| Save | Save the current diagram. The last saved time is shown next to it |
| Import from source | See [Other ways to create tables](#other-ways-to-create-tables) |
| Versions | "Record version" saves the current diagram as a version, which you can view and restore later |
| Activity log | View the editing activity of this diagram |

At the top of the right panel you can switch between three views: the Tables tab, the SQL view and the DBML view. The SQL and DBML views are **read-only**: they show what the current diagram corresponds to and offer a copy button, and **cannot be edited here**. To make changes, go back to the tab interface. The screen can also show an "Issues" panel that lists the problems currently detected.

### Table-level settings [#table-level-settings]

Double-click a table, or right-click it:

| Item | Description |
| --- | --- |
| Edit | Name, color, description, columns, indexes and composite unique constraints |
| Permission settings | Configure [`@oso`](/docs/annotations/permissions) in the interface: choose roles and operations (create, read, update, delete), and optionally add the condition "current user ID". The permissions of the core system tables (`users`, `roles`, `user_roles`) are locked |
| Configure webhooks | Set the **before** and **after** webhook URLs for table creation (C), update (U) and deletion (D). See [Advanced API](/docs/advanced-api) |
| Set a default filter | Force a condition on the list API that cannot be overridden. Corresponds to [`@default_filter`](/docs/annotations/validation-and-output) |
| Set as Public | Choose the methods to open to users who are not signed in (`GET`, `POST`, `PUT`, `DELETE`). Corresponds to [`@public_methods`](/docs/annotations/permissions) |

<Important title="Limits on setting a table as Public">
  - **The core system tables cannot be set as Public.**
  - If any column of a table is marked `@type=auto_set_user_id` (which needs the signed-in user's identity), the table **cannot be set as Public**. Remove that column setting first.
  - Making methods public means anyone can call them without signing in, and the interface reminds you of this.
</Important>

When you rename a table, Designer warns that this affects the API path of that table, and that for a table that already holds data it is a **breaking change**.

## Technical background: how the canvas becomes a database [#technical-background-how-the-canvas-becomes-a-database]

- Each table corresponds to one PostgreSQL table.
- When you save, the server validates your diagram and compares it with the previous version to generate migration SQL. Only when you then press "Deploy" are the changes applied to the database and the API regenerated (see [Saving, checks and deployment](/docs/schema-designer/save-and-checks)).
- After deployment, the generator reads the structure back from the database (columns, types, primary keys, foreign keys, `COMMENT`) and generates the project's API (see [How it works](/docs/architecture)).
- Tables, columns, relationships and annotations are all defined by the database, which is why the database is the source of truth.

### Design rules [#design-rules]

When you save, the server validates against the following rules (see [Saving, checks and deployment](/docs/schema-designer/save-and-checks) for the full list):

| Rule | Description |
| --- | --- |
| Primary key | **Every table must have a single primary key named `id`, of type `INTEGER`, auto-incrementing.** `UUID` and `TEXT` cannot be primary keys (`UUID` can be an ordinary column) |
| Naming | Table and column names may only use letters, digits and underscores, cannot start with a digit and are at most 63 characters. Lowercase snake_case is recommended throughout |
| Names to avoid | SQL reserved words and Go keywords (for example `user`, `order`, `type`) can cause generation or query failures |
| Table name suffix | A table name cannot end with `_test` |
| System tables | `users`, `roles` and `user_roles` cannot be modified, deleted or recreated. To extend user data, add a new table (for example `user_profiles`) and link it to `users.id` with `user_id` |
| Access control | A table without `@oso` has all its endpoints public, with no sign-in required |

<Important title="Only a single id primary key is supported">
  The `scaffold` code generator can handle composite primary keys, but the validation when Designer saves requires every table to have a single `id INTEGER` primary key, and a composite primary key is rejected (`PK_INVALID`). For many-to-many relationships, use a join table that has its own `id` and connect it to both sides with two foreign key columns.
</Important>

### Column options [#column-options]

A column row has a name, a type, "nullable" and "primary key". Expanding the column's detailed settings lets you also set:

| Option | Description |
| --- | --- |
| Primary key | Make it the primary key (must be `id`) |
| Nullable / Not null | Corresponds to `NOT NULL` |
| Unique | Corresponds to `UNIQUE`. For uniqueness of a combination of several columns, use a "composite unique constraint" |
| Auto increment | A sequence column |
| Default value | Corresponds to `DEFAULT` and must match the column type |
| Check condition | Corresponds to `CHECK` |
| Declare as array | Makes the column an array of that type (PostgreSQL) |
| Size | For example the length of `VARCHAR`, the dimension of `VECTOR` |
| Precision | `DECIMAL` / `NUMERIC` are set as "size, scale" |
| Values | The allowed values of an `ENUM` column, which can be entered in bulk separated by commas |
| Vector search settings | The index type and distance metric of a `VECTOR` column |
| Annotation | See below |

At the table level there are also indexes and composite unique constraints.

### The column annotation editor [#the-column-annotation-editor]

You do not need to write column annotations by hand. The annotation editor turns the [`@` tags](/docs/annotations) into options:

| Section | Settings |
| --- | --- |
| Column description | Ordinary descriptive text |
| Alias (`@alias`) | The JSON column name in the API |
| Rule (`@rule`) | Shown or hidden (`hide`) |
| Special type (`@type`) | `encode`, auto created time, auto updated time, user id taken from the token (`auto_set_user_id`), writable by admins only (`admin_only`, which can be combined with `@owner_can_set`), atomic increment and decrement (`atomic`) |
| Validation rules (`@validate`) | Add validation rules and fill in their parameters |

### Optional columns: NULL and DEFAULT [#optional-columns-null-and-default]

Which columns are required in the API's "create" request is decided automatically from the table structure:

- A column that allows `NULL` → optional.
- **A column that is not a primary key and has a `DEFAULT` → optional** (even if it is marked `NOT NULL`).
- Everything else → required.

For example, with `is_active BOOLEAN NOT NULL DEFAULT true`, you may omit this column when creating a user, and the database fills in `true` automatically. When you do not send a value, CGA leaves the column out of the `INSERT` entirely, so the database default takes effect and is not overwritten by a zero value (`false`, `0`, an empty string). Batch creation behaves the same way.

<Important title='To make a column default to false / 0, use DEFAULT rather than relying on the frontend to fill it in'>
  The default is triggered only when the value is truly not sent. If the frontend sends `false` itself, then `false` is what gets written.
</Important>

## Prerequisites [#prerequisites]

- You have a CGA account and have created or chosen a project.
- You know whether you are editing the `dev` or the `prod` environment.

## Procedure [#procedure]

<Steps>
<Step>

### Open Schema Designer [#open-schema-designer]

Choose "Schema Designer" in the sidebar, and check that the right project is selected at the top right (saving writes to that project).

</Step>
<Step>

### Add a table and name it [#add-a-table-and-name-it]

Press "Add table" and give it a name. The name must be unique and not empty.

</Step>
<Step>

### Add columns and choose types [#add-columns-and-choose-types]

Press "Add column", enter the column name and choose the type from the drop-down. See [Column types](/docs/schema-designer/field-types) for the types you can use.

</Step>
<Step>

### Set the primary key [#set-the-primary-key]

Check "Primary key": `id`, `INTEGER`, auto increment.

</Step>
<Step>

### Draw the foreign key relationship [#draw-the-foreign-key-relationship]

Drag the small blue dot on the left of a column onto a column of another table and release. See [Relationships](/docs/schema-designer/relationships) for the details.

</Step>
<Step>

### Save [#save]

Press Save, and the server validates and stores the diagram. After the difference calculation finishes (about 20 seconds), press "Deploy" to make the changes take effect. See [Saving, checks and deployment](/docs/schema-designer/save-and-checks).

</Step>
</Steps>

The finished diagram looks roughly like this (the step "draw the relationship" produces `posts.user_id → users.id`):

<Mermaid
  chart={`erDiagram
  users ||--o{ posts : "user_id"
  users {
    int id PK
    string account
  }
  posts {
    int id PK
    string title
    string content
    int user_id FK
    timestamptz created_at
  }`}
/>

### Other ways to create tables [#other-ways-to-create-tables]

Besides drawing by hand, Designer can start from existing content ("Import from source" in the toolbar):

| Method | Description |
| --- | --- |
| Paste SQL | Paste table-creating DDL and parse it onto the canvas |
| Upload a `.sql` file | Drag and drop or choose a SQL file |
| Import from a file | Import CSV / Excel and infer tables from it. "AI smart translation and type inference" is on by default: it translates Chinese column names into English columns and keeps the Chinese as comments |
| AI-generated schema | The AI assistant produces a schema, then you open `/designer/:aiHistoryID` to add it to the current canvas |
| Marketplace templates | Choose a database template in [Marketplace](/docs/marketplace) and add it to the current diagram |
| Designer links from AI / MCP | An AI tool (cga-mcp) gives you a link that adds the designed tables to the current canvas when opened. If a table name duplicates an existing one, the import is aborted |

<Note title="AI design preview">
  Before saving, the AI can give you a preview link. When you open it, the whole draft is shown **read-only**: nothing is saved, and there is no deploy button. It exists only for you to review what the AI designed.
</Note>

Imported content always goes through the [validation on save](/docs/schema-designer/save-and-checks) again, so primary keys, types and naming must follow the rules.

<Note title="There is no Export menu">
  There is currently no export feature for downloading SQL or DBML. When you need the content, copy it from the "SQL view" or the "DBML view" in the right panel.
</Note>

### Versions and read-only mode [#versions-and-read-only-mode]

- Versions: use "Record version" to save the current diagram by hand, and view or restore it later.
- **The production environment is read-only**: when you switch to production (prod), the canvas cannot be dragged or edited, and you cannot deploy. Make changes in the development environment, then go live with a deployment plan.
- **Unsaved changes**: when the ER diagram has unsaved changes, leaving the page shows a warning. Deploying to the development environment is blocked (only the last saved version would be used). When deploying to production, you are told that unsaved changes are not included.
- **Simultaneous editing**: if, after you opened the diagram, someone else (another tab, another member, or AI / MCP) has saved a newer version, your save is **blocked and does not overwrite it**, and you are asked to "reload the latest version". Reload, then apply your changes again.

## Example: users + posts [#example-users--posts]

To build a blog where "a post comes with its author", the author is the default `users` system table:

1. Add a `posts` table.
2. Add the columns: `id` (`INTEGER`, primary key, auto increment), `title` (`VARCHAR`, not null), `content` (`TEXT`), `user_id` (`INTEGER`, the type must match `users.id`), `created_at` (`TIMESTAMPTZ`, default `now()`).
3. Drag the dot of `posts.user_id` onto `users.id` and confirm the relationship.
4. Add [`@oso`](/docs/annotations/permissions) to the table annotation, otherwise the `posts` API is public.
5. Save, wait for the difference calculation to finish, then deploy.

After that, calling `GET /api/posts?expand=users` returns each post with its author, and the other way round, `GET /api/users/1?expand=posts` lists that user's posts. See [Generated API](/docs/generated-api) for details.

<Note>
  Next: [Column types](/docs/schema-designer/field-types), to learn what each type looks like in the API.
</Note>

## Related resources [#related-resources]

- [Column types](/docs/schema-designer/field-types)
- [Relationships](/docs/schema-designer/relationships)
- [Saving, checks and deployment](/docs/schema-designer/save-and-checks)
- [Annotations](/docs/annotations)
- [How it works](/docs/architecture)
