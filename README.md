# Sellvance MCP server

Find B2B companies, research them with AI, and run cold email campaigns from Claude, ChatGPT, Cursor or any other MCP client.

[Sellvance](https://sellvance.com) is a B2B prospecting and cold email platform. Its MCP server gives your AI agent the whole product: a database of 35M+ companies you can search by what they actually do, AI research and qualification of each company, segments, email sequences, mailboxes and domains, campaigns, and the numbers that tell you whether a campaign worked.

This repository has the connection instructions, the full tool list, two agent skills and worked examples. The server itself is hosted; there is nothing to install or run.

- **Server URL:** `https://sellvance.com/mcp/`. The workspace comes from your sign-in or API key, so the URL is the same for everyone
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 (Claude.ai, Claude Desktop, ChatGPT) or an API key (Claude Code, Cursor, VS Code, scripts)
- **Tools:** 309, one per endpoint of the Sellvance REST API. See [TOOLS.md](TOOLS.md)
- **Price:** the MCP server is included in the free tier, with 2,000 welcome connects. Paid plans from $199/month ([pricing](https://sellvance.com/pricing/))

## Quick start

1. Create a free account at [sellvance.com](https://sellvance.com).
2. For Claude Code, Cursor or VS Code, open **Settings → MCP** in the app and create an API key there. Claude.ai and ChatGPT need no key: they sign in.
3. Connect your client (below) and ask it something, for example: *"Find plastics manufacturers in Ohio with 10–249 employees and show me the first 20."*

### Claude Code

```bash
claude mcp add --transport http sellvance https://sellvance.com/mcp/ \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### Claude.ai and Claude Desktop

**Settings → Connectors → Add custom connector**, paste `https://sellvance.com/mcp/`. Claude opens a Sellvance sign-in page where you pick the workspace and approve access. There is no key to copy. Review or revoke connectors in Sellvance under **Settings → MCP → Connected apps**.

If your Claude Desktop version has no custom connectors, use the `mcp-remote` bridge in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "sellvance": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://sellvance.com/mcp/",
               "--header", "Authorization: Bearer YOUR_API_KEY"]
    }
  }
}
```

### ChatGPT

Turn on Developer mode, then add a connector with `https://sellvance.com/mcp/`. ChatGPT runs the same OAuth sign-in as Claude.ai. Requires a plan with Developer mode.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "sellvance": {
      "url": "https://sellvance.com/mcp/",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### VS Code (Copilot)

`.vscode/mcp.json`:

```json
{
  "servers": {
    "sellvance": {
      "type": "http",
      "url": "https://sellvance.com/mcp/",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

Any other client that speaks Streamable HTTP works the same way: the URL plus an `Authorization: Bearer` header.

### Several workspaces

One connection works with one workspace. For a second workspace, add the connector again (for example "Sellvance — Beta") and pick that workspace at sign-in, or create an API key in that workspace. An account-level API key has no workspace of its own: use it with `https://sellvance.com/mcp/ws/<workspace-id>/` (the ID is on **Settings → MCP**), or with `https://sellvance.com/mcp/account/` for account tools such as workspaces and billing.

## What an agent can do

| Area | Examples |
| --- | --- |
| Company search | Search 35M+ companies by industry tag, official codes (NACE, NAICS, ISIC), country, state or city, size, website technology, and signals such as hiring, new ads or a website change |
| People | List the people at a company and pull the right ones into a segment as leads |
| Research and qualification | AI agents that read each company's website, score it against your ideal customer, find the decision maker and their email |
| Segments and saved searches | Keep a segment filled automatically from a saved search |
| Sequences and messages | Write sequences, generate a personal email for each lead, review and approve before anything is sent |
| Mailboxes and domains | Connect your mailboxes, buy and set up sending domains, check DNS, run inbox placement tests |
| Campaigns | Create, pause and resume, read delivery and reply numbers, run Signal Check on a finished test |
| Compliance | Country rules, suppression list, opt-outs, consent records |

The full list with scopes is in [TOOLS.md](TOOLS.md). Your client only sees the tools your key or connector allows.

## Skills

Tools say what an agent *can* call; skills say how to do the job well. This repository includes the two skills Sellvance uses itself:

- [`skills/create-campaign`](skills/create-campaign/SKILL.md): builds a campaign end to end. Interviews you about the customer, searches the database, sets up segments and the research chain, writes the sequence, and leaves the campaign **paused** for you to review.
- [`skills/write-cold-email`](skills/write-cold-email/SKILL.md): drafts, fixes or grades cold emails. Works without Sellvance too.

**Claude Code:** copy both folders into `~/.claude/skills/`.
**Claude.ai:** upload [create-campaign.zip](https://sellvance.com/skills/create-campaign.zip) and [write-cold-email.zip](https://sellvance.com/skills/write-cold-email.zip) under Settings → Capabilities → Skills.
**ChatGPT, Cursor and others:** paste the plain-text guide from [sellvance.com/skills/create-campaign/](https://sellvance.com/skills/create-campaign/) into the instructions or rules file.

## Examples

- [Build a campaign from Claude Code](examples/campaign-from-claude-code.md)
- [List manufacturers in one industry in one state](examples/manufacturers-in-a-state.md)

## Scopes and safety

- **Scopes.** Each API key and connector has scopes: `discovery`, `leads`, `outreach`, `core`, `compliance`, `billing`, `onboarding`, each `:read` or `:write`. Give an agent that only explores a read-only key.
- **Nothing is sent without approval.** Campaigns built by the skill stay paused, and generated messages wait for review unless you turn on autopilot yourself.
- **Every email passes compliance checks** before it is generated, approved and sent: country rules, the suppression list and opt-outs. Opt-outs are permanent. Agents cannot route around these checks.
- **Costs.** Searching is free. Adding leads, AI research and sending use connects; the free tier starts with 2,000. See [pricing](https://sellvance.com/pricing/).

## How it works

Every screen in Sellvance has a matching REST API endpoint, and the MCP server turns each endpoint into one tool, generated from the OpenAPI schema. There is no separate MCP logic to drift out of date: when the API gets a new endpoint, agents get a new tool. Errors are written for agents, so a failed call says what to do next (for example, which campaigns still use a segment you tried to delete).

REST API reference: [sellvance.com/api/v1/docs/](https://sellvance.com/api/v1/docs/).

## Support

Questions and bugs: open an issue here, or post in [r/Sellvance](https://www.reddit.com/r/sellvance/).

## License

MIT for everything in this repository (docs, skills, examples). The Sellvance service has its own [terms](https://sellvance.com/terms/).
