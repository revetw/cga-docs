# Plans and billing

- URL: https://revetw.github.io/cga-docs/en/docs/project-management/plans-and-billing
- Summary: Quotas and feature differences of the Free, Hobby, Pro and Business plans, the limit rules, and payment methods and billing history.
- Product: CodeGenApps (CGA)

## Overview [#overview]

This page compares the Free, Hobby, Pro and Business plans, and explains what happens when a limit is exceeded and how payment works. The plan decides the number of projects, the limits on tables and workflows, file storage, the API rate limit, how long database backups are kept, and whether you can invite members and bind custom domains. All plans provide the REST, GraphQL and WebSocket APIs.

<Note title="The product's Plans page is authoritative">
  The numbers below come from the plan descriptions in the console and may change. For actual quotas and prices, see the "Plans" page in the console.
</Note>

## Plan comparison [#plan-comparison]

| Item | Free | Hobby | Pro | Business |
| --- | --- | --- | --- | --- |
| Price (per month) | NT$0 | NT$1,000 | NT$6,000 | NT$30,000 |
| Projects | Up to 1, **no production environment** | Up to 2, with a production environment (development and production separate) | Up to 5, development and production separate | Unlimited, the API scales automatically with traffic |
| Tables (per project, excluding system tables) | 10 | 10 | 20 | Unlimited |
| Workflows (per project) | 2 | 2 | 10 | Unlimited |
| File storage (per project, development + production combined) | 1 GB | 5 GB | 10 GB | Unlimited |
| API rate limit | 10 RPS / Burst 30 | 30 RPS / Burst 60 | 100 RPS / Burst 200 | 10000 RPS / Burst 5000 |
| Database backups | Only the latest automatic "before table change" snapshot is kept (can restore the whole environment or a single table) | Daily backups kept 7 days, 3 manual backups, downloadable; single-table restore | Daily backups kept 14 days, 10 manual backups, downloadable; single-table restore | Daily backups kept 30 days, unlimited manual backups, downloadable; single-table restore |
| File restore (deleted or overwritten files) | — | Within 7 days | Within 14 days | Within 30 days |
| API log queries (console and MCP) | ✓ | ✓ | ✓ | ✓ |
| Custom domains | No | No | Yes | Yes |
| Inviting members | No | Can accept invitations, **cannot invite** | Can invite | Can invite |
| Online support | — | — | ✓ | ✓ |

(A "—" in the table means the plan description does not list it.)

<Important title="The Free plan has no production environment">
  The Free plan cannot deploy to a production environment and cannot invite members. When you exceed the limit on tables, workflows or file storage, the backend blocks the request and returns `403`. Upgrade for projects that need to run reliably.
</Important>

## Limits and overages [#limits-and-overages]

- Each project is subject to the **API rate limit** (RPS and Burst). Requests over the limit are blocked and return `429`. The "Plan usage" section of the Dashboard shows the rate limit and the number of requests blocked by it.
- Limits on tables, workflows, file storage and so on are checked when you create or upload, and exceeding them is blocked with a message (for example "reaching the max Workflow count").
- Currently there is **no monthly request quota and no overage billing**.
- If a renewal charge on a paid plan fails, the project uses the limits of the Free plan (data is kept and the plan returns automatically when charging resumes).

You can view usage in [Monitoring and logs](/docs/project-management/monitoring).

## Subscription and payment [#subscription-and-payment]

In "Subscription and billing" in the project settings:

| Item | Description |
| --- | --- |
| Current plan | Your personal subscription plan and the current project plan |
| Manage my subscription | Upgrade or cancel |
| Payment methods | Add or delete credit cards. Card binding uses a secure form provided by ECPay, and card numbers never pass through CGA |
| Billing history | View past payments |

A project's plan is decided by the **project owner's** subscription (features such as the number of members and custom domains follow the owner's plan). A plan can only be **upgraded**; you cannot downgrade or choose the plan you are already on.

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="The API returns 429?">

You exceeded the plan's rate limit (RPS or Burst). Reduce the request frequency, use [batch endpoints](/docs/generated-api), or upgrade the plan.

</Accordion>
<Accordion title="Creating a table or workflow is blocked?">

You have reached the plan limit. Upgrade the plan, or delete items you no longer need.

</Accordion>
<Accordion title="The project cannot be used after the subscription lapsed?">

When a renewal charge fails on Hobby or Pro, the project uses the limits of the Free plan (data is kept). After you update the payment method and charging resumes, it returns automatically.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Project settings](/docs/project-management/settings)
- [Async and performance](/docs/async-performance)
- [Members and roles](/docs/project-management/members)
