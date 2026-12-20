<div align="center">

# MCP Switch 使用手册

**一个 MCP 端点，聚合你所有本地 + 远程 MCP 服务器。**

🔗 **在线控制台演示 → [show.asashiki.com/console](https://show.asashiki.com/console/)**
（真实前端 + 样例数据，无需后端 —— 想先看界面长什么样，直接点开即可）

</div>

---

## 目录

1. [它能帮你做什么](#1-它能帮你做什么)
2. [5 分钟跑起来](#2-5-分钟跑起来)
3. [登录控制台](#3-登录控制台)
4. [概览页](#4-概览页)
5. [接入上游 MCP 服务器](#5-接入上游-mcp-服务器)
6. [技能页：决定暴露哪些工具](#6-技能页决定暴露哪些工具)
7. [Agents：身份与分权](#7-agents身份与分权)
8. [把 AI 接上来](#8-把-ai-接上来)
9. [审计](#9-审计)
10. [常见问题](#10-常见问题)

> 各页面的实际样子，可对照 [在线控制台演示](https://show.asashiki.com/console/) 边看边读。

---

## 1. 它能帮你做什么

Web/App 端的 AI（claude.ai、ChatGPT…）通常**只能连一个远程 MCP 连接器**，而很多好用的 MCP 是**本地 stdio 进程**（`npx`/`uvx`），只有桌面端/CLI 能跑。

MCP Switch 夹在中间：

```
   本地 stdio MCP  ─┐
   远程 HTTP MCP   ─┼──►  MCP Switch  ──►  一个 OAuth URL  ──►  claude.ai / ChatGPT / …
   再一个 MCP      ─┘     (你的服务器)
```

- **聚合**任意多个 MCP（远程 URL 或本地 stdio）到一个端点。
- **连一次**，AI 就能用上背后所有工具。
- **控制台管理**：加服务器、分组、按 agent 分权、看审计。
- **纯中转**：MCP Switch 自身不带工具，原样转发上游的工具、schema、结果，连 MCP Apps 的 UI 组件也透传。

---

## 2. 5 分钟跑起来

### Docker（推荐）

```bash
git clone https://github.com/asashiki/mcp-switch.git
cd mcp-switch
cp .env.example .env
# 编辑 .env：设 MCP_PUBLIC_URL 开启 OAuth + 控制台（留空 = 本地匿名模式）

docker compose -f infra/docker/compose.yaml --env-file .env up -d --build
```

验证：

```bash
curl http://127.0.0.1:4577/health
```

> 同机反代：`.env` 里设置 `MCP_PUBLIC_URL=https://mcp.example.com`，宿主端口继续绑定 `127.0.0.1`；反代把 `/mcp`、`/console`、`/api/console/*` 和 OAuth 端点转发到宿主机 `:4577`。

### 本地试玩（不用 OAuth）

```bash
pnpm install
cp .env.example .env      # MCP_PUBLIC_URL 留空
pnpm dev                  # gateway :4577 + 控制台 :5173
```

---

## 3. 登录控制台

先设管理员密码：

```bash
docker compose -f infra/docker/compose.yaml exec mcp-switch \
  node dist/cli/console-admin.js set admin "你的密码"
```

打开 `http://127.0.0.1:4577/console`（或你的 `MCP_PUBLIC_URL/console`），用 `admin` + 刚设的密码登录。

---

## 4. 概览页

登录后默认进概览，一眼看清：本期调用量、P95 延迟、错误/拦截、活跃 agent，外加工具排行、agent 占比、最近异常、系统健康（`mcp-switch :4577` + 各上游连接器状态）。每 30 秒自动刷新。

---

## 5. 接入上游 MCP 服务器

进 **接入** 页。两种上游，可在表单顶部切换 **远程 / 本地**，也可以直接往导入框粘 JSON 自动识别。

### 方式 A：远程（HTTP）

填服务器 URL；需要鉴权就加 header（如 API key）或走 OAuth。

```json
{ "mcpServers": { "context7": {
  "serverUrl": "https://mcp.context7.com/mcp",
  "headers": { "CONTEXT7_API_KEY": "..." }
}}}
```

如果是无需鉴权 header 的公开 Streamable HTTP 服务器（例如只读医学参考与临床计算器 [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com)，请勿发送可识别个人身份的健康数据）：

```json
{ "mcpServers": { "health-vietnam": {
  "serverUrl": "https://healthvietnam.com/mcp"
}}}
```

### 方式 B：本地（stdio，本机接管）

MCP Switch 会在你的服务器上拉起这个进程，再远程暴露它。

```json
{ "mcpServers": { "steam": {
  "command": "npx",
  "args": ["-y", "steam-mcp-server"],
  "env": { "STEAM_API_KEY": "..." }
}}}
```

> 镜像内置 Node/`npx`；要跑 `uvx`/Python 的 stdio 上游，需在 Dockerfile 里加对应运行时。

### 方式 C：直接粘 JSON

把上面任一段 JSON 粘进导入框，会自动识别 transport（remote/stdio）并填好表单。

添加后会**自动发现**上游的工具并 seed 进技能注册表（**默认全部禁用**，需要你在技能页开）。卡片上能看到 status / 工具数 / lastError，以及「查看 JSON 配置」回显（仅键名，密钥值不外泄）。

---

## 6. 技能页：决定暴露哪些工具

进 **技能** 页。工具按「所属上游服务器」分组，组可折叠，组头有总开关。每个工具显示标题/描述 + 启用开关，并带 本地/远程 标签。

- **启用开关**：打开后这个工具才会出现在 AI 的工具列表里。
- **允许写入**：远程**写工具**默认 OFF，需要额外打开这个开关才会暴露（`allowWrite` 会透传给上游）。只读工具没有这个开关。
- 改完开关后，**已连接的 AI 客户端需重连**才会刷新工具列表（协议限制推不了变更，控制台会提示）。

---

## 7. Agents：身份与分权

进 **Agents** 页。每个 agent 是一个独立的 OAuth 身份。

- **新建**：弹出一次性密钥，记得复制保存（只显示这一次）。
- **启停 / 轮换密钥**：禁用会吊销该 agent 的所有 token。
- **工具可见性**（白名单）：给某个 agent 只露指定的几个工具——空 = 继承全部启用的工具；非空 = 只给白名单里的。不用为此拆出多个 URL。

---

## 8. 把 AI 接上来

以 claude.ai 为例：Settings → Connectors → **Add custom connector**，地址填：

```
https://<你的 MCP_PUBLIC_URL>/mcp
```

走 OAuth 登录，在同意页选一个 agent 身份。完成后，这个 AI 就看到**一个**连接器，背后是你聚合并启用的所有工具。ChatGPT 等其他客户端同理，都只需这一个远程 URL。

---

## 9. 审计

进 **审计** 页，按时间倒序看每一次请求：时间 / 动作 / agent / 成功与否 / 详情。排查「某个工具调用为什么失败」「谁在用」时看这里。

---

## 10. 常见问题

**Q：加了工具，AI 端看不到？**
先确认技能页里该工具**已启用**；然后**让 AI 客户端重连**（断开再连接器）——工具列表只在连接时拉取一次。

**Q：写操作被拒？**
远程写工具默认不暴露。去技能页打开该工具的「允许写入」开关。

**Q：本地 stdio 上游加了不工作？**
确认镜像里有对应运行时（Node/`npx` 内置；`uvx`/Python 要自己加进 Dockerfile）。看上游卡片的 `lastError` 和审计页。

**Q：必须用 OAuth 吗？**
不。`.env` 里 `MCP_PUBLIC_URL` 留空时，`/mcp` 是匿名开放的，适合本地试玩。设了它才开 OAuth + 控制台，用于生产。

**Q：上游需要它自己的 OAuth（比如某些 SaaS MCP）怎么办？**
在接入页对该服务器发起授权，token 会安全落库由 MCP Switch 持有，不暴露给下游 AI。

---

<div align="center">

需要更细的部署/架构说明，见仓库 [`README.md`](../README.md)。

</div>
