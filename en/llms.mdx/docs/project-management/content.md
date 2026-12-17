# Projects and environments

- URL: https://revetw.github.io/cga-docs/en/docs/project-management
- Summary: Creating a project, the dev and prod environments, choosing a project, and how project roles map to API identities.
- Product: CodeGenApps (CGA)

## Overview [#overview]

A project is the basic unit by which CGA manages resources. Each project has its own database, API, workflows, files, members and security keys, and projects are completely isolated from one another. This chapter explains how to sign in to the console, create a project, switch between the development and production environments, and how console roles map to project API roles.

| Concept | Description |
| --- | --- |
| Project | Owns its members, settings, API Key and an independent JWT secret |
| Environment | Every project has two environments, **dev (development)** and **prod (production)**, with separate data and settings. The ID of a dev project starts with `dev-` |
| Owner | The person who created the project, with the highest permissions |

## Signing in to the console [#signing-in-to-the-console]

The console uses a Google or GitHub account to sign in. After you sign in, you reach the "Choose a project" page:

- The project list shows each project's name and last modified time, and shows "Deploying" while a deployment runs.
- The "Invitations" list shows projects that others have invited you to, which you can accept or decline.
- After you choose a project, the system automatically signs you in to the management interface with your role in that project.

<Note title="Insufficient permission">
  If you are told you have no permission to obtain that project's API Key, ask the project owner to enable it for you.
</Note>

## Creating a project [#creating-a-project]

Press "New project" and complete three steps:

<Steps>
<Step>

### Project information [#project-information]

| Column | Description |
| --- | --- |
| Project name | For example "My online shop" |
| Region where the servers are created | Currently only `us-east-1` (N. Virginia) is open |

</Step>
<Step>

### Administrator settings [#administrator-settings]

Set the **Admin Panel password** (at least 8 characters, entered twice to confirm). You can press "Generate" to create a strong 16-character password. After it is generated, save it right away, because it cannot be seen again later.

</Step>
<Step>

### Creation progress [#creation-progress]

The platform initializes the project's infrastructure, which **usually takes under 30 seconds when spare resources are ready, and about 5 minutes when they are not**. Progress is shown according to the actual stage. If it fails or takes too long, the reason is shown, and a stuck project can be deleted. When it finishes, you go directly to the "MCP and Skill" page, which shows a welcome and the next steps.

</Step>
</Steps>

After the project is created, you can go to the [Marketplace](/docs/marketplace) and apply a database template or a "complete solution" (for example an online shop with ECPay, or a booking system) to get started quickly.

<Important title="Choose the region first">
  The server region is decided at creation and cannot be changed later. Currently the only region you can choose is `us-east-1`.
</Important>

## The dev and prod environments [#the-dev-and-prod-environments]

| Plan | Environments |
| --- | --- |
| Free | No production environment, only the development environment |
| Hobby, Pro, Business | The development and production environments are **separate** |

Switch between "Development / Production" at the top:

- The development environment is for design and testing.
- The production environment (prod) is **read-only** in the console (the SQL Console of data management is not shown), and changes go through the API and the deployment flow.
- When you deploy production for the first time, the system prompts "Create and deploy the production environment", and creates it from the current dev content.

After that, use a [production deployment plan](/docs/schema-designer/save-and-checks) for changes, and look carefully at what will change and what data will be deleted.

The "API docs" menu at the top opens the RESTful API (Swagger, `https://{API domain}/swagger/index.html`), the GraphQL Playground, and the WebSocket guide and test window for the current project and environment.

<Note title="Scaffold update reminder">
  The CGA platform keeps improving the generated code (the scaffold). If a project (development or production) is not deployed with the latest version, an "Update now" prompt appears at the top of the page. When a member with permission (viewers excluded) presses it, the platform redeploys the development environment first, and production uses the same version after it succeeds. Members without permission see "Ask the project owner or an admin to update".
</Note>

## How roles map to API identities [#how-roles-map-to-api-identities]

Features such as data management in the console call the project API with **your project role**, so the [`@oso`](/docs/annotations/permissions) rules apply as well:

| Project role | Role in the project API (`actor`) |
| --- | --- |
| Owner | `admin` |
| Admin | `admin` |
| Editor | `admin` |
| Viewer | The read-only role `cga_console_viewer` (can read all data, cannot write) |

This is a **different identity** from the end users (`user` and so on) of your application, see [Roles and permissions](/docs/auth/roles). Console members only manage access to the console, and no account is created in the project's `users` table for them.

## Deleting a project [#deleting-a-project]

You can delete a project in the project list, with a second confirmation, and it **cannot be undone**. **Only the project owner** can delete a project.

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title='A project stays at "Deploying"?'>

Creating a project or deploying takes a few minutes. You cannot deploy again until the deployment (including the build) finishes. If nothing changes for a long time, see [Monitoring and logs](/docs/project-management/monitoring) or contact support.

</Accordion>
<Accordion title="You cannot find a project?">

Check that you signed in with the right account. A project you were invited to must first be accepted in the "Invitations" list.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Members and roles](/docs/project-management/members)
- [Project settings](/docs/project-management/settings)
- [Plans and billing](/docs/project-management/plans-and-billing)
