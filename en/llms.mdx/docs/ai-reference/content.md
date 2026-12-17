# Integration guide for AI and tools

- URL: https://revetw.github.io/cga-docs/en/docs/ai-reference
- Summary: How to let AI assistants and automation tools read this documentation, and how to connect to a CGA project through MCP and Swagger.
- Product: CodeGenApps (CGA)

## Overview [#overview]

One of the design goals of this documentation is that AI assistants can understand CGA accurately. Each page is self-contained and fact-oriented, and several machine-readable ways of accessing it are provided.

## Reading the documentation [#reading-the-documentation]

The English documentation is served under `/en`. The original Traditional Chinese documentation uses the same paths without the `/en` prefix.

| Method | Purpose |
| --- | --- |
| `/en/llms.txt` | A project summary plus the title, description and link of every page, suitable as an entry point |
| `/en/llms-full.txt` | The complete Markdown of all pages, suitable for loading into context at once |
| `/en/llms.mdx/docs/{page path}/content.md` | The Markdown of a single page, for example `/en/llms.mdx/docs/atomic/content.md`. The documentation home is `/en/llms.mdx/docs/content.md` |
| "Copy Markdown" on a page | For pasting into an AI assistant by hand |
| `/sitemap.xml` | A list of all pages in both languages |

Every Markdown file starts with `URL` and `Summary`, so a single page tells you where it came from.

```bash
# Fetch the Markdown of a single page
curl https://<your-docs-domain>/en/llms.mdx/docs/atomic/content.md
```

<Note title="Want AI to operate a project?">
  This page explains how AI reads the documentation and connects to the API. To let an AI tool design schemas, deploy and publish websites directly, see [MCP and Skill](/docs/mcp-and-skill).
</Note>

## Connecting to the project API [#connecting-to-the-project-api]

The documentation explains concepts and conventions. The **actual endpoints and fields** of a given project are defined by that project's live Swagger:

| Item | Location |
| --- | --- |
| Swagger UI | `/swagger/index.html` |
| OpenAPI JSON | `/swagger/doc.json` |
| Public endpoints | `/api/public/*` (actions specified by `@public_methods`, no token needed) |
| Private endpoints | `/api/*` (require `Authorization: Bearer <token>`) |
| Authentication endpoints without a token | Send the `X-API-KEY` header (the API Key is a public key) |

### Using the MCP server [#using-the-mcp-server]

CGA provides an MCP (Model Context Protocol) server (cga-mcp) that lets AI assistants operate the platform directly. Taking cga-mcp 1.15.0 as an example, tool names are always snake_case (unified and locked from 1.14.0; older versions have camelCase names such as `api_listEndpoints`).

To keep the tool list small, **only the "core" tool group is loaded by default**. The other groups (connectors, domains, files, production, settings, site, sql, team, workflows, backups) are enabled with `cga_toolsets` (the AI enables them itself according to the task):

