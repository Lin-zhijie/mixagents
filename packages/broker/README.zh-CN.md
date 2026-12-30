[English](README.md) · [安全说明](SECURITY.md) · [设计说明（英文）](docs/design.md)

# MixAgents Broker

MixAgents Broker 让 Codex 把子任务交给其他模型供应商的 worker，主会话本身保持原来的模型不变。你把不同供应商和模型提前配成 route；派活时 `$broker` Skill 选好 route，本地 MCP server 会给它单起一个 Codex App Server 进程跑完，再把结果带回主对话。

## 适用场景

Codex 原生的 subagent 只能用主会话同一个 provider（见 [subagents 文档](https://learn.chatgpt.com/docs/agent-configuration/subagents)）。想在 Codex 里混用多家模型，常见有三条路：

- **Broker**：主会话直连主力供应商，不经任何代理；子任务按 route 单独起 Codex 进程。适合主力模型不动、把独立子任务分出去的场景。
- **本地 gateway**：把多家供应商聚到一个 Codex provider 后面，原生 subagent 按 model 名切模型，代价是主会话流量也得过 gateway。
- **整场切换 provider**：手动改配置或用 cc-switch 切，同一时间只用一家。和 cc-switch 共存的做法见[下文](#与-cc-switch-共存)。

## 环境要求

- Codex `0.149.0+`（支持插件与 App Server）
- Node.js `22.19.0+`
- 兼容 OpenAI Responses API 的供应商 endpoint 和对应 API key

CI 每周都会拿最新稳定版 Codex 配合本地 mock provider 跑一遍全量测试，盯住上游 App Server 协议变化。

## 安装

先添加 marketplace，再安装插件，装完新开一个 Codex 任务即可生效：

```bash
codex plugin marketplace add Utopia-V/mixagents
codex plugin add mixagents-broker@mixagents
```

也可以在 Codex 的 Plugins 页面里从 **MixAgents** 源直接点安装。

### 与 cc-switch 共存

cc-switch 每次切供应商都会重写 `~/.codex/config.toml`，把没写进「通用配置」里的插件和 marketplace 注册清掉。把下面两段加进 cc-switch 的 Codex 通用配置片段，并在每个供应商弹窗右上角勾上「应用通用配置」，注册就能保留下来：

```toml
[marketplaces.mixagents]
source_type = "git"
source = "https://github.com/Utopia-V/mixagents.git"

[plugins."mixagents-broker@mixagents"]
enabled = true
```

切完用 `codex plugin list` 看一眼即可。如果已经掉了，按顺序重装（第一条不能省，残留副本会导致 `add` 报 `already added from a different source`）：

```bash
codex plugin marketplace remove mixagents
codex plugin marketplace add Utopia-V/mixagents
codex plugin add mixagents-broker@mixagents
```

如果 `$broker` 还没出来，彻底退出再重开 Codex。

## 配置 route

配置文件位置（也可用环境变量 `MIXAGENTS_BROKER_CONFIG` 指定其他绝对路径）：

- Linux / macOS：`~/.config/mixagents/broker.json`
- Windows：`%APPDATA%\MixAgents\broker.json`

最小示例（参考 [examples/broker.example.json](examples/broker.example.json)）：

```json
{
  "defaultRoute": "opencode-deepseek-flash",
  "routes": {
    "opencode-deepseek-flash": {
      "description": "用于审阅、提取和编码任务的快速 worker。",
      "provider": "opencode_go",
      "providerName": "OpenCode Go",
      "model": "deepseek-v4.1-flash",
      "contextWindow": 1000000,
      "baseUrl": "https://opencode.ai/inference/go/openai/v1",
      "envKey": "OPENCODE_API_KEY",
      "tags": ["fast", "low-cost", "coding"],
      "maxAccess": "workspace-write",
      "reasoningEffort": "high"
    }
  }
}
```

这里用的是 [OpenCode Go 的 Codex Responses 地址](https://opencode.ai/docs/console/harnesses/codex)，DeepSeek V4.1 Flash 这类原生 Chat Completions 模型由 OpenCode 负责转协议；DeepSeek 官方 API 目前只列了 Chat Completions 和 Anthropic 接口，本仓库没验证过直连。

改完 `broker.json` 或 `credentials.json` 不用重启 Codex，下一次调 `routes` 或 `spawn_agent` 会自动重读。

`read-only` 任务直接在任意可读的绝对路径运行，不弹窗。`workspace-write` 会先检查 `workspaceRoots` 和 MCP 客户端上报的目录，不在范围内就在派发前弹窗问一次（仅本次连接有效，不写回配置）；客户端不支持弹窗时请显式配置 `workspaceRoots`。

运行状态默认放在 `~/.local/state/mixagents-broker`（Windows 为 `%LOCALAPPDATA%\MixAgents\Broker`），可用 `MIXAGENTS_BROKER_DATA_DIR` 修改。Codex 路径通常会自动找到（Windows 会自动解析 npm 安装的原生 `codex.exe`，避开 `.cmd`/`.ps1`）；找不到时在配置顶层填 `codexBin` 或设 `MIXAGENTS_BROKER_CODEX_BIN`。

### 权限模式与继承沙箱

固定权限路线默认只读、审批策略默认 `"approvalPolicy": "on-request"`；设 `"maxAccess": "workspace-write"` 后，派发时传 `access: "workspace-write"` 即可修改文件。对于不支持 MCP elicitation 审批弹窗的宿主，可在固定权限路线上显式配置 `"approvalPolicy": "never"`，让 worker 严格在沙箱内免审批执行，Broker 会拒绝任何沙箱外提权请求。

如果想省去逐个目录确认、让某条可信路线直接跟随当前 Codex 会话的沙箱，可以把它的 `maxAccess` 设为 `"inherit"`（需要 Codex `0.179+` 提供的内置本地 stdio 沙箱元数据）：

| 当前 Codex 会话 | 省略 `access` 时的子会话 |
| --- | --- |
| 只读 | 只读，不可写（`approvalPolicy: "never"`） |
| 工作区写入 | 沿用父会话的可写根目录，支持目录内的临时 worktree（`approvalPolicy: "never"`） |
| 完全访问 | 无沙箱限制，但强制 `approvalPolicy: "untrusted"`，非只读命令和写入仍需审批确认 |

派发时传 `access: "read-only"` 或 `"workspace-write"` 可以给单次任务收窄权限，工具参数无法自行申请完全访问。因为 MCP 元数据里不含父会话的审批策略，沙箱受限档设为 `never` 以杜绝沙箱外提权，完全访问档设为 `untrusted` 以防绕过父会话的审批保护。继承出来的 worker 会绑定发起线程和当时的沙箱状态，任一变化后都需要重新派发；宿主没发元数据或沙箱规则无法识别时，`routes` 会标出 `inheritance_unavailable` 并拒绝启动。

## 配置凭据

凭据用一个简单的 JSON 对象把 route 里的环境变量名映射到密钥（参考 [examples/credentials.example.json](examples/credentials.example.json)）：

```json
{
  "OPENCODE_API_KEY": "<secret>",
  "ANOTHER_PROVIDER_KEY": "<secret>"
}
```

两种提供方式，按习惯选（同时存在时优先级：`直接环境变量 > MIXAGENTS_BROKER_CREDENTIALS_JSON > credentials.json`）：

- **放文件（桌面版最省事）**：在 `broker.json` 同目录下建 `credentials.json`（或用 `MIXAGENTS_BROKER_CREDENTIALS_FILE` 指定路径）。Linux / macOS 上必须 `chmod 600`，权限太宽会被拒读。
- **走环境变量（多 route 隔离更严）**：通过启动 Codex 的脚本或 secret manager 传入 `MIXAGENTS_BROKER_CREDENTIALS_JSON` 或对应的环境变量。

不要把密钥写进 `broker.json`、prompt、shell 历史或仓库。Broker 只在内存里展开凭据，每个 worker 进程只拿到自己那条 route 的 key，且 worker 跑的 shell 命令读不到这些环境变量。注意磁盘上的 `credentials.json` 和 `~/.codex/auth.json` 暴露面相同，具体安全边界见 [SECURITY.md](SECURITY.md#credentials)。

### 使用本机 Codex ChatGPT 官方登录（`auth: "chatgpt"`）

如果想在非 Codex 宿主（如 Antigravity）里直接通过 Codex 官方 ChatGPT 订阅调用模型、而不配 OpenAI API Key，可在 route 上设置 `"auth": "chatgpt"` 并省略 `baseUrl` 和 `envKey`：

```json
{
  "routes": {
    "codex-official": {
      "description": "使用本机 Codex ChatGPT 官方登录调用 GPT-5.4。",
      "auth": "chatgpt",
      "model": "gpt-5.4",
      "maxAccess": "workspace-write",
      "approvalPolicy": "never"
    }
  }
}
```

Broker 会为所有 `auth: "chatgpt"` 路线维护独立的 `<dataDir>/openai-chatgpt` 作为专用 `CODEX_HOME`（不碰 `~/.codex`，也不会与日常 Codex 终端争抢一次性 OAuth refresh token），并以 `--forced-login-method chatgpt` 启动且排除 `OPENAI_API_KEY`。首次使用前在该目录登录一次即可：

```bash
# Linux / macOS
CODEX_HOME="$HOME/.local/state/mixagents-broker/openai-chatgpt" codex login -c cli_auth_credentials_store=file
```

```powershell
# Windows PowerShell
$env:CODEX_HOME="$env:LOCALAPPDATA\MixAgents\Broker\openai-chatgpt"; codex login -c cli_auth_credentials_store=file
```

## 本地网页展示台

在 `packages/broker` 目录中运行以下命令。首次使用先安装依赖。展示台需要与
Broker 使用相同的配置和数据目录。

```bash
npm ci
npm run console
```

启动后自动打开浏览器。若全局安装了构建后的 npm 包，也可以直接执行 `mixagents`。
仅安装 Codex 插件不会添加终端命令。用 `--no-open` 打印私有启动链接，用
`--lang zh` 或 `--lang en` 选择语言。请勿分享启动链接。在启动窗口按 Ctrl+C
停止展示台，不影响 Broker 任务。

- **子会话** 在页面可见时每三秒刷新一次。按状态或方案筛选，按 `/` 搜索。
  点击会话会在新终端中执行 `codex resume`，使用原线程 UUID 和对应的
  Broker 运行目录作为 `CODEX_HOME`。会话正文和滚动由原生 Codex 处理，
  网页仅获取标题和元数据。
- **方案** 支持新建、编辑、复制、设为默认和删除。权限选项由运行中的 Broker 提供。
  若原方案或当前方案需要父会话授权，独立终端会以只读方式打开，且不申请额外权限。
- **API 密钥** 显示凭据名称和关联方案。可写凭据库支持新增、替换和解绑后
  删除密钥。其他情况下由启动器管理密钥值。本地记录不代表供应商已验证密钥。
  修改方案或凭据后重启 Broker MCP server。

原进程持有会话时，即使该轮任务已经完成，Codex 0.179.0 也会打开只读快照。
快照不会实时刷新。原进程释放后按 `R` 可重试。继续发消息会使用原供应商，
可能产生费用。原工作目录已删除时，展示台会在 Broker 数据目录下的空目录
`resume-workspace` 中请求只读沙箱。Codex 在 `config.toml` 末尾保存的屏幕阅读器
检测结果和项目信任记录不影响重新打开。原方案运行配置变更、密钥不可用或工作目录
受限时，展示台会停止启动并提示相应原因。

打开新终端需要图形桌面。Windows 使用原生 `codex.exe`，Linux 需要 Alacritty
或 xterm，macOS 需要将 Alacritty 安装在 Applications 目录。分享截图前请阅读
[安全说明](SECURITY.md#stored-data)。

可选的 [Windows 启动器](examples/windows/launch.cjs) 使用当前用户的 DPAPI 加密保存密钥。
执行 `npm run build` 后，用 `node examples/windows/launch.cjs console` 打开展示台，
并在 MCP 客户端中用 Node 和脚本的绝对路径启动同一脚本，参数改为 `server`。
两者应使用相同的私有数据目录。密钥名称使用大写并以 `_KEY` 或 `_TOKEN` 结尾，
HTTPS 地址须与方案一致。详见[安全说明](SECURITY.md#stored-data)。

## 使用方式

指定某条 route 干活：

```text
$broker 用 opencode-deepseek-flash 审一下这个模块，挑最重要的三个问题说。
```

或者按描述和标签让它自己挑：

```text
$broker 把这个信息提取任务交给便宜的 worker 处理。
```

派发前主会话会报出选用的 provider 和 model；只把写好的 `task` 和 worker 自己读到的文件内容发给对应供应商，主对话历史不会整段复制过去。worker 直接在传入的 `cwd` 里干活，Broker 不自动建 worktree 也不做合并。权限边界、数据流向和审批细节见 [SECURITY.md](SECURITY.md)，六工具协议和跨对话写锁机制见 [docs/design.md](docs/design.md)。

## Linux sandbox

Ubuntu 24.04 等发行版默认用 AppArmor 限制了非特权 user namespace（`kernel.apparmor_restrict_unprivileged_userns=1`），Codex 的 bubblewrap 沙箱起不来，命令会报 `bwrap: loopback: Failed RTM_NEWADDR`。这是 Codex 本身在 Linux 上的已知问题，OpenAI 的 [sandboxing 文档](https://learn.chatgpt.com/docs/sandboxing) 给出了加载 `bwrap-userns-restrict` AppArmor profile 的方案（参考 [openai/codex#29908](https://github.com/openai/codex/issues/29908)、[openai/codex#38715](https://github.com/openai/codex/issues/38715)）。

## 更新与卸载

```bash
codex plugin marketplace upgrade mixagents
codex plugin add mixagents-broker@mixagents
```

```bash
codex plugin remove mixagents-broker@mixagents
```

## 本地开发

```bash
cd packages/broker
npm ci
npm run check       # 类型检查 + fake App Server 离线测试
npm run pack:check  # 校验 npm 发布包内容
npm run test:codex  # 用本机真实 codex + 内置 mock provider 跑集成测试（离线无费用）
```

生产运行时零第三方依赖，`src/` 编译到 `plugin/mixagents-broker/dist/`（不提交进 git）。
