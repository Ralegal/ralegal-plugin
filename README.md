# RA Legal: Turkish Citizenship by Investment

Agent skills and an MCP server for questions about Turkish citizenship by investment: what it costs beyond the investment, which route fits, which documents each family member needs, how long it takes and what the rules are. Published by [RA Legal](https://ralegal.com.tr), a law firm in Istanbul.

## Install

The skills, in any agent that reads `SKILL.md` files:

```sh
npx skills add Ralegal/ralegal-plugin
```

The MCP server alone, in Claude Code:

```sh
claude mcp add --transport http ralegal https://mcp.ralegal.com.tr/mcp
```

There is no account and no key. Every tool is read-only.

## Where to install

- ChatGPT: RA Legal: Turkish Citizenship, https://chatgpt.com/plugins/plugin_asdk_app_6af46abc050881919522e7ba628ab240
- Claude directory: RA Legal: Turkish Citizenship by Investment, https://claude.ai/directory/267d2944-5035-4769-b85b-cbfe183dbca7; RA Legal Intake, https://claude.ai/directory/19fee198-34b8-42d0-b46b-d755fce41d92
- MCP Registry: `tr.com.ralegal/ralegal` and `tr.com.ralegal/intake`, https://registry.modelcontextprotocol.io/v0/servers?search=tr.com.ralegal
- Grok Build: `grok plugin install Ralegal/ralegal-grok --trust`; xAI plugin marketplace submission: https://github.com/xai-org/plugin-marketplace/pull/3058
- npm: `npx -y ralegal-mcp` (coming soon)

## Skills

| Skill | Use it for |
|---|---|
| [citizenship-costs-and-routes](skills/citizenship-costs-and-routes/SKILL.md) | Costs for a family, choosing a route, what a budget allows, past returns in US dollars |
| [documents-and-timeline](skills/documents-and-timeline/SKILL.md) | Documents per person, apostille and sworn translation, how long a stage takes |
| [programme-rules-and-guides](skills/programme-rules-and-guides/SKILL.md) | Family members, source of funds, title deed checks, revocation and appeals, rule changes |

## Files

- `plugin.json` and `mcp.json`: the [Agent Plugins](https://agent-plugins.org/specification) manifest and server entry
- `.claude-plugin/plugin.json` and `.mcp.json`: the same for Claude Code
- `AGENTS.md`: instructions for an agent working with this repository

## Limits

The answers are general information about Turkish law, not legal, tax or investment advice. Attorney fees are not calculated. A message sent through an assistant is not privileged and does not make anyone a client. Keep identity and financial documents out of the chat.

Documentation: [MCP server](https://ralegal.com.tr/developers/mcp), [HTTP API](https://ralegal.com.tr/developers), [open data](https://github.com/Ralegal/turkish-cbi-data) (CC BY 4.0). Contact: info@ralegal.com.tr.

The contents of this repository are under the MIT licence.
