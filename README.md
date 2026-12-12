<p align="center">
  <img src="icon.png" alt="PAT All in One Logo" width="84" />
</p>

<h1 align="center">PAT All in One</h1>

<p align="center">
  <b>Ghost Proxifier 官方开发工具凭据安全保险箱插件</b><br/>
  将 Git HTTPS PAT、OpenSSH 密码与主流 CLI 访问令牌统一收口到 Ghost 系统级加密保险箱，明文不落盘、按进程精确直注，并内置本机 MCP 供 AI Agent 安全协作。
</p>

<p align="center">
  <a href="https://github.com/liliBestCoder/ghost-pat-all-in-one/releases">Releases 下载</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/liliBestCoder/ghost-proxifier-pro">Ghost Proxifier Pro</a>
  &nbsp;·&nbsp;
  <a href="https://store.ghostproxifier.com/v1/">官方插件商店</a>
  &nbsp;·&nbsp;
  <a href="#快速上手">快速上手</a>
  &nbsp;·&nbsp;
  <a href="#ai-agent-本地-mcp-接入">AI Agent MCP</a>
  &nbsp;·&nbsp;
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <img src="cover.png" alt="PAT All in One Banner" width="820" />
</p>

> [!NOTE]
> 本仓库为 **PAT All in One** 的公开分发仓库，提供官方签名 Release 插件包（`.gpkg`、`ghost-plugin.json`、`ghost-plugin.json.sig`）与完整使用文档。推荐直接在 **Ghost Proxifier 1.3.0+** 客户端的 **「插件中心 → 插件商店」** 中一键安装与在线更新。

---

## 为什么需要 PAT All in One？

在日常研发与 AI 辅助编程中，开发者的个人访问令牌（PAT）、包发布 Token、服务器密码经常面临以下痛点：

- **明文凭据四处散落**：令牌直接写在 `.gitconfig`、`.npmrc`、`.env` 或系统全局环境变量里，容易误提交、被其他软件读取或泄露。
- **多账号切换极易串号**：个人 GitHub、公司自建 GitLab、Gitee、多个测试环境同时存在，频繁改配置既繁琐又容易推送到错误账号。
- **AI Agent 协作时的凭据安全困境**：想让 Antigravity、Codex、Cursor、Claude Code 等 AI Agent 自动执行 `git push` 或 `ssh` 运维命令，但又不想把明文密码/令牌放进提示词、配置文件或全进程继承的环境变量里。

**PAT All in One 的解法**：把 **「凭据托管」** 与 **「工具认证」** 彻底解耦——
- 凭据统一交给 **Ghost 加密保险箱（Watchdog KeyVault）** 托管，前端与磁盘绝不保存明文；
- 继续使用你原有的终端、VS Code、Cursor、Antigravity、Git 与 OpenSSH，**不新建专用启动器、不更换客户端**；
- Ghost 仅在目标接收器程序（如 `pat-aio-credential.exe`、`pat-aio-askpass.exe`、`gh.exe`、`node.exe`、`python.exe`）启动且 **二进制 SHA-256 校验通过** 时，将秘密精准直注给该进程，并在派生无关子进程时自动剥离。

---

## 核心特性

- **🔐 Ghost 加密保险箱零明文托管**：提交凭据后立即加密写入 Ghost 保险箱并清空输入框，插件前端与本地绑定记录仅保留元数据（`secretId`、别名、服务域名等），绝不提供明文回读。
- **🎯 精确接收器绑定与 SHA-256 校验**：每个应用最多可保存 **16 条凭据**（支持独立启用、停用、编辑、解绑与多账号按域名隔离）；支持自动检测本机 `git.exe`、`gh.exe`、`node.exe`、`python.exe` 等真实接收器路径，配置自动持久化，变更后支持一键 **「重启应用」** 生效。
- **🛡️ Git 标准协议与输出门禁**：通过标准 Git `credential.helper` 按完整 HTTPS 域名与用户名精准应答，保留原有 helper 作为回退；内置调用链输出门禁，仅放行正常 `clone` / `fetch` / `pull` / `push` / `ls-remote` 网络操作，拦截直接调用 helper、`git credential fill` 及 alias 导出凭据。
- **AI Agent 会话连接**。在聊天面板中按 SSH 和 Redis 分组选择目标，确认后由 Agent 调用绑定应用内的原生客户端，面板显示 Agent 回报的实际状态。
- **Windows x64 原生插件**。插件主程序由 C++17 实现。使用随包提供的 MCP 客户端适配器需要 Python 3.11 或更高版本。

---

## 工作架构

