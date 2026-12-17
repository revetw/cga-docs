# Appendix: FAQ

- URL: https://revetw.github.io/cga-docs/en/docs/showcase/faq
- Summary: The most common pitfalls when using CGA, things to watch for, and next steps.
- Product: CodeGenApps (CGA)

## Design and deployment [#design-and-deployment]

<Accordions>
<Accordion title="I changed the schema, so why did the API not change?">

Saving only stores the design. You still need to **deploy** to apply it to the database and regenerate the API. After saving it takes about 20 seconds to compute the diff, and only then can you deploy. See [Saving, checks and deployment](/docs/schema-designer/save-and-checks).

</Accordion>
<Accordion title="Why was my save blocked?">

Common reasons: a missing `id`, `INTEGER`, auto-increment primary key; an unsupported type (such as `TIME`); an invalid name, or a table name ending in `_test`. For the full list see [Saving, checks and deployment](/docs/schema-designer/save-and-checks).

</Accordion>
<Accordion title="Why can't I use a composite primary key or a UUID primary key?">

When saving, the Designer requires each table to have a single `id INTEGER` primary key. For many-to-many use a junction table with its own `id`. `UUID` can be used as an ordinary column.

</Accordion>
<Accordion title="How are dev and prod related?">

The two environments are separate. Deploy and verify in dev first, then deploy to prod; the production deployment plan lists the changes and backs up the affected tables.

</Accordion>
</Accordions>

## Security [#security]

<Accordions>
<Accordion title="Can anyone read and write a table without @oso?">

Yes. For a table without `@oso`, all endpoints are public under `/api/public/` and need no sign-in. Saving gives a `TABLE_PUBLIC` warning. See [Permissions](/docs/annotations/permissions).

</Accordion>
<Accordion title="Do I need to hide the API Key?">

No. It is a public key and only blocks requests that have no identity at all. What you need to protect are users' access / refresh tokens and the **keys of third-party services** (the server holds them, so do not put them in the frontend).

</Accordion>
<Accordion title="Do workflows check @oso?">

It depends on the workflow's **permission mode**. A new workflow defaults to "caller permissions", where `apiNode` runs as the caller and `@oso` and `admin_only` apply; a "system permissions" workflow calls the service layer directly and does not check `@oso`. It is a privileged process: whoever can call it can do whatever it contains, so set the endpoint to require a token and do the checks inside the flow. See the [workflow permission model](/docs/workflow#workflow-permission-model).

</Accordion>
<Accordion title="Can a user change their own is_active?">

Not if it is marked `@type=admin_only`: values sent by non-admins are silently stripped. See [Special columns](/docs/annotations/column-types).

</Accordion>
</Accordions>

## Data and files [#data-and-files]

<Accordions>
<Accordion title="What type should I use for money?">

`NUMERIC`. Do not use `REAL`, to avoid precision errors.

</Accordion>
<Accordion title="Where should I store files?">

Put them in S3 (File Storage or the Presigned URL endpoint), and store only the URL in the table (`TEXT`). Do not store `BYTEA`.

</Accordion>
<Accordion title="Why can't I see the SQL Console in the production environment?">

The production environment is read-only. Switch back to the development environment for it to show, and you need the `admin` role.

</Accordion>
</Accordions>

## Frontend and domains [#frontend-and-domains]

<Accordions>
<Accordion title="The frontend's API calls are blocked by CORS?">

`*.pages.dev` is allowed by default. When you bind a custom domain to a site, it is added to the CORS allowed origins automatically. See [Deploying a frontend website](/docs/deploy-frontend).

</Accordion>
<Accordion title="Do I need to redeploy after updating the frontend code?">

A site has two environments, dev and prod, and an AI deploys each through cga-mcp. Every deployment has its own URL, and you can roll back to an earlier version. See [Deploying a frontend website](/docs/deploy-frontend).

</Accordion>
</Accordions>

## Next steps [#next-steps]

- Go back to the [overview](/docs) and walk through the learning map from the start.
- To have an AI assistant help with development, see [Guidance for AI and tools](/docs/ai-reference).
- Read [How it works](/docs/architecture) to see how a schema becomes an API.
