---
name: mcp-config-codex-desktop
description: >
  Configure custom MCP servers for the Codex desktop app. Use when the user wants to
  add, edit, or troubleshoot MCP server configuration in Codex desktop - including
  when servers don't appear in the MCP connector UI, when migrating from Claude or
  other MCP clients, or when the user asks about .mcp.json vs config.toml for MCP.
---

# Codex Desktop MCP Configuration

## Critical: config.toml vs .mcp.json

**Codex desktop MCP connector reads servers from `config.toml`, NOT `.mcp.json`.**

| File | Purpose |
|------|---------|
| `config.toml` → `[mcp_servers]` | **User/project MCP servers** (shown in MCP connector) |
| `.mcp.json` | **Plugin-contributed MCP servers only** |

## Configuration Location

- Global: `$CODEX_HOME\config.toml` (typically `~/.codex/config.toml`)
- Project: `$PROJECT_ROOT/.codex/config.toml`

Use global unless the server is project-specific.

## Stdio Server Format

```toml
[mcp_servers.SERVER_NAME]
command = "executable"
args = ["arg1", "arg2"]
env = { KEY = "value" }       # optional
cwd = "/path/to/working/dir"  # optional

# Optional server settings
enabled = true
startup_timeout_sec = 30.0
tool_timeout_sec = 120.0

# Optional tool control
default_tools_approval_mode = "auto"
enabled_tools = ["tool_name"]
disabled_tools = ["tool_name"]
```

## Streamable HTTP Server Format

```toml
[mcp_servers.SERVER_NAME]
url = "https://example.com/mcp"
bearer_token_env_var = "MY_TOKEN_ENV"  # optional
http_headers = { X-Custom = "value" }   # optional
```

## Common Pitfalls

### 1. BOM (Byte Order Mark)
PowerShell `Set-Content -Encoding UTF8` writes BOM. Use Python `json.dump` or a TOML-aware writer.
Symptom: server silently absent. Check: first byte must not be `\xef\xbb\xbf`.

### 2. Wrong file
`.mcp.json` only works for plugins. For the MCP connector, always use `config.toml`.

### 3. TOML syntax errors
- Array values: `args = ["a", "b"]` — use double quotes for array strings
- Section headers: `[mcp_servers.my-server]` — use `mcp_servers` (snake_case)
- Indent with spaces, not tabs

### 4. Paths not found
Use absolute paths for `command` and `args`. Forward slashes work on Windows.

## Verification

After editing `config.toml`:
1. Restart Codex (required to pick up changes)
2. Open Settings → MCP → Servers list
3. Server should appear with enable/disable toggle

## References

See `references/process.md` for a step-by-step walkthrough of configuring a MATLAB MCP server.
