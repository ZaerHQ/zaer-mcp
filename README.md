# Zaer MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zaerhq-zaer-mcp-a2e4b233/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zaerhq-zaer-mcp-a2e4b233)

Find where visitors get stuck on your website. Zaer sends simulated visitors to your site with a goal, such as "find the pricing and sign up", and reports what got in their way, why, and what to change.

This is the official, hosted MCP server for [Zaer](https://zaer.ai). There is nothing to install or run: connect your AI app to the address below and sign in with your Zaer account.

```
https://mcp.zaer.ai/mcp
```

- Transport: Streamable HTTP
- Sign-in: OAuth (your Zaer account)
- Registry name: `ai.zaer/zaer`

## What you can do

- Set up a run on your website, see its price, and start it only when you agree.
- Read a run's score with its range, what worked, and the issues, worst first.
- Open one issue to see which visitor hit it, at which step, and a suggested fix.
- Compare two runs to see what got better and what is still open.
- Check a design or a screen picture before anything is built.
- With Zaer Live, see what real visitors do on your own site.

Try it free: ask for the example report. Setting up a run is free. Starting one uses your Zaer balance, and you always see the price first. Visitors in a run are simulated, and the report says so.

## Connect

**Claude:** Settings, Connectors, Add custom connector, paste `https://mcp.zaer.ai/mcp`.

**Gemini CLI:**

```
gemini extensions install https://github.com/zaerhq/zaer-mcp
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{ "mcpServers": { "zaer": { "url": "https://mcp.zaer.ai/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`):

```json
{ "servers": { "zaer": { "type": "http", "url": "https://mcp.zaer.ai/mcp" } } }
```

**Grok:** grok.com/connectors, New Connector, Custom, paste `https://mcp.zaer.ai/mcp`.

**Perplexity:** Connectors, Custom connector, Add MCP connector, paste `https://mcp.zaer.ai/mcp`.

## Example prompts

- Show me Zaer's example report and the first thing to fix.
- Set up a run on my website with the goal "find the pricing and sign up", and tell me the price before you start.
- Compare my last two runs. What got better, and what is still open?

## Links

- Website: https://zaer.ai
- Developer docs: https://zaer.ai/developers
- Privacy: https://zaer.ai/privacy
- Support: support@zaer.ai
