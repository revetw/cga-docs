# Deploying a frontend website

- URL: https://revetw.github.io/cga-docs/en/docs/deploy-frontend
- Summary: Build a website with an AI tool and cga-mcp and deploy it to Cloudflare (static or SSR): the flow, limits, versions and rollback, and custom domains.
- Product: CodeGenApps (CGA)

## Overview [#overview]

This page explains how to publish a frontend website to the web. CGA's approach has two steps: first build the website on your own computer, then deploy it to Cloudflare with cga-mcp. The "Sites" page in the console is used to look at deployment history, bind a custom domain or delete a site.

| Item | Description |
| --- | --- |
| Building the site | Use an AI tool (Claude Code, Cursor and so on) together with cga-mcp to connect to the project's API |
| Deployment | Published by the AI through cga-mcp. The platform runs no build and does not handle your files |
| Management | "Sites" in the console sidebar: deployment history, custom domains, deletion |

<Note title="Web Builder has been retired">
  The earlier Web Builder (visual web page editing) has been retired, and its old URLs redirect to the "Sites" page (`/sites`). Please use the flow described on this page to build and deploy sites.
</Note>

## Site types [#site-types]

| Type | Deployed to | Suited for |
| --- | --- | --- |
| Static site (`csr`) | Cloudflare Pages | Pure frontend (for example files built by Vite + React) |
| Server-side rendering (`ssr`) | Cloudflare Workers | Sites that need to generate pages on the server |

After a site is created, its **type is fixed** and cannot be changed later. The default URL is provided by Cloudflare (`*.pages.dev` for a static site). The URL of a new site is made of the project's short code plus the site name (the test site gets a `t-` prefix, for example `t-xwgxt23u-salon.pages.dev`), and is no longer the full project ID.

## How it works [#how-it-works]

<Mermaid
  chart={`sequenceDiagram
  participant A as AI tool (cga-mcp)
  participant P as CGA platform
  participant C as Cloudflare
  A->>A: Build the site locally
  A->>P: deploy/init (site name, file count and size)
  P-->>A: A short-lived credential that can upload only to this site
  A->>C: Upload files directly
  A->>P: deploy/commit (file list, headers and redirects)
  P->>C: Create the deployment
  P-->>A: The dedicated URL of this deployment`}
/>

- The platform's Cloudflare key is **never** given to you. The credential you get can only upload to that one site, and it is time-limited.
- Every deployment has its own dedicated URL, which is not overwritten by later deployments, and the official URL points to the "current version".
- You can roll back to an earlier deployment.
- Site content is split into the dev and prod environments, and they are counted separately.

<Important title="All files of a site are public">
  Anyone can see the files produced by a build, so **do not put any secret in them**. The project's API Key is a public key and may be included. A user's token and third-party service keys may not (third-party keys are held by the server, see [Third-party integrations](/docs/integrations)).
</Important>

## Limits [#limits]

| Item | Limit |
| --- | --- |
| Number of sites per project | Unlimited |
| Site name | Lowercase letters, digits and hyphens, at most 20 characters, and it must start and end with a letter or digit |
| Files per deployment | 20,000 |
| Size of a single file | 25 MB |
| Total size per deployment | 500 MB |
| `_headers`, `_redirects` | 64 KB each |
| Deployment frequency | At most 30 per hour per site |
| Deleting a site, rolling back | Deleting is limited to the project owner or an admin |

An SSR site also has a size limit on the compressed Worker program: 10 MB. The server-side code of an SSR site gets the API URL from `env.CGA_API_BASE_URL` (this value **already includes `/api`**, so do not add it again yourself).

## Prerequisites [#prerequisites]

- cga-mcp is installed and signed in. See [Integration guide for AI and tools](/docs/ai-reference).
- The project's API has been deployed (the website needs to call it).
- Your AI tool is connected to cga-mcp.

## Procedure [#procedure]

<Steps>
<Step>

### Install and connect cga-mcp [#install-and-connect-cga-mcp]

The "MCP and Skill" page in the console has commands you can copy directly. See [Integration guide for AI and tools](/docs/ai-reference).

</Step>
<Step>

### Ask the AI to build a site [#ask-the-ai-to-build-a-site]

Describe what you need to the AI and specify the project, for example: "Build a website with Vite + React that connects to the API of project `<project ID>`, then build it and deploy it to dev." The AI reads the project's Swagger to connect to it.

</Step>
<Step>

### Deploy to dev and verify [#deploy-to-dev-and-verify]

After deployment, the site appears in the "Sites" page of the console. Test it in a browser with the default URL.

</Step>
<Step>

### Deploy to production [#deploy-to-production]

