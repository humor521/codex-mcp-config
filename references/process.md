# Codex Desktop MCP 配置完整流程

## 背景

Codex 桌面应用有两套 MCP 配置体系:

| 文件 | 作用 | 如何加载 |
|------|------|----------|
| config.toml -> [mcp_servers] | 用户/项目级 MCP 服务器 | Codex 应用启动时读取，显示在设置 > MCP 连接器 > Servers |
| .mcp.json | 插件贡献的 MCP 服务器 | 插件加载时读取，显示在设置 > MCP 连接器 > From plugins |

## 流程：配置 MATLAB MCP 服务器

### 1. 安装 MCP 服务器包

```
npm install -g matlab-mcp
```

### 2. 确认 MATLAB 可用

```
where matlab
```

如果 MATLAB 不在 PATH，设置环境变量 MATLAB_PATH。

### 3. 在 config.toml 中添加配置

编辑 CODEX_HOME/config.toml，添加:

```toml
[mcp_servers.matlab]
command = "node"
args = ["C:/Users/<USER>/AppData/Roaming/npm/node_modules/matlab-mcp/build/index.js"]
enabled = true
```

重要:
- 使用绝对路径
- Windows 路径用正斜杠 /
- TOML 数组用双引号

### 4. 验证 TOML 文件

确保文件没有 BOM:

```python
with open(r"config.toml", "rb") as f:
    assert f.read(3) != b"\xef\xbb\xbf", "File has BOM!"
```

### 5. 重启 Codex

Codex 仅在启动时读取 config.toml。修改后必须重启。

### 6. 验证

打开 Codex > 设置(Ctrl+,) > MCP > Servers 列表，应能看到 matlab。

## 常见错误排查

| 症状 | 原因 | 解决 |
|------|------|------|
| MCP 连接器中看不到服务器 | 配置写在了 .mcp.json 而非 config.toml | 移到 config.toml 的 [mcp_servers] |
| 服务器报错无法启动 | command 路径不存在或 node 不在 PATH | 使用绝对路径 |
| 配置文件被忽略 | 文件有 BOM | 用 Python/VS Code 重写，不用 PowerShell Set-Content |
| TOML 解析错误 | 数组用了单引号或缩进用了 Tab | 检查 TOML 语法 |

## MCP 服务器高级配置

```toml
[mcp_servers.my-server]
command = "python"
args = ["-m", "my_mcp_package"]
env = { API_KEY = "sk-xxx" }
cwd = "C:/projects/my-server"
startup_timeout_sec = 60.0
tool_timeout_sec = 300.0
default_tools_approval_mode = "prompt"
enabled_tools = ["tool_a", "tool_b"]
disabled_tools = ["dangerous_tool"]
```
