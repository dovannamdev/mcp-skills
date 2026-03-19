# MCP Skills & Config

MCP server configurations for Antigravity and Cursor IDE. Use this repo to sync configs across machines.

## Files

| File | Description | Target Path |
|---|---|---|
| `antigravity_mcp_config.json` | MCP config for Antigravity | `~/.gemini/antigravity/mcp_config.json` |
| `cursor_mcp_config.json` | MCP config for Cursor | `~/.cursor/mcp.json` |

## Setup on a New Machine

```bash
# Clone repo
git clone https://github.com/dovannamdev/mcp-skills.git

# Copy configs
cp mcp-skills/antigravity_mcp_config.json ~/.gemini/antigravity/mcp_config.json
cp mcp-skills/cursor_mcp_config.json ~/.cursor/mcp.json
```

> ⚠️ Update Node.js path if different: `/Users/namdo/.nvm/versions/node/v22.21.1/bin/npx`

> ⚠️ Replace placeholder API keys (`YOUR_*`) with your actual keys.

## MCP Servers (11)

| # | MCP | Tools | Status |
|---|---|---|---|
| 1 | antigravity-sub-agent | 2 | ✅ |
| 2 | context7 | 2 | ✅ |
| 3 | figma | 2 | ✅ (needs API key) |
| 4 | chrome-devtools | ~30 | ✅ |
| 5 | playwright | 22 | ✅ (headless) |
| 6 | mcp-server-docker | 19 | ✅ |
| 7 | aws | 1 | ✅ |
| 8 | db-mcp | 7 | ✅ |
| 9 | deepwiki | 2 | ✅ |
| 10 | magic-mcp | 3 | ✅ (needs API key) |
| 11 | stripe | 28 | 🔘 off by default (needs API key) |
