# DunSocial

Schedule and publish social posts with OAuth, drafts, media, workspaces, and brand memory.

This repo is a thin Agent Plugin for DunSocial's hosted MCP. It is not the product source, not the knowledge base, and not the CLI skill repo.

## Hosted MCP

| | |
| --- | --- |
| URL | `https://mcp.dunsocial.com/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth in the client |
| Registry name | `com.dunsocial/dunsocial` |

Hosted only. No API key, no token paste, and no `Authorization` header in MCP config. Confirm with the user before publishing a post.

## AI models used by some tools

Three tools pass your request to another AI model, which writes the result. The model is Claude, run by Anthropic. DunSocial calls it through Cloudflare AI Gateway.

| Tool | What is sent to Anthropic |
| --- | --- |
| `repurpose_content` | The post you want adapted and your workspace's brand voice |
| `get_daily_ideas` | Your brand voice, saved memories, recent posts and connected networks |
| `generate_alt_text` | The image you choose |

When you save, update or search memories, Cloudflare Workers AI turns the text into numbers so it can be searched. That model does not write anything.

## Install

### Claude Code

```bash
/plugin marketplace add thisuxhq/dunsocial-plugin
/plugin install dunsocial@dunsocial
```

Or load this repo for one session:

```bash
claude --plugin-dir /path/to/dunsocial-plugin
```

After install, open `/mcp`, connect DunSocial, and finish the browser OAuth prompt. Sign in, choose one or more workspaces, and grant the scopes you want. Wait until that approval finishes. The agent should not type passwords or paste tokens.

Submit this public repo through the [Claude Code Plugin Directory](https://claude.com/docs) form when you want it listed for Claude Code & Cowork.

### Cursor

Cursor and other Agent Plugin clients can install this repository. Cursor reads `.cursor-plugin/plugin.json`. Portable clients read root `plugin.json` and `mcp.json`.

After install, approve the OAuth prompt in your browser. Sign in, choose one or more workspaces, and grant the scopes you want.

Submit this public repo at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish) when you want it listed on the Cursor Marketplace.

## Add the MCP URL yourself

In any OAuth-capable MCP client, add a Streamable HTTP server named DunSocial:

```text
https://mcp.dunsocial.com/mcp
```

The client opens DunSocial for OAuth. Approve access there, then return to the client.

### Claude Code (manual)

```bash
claude mcp add --transport http dunsocial https://mcp.dunsocial.com/mcp
```

Then run `/mcp` and complete OAuth.

## Layout

| Path | Client |
| --- | --- |
| `.claude-plugin/plugin.json` | Claude Code plugin manifest |
| `.claude-plugin/marketplace.json` | Claude Code marketplace catalog |
| `.mcp.json` | Claude Code hosted MCP |
| `.cursor-plugin/plugin.json` | Cursor plugin manifest |
| `plugin.json` + `mcp.json` | Portable Agent Plugin clients |

## Links

- Product and MCP setup: [dunsocial.com/mcp](https://www.dunsocial.com/mcp)
- Knowledge base (do not copy it here): [thisuxhq/dunsocial](https://github.com/thisuxhq/dunsocial)
- CLI skills (separate project): [thisuxhq/dunsocial-skills](https://github.com/thisuxhq/dunsocial-skills)

## License

MIT. Copyright THISUX Private Limited 2026.

Security reports: [support@dunsocial.com](mailto:support@dunsocial.com)
