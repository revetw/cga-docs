# Validation and output

- URL: https://revetw.github.io/cga-docs/en/docs/annotations/validation-and-output
- Summary: Validate columns with @validate, rename with @alias, hide columns with @rule=hide, and force list filtering with @default_filter.
- Product: CodeGenApps (CGA)

## Overview [#overview]

This page introduces four tags related to input validation and output format: validating request content, giving a column an alias, hiding a column, and adding a fixed filter to list queries.

| Tag | Purpose |
| --- | --- |
| `@validate` | Adds validation rules to a request column |
| `@alias` | Uses an alias for the column in the API JSON |
| `@rule=hide` | Hides the column from responses |
| `@default_filter` | Forces a filter on the list API that cannot be overridden |

## @validate: column validation [#validate-column-validation]

Validation is performed by [go-playground/validator](https://github.com/go-playground/validator), and rules are joined with commas. The column editor of Designer shows only the rules that apply to the column type.

```sql
COMMENT ON COLUMN users.account IS 'Account @validate="required,email|e164"';
COMMENT ON COLUMN products.name  IS 'Name @validate="required,min=2,max=100"';
COMMENT ON COLUMN products.price IS 'Price @validate="gte=0"';
```

When validation fails, the API returns `400`. Validation is also applied to REST and WebSocket requests. `@validate`, `@alias` and `@rule` accept both quoted and unquoted forms.

### Available rules (24) [#available-rules-24]

| Category | Rule | Description | Example |
| --- | --- | --- | --- |
| General | `required` | Required, cannot be a zero value (empty string, 0, false) | `required` |
| | `omitempty` | Skips the remaining validation when the value is empty | `omitempty` |
| String | `min=` | Minimum length | `min=5` |
| | `max=` | Maximum length | `max=255` |
| | `len=` | Fixed length | `len=10` |
| | `alpha` | Letters only | `alpha` |
| | `alphanum` | Letters and digits only | `alphanum` |
| | `lowercase` | Must be all lowercase | `lowercase` |
| | `uppercase` | Must be all uppercase | `uppercase` |
| Number | `numeric` | Must be a number | `numeric` |
| | `gt=` | Greater than | `gt=0` |
| | `gte=` | Greater than or equal to | `gte=0` |
| | `lt=` | Less than | `lt=100` |
| | `lte=` | Less than or equal to | `lte=100` |
| Network | `email` | Email format | `email` |
| | `url` | URL format | `url` |
| | `ip` | IPv4 or IPv6 | `ip` |
| | `ipv4` | IPv4 | `ipv4` |
| | `ipv6` | IPv6 | `ipv6` |
| Format | `uuid` | UUID format | `uuid` |
| | `json` | A valid JSON string | `json` |
| | `base64` | A Base64 string | `base64` |
| | `datetime=` | Matches the given time format | `datetime=2006-01-02` |
| Other | `oneof=` | Must be one of the listed values (space-separated) | `oneof=red green blue` |

<Tip>
  Use `|` to mean "or". For example `email|e164` means an email or an international phone number format.
</Tip>

## @alias: rename the JSON column [#alias-rename-the-json-column]

```sql
COMMENT ON COLUMN users.full_name IS 'Name @alias=fullName';
```

Both requests and responses of the API use `fullName`, while the database column is still `full_name`.

## @rule=hide: hide a column [#rulehide-hide-a-column]

```sql
COMMENT ON COLUMN users.password_hash IS 'Password hash @rule=hide';
```

- The column **does not appear in any API response**.
- It is often combined with `@type=encode` to protect passwords, and is also used for internal columns such as `totp_secret`.

## @default_filter: force a filter on lists [#default_filter-force-a-filter-on-lists]

```sql
COMMENT ON COLUMN posts.is_published IS 'Published @default_filter="eq,true"';
```

The list API **always** adds this condition, and the user's `filter` parameter cannot override it. It is suited to hiding soft-deleted or unpublished data.

| Operator | Description | Example |
| --- | --- | --- |
| `eq` `neq` | Equal, not equal | `@default_filter="eq,true"` |
| `gt` `gte` `lt` `lte` | Comparison | `@default_filter="gte,0"` |
| `like` | Fuzzy match | `@default_filter="like,draft"` |
| `in` | In a set (values separated by commas) | `@default_filter="in,1,2,3"` |

<Note>
  The format must have two parts, `operator,value`, and a missing value is ignored. The default filter is shown in the description of the list endpoint in Swagger.
</Note>

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="@validate has no effect?">

Check that the rule is written in the column comment, that the double quotes are paired, and that the code has been regenerated. Rules are applied according to the column type, for example `min=` applies to string length, and for numeric columns use `gte=`.

</Accordion>
<Accordion title="The frontend still receives a hidden column?">

`@rule=hide` only affects API responses. If the frontend reads from a cache or another source directly, check whether the latest API has been regenerated and deployed.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Annotations overview](/docs/annotations)
- [Special columns](/docs/annotations/column-types)
- [List queries](/docs/generated-api/list-queries)
