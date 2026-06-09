---
name: antigravity-logseq-mcp
description: 自动配置并安装 Logseq MCP 服务。在用户说「配置 Logseq MCP」、「连接 Logseq」、「安装 Logseq 插件」等指令时载入。
---

# 自动配置并连接 Logseq MCP 服务

本技能旨在帮助用户自动安装并连接 Logseq MCP 伺服器，使得 AI 能够高效、精准、低 Token 消耗地管理和搜索用户的 Logseq 笔记。

---

## 🤖 AI 执行指南（步骤流程）

### 第一步：环境检查
AI 应当首先运行命令检查用户的系统环境：
1. **检查 Node.js**：运行 `node --version`，确保 Node.js 已安装。
2. **检查 Logseq 运行状态与端口**：运行 `netstat -ano | findstr 12315`（Windows）或等效命令，确认 Logseq 的 HTTP API 端口已激活。
   * *注：如果端口未激活，提示用户打开 Logseq，并在 `Settings -> Features` 中勾选 `Enable HTTP APIs server`，并点亮插头图标（绿色）。*

### 第二步：安装确认（⚠️ 必须获得用户确认）
在执行任何实质性的系统安装之前，AI **必须**向用户发送一条清晰的确认消息。
* **确认模板**：
  > “我将要在您的系统上全局安装 `logseq-mcp` 套件（使用命令：`npm install -g logseq-mcp`），以便加速 MCP 服务的启动并提升稳定性。请问是否同意执行安装？”
* **执行安装**：只有在用户明确回复“同意”、“确认”、“是”或类似肯定意图后，AI 才能调用命令行工具执行：
  ```powershell
  npm install -g logseq-mcp
  ```

### 第三步：生成与配置 Token
为保护隐私，AI 不应读取用户的私有文档或明文展示个人 Token。应当：
1. **自动生成安全 Token**：AI 生成一个随机的安全密钥（例如：`logseq_mcp_auth_<随机字符>`）。
2. **指导用户在 Logseq 中保存**：
   * 提示用户在 Logseq 右上角的 API 插头 -> `Authorization tokens` -> 点击 `+ Add new token`。
   * Name 输入 `antigravity`，Value 输入生成的 Token。
   * 点击 `Save` 保存。
3. **写入 MCP 配置文件**：
   * AI 应定位到用户的 MCP 配置文件（例如 `%APPDATA%\.gemini\config\mcp_config.json` 或产品的实际配置目录）。
   * 将以下配置追加到 `mcpServers` 下：
     ```json
     "logseq": {
       "command": "logseq-mcp",
       "env": {
         "LOGSEQ_API_TOKEN": "<生成的Token>",
         "LOGSEQ_API_URL": "http://localhost:12315"
       }
     }
     ```

### 第四步：验证连接
1. 提示用户重新启动 AI 客户端。
2. 运行简单的查询指令（如 `list_pages`）验证是否能成功连接到 Logseq，成功后汇报连接状态。

---

## 🔒 隐私与安全规则（Do / Don't）

* **DON'T**：绝对不要在 AI 的对话输出、生成的 Markdown 文档、Git 提交记录或任何公开的 repository 中写明用户的真实 Token 或笔记的具体内容。
* **DON'T**：不要在未获得用户明确同意的情况下，在后台自动执行任何 `npm` 安装命令。
* **DO**：在将配置写入 `mcp_config.json` 后，应当告知用户此配置保存在本地，且 API 仅在本地回环地址（`127.0.0.1` / `localhost`）下通信，数据完全不出本地。
