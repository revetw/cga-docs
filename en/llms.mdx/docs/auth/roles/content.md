# Roles and permissions

- URL: https://revetw.github.io/cga-docs/en/docs/auth/roles
- Summary: The default users, roles and user_roles tables, how roles get into the JWT, and how to do owner-scoped access.
- Product: CodeGenApps (CGA)

## Overview [#overview]

This page explains how the roles of end users work. Roles are stored in the database and written into the JWT when a user signs in, and the [`@oso` rules](/docs/annotations/permissions) on tables then decide what each role can do. The roles here are the user roles of your application. They are a different mechanism from the project roles of the development team in the console, which are covered in [Members and roles](/docs/project-management/members).

## Default tables [#default-tables]

The default schema contains three tables related to authentication:

| Table | Purpose | Main columns |
| --- | --- | --- |
| `users` | Users | `id`, `account`, `provider`, `password_hash`, `is_active`, `totp_secret`, `created_at`, `updated_at` |
| `roles` | Role definitions | `id`, `name` (unique), `description` |
| `user_roles` | The mapping between users and roles | `user_id`, `role_id` |

The combination `(provider, account)` of `users` is unique. `provider` indicates the sign-in method, for example `email`, `phone`, `google`, `github`, `line`.

The default roles:

| id | name | Description |
| --- | --- | --- |
| 1 | `admin` | Super administrator with all permissions |
| 2 | `editor` | Can view and edit |
| 3 | `viewer` | Can only view |
| 4 | `user` | An ordinary user who can read and write their own data |
| 5 | `manager` | Product manager who can read and write product data |

## How it works [#how-it-works]

1. At sign-in, `GetRolesByUserID` queries `user_roles` to get the user's role names.
2. The roles are put into the `roles` of the access token.
3. For each request, the permission check evaluates the `@oso` rules with the roles in the token and the user id.
4. When a user registers, a `user_roles` row is added automatically, with the role `user` (id 4).

To change a user's role, edit `user_roles` (in Data Manage or through the API, which requires admin permission). A token that was already issued reflects the new role only after the next sign-in or refresh.

## Default permissions of the users table [#default-permissions-of-the-users-table]

The comment of the default `users` table already contains rules:

```sql
COMMENT ON TABLE users IS 'Core user table @oso={"rules":[
  {"actor":"admin","actions":["read","create","update","delete"],"condition":null},
  {"actor":"user","actions":["read","update"],
    "condition":{"field":"id","operator":"eq","target":"actor.id"}}
]}';
```

| Role | Effect |
| --- | --- |
| `admin` | Reads and writes all users |
| `user` | Can only read and modify the one record whose `id` equals their own |

`is_active` and `totp_secret` are both marked `@type=admin_only`, so ordinary users cannot change them.

The default permissions of `roles` and `user_roles`:

| Table | `admin` | `user` |
| --- | --- | --- |
| `roles` | Read and write | Read only |
| `user_roles` | Read and write | Can only read rows whose `user_id` equals their own |

The other roles (`editor`, `viewer`, `manager`) have **no rules** on the default tables. Add them to `@oso` yourself when you need them.

## owner-scoped: manage only your own data [#owner-scoped-manage-only-your-own-data]

This is the most common pattern: users can only see and change the data they created.

<Steps>
<Step>

### Add an owner column [#add-an-owner-column]

Add a `user_id` column to the table and mark it [`@type=auto_set_user_id`](/docs/annotations/column-types), so the current user is filled in automatically on creation.

</Step>
<Step>

### Write the `@oso` rules [#write-the-oso-rules]

Grant the `user` role create permission, and give read, update and delete the condition `user_id eq actor.id`.

</Step>
</Steps>

```sql
COMMENT ON COLUMN notes.user_id IS 'Owner @type=auto_set_user_id';
COMMENT ON TABLE notes IS 'Notes @oso={"rules":[
  {"actor":"admin","actions":["*"],"condition":null},
  {"actor":"user","actions":["create"],"condition":null},
  {"actor":"user","actions":["read","update","delete"],
    "condition":{"field":"user_id","operator":"eq","target":"actor.id"}}
]}';
```

Effect: when `user` calls `GET /api/notes`, the system automatically adds `WHERE user_id = <own id>`, and calling `PUT /api/notes/{someone else's id}` is rejected.

## Examples [#examples]

### The signed-in user [#the-signed-in-user]

```bash
curl http://localhost:8080/api/users/me \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

### Query the roles of a user [#query-the-roles-of-a-user]

```bash
curl http://localhost:8080/api/users/1/roles \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

## Related resources [#related-resources]

- [Authentication, roles and 2FA](/docs/auth)
- [Permissions @oso](/docs/annotations/permissions)
- [Special columns @type](/docs/annotations/column-types)
