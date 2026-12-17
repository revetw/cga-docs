# Column types

- URL: https://revetw.github.io/cga-docs/en/docs/schema-designer/field-types
- Summary: The PostgreSQL types Designer offers, and how they map to the backend and the API.
- Product: CodeGenApps (CGA)

## Types you can choose in Designer [#types-you-can-choose-in-designer]

A column type determines how data is stored, and also how the API serializes it. This page lists the types you can choose in Designer, how they map to the backend and to JSON, and points to watch when using them.

When PostgreSQL is selected, the column type drop-down offers the following types (23 in total, including ENUM). The list matches the rules the server uses to validate on save:

| Category | Types |
| --- | --- |
| Integers | `SMALLINT` `INTEGER` `BIGINT` |
| Exact decimals | `DECIMAL` `NUMERIC` |
| Floating point | `REAL` |
| Strings | `VARCHAR` `TEXT` |
| Binary | `BYTEA` |
| Time | `DATE` `TIMESTAMP` `TIMESTAMPTZ` |
| Boolean | `BOOLEAN` |
| Network addresses | `CIDR` `INET` `MACADDR` |
| Geometry | `POINT` |
| Search and vectors | `TSVECTOR` `VECTOR` |
| Structured | `JSON` `JSONB` `UUID` (can be an ordinary column, not a primary key) |
| Enumeration | `ENUM` (the allowed values are set directly on the column) |

## Type mapping [#type-mapping]

How database types map to backend (Go) types. The JSON columns of the API are serialized accordingly.

| PostgreSQL type | Backend type | What it looks like in JSON |
| --- | --- | --- |
| `varchar` `char` `text` | `string` | String |
| `smallint` `integer` | `int` | Number |
| `bigint` | `int64` | Number |
| `numeric` `decimal` | `decimal.Decimal` | Exact decimal |
| `real` `double precision` | `float64` | Number |
| `boolean` | `bool` | `true` / `false` |
| `timestamp` `timestamptz` `date` | `time.Time` | ISO time string. For points in time, always use `TIMESTAMPTZ` |
| `json` `jsonb` | `json.RawMessage` | The JSON as is |
| `uuid` | `uuid.UUID` | String |
| `bytea` | `[]byte` | Binary. Store files in S3 and keep the URL in a column (`TEXT`); do not use `BYTEA` |
| `tsvector` `inet` `cidr` `macaddr` | `string` | String |
| `point` | `Point` | A coordinate object `{"x":1.2,"y":3.4}` |
| `vector` | `pgvector.Vector` | Array of numbers |
| `halfvec` | `pgvector.HalfVector` | Array of numbers |
| `sparsevec` | `SparseVector` | Sparse vector |
| Enumeration | A Go type generated from the enumeration name | String (restricted values) |

### Arrays [#arrays]

`text[]`, `varchar[]`, `int[]`, `bigint[]`, `boolean[]` and `float[]` are all supported, and are JSON arrays in the API. Arrays of other element types degrade to arrays of strings.

<Note title="halfvec and sparsevec">
  Designer's type list only has `VECTOR`. After you choose `VECTOR`, you can pick `vector`, `halfvec` or `sparsevec` in the column's "Storage format".
</Note>

<Note title="Use numeric for money">
  Always use `NUMERIC` / `DECIMAL` for amounts of money, which the API handles as exact decimals. Do not store money in `REAL` or other floating-point types, which introduce rounding errors.
</Note>

## Unsupported types [#unsupported-types]

<Important title="Unsupported types are rejected on save">
  Using a type outside the list (for example `TIME`) produces a `TYPE_UNSUPPORTED` error on save, and **nothing is saved**. Change to the alternatives in the table below first.
</Important>