Once dev is tested, ask the AI to deploy to prod. **Before deploying to or changing production, the AI always asks for your approval first.**

</Step>
<Step>

### (Optional) Bind a custom domain [#optional-bind-a-custom-domain]

See below.

</Step>
</Steps>

## Deployment history, rollback and deletion [#deployment-history-rollback-and-deletion]

Expand a site in the "Sites" page to see:

| Information | Description |
| --- | --- |
| Version and last deployment time | The current version of the site |
| Deployment history | The time, status and dedicated URL of each deployment, with the one that is the "current version" marked |
| Delete | The site **goes offline immediately** and all deployment records are deleted, and it **cannot be undone**. Limited to the project owner or an admin |

Deployments, rollbacks and deletions are all written to the audit log.

## CORS of the API [#cors-of-the-api]

For the browser code of a site to call the project API, its domain must be in the API's CORS allowed origins:

- The project API already allows `https://*.pages.dev` by default, so a static site needs no extra setup. The default domain of an SSR site is also allowed by default.
- A custom domain you bind is added to the project's CORS allowed origins automatically, and removed when you unbind the domain.

## Custom domains [#custom-domains]

Bind your own domain to a site in the "Sites" page:

| Item | Description |
| --- | --- |
| Plan | A plan that supports custom domains is needed (it shares the same switch as API custom domains) |
| Number | At most 3 site domains per project (dev and prod each) |
| Domain format | Only **subdomains** can be used (for example `www.example.com`). A root domain (`example.com`) cannot have a `CNAME` |
| Certificate | An HTTPS certificate is issued automatically |

<Steps>
<Step>

### Bind [#bind]

Enter the subdomain and press "Bind domain".

</Step>
<Step>

### Set up DNS [#set-up-dns]

The page shows the DNS record to add (type, name, value, which you can copy). Add this `CNAME` at your DNS provider.

</Step>
<Step>

### Wait for it to take effect [#wait-for-it-to-take-effect]

The status changes from "Waiting for DNS / certificate" to "Active", which usually takes a few minutes and at most about an hour.

</Step>
</Steps>

<Important title="When DNS is on Cloudflare, set it to DNS only">
  If your DNS is on Cloudflare, that `CNAME` must be set to DNS only (grey cloud). Turning on the proxy (orange cloud) leaves it stuck in the "Waiting" state.
</Important>

When you unbind a domain, the site stops answering that domain immediately, and the domain is also removed from the API's CORS allowed origins. You can bind it again later.

## API custom domains [#api-custom-domains]

To connect your own domain to the project's API (for example `api.example.com`), use the "API custom domains" tab in the project settings:

<Steps>
<Step>

### Request a certificate [#request-a-certificate]

Enter the domain and press "Request certificate". The platform issues an SSL certificate for you.

</Step>
<Step>

### Set up DNS [#set-up-dns-1]

Add the CNAME record shown on screen at your DNS provider. The name and content must match exactly, and it is used to verify ownership.

</Step>
<Step>

### Verify [#verify]

DNS may take a few minutes to take effect. Press "Verify DNS", and after success the domain is bound to the API.

</Step>
</Steps>

After binding, it is listed under "Active API domains" and you can visit it directly.

<Note title="Buying domains is not open for now">
  The "Buy a new domain" page in the console is hidden for now, and the old `/domains` URL redirects to the "Sites" page. If you need a domain, buy it from a domain registrar yourself.
</Note>

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="The Sites page is empty?">

A site appears only after the AI has deployed it through cga-mcp. Check that cga-mcp is signed in, connected to your AI tool, and that the right project was specified.

</Accordion>
<Accordion title="A deployment was refused?">

You may have exceeded a limit: the file count or size is over the limit, the name does not follow the rules, or you deployed more than 30 times within an hour.

</Accordion>
<Accordion title="The website's calls to the API are blocked by CORS?">

The default `*.pages.dev` is already allowed. If it is a custom domain, check that it has been bound successfully (the status is "Active").

</Accordion>
<Accordion title='A custom domain stays at "Waiting for DNS / certificate"?'>

Check that the name and value of the `CNAME` match exactly what the page shows. If DNS is on Cloudflare, check that it is set to DNS only.

</Accordion>
<Accordion title="Binding a custom domain is blocked?">

Check that your plan supports custom domains, that you entered a subdomain and not a root domain, and that you have not exceeded 3 site domains per project.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Integration guide for AI and tools](/docs/ai-reference)
- [File storage](/docs/file-storage)
- [Authentication, roles and 2FA](/docs/auth)
- [Showcase: a small online shop](/docs/showcase/ecommerce)
