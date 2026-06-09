# Anti-Gravity Logseq MCP Skill

本仓库提供了一个用于 **Anti-Gravity**（或支持 MCP 技能的 AI 编码助手）的 Logseq 自动化集成技能（Skill）。

通过此技能，AI 助手将能**全自动检查环境、获得用户确认后安装本地 Logseq MCP 伺服器，并修改配置文件**，实现 AI 与 Logseq 笔记的低 Token 高效安全连接！

## 📦 包含文件

* **`SKILL.md`**：Logseq MCP 集成与自动安装的技能指南文件。

## 🚀 如何使用此技能？

如果您想让您的 AI 编码助手加载并执行本技能：

1. **导入技能**：
   * 将 `SKILL.md` 文件复制并粘贴到您的 Anti-Gravity 技能目录下（通常在全局或项目配置的 `skills/` 或 `.gemini/antigravity/skills/` 文件夹内）。
2. **触发技能**：
   * 在聊天窗口对 AI 说：
     > “配置 Logseq MCP” 或 “连接 Logseq 笔记”
3. **根据 AI 提示确认**：
   * AI 会自动检查您的 Node.js 环境与 Logseq 的 API 端口运行状况。
   * AI 会请求您确认是否要在本地安装 `logseq-mcp` 服务。
   * AI 将会生成一个本地的安全 Token，并一步步引导您在 Logseq 本地完成最后的授权保存。

## 🔒 隐私与安全性

* **数据不出本地**：Logseq MCP 与本地 Logseq 的数据交互完全基于本地回环网络（`http://localhost:12315`），所有笔记数据和 API 鉴权 Token 均保存在本地电脑上，不会上传至任何云端。
* **无敏感信息泄漏**：本仓库中不包含任何个人日记、笔记内容以及 API Token，供所有人安全克隆和使用。
