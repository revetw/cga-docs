# Overview

- URL: https://revetw.github.io/cga-docs/en/docs
- Summary: The mental model and a map of the whole manual, which the rest of the chapters build on.
- Product: CodeGenApps (CGA)

## What this manual covers [#what-this-manual-covers]

CodeGenApps (CGA) is a backend platform. You define tables and annotations in a database, and the platform generates a complete backend API from them. This manual explains how to design tables, express rules with annotations, deploy, and connect frontends and AI tools. It is written for developers and product owners who are new to CGA, and for maintainers who need to understand how the platform behaves in detail.

## How it works [#how-it-works]

The core idea of CGA is that **the backend specification is the structure of your database**. In practice there are three steps:

1. Design tables and relationships in Schema Designer.
2. Describe behavior, validation and permissions with annotation tags in the `COMMENT` of tables and columns.
3. After you deploy, the platform generates the corresponding REST, GraphQL and WebSocket APIs, together with Swagger documentation.

So when you change a table or an annotation and deploy again, the behavior of the API changes with it. Routes, validation and permissions never need to be written as separate code, which is the main difference between CGA and typical backend-as-a-service (BaaS) products. The following chapters all build on this idea.

## Suggested reading order [#suggested-reading-order]

The diagram below shows the suggested reading order. Each step builds on the previous one. If you are already familiar with a topic, you can jump straight to the chapter you need.

<Mermaid
  chart={`flowchart LR
  A[Design tables] --> B[Annotations<br/>behavior·security]
  B --> C[Generated API<br/>REST·GraphQL·WS]
  C --> D[Auth·roles·2FA]
  D --> E[Atomic·workflows]
  E --> F[Data·files]
  F --> G[Deploy frontend]
  G --> H[Showcase]`}
/>

## Before you start [#before-you-start]

Before you start reading, please prepare the following:

- A CGA account and at least one project.
- An understanding that every project has two environments, **dev (development)** and **prod (production)**, whose data and settings are independent. We recommend validating in dev first and then deploying to prod.
- The project's public API Key, which you can find in the project settings.

<Note title="The API Key is not a secret">
  The API Key is a public key. It identifies the caller and blocks requests that have no identity at all (for example endpoints such as `login` and `register`, which are called before a token exists), so it can be placed in frontend code. What you really need to protect are the user's access token and refresh token; see [Authentication, roles and 2FA](/docs/auth).
</Note>

## Console modules at a glance [#console-modules-at-a-glance]

The main modules in the console sidebar:

| Module | What it manages | See |
| --- | --- | --- |
| Dashboard | Plan usage, API metrics, API call logs and workflow failure logs | [Monitoring and logs](/docs/project-management/monitoring) |
| Schema Designer | Visually design tables and relationships | [Designing tables](/docs/schema-designer) |
| Data Manage | Browse, edit, import and export data in the console; turn SQL into APIs | [Data management](/docs/data-management) |
| File Storage | Upload and manage files | [File storage](/docs/file-storage) |
| Workflow | Visually chain APIs into business processes | [Workflow engine](/docs/workflow) |
| Sites | Manage the websites and custom domains deployed by AI through cga-mcp | [Deploying a frontend website](/docs/deploy-frontend) |
| Marketplace | Database templates and third-party service connectors | [Marketplace](/docs/marketplace) |
| Backup and restore | Automatic snapshots, manual backups and restore of the database | [Backup and restore](/docs/project-management/backups) |
| MCP and Skill | Let AI tools operate or understand your project | [MCP and Skill](/docs/mcp-and-skill) |

Project settings (members, API Key, sign-in methods, plans and billing) are covered in [Project management](/docs/project-management).

## Next [#next]

<Cards>
  <Card title="Designing tables" href="/docs/schema-designer" description="Start with the first table" />
  <Card title="Annotations" href="/docs/annotations" description="The heart of CGA" />
  <Card title="Showcase" href="/docs/showcase" description="See how the features work together" />
</Cards>