```text
插件页面输入凭据
    │
    ▼
Ghost 系统加密保险箱 (Watchdog KeyVault) ──▶ 返回 secretId（仅暴露元数据，不回读明文）
    │
    ▼
Ghost 原生目标选择窗口 ──▶ 借用已有终端 / IDE 目标（获取 leaseId）
    │
    ▼
绑定 secretEnv（secretId + 精确接收器 .exe + 宿主计算的二进制 SHA-256）
    │
    ▼
重启原有应用，照常在原终端 / IDE / AI Agent 中执行 git / ssh / cli 命令
    │
    ▼
Ghost 校验接收器路径与哈希 ──▶ 仅向真实提供器进程直注秘密（子进程自动剥离）
    │
    ▼
标准 Git credential.helper / OpenSSH SSH_ASKPASS / CLI 环境变量完成认证
```

---

## 支持的开发工具与凭据场景

| 服务 / 工具 | 接入方式 | 注入变量 / 匹配范围 | 说明 |
| :--- | :--- | :--- | :--- |
| **GitHub** · Git HTTPS | 标准 `credential.helper` | 按完整域名、显式端口与用户名匹配 | 默认用户名 `x-access-token`，支持多账号并存 |
| **GitLab** · Git HTTPS | 标准 `credential.helper` | 按完整域名、显式端口与用户名匹配 | 默认用户名 `oauth2`，兼容自建 GitLab 域名 |
| **Gitee** · Git HTTPS | 标准 `credential.helper` | 按完整域名、显式端口与用户名匹配 | 支持自定义用户名 |
| **Azure Repos** · Git HTTPS | 标准 `credential.helper` | 按完整域名、显式端口与用户名匹配 | 默认用户名 `pat` |
| **OpenSSH** · 用户名密码 | 标准 `SSH_ASKPASS` | 按主机名与用户名精确应答密码提示 | 支持自建服务器与自定义端口（MCP 拼命令）；密码上限 1022 UTF-8 字节 |
| **Redis CLI** | 环境变量精确直注 | `REDISCLI_AUTH` | 绑定 Windows 版 `redis-cli.exe`，支持 ACL 用户、库号、TLS 和自定义 CA |
| **GitHub CLI (`gh`)** | 环境变量精确直注 | `GH_TOKEN` | 绑定真实 `gh.exe` |
| **GitLab CLI (`glab`)** | 环境变量精确直注 | `GITLAB_TOKEN` | 绑定真实 `glab.exe`；自建实例可配 `--hostname` |
| **npm Registry** | 环境变量精确直注 | `NPM_TOKEN` | 绑定实际执行 npm 的 `node.exe`，需在 `.npmrc` 加入限定引用（见下） |
| **PyPI / Twine** | 环境变量精确直注 | `TWINE_PASSWORD`（固定用户名 `__token__`） | 绑定实际 `python.exe` / `twine.exe`，用于包发布 |
| **Hugging Face Hub** | 环境变量精确直注 | `HF_TOKEN` | 绑定实际 `python.exe` / `hf.exe` |
| **Azure DevOps CLI** | 环境变量精确直注 | `AZURE_DEVOPS_EXT_PAT` | 绑定实际 `python.exe`，适用于 Azure CLI DevOps 扩展 |

> [!TIP]
> **npm 使用提示**：仅注入 `NPM_TOKEN` 不会自动启用认证，需在项目的 `.npmrc` 中添加按 registry 限定的变量引用（勿写明文令牌）：
> ```ini
> //registry.npmjs.org/:_authToken=${NPM_TOKEN}
> ```

---

## 快速上手

### 环境要求

