# Monitoring and logs

- URL: https://revetw.github.io/cga-docs/en/docs/project-management/monitoring
- Summary: Usage and API metrics on the Dashboard, the latest request logs (errors only if you like), and the audit log of important operations.
- Product: CodeGenApps (CGA)

## Overview [#overview]

The console Dashboard shows a project's usage and how its API is running. Use it to tell whether usage is close to the plan limits and to find failing requests. This page explains what each metric means, how to query logs and how long they are kept, and the audit log of important management operations.

| Category | Content |
| --- | --- |
| Plan usage | The current plan, the number of tables, workflows and files, the API rate limit, and the number of requests blocked by the rate limit |
| API metrics | This month's API calls, response time and data transfer |
| Last 30 days trends | Daily API calls, average response time, error rate (4xx / 5xx), file count, plus total members and new members in the last 7 days |
| AWS usage cost | Cumulative for this month (USD, updated daily), covering only this project's Lambda and API Gateway; shared resources such as the database and file storage are not included |
| Getting started | A checklist for new projects: create the project, design tables and deploy, connect MCP, make the first API call; you can choose "Don't show again" |
| Deployment status | The deployment status of the infrastructure and the schema; when it fails you can view the error log |
| API call log | A list of requests and the detail of a single request (errors only if you like) |
| Workflow failures | Only failed workflow runs are recorded |
| Project information | Project ID, public API Key, API domain, CORS |

## Usage [#usage]

Compare with the limits in [Plans and billing](/docs/project-management/plans-and-billing):

- **Number of tables and workflows**: you cannot add more once you reach the limit (the table count excludes system tables).
- **File storage**: usage and capacity of the development and production environments combined (see [File storage](/docs/file-storage)).
- **API rate**: compare with the plan's rate limit. The number of requests blocked by the rate limit is estimated as API Gateway requests minus Lambda invocations, and never exceeds the number of 4xx responses.

## Last 30 days trends [#last-30-days-trends]

The trend charts update early each morning, and the data runs through **yesterday**. Hover over a bar to see that day's value. Use them to see whether traffic is growing, whether the error rate suddenly rose, and how the file count and member count change.

## API call and workflow logs [#api-call-and-workflow-logs]

The logs area of the Dashboard has two tabs, "API calls" and "Workflow failures". The "API logs" sub-link in the sidebar opens directly to this area.

| Feature | Description |
| --- | --- |
| Time range | 1 hour, 24 hours or 7 days. Logs are kept for **at most 7 days** |
| Filters | Filter by HTTP method and path, or show only errors (status code `>= 400`). Filtering happens at query time, so **errors are not crowded out by a large number of normal requests** |
| List | 50 entries per page, with 4xx / 5xx statistics on the first page |
| Detail | Open an entry to see the request and response content, the status code and the duration; responses show up to 8KB |
| Workflow failures | Lists failed workflow runs and the reasons (successful runs are not recorded) |
| Environment | The development and production environments are queried separately |

<Note title="Logs do not record secrets">
  Sensitive content in the detail, such as passwords, tokens, `X-API-KEY` and third-party service keys, is masked. Request content is kept to at most 8KB when written to the log.
</Note>

A suggested order for investigating a problem: first "errors only" to find the status code and path, then compare with [Errors and status codes](/docs/errors) and the troubleshooting section of that feature.

## Audit log [#audit-log]

Important management operations are written to the audit log, including who did them and the details:

- Projects: creating and deleting projects, generating API Keys, regenerating secrets, changing CORS;
- Schema and deployment: saving a schema, deploying dev / prod, generating a deployment plan;
- Members: inviting and removing members;
- Sites: deploying, rolling back and deleting;
- Backups and files: creating, deleting, downloading and restoring backups, single-table restores, file restores.

The log marks the source: requests from MCP carry the `cga-mcp` version, and the others come from the console (`web`). This answers "who made this change, and from where". The audit log is written to the platform's logging system (CloudWatch Logs), and **the console currently has no page to view it**; contact support if you need to look something up.

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="The Dashboard has no data?">

The project has not been deployed or has no traffic yet. Check that you selected the right environment (dev / prod).

</Accordion>
<Accordion title="You cannot find logs for the production environment?">

The production environment has its own log source. Check that the production environment is deployed, and switch to it at the top before querying.

</Accordion>
<Accordion title="You cannot find requests from a week ago?">

API call logs are kept for at most 7 days. To find a specific error, use "errors only" and narrow the time range.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Plans and billing](/docs/project-management/plans-and-billing)
- [Projects and environments](/docs/project-management)
- [Async and performance](/docs/async-performance)
