<p align="center">
  <img src="icon.png" alt="PAT All in One Logo" width="84" />
</p>

<h1 align="center">PAT All in One</h1>

<p align="center">
  <b>让 AI Agent 照常执行 git push、ssh 和 npm 命令，无需把密码或令牌贴进聊天。</b><br/>
  Ghost Proxifier Pro 官方 Windows 凭据插件 · 加密保存 · 按进程授权 · 沿用原来的终端和 IDE
</p>

<p align="center">
  <a href="#快速上手">快速上手</a>
  &nbsp;·&nbsp;
  <a href="#支持的开发工具与凭据场景">支持的工具</a>
  &nbsp;·&nbsp;
  <a href="#ai-agent-本地-mcp-接入">AI Agent MCP</a>
  &nbsp;·&nbsp;
  <a href="#凭据如何到达目标进程">凭据如何到达目标进程</a>
  &nbsp;·&nbsp;
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <img src="cover.png" alt="PAT All in One Banner" width="820" />
</p>

**Windows 10 / 11 x64** · [Ghost Proxifier Pro 1.3.0+](https://github.com/liliBestCoder/ghost-proxifier-pro) · [官方插件商店](https://store.ghostproxifier.com/v1/) · [签名包下载](https://github.com/liliBestCoder/ghost-pat-all-in-one/releases)

## 为什么需要 PAT All in One？

让 Codex 推送代码时，Git 需要访问令牌。把令牌贴给 Agent，它可能留在聊天记录里。把它写进 `.env` 或 `.npmrc`，又可能误提交到仓库。即使只在终端设置环境变量，后续启动的其他程序也可能继承它。

在 PAT All in One 里，你可以把令牌存进保险箱，只授权指定应用中的工具使用。比如让 Codex 里的 Git 使用公司账号，让 VS Code 里的 Git 使用个人账号。**你仍然执行同一条 `git push` 命令，无需更换终端或使用专用启动器。**

| 你想做的事 | 配置好以后怎么用 |
| :--- | :--- |
| 在同一台电脑上使用个人和公司 Git 账号 | 同一域名绑定了多个账号时，在仓库的 HTTPS 地址中写明用户名，例如 `https://alice@github.com/org/repo.git`。在原终端照常运行 `git push`，无需把令牌写进 URL。 |
| 让 Agent 检查测试机或 Redis 实例 | 在聊天里说「打开连接面板」，核对主机、端口和账号后确认。Agent 在绑定的应用里运行原生 `ssh` 或 `redis-cli`。 |
| 在 IDE 里使用 GitHub CLI 或 npm | 给该应用绑定实际运行的 `gh.exe` 或 `node.exe`。照常运行 `gh pr list` 或 `npm publish`，npm 的配置文件只写变量引用。 |

> [!TIP]
> 只需要 Git、SSH 或 CLI 认证时，无需配置 MCP。想在聊天里选择 SSH 和 Redis 目标，再接入[本地 MCP](#ai-agent-本地-mcp-接入)。

## 快速上手

在 Ghost Proxifier Pro 中启用 Ghost 安全服务，打开 **插件中心 → 插件商店**，找到 **PAT All in One**，点击 **一键安装**。支持免费试用。

启用插件时按提示批准权限。目标应用使用代理节点时，在「允许上游节点」中只勾选它正在使用的节点，原有路由保持不变。

### 示例：让 Codex 通过 HTTPS 推送到 GitHub

1. **保存凭据。** 在插件里选择 GitHub，填写凭据名称和有目标仓库写入权限的个人访问令牌（PAT），保存到 Ghost 保险箱。请勿将令牌粘贴到聊天框。
2. **绑定应用。** 点击「在 Ghost 中选择现有应用」，选择实际运行 Git 的应用。使用 Codex 桌面端时选对应的应用目标，在终端里运行 Codex CLI 时选对应的终端目标。添加 Git HTTPS 凭据，核对域名和用户名。每个应用最多可绑定 16 条凭据，可分别启用、停用或解绑。
3. **登记 Git 并重启。** 在「第三步 / 首次设置」中点击「生成 Git 设置脚本」，核对路径和域名，点击「复制设置命令」，在外部 PowerShell 中执行一次。登记前会备份原配置。回到应用卡片点击「重启应用」。

在已绑定的应用中打开终端，进入已有提交的私有仓库。确认 `origin` 指向该账号可访问的 HTTPS 地址后，运行以下命令检查读取权限。

```sh
git ls-remote origin HEAD
```

看到提交哈希和 `HEAD`，表示当前能读取远程仓库。这条命令只读，不验证推送权限。Git 可能调用原有的凭据助手，因此仅凭返回结果无法判断凭据来源。

### 使用 OpenSSH 或其他 CLI

- OpenSSH 密码登录需要点击「生成 SSH 设置脚本」，按提示完成首次登记。Git 和 SSH 都使用插件随附的专用程序。
- 对于 `gh`、`redis-cli` 等工具，请在候选列表中选择实际运行的 `.exe`，必要时手动指定路径。

### 购买与激活

可在插件商店内购买，或选择下列授权周期。付款后按订单说明领取许可密钥，回到商店点击「输入许可」激活。

| 授权周期 | 价格 | 官方购买入口 |
| :--- | :---: | :--- |
| 月度授权（30 天） | ¥9.9 | [链动小铺购买](https://wzyp.cn/item/hmilse) |
| 季度授权（90 天） | ¥22.9 | [链动小铺购买](https://wzyp.cn/item/dwtvwt) |
| 年度授权（365 天） | ¥99.9 | [链动小铺购买](https://wzyp.cn/item/djr86i) |

## 支持的开发工具与凭据场景

| 服务 / 工具 | 接入方式 | 注入变量 / 匹配范围 | 说明 |
| :--- | :--- | :--- | :--- |
| **GitHub** · Git HTTPS | 标准 `credential.helper` | 按完整域名、显式端口与用户名匹配 | 默认用户名 `x-access-token`，支持多账号并存 |
| **GitLab** · Git HTTPS | 标准 `credential.helper` | 按完整域名、显式端口与用户名匹配 | 默认用户名 `oauth2`，兼容自建 GitLab 域名 |
| **Gitee** · Git HTTPS | 标准 `credential.helper` | 按完整域名、显式端口与用户名匹配 | 支持自定义用户名 |
| **Azure Repos** · Git HTTPS | 标准 `credential.helper` | 按完整域名、显式端口与用户名匹配 | 默认用户名 `pat` |
| **OpenSSH** · 用户名密码 | 标准 `SSH_ASKPASS` | 按主机名与用户名精确应答密码提示 | 支持自建服务器与自定义端口（由 MCP 生成命令建议）；密码上限 1022 UTF-8 字节 |
| **Redis CLI** | 环境变量精确直注 | `REDISCLI_AUTH` | 绑定 Windows 版 `redis-cli.exe`，支持 ACL 用户、库号、TLS 和自定义 CA |
| **GitHub CLI (`gh`)** | 环境变量精确直注 | `GH_TOKEN` | 绑定真实 `gh.exe` |
| **GitLab CLI (`glab`)** | 环境变量精确直注 | `GITLAB_TOKEN` | 绑定真实 `glab.exe`；自建实例可配 `--hostname` |
| **npm Registry** | 环境变量精确直注 | `NPM_TOKEN` | 绑定实际执行 npm 的 `node.exe`，需在 `.npmrc` 加入限定引用（见下） |
| **PyPI / Twine** | 环境变量精确直注 | `TWINE_PASSWORD`（固定用户名 `__token__`） | 绑定实际 `python.exe` / `twine.exe`，用于包发布 |
| **Hugging Face Hub** | 环境变量精确直注 | `HF_TOKEN` | 绑定实际 `python.exe` / `hf.exe` |
| **Azure DevOps CLI** | 环境变量精确直注 | `AZURE_DEVOPS_EXT_PAT` | 绑定实际 `python.exe`，适用于 Azure CLI DevOps 扩展 |

> [!TIP]
> **npm 使用提示**：在项目的 `.npmrc` 中为指定的 registry 引用 `NPM_TOKEN`，不要写入令牌本身。
> ```ini
> //registry.npmjs.org/:_authToken=${NPM_TOKEN}
> ```

## 凭据如何到达目标进程

以 `git push` 为例，**绑定的应用决定从哪里发起操作，接收凭据的程序决定谁可以拿到令牌。** 你可以授权 Codex 启动的 Git 使用某个账号，无需把令牌放进 Codex 的聊天或整个终端的环境里。

1. **保存。** 提交后页面清空输入框，Ghost 加密保存凭据。插件的绑定记录只保存 `secretId`、别名、服务域名等信息。管理页面和 MCP 都不提供已保存密码或令牌的明文回读。
2. **保护密钥。** Ghost 将保险箱主密钥保存在受 Windows 访问控制保护的注册表项中。该项只向 Ghost 服务身份和 `SYSTEM` 授权。普通用户进程和运行在低完整性级别（Low-IL）沙箱中的插件没有直接读取权限。
3. **核对接收程序。** 在绑定应用中启动工具时，Ghost 通过本机进程间通信（IPC）处理凭据请求，校验接收程序的路径和 SHA-256 指纹。校验通过后，凭据只交给对应进程，不写入命令行参数或整个终端的共享环境。Ghost 创建子进程环境时会移除这些凭据变量。
4. **按原生协议认证。** Git 通过 `credential.helper` 获取 HTTPS 凭据，OpenSSH 通过 `SSH_ASKPASS` 应答密码提示。`gh` 等 CLI 则在获准的进程内读取自己的环境变量，例如 `GH_TOKEN`。

**Git 凭据输出限制。** 插件的 Git 助手会检查调用链，只为 `clone`、`fetch`、`pull`、`push` 和 `ls-remote` 等受支持的网络操作提供凭据。直接调用助手、通过 `git credential fill` 或别名尝试导出凭据时，该助手会拒绝应答。此限制仅适用于插件的 Git 助手，不覆盖其他助手或任意 CLI 的输出。

> [!IMPORTANT]
> **能使用凭据，就可能执行该账号获准的操作。** 给 Agent 的令牌只授予任务所需的权限。绑定 `node.exe`、`python.exe` 等通用解释器时，在该进程中运行的代码也能读取注入的变量。请只运行可信脚本，并在推送代码、发布包或修改服务器前核对目标。

## AI Agent 本地 MCP 接入

PAT All in One 在宿主模式下内置本机回环 **Streamable HTTP MCP** 服务（默认监听 `http://127.0.0.1:23561/mcp`，端口冲突时顺延 `23562–23570`），采用 256 位随机 Bearer 令牌持久化鉴权，拒绝任何携带浏览器 `Origin` 头的跨站请求。

### 在聊天里选择 SSH 或 Redis

1. 把 AI 客户端绑定到 Ghost，启用 OpenSSH 密码或 Redis CLI 凭据。Redis 需要支持 `REDISCLI_AUTH` 的 Windows 版 `redis-cli.exe`。请核对实例地址和启用的凭据，凭据绑定本身无法限制客户端访问的服务器。
2. 准备 Python 3.11+。在第三步勾选「在 AI 聊天里选择连接」，选择客户端并生成设置命令。在绑定的应用环境中执行一次并重启客户端。升级已有 MCP 适配器时，重新生成并执行新版设置命令即可。Redis 无需手动执行连接命令。
3. 在聊天中让 Agent 连接 Redis 或检查 SSH 服务器。支持 MCP Apps 的客户端可内嵌面板，其他客户端可按面板编号在 PAT 顶部的「会话连接」中选择。核对目标后勾选并确认。
4. Agent 通过当前应用的终端调用原生客户端，使用 `report_connection_status` 回报状态。勾选表示会话选择，「已连接」表示客户端连接成功。单次 Redis 检查结束后客户端退出，面板会显示「已断开」。

随包安装器支持 Codex、Claude Code、Claude Desktop、Gemini CLI、Antigravity 和 Cursor。内嵌显示取决于客户端支持。使用 Codex 适配器时，确认选择不会向聊天插入用户消息。

### 直接使用 HTTP MCP

在插件的第三步勾选「在 AI 聊天里选择连接」，展开「高级设置与安装说明」查看「本机地址」。其他支持 Streamable HTTP 的客户端可以展开「其他客户端的手动配置」，点击「复制 MCP 配置」，粘贴到客户端的本地 MCP 设置中。**配置包含 Bearer 令牌，请勿发到聊天或提交到仓库。** 若令牌泄露，点击「重置令牌」，再更新已接入的客户端配置。

### 会话选择和应用默认值有什么区别？

| 使用方式 | 选择保存在哪里 | 适用场景 |
| :--- | :--- | :--- |
| 聊天连接面板 | 当前 MCP 会话，可以选择 SSH 和 Redis 目标 | 一个会话查测试机，另一个会话查 Redis，各自确认自己的选择 |
| 旧版 SSH 管理工具 | 按应用保存默认 SSH 目标 | 同一应用后续查询默认目标时复用该选择，无需重启或改写 `~/.ssh/config` |

绑定应用会获得非敏感环境变量 `PAT_AIO_APP_ID`。支持环境变量展开的客户端可用它设置请求头 `X-Pat-Aio-App-Id`，也可在支持的工具中传入 `appId` 参数。应用 ID 用于筛选目标，不能代替 Bearer 令牌鉴权。

### MCP 工具

连接面板使用 `open_connection_panel`、`get_session_connections` 和 `report_connection_status`。进入面板模式后，当前 MCP 会话不再提供下列旧版管理工具。

| 工具名 | 作用 |
| :--- | :--- |
| `list_credentials` | 查看已绑定应用的 Git HTTPS / OpenSSH / CLI 凭据元数据与保险箱摘要 |
| `list_ssh_targets` | 查看已绑定的 OpenSSH 服务器列表（含主机、自定义端口、用户名与原生 `sshCommand`） |
| `get_current_ssh_target` | 获取当前应用的默认 SSH 目标 |
| `set_current_ssh_target` | 更改指定应用的默认 SSH 目标 |
| `clear_current_ssh_target` | 清除当前应用的默认 SSH 选择 |

这些工具只返回操作所需的目标信息、命令建议或状态。实际认证仍由原生客户端和对应的凭据接收程序完成。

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

**换一个 AI 客户端，还要重新输入密码吗？**

不用重新录入同一份凭据。比如从 Codex 换到 Antigravity，在 Ghost 中选择新应用，给它单独绑定保险箱里已有的凭据。需要聊天面板时，还要为新客户端配置 MCP。只在同一个已绑定应用里新开聊天，无需重新绑定。

**绑定一次能用多久？重启电脑会失效吗？**

应用绑定没有固定到期日，重启电脑通常无需重配。令牌本身仍可能过期。以下三种情况可能需要重新配置。

| 情况 | 怎么处理 |
| :--- | :--- |
| 令牌到期、被撤销或密码已更换 | 保存新凭据，更新相关应用的绑定。 |
| `gh.exe`、`redis-cli.exe` 等接收程序升级后，路径或指纹变化 | 核对新版程序来源，在应用卡片展开「工具更新后无法使用凭据？」，点击「为更新后的工具重新绑定凭据」，再重启应用。 |
| Ghost 提示应用借用失效 | 点击「再次借用并绑定」，在 Ghost 窗口重新选择应用，恢复已保存的配置。 |

**本机 MCP 有鉴权吗？其他进程能切换我的服务器吗？**

仅知道本机端口无法调用工具，每次请求都需要有效的 Bearer 令牌。在另一个 MCP 会话中勾选服务器，不会改变当前面板的选择。但旧版工具可以修改应用的默认 SSH 目标，同一应用中依赖该默认值的客户端会受到影响。请把 MCP 配置只交给可信客户端。

**选中服务器就等于已连接吗？**

选中表示你确认了本次操作的目标。Agent 还要运行原生客户端并回报结果，面板才会显示连接状态。面板选择不会限制原生客户端能访问哪些地址，执行前仍要核对实际命令中的主机和端口。

**插件如何升级？升级会丢失已保存的 PAT 或凭据吗？**

请在 Ghost 插件中心直接升级，保留已有凭据和绑定。v1.1.0 沿用首版 Git 和 SSH 提供器。首次迁移旧版登记路径时，按提示重新执行对应设置命令，再重启绑定应用。使用聊天面板时请一并更新客户端的 MCP 适配器。

**为什么提示「需要批准出网权限 / 宿主拒绝此应用的绑定」？**

当你绑定的已有目标本身配置了代理节点时，Ghost 宿主在更新该目标的 `secretEnv` 前会检查插件是否获准操作该节点。只需在 Ghost 插件中心批准 `ghost.egress.v1` 权限，并在 **「允许上游节点」** 中勾选该应用实际使用的上游节点，重新启用插件后再试即可。

**为什么在插件页面里看不到「立即执行」首次设置按钮？**

Ghost 外部插件默认运行在 Low-IL 受限沙箱下，无法直接改写用户全局 `.gitconfig` 或 `HKCU\Environment`，这是刻意的安全隔离设计。只需点击 **「复制设置命令」**，粘贴到普通 PowerShell 窗口运行一次即可完成登记。

**如何反馈问题或获取支持？**

可在 [Linux SB 的原帖](https://linux.sb/topic/39185) 讨论设计和使用体验，也欢迎通过 [GitHub Issues](https://github.com/liliBestCoder/ghost-pat-all-in-one/issues) 或 Ghost Proxifier 官方交流群（QQ 群 `945138408` / [Telegram 频道](https://t.me/ghostproxifier)）反馈。请先遮盖账号、主机地址、令牌和 MCP 配置等敏感信息。

---

## 第三方许可声明

本插件包含的第三方依赖许可声明详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
