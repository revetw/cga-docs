# Showcase hands-on

- URL: https://revetw.github.io/cga-docs/en/docs/showcase
- Summary: Combine the earlier features into complete small apps: a small online shop, a multi-user to-do list and a flash sale. Each example says which chapters it uses.
- Product: CodeGenApps (CGA)

## Overview [#overview]

The earlier chapters introduce the features one by one. Here they are combined into three small projects you can complete step by step, to help you see how the features work together. Each example includes the table design, annotation and permission settings, the APIs to call, and how to verify the result. We suggest reading the related chapters first and then coming back to follow along.

| Example | What you will learn | Chapters used |
| --- | --- | --- |
| [A. Small online shop](/docs/showcase/ecommerce) (flagship) | Atomic stock deduction, checkout transactions, ECPay payments, product images, frontend | [Annotations](/docs/annotations), [Atomic operations](/docs/atomic), [Workflows](/docs/workflow), [Integrations](/docs/integrations), [Files](/docs/file-storage), [Deployment](/docs/deploy-frontend) |
| [B. Multi-user to-do / expenses](/docs/showcase/todo) | owner-scoped: everyone sees only their own data | [Annotations and permissions](/docs/annotations/permissions), [Authentication](/docs/auth) |
| [C. Flash sale](/docs/showcase/flash-sale) | Preventing overselling under high concurrency, and "roll back everything on failure" | [Atomic operations](/docs/atomic), [Workflow transactions](/docs/workflow/data-and-transactions) |

<Cards>
  <Card title="A. Small online shop" href="/docs/showcase/ecommerce" description="A complete buying flow with atomic operations, workflows and payments" />
  <Card title="B. Multi-user to-do / expenses" href="/docs/showcase/todo" description="Everyone sees only their own data" />
  <Card title="C. Flash sale" href="/docs/showcase/flash-sale" description="50 people compete for 20 items, with no overselling" />
  <Card title="Appendix: FAQ" href="/docs/showcase/faq" description="Things to watch for and next steps" />
</Cards>

## Before you start [#before-you-start]

All three examples assume:

- You have a CGA account and a project, using the **development environment**.
- The project uses the default authentication tables (`users`, `roles`, `user_roles`).
- You know the project's **API URL** and **API Key** (see the [overview](/docs)). The examples below use `$API` for the API URL and `$API_KEY` for the API Key.

<Important title="The common pattern of the three examples">
  1. Draw the tables and write the annotations in the Schema Designer → **Save** → wait for the diff to finish → **Deploy** (see [Saving, checks and deployment](/docs/schema-designer/save-and-checks)).
  2. Check the endpoints in Swagger.
  3. Call them with `curl` or the frontend and verify.

  Every time you change the schema or annotations, save and deploy again.
</Important>