| Category | Tools | Purpose |
| --- | --- | --- |
| Guides | `cga_guide`, `cga_rules`, `cga_toolsets` | CGA design rules and annotation rules. `cga_toolsets` enables or disables tool groups. The AI should read `cga_guide` before starting |
| Projects | `projects_list`, `projects_get`, `projects_create`, `projects_update`, `projects_use`, `projects_delete`, `projects_deploy`, `projects_refresh_spec` | Manage and switch projects, redeploy, fetch the API specification again |
| | `projects_usage`, `projects_cors`, `projects_jwt`, `projects_auth_configs`, `projects_auth_setup`, `projects_auth_remove` | Plan usage, CORS, JWT lifetimes, social sign-in settings (the user enters keys in the console, never in the conversation) |
| | `projects_api_key`, `projects_regenerate_api_key` | View or regenerate the public API Key |
| Schema | `schema_get`, `schema_validate`, `schema_preview`, `schema_save`, `schema_apply`, `schema_versions`, `schema_restore` | Read, validate, preview, save and apply table designs; version history and restore |
| | `schema_templates`, `schema_install_template` | Templates. `schema_install_template` installs a complete solution in one go (tables, deployment, workflows, sample data) |
| Deployment | `deploy_start`, `deploy_status`, `deploy_prod_plan`, `deploy_prod_apply` | Deploy the dev environment; create and apply a production deployment plan; check progress |
| API | `api_endpoints`, `api_endpoint_schema` | List endpoints and get the request and response structure of one endpoint |
| | `api_call`, `api_login`, `api_test_data`, `api_logs`, `api_canvas_url` | Call the API directly, sign in as a test member, generate test data, view request and workflow failure logs, generate a designer import link |
| Workflows | `workflows_list`, `workflows_get`, `workflows_create`, `workflows_update`, `workflows_validate`, `workflows_run`, `workflows_copy_to_prod`, `workflows_delete`, `workflows_set_permission` | Manage workflows, trial runs, copy to production. The permission mode can only be switched with `workflows_set_permission` (switching to system permission needs the user's confirmation, and a public endpoint needs an additional confirmation) |
| Connectors | `connectors_catalog`, `connectors_list`, `connectors_describe`, `connectors_setup`, `connectors_set_roles`, `connectors_delete` | Connector catalog and the request format of each action, setup links, who may call directly, deletion |
| SQL | `sql_api_list`, `sql_api_create`, `sql_api_update`, `sql_api_delete`, `sql_api_copy_to_prod` | Custom APIs of the SQL Builder |
| | `sql_preview`, `sql_dry_run`, `sql_exec` | Preview a `SELECT`, trial-run a write (rolled back), SQL Console (a write is always trial-run first and then confirmed with the same SQL) |
| Data and files | `data_export`, `data_import`, `files_list`, `files_upload`, `files_delete`, `files_move` | CSV / JSON import and export, file management |
| Backups | `backups_list`, `backups_create`, `backups_delete`, `backups_download`, `backups_restore`, `backups_restore_table`, `backups_restore_file`, `backups_file_versions` | Database backups, full restore, single-table restore, file restore |
| Sites | `site_deploy`, `site_status`, `site_list`, `site_rollback`, `site_delete`, `site_domains_add`, `site_domains_remove`, `site_domains_status` | Deploy and manage sites and domains |
| Custom API domains | `domains_add`, `domains_verify`, `domains_status`, `domains_remove` | Request a certificate, verify DNS, connect and remove API domains |
| Members | `members_list`, `members_invite`, `members_remove`, `members_update_role`, `invitations_list`, `invitations_accept`, `invitations_delete` | Members, roles and invitations |
| Authentication and support | `auth_status`, `auth_login_command`, `auth_logout`, `support_ticket` | Sign-in status, the sign-in command, sign out, create a support ticket |

The actual list depends on the cga-mcp version you installed and the groups that are enabled; check it in your AI tool. See [MCP and Skill](/docs/mcp-and-skill).

<Tip>
  Recommended flow: read the rules with `cga_guide`, choose the project with `projects_use`, explore endpoints with `api_endpoints` and `api_endpoint_schema`, and write the frontend calls directly with `fetch` based on each endpoint's request and response structure.
</Tip>

### Conventions of the generated API [#conventions-of-the-generated-api]

| Item | Convention |
| --- | --- |
| Responses | A uniform envelope |
| Authentication | JWT (`Authorization: Bearer`) and `X-API-KEY` |
| List parameters | `page`, `pageSize`, `sort`, `filter`, `q`, `expand`, `meta`, `groupBy` |
| Batch and composite primary keys | Dedicated routes |
| GraphQL | Shares permissions with REST |

See [Generated API](/docs/generated-api) for details.

## A note for AI writers [#a-note-for-ai-writers]

If you are an AI assistant helping to write or edit this documentation, read `AGENTS.md` in the project root first. It contains the page structure, terminology and verification rules.

## Related resources [#related-resources]

- [How it works](/docs/architecture)
- [Glossary](/docs/glossary)
- [Generated API](/docs/generated-api)
