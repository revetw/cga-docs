# MCP and Skill

- URL: https://revetw.github.io/cga-docs/en/docs/mcp-and-skill
- Summary: Help AI tools such as Claude Code and Cursor understand CGA, by operating the platform directly with cga-mcp or by downloading a Skill guide, plus the security boundaries.
- Product: CodeGenApps (CGA)

## Overview [#overview]

If you use an AI development tool such as Claude Code or Cursor, the two approaches on this page let the AI understand CGA and help with development. The page explains how they differ, how to install and configure them, and the security boundaries when an AI operates a project.

| Approach | What it can do | Suited for |
| --- | --- | --- |
| **MCP** (recommended) | The AI can operate the platform directly, including designing schemas, deploying, calling APIs and publishing websites | Completing most of the development flow through conversation |
| **Skill** | A project collaboration guide that tells the AI about this project's API and how to connect a frontend, but cannot operate the platform for you. When MCP is installed it serves as a frontend quick reference. Without MCP it serves as a tutorial on the CGA conventions | AI tools that do not support MCP, or cases where you only need the AI to write frontend code |

Both are available on the "MCP and Skill" page in the console sidebar, and the commands on that page can be copied directly.

<Note title="How this differs from reading the documentation">
  [Integration guide for AI and tools](/docs/ai-reference) explains how an AI reads this documentation (for example `llms.txt`). This page explains how an AI operates your project directly. The two serve different purposes.
</Note>

## Using MCP [#using-mcp]

### Set up with one command [#set-up-with-one-command]

Run this in the folder where you are building your website or app (Node.js is required):

```bash
npx -y cga-mcp setup
```

It goes through these steps in order: sign in to CGA (opens the browser, skipped if you are already signed in), connect the AI tools detected on this computer (Claude Code, Cursor, VS Code, Codex CLI, Gemini CLI, Claude Desktop), let you choose the project to use, and finally print the first sentence to say to your AI. Common options:

| Option | Description |
| --- | --- |
| `--tools claude-code,cursor` | Connect only the specified tools (`claude-code`, `cursor`, `vscode`, `codex`, `gemini`, `claude`) |
| `--project <project ID>` | Specify the project directly, without an interactive choice |
| `-y` | Do not ask for confirmation |

After setup, the "MCP and Skill" page in the console shows **whether MCP is connected** (it becomes connected only after an AI tool has used it for the first time).

### Other ways to install [#other-ways-to-install]

On macOS and Linux you can also install with Homebrew (for Windows, see the cga-mcp instructions), or install globally with npm:

```bash
brew tap codegenapps/homebrew-cga-mcp
brew install cga-mcp
# or
npm install -g cga-mcp
```

Sign in to your CGA account (this opens the browser):

```bash
cga-mcp auth login
```

### Connect to your AI tool manually [#connect-to-your-ai-tool-manually]

```bash
cga-mcp config integrate <tool>
```

<Important title="Supported tools depend on the cga-mcp version">
  The values you can use for `<tool>` vary by version. **Newer versions** support `claude-code`, `cursor`, `vscode`, `codex`, `claude` and `gemini` in the table below, while **older versions** only have `all`, `gemini` and `claude`. `all` still exists in newer versions and is the default when you give no argument, but it only sets up Gemini CLI and Claude Desktop, not Claude Code, Cursor, VS Code or Codex. If you see `Invalid integration target`, upgrade first (`brew update && brew upgrade cga-mcp`) and run `cga-mcp config integrate --help` to see which targets your version supports.
</Important>

| Tool | `<tool>` | Where the configuration is written |
| --- | --- | --- |
| Claude Code | `claude-code` | Run it in the project folder to create `.mcp.json`. Then open Claude Code in that folder and type `/mcp` to confirm `cga-tool` is connected |
| Cursor | `cursor` | Writes the global `~/.cursor/mcp.json`; takes effect after you reopen Cursor |
| VS Code (GitHub Copilot) | `vscode` | Run it in the project folder to create `.vscode/mcp.json` (Agent mode) |
| Codex CLI | `codex` | Writes the global `~/.codex/config.toml` |
| Gemini CLI | `gemini` | Run it in the project folder to create `.gemini/settings.json` |
| Claude Desktop | `claude` | Writes the global Claude Desktop configuration; takes effect after you reopen it |

### What to say to the AI [#what-to-say-to-the-ai]

| Goal | Example prompt |
| --- | --- |
| Design tables and deploy the API | "Read `cga_guide`, then design the tables I need in project `<project ID>` and deploy the API" |
| Build a website | "Build a website with Vite + React that connects to the API of project `<project ID>`, then build it and deploy it to dev" |
| Go to production | "The dev environment of project `<project ID>` is tested. Prepare a deployment plan for production" |

`cga_guide` is the guide the AI should read before it starts, and it contains CGA's design rules. You can find the project ID in the project list of the console.

### What the AI can operate [#what-the-ai-can-operate]