| Type you wanted | Status | Use instead |
| --- | --- | --- |
| `TIME` | Not supported: the returned format is wrong (`0000-01-01T14:30:00Z`) | Use `TIMESTAMPTZ` for points in time; for hours and minutes only, use `VARCHAR(5)` (`HH:MM`) |
| `money` | Not in the list | `NUMERIC(12,2)`, with another column for the currency |
| `interval` | Not in the list | `INTEGER` (seconds or minutes) or `BIGINT` |
| `bit` | Not in the list | `BOOLEAN`, or `INTEGER` as a bit mask |
| `range` | Not in the list | Two columns: start and end |
| `hstore` | Not in the list | `JSONB` |

<Note title="Columns created directly in the database">
  If a type was created directly in the database, bypassing Designer, `scaffold` degrades types it does not recognize to strings when reading and leaves a warning in the log (`interval` is explicitly handled as a string). We recommend always managing the schema through Designer so that validation applies.
</Note>

## Settings for special types [#settings-for-special-types]

### Enumeration (ENUM) [#enumeration-enum]

Designer for PostgreSQL has **no separate Enums tab**. The allowed values of an ENUM are set directly on the column:

1. Choose `ENUM` as the column type.
2. In the column's detailed settings, enter the allowed values under "Values". You can enter several at once separated by commas (for example `pending,paid,shipped`).

After you save, the system creates an enumeration type named `{table}_{column}_enum` for this column. The API treats the allowed values as restricted strings.

- An `ENUM` column with no values is blocked by the check and cannot be saved.
- Design suggestions remind you to change text columns that "look like a status or a type" (for example `status`, `type`) to `ENUM`, to avoid typos and undefined states.

### Vectors (VECTOR) [#vectors-vector]

Vector columns are used for similarity search (AI / RAG applications). Settings:

| Setting | Options |
| --- | --- |
| Size | The vector dimension, for example `1536` |
| Index type | `ivfflat`, `hnsw` |
| Distance metric | `l2_distance`, `cosine_distance`, `inner_product` |

<Note title="The interface lists other distance metrics">
  The settings dialog also lists `hamming_distance` and `jaccard_distance`, but the platform currently supports only the three in the table above. If you choose another value, saving produces an `ANNOTATION_INVALID` warning and the value is ignored.
</Note>

These settings are written as the column's `@vector_searchable` annotation, and the `/{table}/search/vector` endpoint is generated automatically. If a table has a `vector` column but no annotation is set, the system **enables vector search by default**, using the first `vector` column and `cosine_distance`. See [Advanced API](/docs/advanced-api).

<Important>
  A `vector` needs a dimension, for example `VECTOR(1536)`. If it exceeds 2000 dimensions (4000 for `halfvec`) and an HNSW / IVFFlat index is created, the check blocks it. Lower the dimension, or do not create the index.
</Important>

### Full-text search (TSVECTOR) [#full-text-search-tsvector]

Create a `TSVECTOR` column named `search_vector` and index it, and the `q` parameter of the list API automatically enables full-text search. See [Advanced API](/docs/advanced-api).

### JSON and arrays [#json-and-arrays]

Arrays are enabled with "Declare as array" in the column's detailed settings. For data with a flexible structure, prefer `JSONB`. The API returns it as is, and does not parse or validate its content.

## Quick guide to choosing a type [#quick-guide-to-choosing-a-type]

| What you want to store | What to use |
| --- | --- |
| Names, titles | `VARCHAR` (remember to set the length) |
| Long text | `TEXT` |
| Quantities, stock | `INTEGER` / `BIGINT` (for adding and subtracting stock see [Atomic operations](/docs/atomic)) |
| Money | `NUMERIC(12,2)` |
| Switches | `BOOLEAN` |
| Created / updated time | `TIMESTAMPTZ` (combined with annotations such as `auto_createdtime`) |
| Flexible columns | `JSONB` |
| Publicly exposed identifiers | `UUID` |
| Embedding vectors | `VECTOR` |

## Related resources [#related-resources]

- [Designing tables](/docs/schema-designer)
- [Annotations](/docs/annotations)
- [Advanced API](/docs/advanced-api)
