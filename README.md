# Spira MCP

Spira makes and publishes social content: short videos from a script, a product link or a clip, presenter and podcast videos, images, voice-overs, translations, background removal and other media tools, plus drafting, scheduling and publishing posts on the user's connected social accounts (X, TikTok, LinkedIn and more).

This repository is the public metadata for Spira's remote MCP server. It hosts no server code: Spira is a hosted service at `spira.ai`.

## Endpoint

| URL | Surface |
| --- | --- |
| `https://spira.ai/api/mcp` | Full connector |
| `https://spira.ai/api/mcp/social` | Social publishing and scheduling only |
| `https://spira.ai/api/mcp/creative` | AI image/video generation and creative tools only |

- Transport: Streamable HTTP
- Auth: OAuth 2.1 with dynamic client registration (PKCE); sign in with your Spira account in the browser. No API key.

## Connect an agent

### Claude Code

```bash
claude mcp add --transport http -s user spira https://spira.ai/api/mcp
```

### Codex

```bash
codex mcp add spira --url https://spira.ai/api/mcp
codex mcp login spira
```

### Cursor, Windsurf and other MCP clients

Add a server named `spira` with the URL `https://spira.ai/api/mcp` to the client's MCP config, keeping any servers already there:

```json
{
  "mcpServers": {
    "spira": {
      "type": "http",
      "url": "https://spira.ai/api/mcp"
    }
  }
}
```

## One-click install

- Cursor: [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=Spira&config=eyJ0eXBlIjoiaHR0cCIsInVybCI6Imh0dHBzOi8vc3BpcmEuYWkvYXBpL21jcCJ9)
- Claude Code: `claude mcp add --transport http -s user spira https://spira.ai/api/mcp`

## Links

- Setup hub: https://spira.ai/mcp
- Agent setup file: https://spira.ai/SKILL.md
- Official MCP Registry: `ai.spira/spira` — https://registry.modelcontextprotocol.io/v0/servers?search=ai.spira%2Fspira
- CLI: `@spira-lab/cli` — https://www.npmjs.com/package/@spira-lab/cli
