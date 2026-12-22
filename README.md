# Orchestrator Local Desktop

Run coding agents against a local Git repository. Start a Codex or Claude Code
chat, delegate tasks to workers, review the combined diff and set up local
automations. The Electron desktop app and the `ao` CLI use the same Go daemon
and local SQLite profile.

**Ordinary Codex and Claude Code chats share your current checkout.** In a
single-repository project, a new chat gets its own history and attachments
while sharing the branch, staging area and working files. Use a separate
[worktree](#shared-git-checkout) when tasks need independent changes.

You can use AO without an AO account, a Git remote or GitHub. This build
omits hosted projects, device pairing, built-in GitHub sync, analytics
uploads and automatic updates. The daemon listens on `127.0.0.1` and checks
local credentials. Installed agents, hooks, tools and shell commands can
still contact external services. See [Privacy](PRIVACY.md) and
[Local security](docs/local-security.md).

**Development status** — The [verification report in Ukrainian](docs/security-verification.uk.md)
covers a local macOS Apple silicon build and simulated agents. Live model
delegation, the complete edit-and-review workflow and other desktop platforms
remain unverified in that report. Some older documentation and source files
still describe upstream features.

## Run locally

Start with a [local build](#build-from-this-checkout) or use the
[CLI](#cli-quickstart). For a real session, install and authenticate the
provider CLI you plan to use, such as `codex` or `claude`. Model access depends
on your provider account. You can choose **Skip setup** to explore Desktop
without starting an agent.

1. Open **Orchestrator Local Desktop** and add a local Git repository.
2. Choose **Keep restricted** until you have reviewed the project's settings,
   hooks and tools. You can [change trust later](#project-trust-for-codex-and-claude-code).
3. Select **New task**, choose an installed agent and start a Chat. For a
   first task, ask it to summarize the current diff without editing files.
4. Review the files and test results. Send corrections to the same session
   so the worker retains its context.

The default profile is `~/.ao/local`. To try a separate profile, launch the
executable with `AO_DATA_DIR` set to a private absolute path, for example
`export AO_DATA_DIR="$HOME/.ao-desktop-test"`. Use the same value in every
CLI shell that should see those sessions. Leave `AO_RUN_FILE` unset. Keep
profiles outside the original `~/.ao` directory except for `~/.ao/local`.
A separate AO profile does not isolate the project files or provider accounts.

### Shared Git checkout

| When you start a session | Where it works |
| --- | --- |
| Ordinary Codex or Claude Code Chat in a single repository | The registered folder on its current branch |
| A session with an explicit `--branch` or `--base` | A managed Git worktree |
| An imported conversation from the project or a subdirectory without an assigned workspace | The registered checkout, preserving the original subdirectory when available |
| A chat already attached to a separate worktree | Its existing worktree |

Switching branches, staging files or undoing edits in the shared folder
affects every chat there. Assign different files to parallel workers and
check `git status` and the full diff before committing. Closing a chat leaves
the checkout in place. AO skips managed worktree setup and cleanup scripts
in that folder.

Session forks, transfers, automation runs and isolated subagents follow
separate workspace rules. Git worktrees still share refs, configuration and
the operating system account.

### Project trust for Codex and Claude Code

Three settings control different actions.

| Setting | Effect |
| --- | --- |
| **Project settings → General → Project trust** | Allows agents in the registered folder to use project configuration, hooks and MCP servers. A trusted Codex orchestrator can edit files and delegate work. |
| Chat permissions | **Ask for approval** is the default. **Approve for me** lets the provider review routine actions where supported. It can still ask you for approval. **Remember for this project** saves the selection for future chats. |
| `ao project trust-scripts PROJECT_ID` | Reviews and approves the saved setup, cleanup, links and environment for managed worktrees. |

Review [what the trust check covers](docs/local-security.md#project-trust)
before granting access. Changes to checked files can return the project to
restricted settings. Restart existing agents after changing trust. Revoking
trust leaves running processes with their existing access until stopped.
Separate worktrees and reviewers do not inherit the grant. The older
`ao project trust-claude PROJECT_ID` covers only Claude Code worker Chat.

### Chat, Terminal and delegation

- **Codex orchestrator** — Use Chat to coordinate workers. In a trusted
  shared checkout, switch to Terminal when AO offers the option to continue
  the same provider thread in the native interface.
- **Claude Code worker** — A manually selected Claude Code Chat uses the SDK.
  In a trusted shared checkout, a new worker delegated to Claude Code starts
  in the interactive CLI even if the request specified Chat. Its parent
  orchestrator can follow up with `ao send` when the prompt is idle and empty.
  Resolve any pending provider prompts in Terminal first.

### Continue a local conversation in another client

To import a conversation, finish the turn and close the original client.
In **Project settings → General → Earlier chats → Import chats…**, choose
the conversations to bring into AO. Use the same project folder and provider
profile. A different `CODEX_HOME` or `CLAUDE_CONFIG_DIR` can change which
history is available.

To move a worker back to its provider CLI, pause delegation and wait for the
turn to finish. Using the [local CLI](#cli-quickstart), run the following
with the AO session ID.

```sh
ao session ls
ao session get SESSION_ID
ao session exit-agent SESSION_ID
```

Once the managed agent exits, open the provider CLI in the same folder and
use `/resume`. If the picker omits a saved conversation, check the output of
`ao session get SESSION_ID` for a native resume command. Commands such as
`claude --resume UUID` or `codex resume UUID` use the **provider's** ID.
Close the external client before running `ao session resume-agent SESSION_ID`.
Use one writer at a time. The two histories do not continuously sync.

## Build from this checkout

Run the commands from the repository root in a disposable checkout. Use Git,
Go 1.27.5 or newer, Node.js with npm (Node 24 recommended), Python 3 and a C
compiler. On macOS install the Xcode command line tools with Swift. Install
tmux for workflows that use it. No private submodules or release credentials
are required.

### Prepare dependencies

The initial Go and npm installs may contact their registries. The daemon
build script sets `GOPROXY=off`, so cache the Go toolchain and modules first.

```sh
export GOWORK=off GOTELEMETRY=off
(cd backend && go mod download)
npm ci --ignore-scripts --no-fund --no-audit
npm --prefix packages/product-ui ci --ignore-scripts --no-fund --no-audit
npm --prefix frontend ci --ignore-scripts --no-fund --no-audit
npm --prefix frontend/acp-runtime ci --ignore-scripts --no-fund --no-audit
```

Place the official Electron ZIP for your OS and architecture in
`frontend/out/dependencies/` or point `ELECTRON_ZIP_DIR` at its directory.
For macOS Apple silicon the current filename is
`electron-v44.13.3-darwin-arm64.zip`. The [archive check](frontend/scripts/electron-archive.mjs)
uses the version in [frontend/package.json](frontend/package.json) and the
SHA-256 checksum bundled with the pinned Electron package.

```sh
export ELECTRON_ZIP_DIR="$PWD/frontend/out/dependencies"
```

### Package Desktop

```sh
AO_REACT_COMPILER=0 npm --prefix frontend run package
```

Packaging builds the daemon and helpers, prepares the Claude Chat runtime
through npm, bundles Desktop and prints the output path. For offline
rebuilds, first populate the npm cache on the same platform, including the
runtime install, then set `npm_config_offline=true` and `GOPROXY=off`.

On macOS Apple silicon, verify and launch the local package from the same shell.

```sh
APP="$PWD/frontend/out/Orchestrator Local Desktop-darwin-arm64/Orchestrator Local Desktop.app"
bash frontend/scripts/verify-mac-artifact.sh --local "$APP"
AO_DATA_DIR="$HOME/.ao-desktop-test" "$APP/Contents/MacOS/Orchestrator Local Desktop"
```

The macOS package is ad hoc signed for local use. The seal check does not
establish notarization. Back up the profile and keep the previous build
before [updating manually](docs/local-security.md#manual-update-and-rollback).

### Run a development build

After preparing dependencies and the Electron ZIP, build the local runtime,
daemon and UI before launching Electron. Repeat `dev:warm` after changing
daemon or UI code. The `dev` command launches the existing build.

```sh
npm --prefix frontend run build:acp-runtime
AO_REACT_COMPILER=0 npm --prefix frontend run dev:warm
AO_DATA_DIR="$HOME/.ao-desktop-test" npm --prefix frontend run dev
```

## CLI quickstart

For CLI-only use, build the three Go binaries together. A Desktop build
already puts them in `frontend/daemon/`. For Claude Code Chat, also run
`npm --prefix frontend run build:acp-runtime` after preparing dependencies.

```sh
(cd backend && go build -o ../frontend/daemon/ ./cmd/ao ./cmd/ao-chat-host ./cmd/ao-mcp)
```

In each terminal, start at the repository root and select the same profile.
The PATH change applies only to the current shell.

```sh
export PATH="$PWD/frontend/daemon:$PATH"
export AO_DATA_DIR="$HOME/.ao-desktop-test"
```

If Desktop is already running with that profile, use its daemon. Otherwise,
start one in the first terminal.

```sh
ao serve --foreground
```

In the second terminal, replace the path and `main` with your repository and
its default branch. Register it once. Specify `--default-branch` for a
repository without a remote so AO can create worktrees.

```sh
ao project add --id example --path /absolute/path/to/repo --default-branch main --worker-agent codex
ao project ls
```

With Codex installed and authenticated, start a named worker. For an existing
project, replace `example` with the ID printed by `ao project ls`.

```sh
ao spawn --project example --name "Review local changes" --agent codex --mode chat \
  --prompt "Summarize the current diff without modifying files."
ao session ls
```

`--name` is required. Use `--agent claude-code` for Claude Code or add
`--kind orchestrator` for a coordinator. Omit `--model` to use the configured
default, or supply a model ID available to that provider. When you finish
with a CLI-only daemon, run `ao stop` in the second terminal.

## Offline check with simulated agents

From the repository root on macOS or Linux, run the source checks alone or
the full local fixture. The fixture requires cached dependencies, a C compiler
and permission to open loopback sockets. It uses a temporary home, synthetic
repositories and simulated providers.

```sh
npm run security:check -- --source-only
npm run security:check
```

To include packaged Electron, set `APP` as shown under
[Package Desktop](#package-desktop) and run the following on macOS.

```sh
npm run security:check -- --binary "$APP/Contents/MacOS/Orchestrator Local Desktop"
```

The [network observer](test/network/README.md) records intercepted attempts
by process. Its coverage is limited. Simulated agents exercise AO's protocol
without testing provider credentials, model availability or output quality.

## License

See the repository's [Apache License 2.0](LICENSE) and the applicable
third-party notices.
