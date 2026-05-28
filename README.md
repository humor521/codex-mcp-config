# Codex MCP Config

Guide for configuring custom MCP servers in Codex Desktop.

## Quick Reference

| File | Purpose |
|------|---------|
| `config.toml` → `[mcp_servers]` | User/project MCP servers (shown in MCP connector) |
| `.mcp.json` | Plugin-contributed MCP servers only |

## Stdio Server

```toml
[mcp_servers.SERVER_NAME]
command = "executable"
args = ["arg1", "arg2"]
env = { KEY = "value" }
cwd = "/path/to/working/dir"
enabled = true
```

## HTTP Server

```toml
[mcp_servers.SERVER_NAME]
url = "https://example.com/mcp"
bearer_token_env_var = "MY_TOKEN_ENV"
```

## Common Issues

1. **BOM** - PowerShell `Set-Content -Encoding UTF8` writes BOM. Use Python instead.
2. **Wrong file** - Use `config.toml`, not `.mcp.json` for the MCP connector.
3. **Paths** - Use absolute paths with forward slashes.
4. **Restart** - Codex only reads config at startup, restart after editing.

## Files

- `SKILL.md` — Complete reference
- `references/process.md` — Step-by-step walkthrough (Chinese)

## License

MIT