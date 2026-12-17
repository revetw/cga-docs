# Marketplace

- URL: https://revetw.github.io/cga-docs/en/docs/marketplace
- Summary: Database templates and third-party API connectors: how to find them, how to apply or configure them, and what the platform does after you configure them.
- Product: CodeGenApps (CGA)

## Overview [#overview]

The Marketplace provides ready-made database templates and third-party service connectors, so you do not have to build a project from scratch. This page explains how the two differ, how to apply and configure them, and what the platform does after you configure them.

| Type | What it does |
| --- | --- |
| **Database templates** | Add a ready-made set of tables (with relationships and permissions) to your Schema Designer in one step. A "complete solution" also comes with workflows and sample data |
| API connectors | Enter a third-party service's key, and a dedicated API endpoint is generated automatically. See [Third-party integrations](/docs/integrations) |

Choose "Marketplace" (the "市集" page) in the sidebar (path `/marketplace`). The tabs at the top of the page are: API services in use, All, Database, API connectors.

<Note title="All current templates and connectors are free">
  Cards show "Free". The interface keeps the states "Purchase" and "Purchased".
</Note>

## Database templates [#database-templates]

The "Database" section of the Marketplace has two kinds: complete solutions and plain schema templates.

### Complete solutions [#complete-solutions]

Besides tables and permissions, a complete solution also comes with workflows, sample data and a frontend integration guide for AI. The card is marked "Complete solution":

| Solution | Content |
| --- | --- |
| Member points | Member points and reward redemption: points are issued after purchases, and members redeem points for rewards. Deducting points and deducting stock happen in the same transaction, so nothing is over-deducted |
| Online shop with ECPay | Products, cart checkout, ECPay payment and order cancellation. Several items are deducted from stock at once without overselling, and payment notifications update the order automatically |
| Event registration | Events, seats, registration and cancellation. Seats are deducted atomically without exceeding capacity, one member cannot register twice, and cancelling returns the seat |
| Booking system (enhanced) | Services, staff and member bookings: time slots do not overlap, only one booking succeeds when several compete for the same slot, members can cancel, and a LINE reminder is sent the day before |
| Live message board / chat room | Members can read everything but only edit their own messages, and new messages are pushed in real time with WebSocket |
| Content site / blog CMS | Categories, author drafts, publish / unpublish. Drafts do not leak, and the public site only reads published posts |
| Support tickets | Customers see only their own tickets and replies, support staff (the `admin` / `support` roles) see all of them, and a reply updates the ticket status automatically |
| Polls / voting | Poll topics, options and live vote counts. One vote per member is guaranteed by a unique database index, and vote counts increment atomically |

### Schema templates [#schema-templates]

Tables only, with no workflows:

| Template | Content |
| --- | --- |
| Member profile extension | Extends member profiles, shipping addresses and preferences beyond the system `users` table. Users can only access their own data |
| Project management | Projects, tasks and comments |
| LINE Webhook structure, Telegram Webhook structure | Receive and store events from the LINE Messaging API and the Telegram Bot API |

<Note title="System tables cannot be modified, so there is no 'core user authentication' template">
  `users`, `roles` and `user_roles` exist in every project and cannot be modified. To extend member data, create a separate table with the "Member profile extension" template.
</Note>

### Finishing the setup (complete solutions) [#finishing-the-setup-complete-solutions]

After you apply the tables of a complete solution, save and deploy, press "Finish setup" on the card and go through these in order:

| Step | Description |
| --- | --- |
| 1. Tables | Shows which tables are deployed. For the ones not yet deployed, first "Add tables", then save and deploy in the designer |
| 2. Workflows | Creates the workflows that come with the solution in one go. Some need the matching connector to be configured first (for example ECPay or LINE). After a workflow with a custom endpoint is created, the project API is redeployed (about 1–3 minutes) before it can be called. Only the project owner or an admin can create them |
| 3. Sample data | Imports the sample data (for example sample rewards or sample products), so you can test right away |
| 4. Frontend integration guide | Copy a guide and paste it to your AI, and it knows which APIs to call and how to handle errors |

<Important title="The number of workflows must stay within the plan limit">
  A complete solution creates several workflows in one go: "Online shop with ECPay" creates 4, "Booking system (enhanced)" creates 3, "Member points", "Event registration" and "Content site / blog CMS" create 2 each, and the others create 1 each. Free and Hobby allow at most 2 workflows per project, so when you install "Online shop with ECPay" or "Booking system (enhanced)", creating the 3rd one is blocked with `403` (`reaching the max Workflow count`), and there is no warning before the installation. The Pro limit is 10. Check your plan and how many workflows the project already has first, see [Plans and billing](/docs/project-management/plans-and-billing).
</Important>

