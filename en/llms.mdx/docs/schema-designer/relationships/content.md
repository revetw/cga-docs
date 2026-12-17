# Relationships

- URL: https://revetw.github.io/cga-docs/en/docs/schema-designer/relationships
- Summary: Draw relationship lines to create foreign keys, and learn how they become nested expansion in the API.
- Product: CodeGenApps (CGA)

## Creating a relationship [#creating-a-relationship]

A relationship describes how tables refer to each other. It creates a foreign key constraint in the database and lets the API support relationship expansion (`expand`). This page explains how to create one-to-one, one-to-many and many-to-many relationships on the canvas, and what each property means.

Every column has a small blue dot on its left, which you drag to create a relationship.

<Steps>
<Step>

### Press and hold the dot [#press-and-hold-the-dot]

Press and hold the blue dot on the left of the starting column, and drag out a line.

</Step>
<Step>

### Drop it on the target column [#drop-it-on-the-target-column]

Release it on a column of another table.

</Step>
<Step>

### Confirm the proposal [#confirm-the-proposal]

Designer shows a relationship proposal dialog, and the relationship is only created after you confirm.

</Step>
</Steps>

The result of dragging is a relationship from the "foreign key column" to the "primary key column":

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

### Designer works out the direction for you [#designer-works-out-the-direction-for-you]

Usually you drag from an "ordinary column" (for example `posts.user_id`) to a "primary key / unique column" (for example `users.id`). Designer handles the two ends automatically according to their nature:

| Direction you dragged | Result |
| --- | --- |
| Ordinary column → primary key / unique column | A proposal right away (the most common correct operation) |
| Primary key / unique column → ordinary column | The direction is reversed, so it is **corrected automatically** before proposing |
| Primary key / unique column ↔ primary key / unique column | You are asked to choose the type of relationship |
| Ordinary column ↔ ordinary column | It cannot be created automatically, because the target column is not a unique key |

<Important title="The target column must be a primary key or a unique column">
  A foreign key must point to a primary key or to a column with a unique constraint. If the target is an ordinary column, first mark it as "unique", or drag to the primary key instead.
</Important>

If a relationship already exists between the same two columns, it is not created again, and a column cannot be connected back to itself.

### Many-to-many [#many-to-many]

A many-to-many relationship needs a **join table**. Choose "Many-to-many" in the proposal dialog, and Designer creates the following automatically:

| Item | Content |
| --- | --- |
| Table | Named `{tableA}_{tableB}`, for example `students` and `courses` give `students_courses` |
| Primary key | Its own `id` (`INTEGER`, auto increment), following the [design rules](/docs/schema-designer) |
| Foreign key columns | `{tableA}_id` and `{tableB}_id`, not null, with types that follow the primary keys of the two tables |
| Time columns | `created_at`, `updated_at` |
| Composite unique constraint | `({tableA}_id, {tableB}_id)`, so the same pair is never duplicated |
| Relationships | Two many-to-one relationships with `Cascade` on delete (if either side is deleted, the join table's records are removed with it) |
| Permissions | By default only `admin` can access it (`@oso`). To let ordinary users use it, change the permissions yourself |

## Relationship properties [#relationship-properties]

You can edit these in the "Relationships" tab (or by clicking a relationship line on the canvas):

| Property | Description |
| --- | --- |
| Name | The name of the relationship (foreign key constraint), which must be unique |
| Start / end | Which column of which table; press "Swap" to reverse them |
| Cardinality | One-to-one, one-to-many, many-to-one |
| Many-side label | For display only |
| On update (ON UPDATE) | Behavior when the referenced value changes |
| On delete (ON DELETE) | Behavior when the referenced data is deleted |

`ON UPDATE` / `ON DELETE` can be set to:

| Option | Behavior |
| --- | --- |
| No action | The default. Rejects the change when a constraint would be violated |
| Restrict | Forbids it if child data exists |
| Cascade | Child data is updated / deleted together |
| Set null | The child's foreign key is set to `NULL` (the column must allow null) |
| Set default | The child's foreign key is set to its default value |

<Note title="How to choose the delete behavior">
  A post belongs to a user, and when the user is deleted the posts should disappear too → `Cascade`. An order references a product, and the product should not be deleted casually → `Restrict`.
</Note>

## How relationships affect the API [#how-relationships-affect-the-api]

Database foreign keys give the generated API **nested expansion**, so the `expand` query parameter returns related data in one request:

| Form | Effect |
| --- | --- |
| `?expand=users` | Expands the object the foreign key points to (a post comes with its author) |
| `?expand=posts` | **Reverse one-to-many**: a user comes with all their posts (detected even when the database has no corresponding physical foreign key) |
| `?expand=posts.users.profiles` | Multi-level expansion, with no limit on depth |
| `?expand=users(id,account)` | Restricts the returned columns; the other columns do not appear in the JSON at all |

Batch loading (Dataloader) lets these expansions finish in a fixed number of queries, so there is no N+1 problem. Both single and composite primary keys are supported.

<Note title="Expansion does not bypass permissions">
  Every expanded child object goes through the [permission (`@oso`)](/docs/annotations/permissions) check again. A child object the caller is not allowed to read is safely filtered to `null`, and GraphQL nested queries behave the same way.
</Note>

REST and GraphQL share the same relationships and permissions, so a line drawn in Designer gives you the corresponding nested queries in both protocols.

## Related resources [#related-resources]

- [Designing tables](/docs/schema-designer)
- [Generated API](/docs/generated-api)
- [Authentication, roles and 2FA](/docs/auth)
