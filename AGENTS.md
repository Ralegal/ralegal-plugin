# Instructions for agents

This repository packages RA Legal's agent skills and MCP server for Turkish citizenship by investment. It holds instructions and configuration, no application code and nothing to build.

## Answering a question about Turkish citizenship by investment

1. Pick the skill whose description matches the request and follow it.
2. Call the tool it names on `https://mcp.ralegal.com.tr/mcp` (Streamable HTTP, no sign-in, read-only). If you have no MCP client, `POST https://ralegal.com.tr/ask` with `{"query":{"text":"..."}}` returns passages from the published guides.
3. Take thresholds, fees and durations from the result, not from memory: they change. Keep the as-of date and the Source link in the answer.
4. Do not estimate an attorney fee, predict whether an application will be approved, or rank law firms.
5. Do not ask the person to paste identity or financial documents.

Reference data as JSON and CSV: https://github.com/Ralegal/turkish-cbi-data. API description: https://ralegal.com.tr/openapi.json.

## Integrating the server into a codebase

- Every tool only reads, so calls in tests are safe. `/ask` allows 60 questions a minute per address and answers 429 with `Retry-After` above that.
- Read tool schemas from `tools/list` at run time instead of copying them.
- Show the Source line that ends each result.

## Changing this repository

- The three `SKILL.md` files are also served at `https://ralegal.com.tr/.well-known/agent-skills/` with a digest. Change both copies together.
- Keep `version` equal in `plugin.json` and `.claude-plugin/plugin.json`.
- No fee amounts, success rates or superlatives about the firm, and no em dashes.
