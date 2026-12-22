# Astraya Oracle agent skills and plugin

An agent skill and a plugin for using [Astraya Oracle](https://astrayaoracle.com) pay-per-call
astrology, tarot, numerology, calendar and ephemeris APIs from AI agents. Tools are paid per
successful call with x402 (HTTP 402) in USDC on Base, Solana, Polygon or Arbitrum. No signup and
no API key.

For entertainment and self-reflection only.

## Install the skill

```bash
npx skills add arkaduush-code/astraya-oracle-agent-skills
```

Or copy [`skills/astraya-oracle/SKILL.md`](./skills/astraya-oracle/SKILL.md) into your agent's
skills folder. The same file is served live at https://astrayaoracle.com/skill.md.

## Install as a plugin (MCP server + skill)

This repo is a plugin marketplace. The `astraya-oracle` plugin connects the remote MCP server
`https://astrayaoracle.com/mcp` and adds the skill.

Claude Code:

```text
/plugin marketplace add arkaduush-code/astraya-oracle-agent-skills
/plugin install astraya-oracle@astraya-oracle
```

Cursor: [Add the MCP server](cursor://anysphere.cursor-deeplink/mcp/install?name=astraya-oracle&config=eyJ1cmwiOiJodHRwczovL2FzdHJheWFvcmFjbGUuY29tL21jcCJ9),
or put `{"mcpServers":{"astraya-oracle":{"url":"https://astrayaoracle.com/mcp"}}}` in
`~/.cursor/mcp.json`.

Listing tools is free. Paid tools return x402 payment instructions.

## Free discovery

- Overview for LLMs: https://astrayaoracle.com/llms.txt
- x402 catalog: https://astrayaoracle.com/.well-known/x402
- OpenAPI: https://astrayaoracle.com/openapi.json
- MCP server card: https://astrayaoracle.com/mcp/server-card
- Developer docs: https://astrayaoracle.com/developers

## License

[MIT](./LICENSE)