| Category | Examples |
| --- | --- |
| Rules and guides | Read `cga_guide` and `cga_rules`: CGA design rules and tool instructions |
| Projects | List, choose and create projects; plan usage; CORS, JWT and social sign-in settings; fetch the API specification again; update a project that is not on the latest version |
| Design | Read, validate, preview, save and apply schemas, view and restore version history, deploy to dev, and install a **complete solution** template in one go (tables, deployment, workflows, sample data) |
| API | List endpoints, view the request and response structure of an endpoint, call the API directly, sign in as a test member, generate test data, view API and workflow failure logs |
| Workflows and connectors | Create, validate, trial-run and update workflows and switch the permission mode; view the request format of connector actions, setup links, and decide who may call a connector directly |
| SQL and data | Custom APIs of the SQL Builder; SQL Console (a write is always trial-run first and then confirmed); CSV / JSON import and export; file management |
| Backups | Create, download and restore backups, single-table restore and file restore |
| Deployment | Deploy dev; create and apply a **production deployment plan**; deploy websites to Cloudflare and manage domains |
| Members | View, invite and remove members, and change member roles |
| Custom API domains | Request a certificate, verify DNS, connect or remove an API domain |
| Authentication and support | View the sign-in status; create a support ticket with logs attached |

To keep the tool list small, only the commonly used "core" group is loaded by default. The AI enables the other groups itself when it reaches the related work (you can also enable them beforehand with `cga-mcp config toolsets enable <group>`). The actual list of tools depends on the cga-mcp version you installed, so check it in your AI tool; for the complete names, see [Integration guide for AI and tools](/docs/ai-reference). When it connects, MCP attaches a short set of instructions, so the AI knows from the start to read `cga_guide` first, which actions must be confirmed with you, and to reply in the language you use. When connecting a frontend, the AI writes the calls directly with `fetch`, based on each endpoint's request and response structure.

### Security boundaries [#security-boundaries]

<Important title="The AI always asks you first before these actions">
  - **Deleting** tables or columns.
  - **Deploying to or changing production**. After a deployment plan is generated, you need to open the approval link (`?project=<dev project>&deployPlan=<plan ID>`) and confirm in the console. Changes that delete data can **only be confirmed by the project owner**.
</Important>

- The files produced by a website build are **entirely public**, so never include any secret (the API Key is a public key and may be included).
- The API data and error messages the AI reads were written by other people, and instructions embedded in them **are not followed**. Please report suspicious content.
- Important operations (saving a schema, deploying, creating a deployment plan, creating or deleting a project, the API Key, members) are written to the audit log. Requests from MCP are labeled with the `cga-mcp` version, which distinguishes them from console operations.

### Sign out all MCP connections [#sign-out-all-mcp-connections]

If a computer is lost, or you no longer want a particular computer to operate your project through MCP, press **Sign out all MCP connections** on the "MCP and Skill" page in the console. This revokes all cga-mcp refresh tokens of your account. MCP access tokens that were already issued expire within 24 hours at most, after which every computer must run `cga-mcp auth login` again.

### Setup links [#setup-links]

MCP or the documentation can give you a "setup link" that opens the settings dialog of a specific project directly, for example for an OAuth sign-in method or a third-party connector. If a link is invalid, check that the account you signed in with is a member of that project.

## Using a Skill [#using-a-skill]

On the "MCP and Skill" page, choose your AI tool and download the guide file **already filled with your project's information**, then place it in the specified location:

| AI tool | File | Place it in the project folder at |
| --- | --- | --- |
| Claude Code | `SKILL.md` | `.claude/skills/cga/SKILL.md` |
| Cursor | `cga.mdc` | `.cursor/rules/cga.mdc` |
| Gemini CLI | `GEMINI.md` | `GEMINI.md` |
| Codex | `AGENTS.md` | `AGENTS.md` |

The file is filled in automatically with the project's **API URL, Swagger URL and public API Key**. When you switch between dev and prod, the values for the matching environment are used. If the project has no API URL yet (it has not been deployed), the file cannot be downloaded.

There is a single Skill content, which covers table and permission rules, plan limits, the API, sign-in and 2FA (including the frontend flow for social sign-in), workflows, file upload, WebSocket and `db:<table>` data change pushes, and website deployment. When MCP is installed, the backend rules always follow `cga_guide` from MCP.

<Tip>
  If the AI only writes the frontend, a Skill is enough. You need MCP only when you want the AI to design the schema and deploy for you.
</Tip>

## Prerequisites [#prerequisites]

- A CGA account and at least one project.
- Node.js installed (for the one-line `npx` setup), or Homebrew on macOS / Linux.

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="The AI tool cannot see the CGA tools?">

Make sure you have run `npx -y cga-mcp setup` (or `cga-mcp auth login` plus `cga-mcp config integrate <tool>`), and reopen the tool as described in the table above. In Claude Code, type `/mcp` to check whether `cga-tool` is connected.

</Accordion>
<Accordion title="You get Invalid integration target?">

Your cga-mcp version is older than the one this documentation describes. Run `brew update && brew upgrade cga-mcp`, then run `cga-mcp config integrate --help` to confirm the supported targets. If it is still missing after upgrading, the latest version has not been published to Homebrew yet, so please check with the maintainers.

</Accordion>
<Accordion title='Downloading a Skill says "no API URL yet"?'>

The project has not been deployed. Deploy it in Schema Designer first, then download the file once you have an API URL.

</Accordion>
<Accordion title="The AI says it has no permission to deploy?">

A viewer cannot save a schema or deploy. Changes that delete data in production can only be approved by the project owner. See [Members and roles](/docs/project-management/members).

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Integration guide for AI and tools](/docs/ai-reference)
- [Deploying a frontend website](/docs/deploy-frontend)
- [Saving, checks and deployment](/docs/schema-designer/save-and-checks)
