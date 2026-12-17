# List queries

- URL: https://revetw.github.io/cga-docs/en/docs/generated-api/list-queries
- Summary: A quick reference for the pagination, sorting, filtering, full-text search, aggregation, grouping and relationship expansion parameters of the list API.
- Product: CodeGenApps (CGA)

## Overview [#overview]

List endpoints are used for data tables, search and reports. This page gathers the parameters and usage of pagination, sorting, filtering, full-text search, aggregation, grouping and relationship expansion, as a quick reference when the frontend queries data. The list endpoint of every table (`GET /api/{table}`) supports the same set of query parameters:

| Parameter | Description | Example |
| --- | --- | --- |
| `page` | Page number, `1` by default | `page=2` |
| `pageSize` | Records per page, `10` by default, at most `100` | `pageSize=50` |
| `sort` | Sorting, comma-separated, append `_asc` or `_desc` to the column | `sort=price_desc,id_asc` |
| `filter` | Filtering, in the format `column,operator,value`, can be repeated | `filter=status,eq,active` |
| `q` | Full-text search (needs a `search_vector` column) | `q=laptop` |
| `meta` | Aggregation, `function(column)` | `meta=count(id),sum(price)` |
| `groupBy` | Grouping, comma-separated columns | `groupBy=status` |
| `expand` | Expand related objects | `expand=users` |

A list response contains `pagination` (`total`, `page`, `pageSize`) and `meta` (always present, with at least `total`; when you use the `meta` parameter the aggregates you asked for are added). With only `groupBy` there is no `meta`. See [Response format](/docs/generated-api).

<Note title="Swagger is authoritative for the usable columns">
  The Swagger description of every list endpoint lists the columns of that table that can be used for `filter` and `sort`. Columns hidden by `@rule=hide` cannot be used.
</Note>

## Pagination [#pagination]

```text
GET /api/posts?page=2&pageSize=20
```

A `page` below 1 is treated as 1. A `pageSize` below 1 uses the default 10, and above 100 it is changed to 100.

## Sorting [#sorting]

Append `_asc` (ascending) or `_desc` (descending) to the column name. Separate several columns with commas, and earlier ones take priority:

```text
GET /api/products?sort=price_desc,name_asc
```

## Filtering [#filtering]

The format is `filter=column,operator,value`.

| Operator | Description |
| --- | --- |
| `eq` | Equal |
| `neq` | Not equal |
| `gt` | Greater than |
| `gte` | Greater than or equal |
| `lt` | Less than |
| `lte` | Less than or equal |
| `like` | Fuzzy match (substring, **case-sensitive**) |
| `in` | In a set. The value is a comma-separated list, for example `1,2,3` |

### AND: repeat `filter` [#and-repeat-filter]

```text
GET /api/products?filter=status,eq,active&filter=price,gt,100
```

`status = active` **and** `price > 100`.

### OR: separate with `|` [#or-separate-with-]

Within one `filter`, separate several conditions with `|`. They can span columns:

```text
GET /api/products?filter=name,like,laptop|description,like,laptop
```

The name **or** the description contains `laptop`.

<Important title="The default filter cannot be overridden">
  If a column has [`@default_filter`](/docs/annotations/validation-and-output), that condition is always added and the user's `filter` cannot override it. If [`@oso` owner-scoped rules](/docs/annotations/permissions) are enabled, `WHERE user_id = <the caller>` is also added automatically.
</Important>

## Full-text search [#full-text-search]

When a table has a `tsvector` column named `search_vector`, the list endpoint supports `q` automatically:

```text
GET /api/articles?q=search+term
```

## Aggregation and grouping [#aggregation-and-grouping]

Use `meta` to get statistics over the whole result set. The functions are `count`, `sum`, `avg`, `max` and `min`:

```text
GET /api/orders?meta=count(id),sum(total)
```

Combine it with `groupBy` for grouped statistics. The response contains only the grouping columns and the requested aggregate values:

```text
GET /api/orders?groupBy=status&meta=count(id)
```

It suits dashboards and report-style list pages.

## Relationship expansion [#relationship-expansion]

`expand` returns related objects in one go, without multiple requests:

| Form | Effect |
| --- | --- |
| `?expand=users` | Expands the object the foreign key points to |
| `?expand=posts` | Reverse one-to-many: a user comes with their posts |
| `?expand=posts.users.profiles` | Multi-level expansion, with no limit on depth |
| `?expand=users(id,account)` | Returns only the specified columns; the other columns do not appear in the JSON at all |

- It is implemented with batch loading (Dataloader), so there is no N+1 problem.
- Expanded child objects are protected by [permissions](/docs/annotations/permissions) as well. Ones the caller may not read become `null`.
- Both single and composite primary keys are supported.
- Several relationships can be given with commas (`expand=users,roles`) or with a repeated parameter (`expand=users&expand=roles`, the default form of the browser's `URLSearchParams`). Both work the same way, and every relationship is expanded.
- If the table being expanded is **publicly readable** (it has no `@oso`, or `@public_methods` includes `GET`), ordinary members and users who are not signed in can also expand it. A table that is not public is still decided by `@oso`.

The names of the relationships you can use are listed in the Swagger description of each endpoint. See [Relationships](/docs/schema-designer/relationships) for how foreign keys are set up.

## Examples [#examples]

```bash
# The latest 20 products that are listed and cost more than 100, with the total count and average price
curl "http://localhost:8080/api/products?filter=status,eq,active&filter=price,gt,100&sort=id_desc&pageSize=20&meta=count(id),avg(price)" \
  -H "Authorization: Bearer $TOKEN"

# A list of posts, with the author's id and account
curl "http://localhost:8080/api/posts?expand=users(id,account)" \
  -H "Authorization: Bearer $TOKEN"
```

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="filter has no effect?">

A wrong `filter` **does not return `400`**: when the format is wrong, the column is not in the usable list of the endpoint or the operator is not recognized, that condition is silently ignored and **unfiltered data** is returned, so always check the result. Check that the format is `column,operator,value`, that the column is in the usable list of that endpoint, and that the operator is spelled correctly. The value of `in` must be separated by commas, and an OR condition must be placed in a single `filter`.

</Accordion>
<Accordion title="Why can't I get some data?">

A `@default_filter` or an owner-scoped rule of `@oso` may have added a condition automatically. These conditions cannot be removed through query parameters.

</Accordion>
<Accordion title="A list does not change right after the data was updated?">

The list API caches for 15 seconds, keyed by the full URL, and the cache is invalidated immediately after a write. See [Async and performance](/docs/async-performance).

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Generated API](/docs/generated-api)
- [GraphQL and WebSocket](/docs/generated-api/graphql-and-websocket)
- [Validation and output](/docs/annotations/validation-and-output)