- **操作系统**：Windows 10 / Windows 11（64 位）
- **宿主版本**：[Ghost Proxifier Pro](https://github.com/liliBestCoder/ghost-proxifier-pro) **v1.3.0 及以上**（需已启用 Ghost 安全服务 / Broker 凭据服务）

### 安装方式

1. 打开 **Ghost Proxifier Pro 1.3.0+**，在左侧进入 **「插件中心 → 插件商店」**。
2. 找到 **PAT All in One**，点击 **一键安装**（支持免费试用；如需正式授权，可直接在插件商店点击购买，或在下方选择授权周期）：

| 授权周期 | 价格 | 官方购买入口 |
| :--- | :---: | :--- |
| 月度授权（30 天） | ¥9.9 | [面包多购买](https://mbd.pub/o/bread/YZaXk5ZpZw==) |
| 季度授权（90 天） | ¥22.9 | [面包多购买](https://mbd.pub/o/bread/YZaXk5Zpaw==) |
| 年度授权（365 天） | ¥99.9 | [面包多购买](https://mbd.pub/o/bread/YZaXk5ZpbA==) |

3. 启用插件时，按提示批准所需权限；若你要绑定的目标应用使用了代理节点，在插件中心的 **「允许上游节点」** 中**仅勾选该目标实际使用的节点**即可（绑定不会改变目标原有路由）。

### 三步完成配置

1. **第一步 · 保存凭据**  
   在插件左侧选择服务类型（如 GitHub / OpenSSH / GitHub CLI 等），填写凭据名称与 PAT / Token / 密码并保存到 Ghost 加密保险箱。提交后输入框立即清空，不提供明文回读。
2. **第二步 · 绑定现有应用**  
   点击 **「在 Ghost 中选择现有应用」**，在 Ghost 原生目标选择窗口中选中你常用的终端、IDE 或 AI 工具（可为其添加备注方便辨认），随后选择服务适配器与已存凭据并添加绑定。
   - Git / OpenSSH 会自动绑定随包提供的专用原生提供器；
   - CLI 环境变量工具会自动扫描并列出本机真实 `.exe` 候选，也可手动指定路径；
   - 同一主机存在多个启用中的 Git 账号时，请在仓库 URL 中指明用户名（如 `https://alice@github.com/org/repo.git`），提供器不会盲猜账号。
3. **第三步 · 完成首次设置并重启应用**  
   - **Git HTTPS / OpenSSH 首次使用**：在页面「连接 Git / SSH 与 Ghost（首次设置）」区域点击 **「生成首次设置命令」**，点击 **「复制 PowerShell 命令」** 并粘贴到外部 PowerShell 窗口运行一次即可完成登记（受 Ghost Low-IL 沙箱保护，插件不会静默修改用户全局配置）。登记前会自动备份原配置。
   - **重启目标生效**：点击应用卡片上的 **「重启应用」**（或在 Ghost 主界面重启该程序），之后在原工具中照常执行命令即可无感认证。

---

## AI Agent 本地 MCP 接入

PAT All in One 在宿主模式下内置本机回环 **Streamable HTTP MCP** 服务（默认监听 `http://127.0.0.1:23561/mcp`，端口冲突时顺延 `23562–23570`），采用 256 位随机 Bearer 令牌持久化鉴权，拒绝任何携带浏览器 `Origin` 头的跨站请求。

### 在聊天里选择 SSH 或 Redis

1. 把 AI 客户端绑定到 Ghost，启用 OpenSSH 密码或 Redis CLI 凭据。Redis 需要支持 `REDISCLI_AUTH` 的 Windows 版 `redis-cli.exe`。请核对实例地址和启用的凭据，凭据绑定本身无法限制客户端访问的服务器。
2. 准备 Python 3.11+。在第三步勾选「在 AI 聊天里选择连接」，选择客户端并生成设置命令。在绑定的应用环境中执行一次并重启客户端。升级已有 MCP 适配器时，重新生成并执行新版设置命令即可。Redis 无需手动执行连接命令。
3. 在聊天中让 Agent 连接 Redis 或检查 SSH 服务器。支持 MCP Apps 的客户端可内嵌面板，其他客户端可按面板编号在 PAT 顶部的「会话连接」中选择。核对目标后勾选并确认。
4. Agent 通过当前应用的终端调用原生客户端，使用 `report_connection_status` 回报状态。勾选表示会话选择，「已连接」表示客户端连接成功。单次 Redis 检查结束后客户端退出，面板会显示「已断开」。

随包安装器支持 Codex、Claude Code、Claude Desktop、Gemini CLI、Antigravity 和 Cursor。内嵌显示取决于客户端支持。使用 Codex 适配器时，确认选择不会向聊天插入用户消息。

### 直接使用 HTTP MCP

### 按应用自动隔离

插件会自动为每个已绑定凭据的应用注入非敏感环境变量 `PAT_AIO_APP_ID`：
- **请求头直传过滤**：支持环境变量展开的客户端（如 Codex 的 `env_http_headers = { "X-Pat-Aio-App-Id" = "PAT_AIO_APP_ID" }`）可直接按应用锁定视图；
- **工具参数过滤**：AI Agent 也可将自身 `PAT_AIO_APP_ID` 传入工具的 `appId` 参数，由服务端精准过滤；
- 每个应用的默认 SSH 目标独立存储，多开终端/多个 Agent 同时工作互不干扰。

### MCP 工具

连接面板使用 `open_connection_panel`、`get_session_connections` 和 `report_connection_status`。进入面板模式后，当前 MCP 会话不再提供下列旧版管理工具。

| 工具名 | 作用 |
| :--- | :--- |
| `list_credentials` | 查看已绑定应用的 Git HTTPS / OpenSSH / CLI 凭据元数据与保险箱摘要 |
| `list_ssh_targets` | 查看已绑定的 OpenSSH 服务器列表（含主机、自定义端口、用户名与原生 `sshCommand`） |
| `get_current_ssh_target` | 获取当前应用的默认 SSH 目标 |
| `set_current_ssh_target` | 按应用秒切默认 SSH 服务器（无需重启 AI Agent、无需改写 `~/.ssh/config`） |
| `clear_current_ssh_target` | 清除当前应用的默认 SSH 选择 |

AI Agent 切好目标后直接调用原生 `ssh` 命令即可，真实密码仍仅由 Ghost 注入给 `pat-aio-askpass.exe`，**AI 永远接触不到任何密码明文**。

---

## 插件权限与安全边界说明

### 申请的 4 项 Ghost 权限

| 权限 | 用途说明 |
| :--- | :--- |
| `ghost.target.v1` | 通过租约对已借用目标执行更新与重启（不新建目标） |
| `ghost.target.borrow.v1` | 唤起 Ghost 原生选择窗口借用已有应用，插件仅收到 `leaseId`，不窥探原目标路径 |
| `ghost.secret_env.v1` | 向 Ghost 加密保险箱写入/管理本插件归属的凭据，并按进程 SHA-256 绑定至借用目标 |
| `ghost.egress.v1` | 当所选目标本身使用上游代理节点时，配合宿主完成目标节点授权门禁校验（不修改原路由） |

### 随包提供的 4 个原生组件

| 文件 | 职责 |
| :--- | :--- |
| `pat-all-in-one.exe` | 插件主进程、嵌入式管理 UI、Ghost 保险箱/租约协作与本机 MCP 服务 |
| `pat-aio-credential.exe` | 标准 Git HTTPS `credential.helper` 提供器（含调用链输出门禁） |
| `pat-aio-askpass.exe` | 原生 OpenSSH 标准 `SSH_ASKPASS` 密码提示提供器 |
| `pat-aio-integrate.exe` | 供用户在外部 PowerShell 显式执行的 Git/SSH 登记与备份恢复工具 |

### 使用边界与安全提示

- **不支持 SSH 私钥登录**：OpenSSH 密码模式仅适用于允许密码登录的服务器（不适用于 GitHub / GitLab.com 的 SSH 公钥认证）；askpass 不自动应答主机指纹确认（host key verification）或多因素交互。
- **凭据上限**：SSH 密码上限 `1022` UTF-8 字节且不含换行；其他 PAT / Token 上限 `4096` UTF-8 字节。
- **恢复首次登记配置**：归还应用借用与撤销 Git / SSH 登记是两个独立操作。所有首次登记前都会在 `%LOCALAPPDATA%\GhostCredentialIntegration\backups` 生成备份文件，随时可执行恢复：
  ```powershell
  # 将路径替换为实际的插件安装目录与对应备份文件
  & '<插件安装目录>\pat-aio-integrate.exe' restore --state "$env:LOCALAPPDATA\GhostCredentialIntegration\backups\git-github.com.json"
  & '<插件安装目录>\pat-aio-integrate.exe' restore --state "$env:LOCALAPPDATA\GhostCredentialIntegration\backups\ssh-askpass.json"
  ```
- **信任校验**：本仓库根目录附带开发者签名公钥 `dev-public.b64`，每个 Release 均包含 `ghost-plugin.json`、`ghost-plugin.json.sig` 与 `com.ghostproxifier.pat-all-in-one-<version>.gpkg`，由 Ghost Proxifier 客户端基于官方签名注册表自动验签后安装。

---

## FAQ

**插件如何升级？升级会丢失已保存的 PAT 或凭据吗？**  
请在 Ghost 插件中心直接升级，保留已有凭据和绑定。v1.1.0 沿用首版 Git 和 SSH 提供器。首次迁移旧版登记路径时，按提示重新执行对应设置命令，再重启绑定应用。使用聊天面板时请一并更新客户端的 MCP 适配器。

**为什么提示「需要批准出网权限 / 宿主拒绝此应用的绑定」？**  
当你绑定的已有目标本身配置了代理节点时，Ghost 宿主在更新该目标的 `secretEnv` 前会检查插件是否获准操作该节点。只需在 Ghost 插件中心批准 `ghost.egress.v1` 权限，并在 **「允许上游节点」** 中勾选该应用实际使用的上游节点，重新启用插件后再试即可。

**为什么在插件页面里看不到「立即执行」首次设置按钮？**  
Ghost 外部插件默认运行在 Low-IL 受限沙箱下，无法直接改写用户全局 `.gitconfig` 或 `HKCU\Environment`，这是刻意的安全隔离设计。只需点击 **「复制 PowerShell 命令」**，粘贴到普通 PowerShell 窗口运行一次即可完成登记。

**如何反馈问题或获取支持？**  
欢迎通过本仓库 [Issues](https://github.com/liliBestCoder/ghost-pat-all-in-one/issues) 或 Ghost Proxifier 官方交流群（QQ 群 `945138408` / [Telegram 频道](https://t.me/ghostproxifier)）反馈。

---

## 第三方许可声明

本插件包含的第三方依赖许可声明详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
