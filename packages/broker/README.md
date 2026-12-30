[简体中文](README.zh-CN.md) · [Security](SECURITY.md) · [Design](docs/design.md)

# MixAgents Broker

MixAgents Broker lets a Codex session delegate subtasks to workers on other model providers while keeping the main chat on its original provider. You define routes in JSON; the `$broker` Skill picks one, and the local MCP server runs a separate Codex App Server process on that route and returns its final reply.

## Alternatives

Codex native subagents always inherit the parent's provider ([subagents docs](https://learn.chatgpt.com/docs/agent-configuration/subagents)). If you want multiple providers in Codex, there are three common setups:

- **Broker**: the main session talks directly to your primary provider with no proxy in front, and each delegated task runs in its own Codex App Server process on another provider.
- **Local gateway**: puts multiple providers behind one Codex provider entry so native subagents can switch by model name, at the cost of routing main-session traffic through the gateway too.
- **Whole-session switching**: swap providers manually or with a tool like cc-switch so the entire session uses one provider at a time (see [Coexisting with cc-switch](#coexisting-with-cc-switch)).

## Requirements

- Codex `0.149.0+` (plugins and App Server)
- Node.js `22.19.0+`
- Provider endpoints compatible with the OpenAI Responses API, plus API keys

Weekly CI runs Broker against the latest stable Codex with a local mock provider to catch upstream App Server protocol changes.

## Install

Add the marketplace and install the plugin (or install **MixAgents Broker** from the **MixAgents** source in the Codex Plugins UI), then open a new Codex task:

```bash
codex plugin marketplace add Utopia-V/mixagents
codex plugin add mixagents-broker@mixagents
```

### Coexisting with cc-switch

Whenever cc-switch changes your Codex provider, it regenerates `~/.codex/config.toml` and drops plugin registrations that are not in its common config snippet. Add both blocks below to your cc-switch Codex common config and enable "apply common config" (应用通用配置) on each provider:

```toml
[marketplaces.mixagents]
source_type = "git"
source = "https://github.com/Utopia-V/mixagents.git"

[plugins."mixagents-broker@mixagents"]
enabled = true
```

Check `codex plugin list` after switching. If the plugin was already dropped, reinstall in this order (the first line clears any stale marketplace entry that causes `already added from a different source`):

```bash
codex plugin marketplace remove mixagents
codex plugin marketplace add Utopia-V/mixagents
codex plugin add mixagents-broker@mixagents
```

Restart Codex if `$broker` still does not show up.

## Configure routes

Create your config file (or override its path with `MIXAGENTS_BROKER_CONFIG`):

- Linux / macOS: `~/.config/mixagents/broker.json`
- Windows: `%APPDATA%\MixAgents\broker.json`

Example (see [examples/broker.example.json](examples/broker.example.json)):

```json
{
  "defaultRoute": "opencode-deepseek-flash",
  "routes": {
    "opencode-deepseek-flash": {
      "description": "Fast worker for review, extraction, and coding tasks.",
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

This example points at [OpenCode Go's Codex Responses endpoint](https://opencode.ai/docs/console/harnesses/codex), which translates Responses requests for models like DeepSeek V4.1 Flash. DeepSeek's direct API currently documents Chat Completions and Anthropic endpoints only, and has not been verified here.

Edits to `broker.json` or `credentials.json` take effect on the next `routes` or `spawn_agent` call without restarting Codex.

`read-only` tasks run in any readable absolute directory with no prompt. `workspace-write` tasks check `workspaceRoots` and MCP client roots first, then prompt once per connection for unlisted directories (never saved to disk); clients without elicitation need `workspaceRoots` set explicitly for `workspace-write`.

Runtime state lives in `~/.local/state/mixagents-broker` (`%LOCALAPPDATA%\MixAgents\Broker` on Windows), overridable via `MIXAGENTS_BROKER_DATA_DIR`. Broker resolves `codex` automatically (including the native `codex.exe` inside npm installations on Windows); set top-level `codexBin` or `MIXAGENTS_BROKER_CODEX_BIN` if auto-detection fails.

### Access modes and inheriting the host sandbox

Fixed routes default to `read-only` and `approvalPolicy: "on-request"`; set `"maxAccess": "workspace-write"` to allow explicit write requests. For MCP hosts that cannot show approval prompts (no MCP elicitation), set `"approvalPolicy": "never"` on a fixed route to run strictly inside its sandbox without interactive approvals; Broker refuses sandbox-escape requests on such routes.

On a trusted route, setting `"maxAccess": "inherit"` follows the calling Codex session's built-in sandbox metadata (Codex `0.179+`) so you don't need `workspaceRoots` or directory prompts for nested worktrees:

| Calling session | Worker when `access` is omitted |
| --- | --- |
| Read-only | Read-only, no writes (`approvalPolicy: "never"`) |
| Workspace-write | Uses the parent's writable roots, including nested worktrees (`approvalPolicy: "never"`) |
| Full access | Unsandboxed, with `approvalPolicy: "untrusted"` so untrusted commands and writes still ask for approval |

You can narrow any single call with `access: "read-only"` or `"workspace-write"`, and tool arguments can never request full access. Because Codex MCP metadata does not carry the parent's approval policy, sandboxed modes use `never` to block sandbox escapes, while full access uses `untrusted` so a worker cannot bypass a parent's approval gate. Inherited workers stay bound to their calling thread and sandbox profile; if either changes, spawn a new worker. If the host sends no metadata or an unrecognized sandbox policy, `routes` reports `inheritance_unavailable` and blocks dispatch.

## Configure credentials

Credentials map route environment-variable names to secrets in a JSON object (see [examples/credentials.example.json](examples/credentials.example.json)):

```json
{
  "OPENCODE_API_KEY": "<secret>",
  "ANOTHER_PROVIDER_KEY": "<secret>"
}
```

Choose whichever fits your setup (precedence when both exist: direct env vars > `MIXAGENTS_BROKER_CREDENTIALS_JSON` > `credentials.json`):

- **Credentials file** (easiest on Codex Desktop): save `credentials.json` beside `broker.json`, or point `MIXAGENTS_BROKER_CREDENTIALS_FILE` at it. On Linux and macOS it must be owner-only (`chmod 600`), or Broker refuses to load it.
- **Environment variables** (stronger cross-route isolation): pass `MIXAGENTS_BROKER_CREDENTIALS_JSON` or individual variables from your launcher or secret manager.

Keep secrets out of `broker.json`, prompts, shell history, and git. Broker expands credentials in memory, passes each runtime only its own route's keys, and filters them out of worker shell commands. Disk-stored `credentials.json` shares the same local read surface as `~/.codex/auth.json`; see [SECURITY.md](SECURITY.md#credentials) for the tradeoff.

### Built-in Codex ChatGPT login (`auth: "chatgpt"`)

To run workers through your local Codex ChatGPT subscription (for example from a non-Codex MCP host without an OpenAI API key), set `"auth": "chatgpt"` and omit `baseUrl` and `envKey`:

```json
{
  "routes": {
    "codex-official": {
      "description": "OpenAI GPT-5.4 via local Codex ChatGPT login.",
      "auth": "chatgpt",
      "model": "gpt-5.4",
      "maxAccess": "workspace-write",
      "approvalPolicy": "never"
    }
  }
}
```

Broker keeps a dedicated `CODEX_HOME` at `<dataDir>/openai-chatgpt` shared across `auth: "chatgpt"` routes (never modifying `~/.codex` or competing with its refresh token), launches App Server with `--forced-login-method chatgpt`, and excludes `OPENAI_API_KEY`. Sign in once for that directory:

```bash
# Linux / macOS
CODEX_HOME="$HOME/.local/state/mixagents-broker/openai-chatgpt" codex login -c cli_auth_credentials_store=file
```

```powershell
# Windows PowerShell
$env:CODEX_HOME="$env:LOCALAPPDATA\MixAgents\Broker\openai-chatgpt"; codex login -c cli_auth_credentials_store=file
```

## Local web dashboard

From the `packages/broker` source directory, use the same configuration and
data directory as Broker. Install the development dependencies once.

```bash
npm ci
npm run console
```

The dashboard opens in your browser. A global installation of the built npm
package also provides `mixagents`. Installing the Codex plugin alone does
not add shell commands. Use `--no-open` to print the private launch link, or
`--lang en` and `--lang zh` to choose a language. Keep the link private.
Press Ctrl+C in the launcher to stop the local server. Workers keep running.

- **Sessions** refreshes every three seconds while the page is visible.
  Filter by status or route and press `/` to search. Click a row to open
  `codex resume` in a new terminal, with the thread UUID and its Broker
  runtime as `CODEX_HOME`. Codex displays the conversation and handles
  scrolling. The browser gets a title and metadata only.
- **Routes** lets you create, edit, duplicate and delete routes and set the
  default. The editor lists the policies supported by the running Broker.
  A standalone terminal opens read-only without approval prompts if either
  the original or current route depends on a parent session for authorization.
- **API keys** lists aliases and their linked routes. With a writable credential
  store you can add or replace values, or delete a key after unbinding it.
  Otherwise use your launcher to manage values. Key status indicates local
  presence only. Restart the Broker MCP server after editing its configuration
  or credentials.

Codex 0.179.0 shows a read-only snapshot when another process holds the
thread, even after a turn has completed. This snapshot does not update live.
Press `R` after the owner releases it to retry. Sending a new turn uses the
original provider and may incur charges. If the workspace was deleted, the
dashboard requests a read-only sandbox in an empty `resume-workspace` under
the Broker data directory. Codex can append its screen reader preference and
project trust records to `config.toml` without preventing resume. If the route
configuration changes, a key is unavailable or workspace access is denied,
the dashboard stops and reports which check failed.

Opening a terminal requires a graphical desktop and a native `codex.exe` on
Windows, Alacritty or xterm on Linux, or Alacritty in Applications on macOS.
See the [security notes](SECURITY.md#stored-data) before sharing screenshots.

The optional [Windows launcher](examples/windows/launch.cjs) demonstrates
encrypted key storage using current-user DPAPI. After `npm run build`, run
`node examples/windows/launch.cjs console` and configure your MCP host to
run that same script with `server`. Use absolute paths in the host and the
same private data directory for both. Use an uppercase alias ending in `_KEY`
or `_TOKEN` and the exact HTTPS base URL of the route. See [security notes](SECURITY.md#stored-data).

## Use

Target a specific route:

```text
$broker Use opencode-deepseek-flash to review this module and return the three most important findings.
```

Or let Broker choose from descriptions and tags:

```text
$broker Delegate this extraction task to a configured low-cost worker.
```

Before dispatch, the controller prints the chosen provider and model. Only the assignment and whatever files the worker reads go to that provider; the parent chat is not copied. Workers edit the supplied `cwd` directly without creating worktrees. See [SECURITY.md](SECURITY.md) for data and permission boundaries, and [docs/design.md](docs/design.md) for the six-tool contract and cross-chat locking behavior.

## Linux sandbox

Ubuntu 24.04 restricts unprivileged user namespaces via AppArmor (`kernel.apparmor_restrict_unprivileged_userns=1`), which prevents Codex's bubblewrap sandbox from starting (`bwrap: loopback: Failed RTM_NEWADDR`). This affects Codex itself; see OpenAI's [sandboxing guide](https://learn.chatgpt.com/docs/sandboxing) for the `bwrap-userns-restrict` AppArmor profile (tracked in [openai/codex#29908](https://github.com/openai/codex/issues/29908) and [openai/codex#38715](https://github.com/openai/codex/issues/38715)).

## Update or remove

```bash
codex plugin marketplace upgrade mixagents
codex plugin add mixagents-broker@mixagents
```

```bash
codex plugin remove mixagents-broker@mixagents
```

## Develop

```bash
cd packages/broker
npm ci
npm run check       # typecheck + offline tests against fake App Server
npm run pack:check  # inspect npm tarball contents
npm run test:codex  # offline integration tests against real `codex` + local mock provider
```

The published runtime has zero production dependencies; `npm run build` compiles `src/` into `plugin/mixagents-broker/dist/` (not committed).