<Important title="The workflows of a complete solution use system permissions">
  These workflows do things for members that they cannot do directly (for example deducting their own points, or deducting stock when placing an order), so they are set to [system permissions](/docs/workflow#workflow-permission-model), and you are asked to confirm when they are created. The flows already include the necessary checks: the member's identity comes from the signed-in token and cannot act for someone else, quantities are deducted atomically so they are never over-deducted, and flows meant only for administrators (for example issuing points) are restricted so that only `admin` can call them.
</Important>

Finishing the setup can only be done in the development environment. Workflows for production are copied over from development.

### Applying a template [#applying-a-template]

<Steps>
<Step>

### Choose a template [#choose-a-template]

Find the template in the "Database" tab and press "Use".

</Step>
<Step>

### Confirm adding it [#confirm-adding-it]

The system asks "This will add the template to your current diagram". Press confirm.

</Step>
<Step>

### Adjust in Designer and save [#adjust-in-designer-and-save]

The template is **added to the Schema Designer canvas automatically**, but it is **not yet saved**. After adjusting what you need, press Save by hand, wait for the difference calculation to finish and then deploy. See [Saving, checks and deployment](/docs/schema-designer/save-and-checks).

</Step>
</Steps>

<Important title="A template is a starting point, not a finished product">
  After a template is added, it must also pass the [validation on save](/docs/schema-designer/save-and-checks) (a single `id INTEGER` primary key, naming, types and so on), and please check the `@oso` of every table: a table without `@oso` has a fully public API. If a table the template adds has the same name as one of your existing tables, the duplicate check blocks it, so adjust the name first.
</Important>

## API connectors [#api-connectors]

The supported services:

| Category | Connectors |
| --- | --- |
| Messaging | LINE Messaging API, Telegram, Twilio SMS, SendGrid Email, Gmail, FCM (Firebase Cloud Messaging) |
| Payments | Stripe Payments, ECPay |
| AI | Gemini, OpenAI, Claude, KlingAI |
| Files and data | Presigned URL, Google Sheets |
| Image analysis | AWS Rekognition: Labels, Moderation, Text, Faces |

For the endpoints and request columns generated for each service, see [Third-party integrations](/docs/integrations).

### Configuring a connector [#configuring-a-connector]

<Steps>
<Step>

### Choose a connector [#choose-a-connector]

Press the card in the "API connectors" tab to open the settings dialog of that service.

</Step>
<Step>

### Enter the keys [#enter-the-keys]

Fill in the form. For example:

| Service | Information needed |
| --- | --- |
| Stripe | Secret Key |
| LINE | Channel Access Token |
| Twilio | Account SID, Auth Token (the default sending number is optional) |
| ECPay | Merchant ID (MerchantID), HashKey, HashIV, environment (`stage` test / `production` live) |

Secret fields are entered hidden. LINE, Telegram, Stripe and SendGrid also have a webhook verification secret (`webhook_secret`), which is stored in the connector settings of that environment and used to verify the source of webhooks (see [Workflow: webhook source verification](/docs/workflow#webhook-source-verification)). When you turn on ECPay payment notifications, a ready-to-use workflow is created automatically (it verifies the signature and replies `1|OK` to ECPay).

</Step>
<Step>

### Save [#save]

After saving, "Settings saved successfully" is shown, and the card is marked as a connected service.

<Note title="Development and production are configured separately">
  Connector settings are **separate per environment**: the development and production environments each have their own (use live keys in production). A viewer can only look. A connected connector shows "Who can call directly" and lets you configure it (see below). The card in the development environment has "Copy to production": non-secret columns are pre-filled and the keys must be entered again. The settings dialog in production does not create or modify workflows (a webhook workflow must first be copied over from development), and deleting a connector in production does not delete the workflow.
</Note>

</Step>
<Step>

### Wait for the redeployment [#wait-for-the-redeployment]

**Adding, changing or deleting connector settings all trigger the project API of that environment to be regenerated and deployed**, and the endpoints appear (or disappear) only after the deployment finishes. Check in Swagger.

</Step>
</Steps>

### Who can call a connector directly [#who-can-call-a-connector-directly]

A connector's API calls the third party with your project's keys (for example ECPay refunds, LINE broadcasts, sending email as your company's sender), so **by default only `admin` can call it directly**. Presigned URL is an exception: uploads and downloads are open to all signed-in members, and the other actions are still admin only.

- Press "Settings" on a connected connector's card to check extra roles to open it to, or open it to "all signed-in members". After saving, the project API is redeployed (about 1–3 minutes).
- Before opening it, confirm that your site really needs this and that the third party cannot be abused. In general, let members use it through a workflow (which checks inside the flow that the data belongs to them). Workflows are not subject to this setting.

### Changing and deleting [#changing-and-deleting]

- A connected connector's settings can be edited, and saving also triggers a redeployment.
- Deletion needs a second confirmation. Deleting a connector in the development environment also deletes that connector's webhook workflow; deleting it in production keeps the workflow. After deletion, that service's endpoints are removed after the redeployment, and users can no longer call them.

<Important title="Keys are held by the server">
  The third-party keys you enter exist only on the server and are supplied by the server when calling, so **they never appear in the frontend**. Do not put these keys in a website or frontend code. See [Security best practices](/docs/security).
</Important>

### Setup links [#setup-links]

MCP, the documentation or other people can give you a setup link that opens the settings dialog of a particular connector in a project directly. If it says "The setup link is invalid", check that the account you signed in with is a member of that project.

## Workflow templates [#workflow-templates]

Besides the Marketplace, the sidebar of the [workflow editor](/docs/workflow) also has workflow templates you can insert, for example "ECPay payment callback (verify signature + reply)". It already has signature verification, the check for a successful payment and the plain-text reply `1|OK` wired up, and you only need to attach your own step that updates the order. See [Showcase: a small online shop](/docs/showcase/ecommerce).

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="After applying a template there are tables on the canvas but no API?">

The template has only been added to the canvas and not saved yet. Save, wait for the difference calculation to finish, then deploy, and only then is the API generated.

</Accordion>
<Accordion title="After saving connector settings, the endpoint has not appeared yet?">

The settings trigger a redeployment, which takes a few minutes. Until the deployment finishes, Swagger does not show the new endpoint.

</Accordion>
<Accordion title='Cannot find "website templates"?'>

The website templates tab is hidden for now. Websites are now deployed by AI together with cga-mcp. See [Deploying a frontend website](/docs/deploy-frontend).

</Accordion>
<Accordion title="After adding a template it cannot be saved?">

Look at the list of problems reported on save. Common causes are duplicate table names, a missing `id` primary key, or an unsupported type.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Third-party integrations](/docs/integrations)
- [Designing tables](/docs/schema-designer)
- [Workflow engine](/docs/workflow)
