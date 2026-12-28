---
type: Runbook
title: AI agent sandbox (Docker Sandboxes / sbx)
description: Operating a microVM-isolated agent runtime with sbx, the kit spec v3 kit and the environment files in .sandbox/
tags: [sandbox, agents, security]
timestamp: 2026-11-09T00:00:00Z
---

# AI agent sandbox (Docker Sandboxes / sbx)

Runs AI agents inside a microVM with [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) (`sbx`). The kit and the environment files live in `.sandbox/`. This is the only supported agent runtime for this repository (the Dev Container was removed in 2026-10 once sbx proved itself in daily use).

What it guarantees:

- **microVM boundary** — a separate kernel, so a container-escape kernel exploit stays contained
- **deny-by-default networking** — outbound TCP only to allowlisted domains (UDP / ICMP are blocked)
- **credentials never enter the VM** — a host-side proxy injects tokens into HTTP headers; the VM only sees sentinels
- **a Docker daemon per sandbox** — the host's Docker is never touched

What has and has not been verified is tracked in [sbx verification](/docs/knowledge/research/sbx-verification.md).

> `sbx` runs **on the host OS**. There is no `sbx` inside the VM.

## Prerequisites and install

macOS 14+ / Apple Silicon, Windows 11, or Ubuntu 24.04+ (KVM enabled). Docker Desktop / Engine is not required. **sbx v0.51.0 or later** — the kit is written to kit spec v3 and the launchers are environment files, both of which need it.

```bash
brew install docker/tap/sbx   # macOS; see the official docs for other OSes
sbx version
sbx login                     # required — every command fails with an auth error otherwise
```

You may be asked to pick a default network policy on first use. Choose **Locked Down or Balanced**; the kit adds the domains it needs.

## First-time setup

```bash
cd <checkout of this repository>

# 1) Preview what gets created (sandbox, kit, git remote, launch command)
sbx env plan ./.sandbox/claude-auto

# 2) Create on first run (install hooks run here), then attach with
#    `claude --permission-mode auto`. Approve the plan once when asked.
#    Always enter this way — `sbx run` / `sbx env exec` start the default YOLO launch.
sbx env run ./.sandbox/claude-auto

# 3) Register a fine-grained GitHub PAT scoped to that sandbox (value is prompted for;
#    applies immediately, no recreate needed)
sbx secret set github --sandbox claude-<directory-name>

# Codex works the same way (`codex --approve-for-me`).
sbx env run ./.sandbox/codex-approve
```

The sandbox is called `<agent>-<directory-name>` (check with `sbx ls`, or `$SANDBOX_NAME` inside the VM). Subscription auth (Claude Max / ChatGPT) is kept, because the environment file selects the built-in agent rather than replacing it. Each agent needs its own first-time authentication; VM state persists until `sbx env rm`.

> **Never use `-g` (global).** A global secret can be injected into other repositories' sandboxes, which defeats per-repository scoping. The argument shape of `sbx secret set` has changed between CLI versions — if it differs, check `sbx secret set --help`.

What the kit (`.sandbox/kit/spec.yaml`) sets up at creation:

- the MoonBit toolchain (latest, same as the Dockerfile and CI), symlinked into `/usr/local/bin` so non-interactive agent shells find it
- `just` (pinned to the Dockerfile's version), Node for the js target (Debian's, when the image has no npm), `build-essential` for the native target
- a populated mooncakes registry index (`moon update`)
- the Codex CLI plus its Claude Code plugin registration, and a Codex config seed (never overwrites an existing one)
- the network allowlist and the GitHub PAT header-injection rule

Confirm from inside the VM:

```bash
moon version --all && just --version
just ci-all          # fmt/info checks + js and native tests
```

## Environment files

Each launch is described by an [environment file](https://docs.docker.com/ai/sandboxes/configuration/environment-files/) (`sbxenv.yaml`, experimental) that pins the agent, the shared kit (`../kit`), the workspace (`../..` = the repository root, resolved from the file's directory) with `clone: true`, and the launch command:

| File | Agent | Launch |
|---|---|---|
| [claude-auto/sbxenv.yaml](/.sandbox/claude-auto/sbxenv.yaml) | `claude` | `claude --permission-mode auto` |
| [codex-approve/sbxenv.yaml](/.sandbox/codex-approve/sbxenv.yaml) | `codex` | `codex --approve-for-me` |

The files set no `name:`, so each checkout directory gets its own sandbox. `--name` overrides it, and then every `sbx env` command for that sandbox needs the same `--name`.

| Command | What it does |
|---|---|
| `sbx env plan <dir>` | Prints what applying the file would set up, without applying it |
| `sbx env run <dir>` | Creates the sandbox if missing (running the kit's install hooks), then attaches with the file's launch command. On an existing sandbox it only starts and re-attaches |
| `sbx env create <dir>` | Creates without attaching |
| `sbx env exec <dir> -- <cmd>` | Runs a command in the sandbox — **without** the launch override |
| `sbx env rm <dir>` | Removes the sandbox, the secrets scoped to it, and its `sandbox-<name>` git remote |

Passing several paths deep-merges them in order (later files win; `entrypoint` / `cmd` arrays are replaced, not concatenated) — that is how a personal overlay such as `.sandbox/local.yaml` layers on top (see "Giving the agent access to other host folders"). Changes to kits, workspaces, and secrets declared in the file apply only at creation (`sbx env rm` + run); `entrypoint` / `cmd` apply on every run. Applying a file asks for approval once per change (`--force` skips the prompt).

## Overriding the YOLO default

The built-in agent kits (`docker.io/sbx/<agent>:latest`; check with `sbx kit inspect docker.io/sbx/claude:latest` → "Run Options") default to `claude --dangerously-skip-permissions` and `codex --dangerously-bypass-approvals-and-sandbox`. In the sandbox they are replaced with `claude --permission-mode auto` (the model decides, but nothing is bypassed) and `codex --approve-for-me` (keeps workspace-write and routes approval requests to the automatic reviewer).

The microVM contains the blast radius either way; the permission layer is what keeps an agent from, say, force-pushing over a branch through the injected GitHub credential.

**Pass-through with `sbx run claude -- <args>` cannot do this** — the arguments are appended after the default ones, so the bypass flag stays. In kit spec v3 a mixin cannot change the workload's launch command and there is no fork (`extends`), so the override lives in the environment file:

```yaml
entrypoint: [claude]
cmd: [--permission-mode, auto]
```

- **Both** `entrypoint` and `cmd` are declared so nothing of the built-in default (the bypass flag) is inherited — an omitted field inherits the default.
- Arguments after `--` replace `cmd`: `sbx env run ./.sandbox/claude-auto -- --permission-mode auto --continue`. Leaving the permission flag out of that list drops it.
- The override applies only to `sbx env run`. `sbx run`, `sbx env exec` and `sbx exec` start or run under the default YOLO launcher, so **reconnect with `sbx env run` too**.

Verify inside the VM with `ps -eo args | grep -E '^(claude|codex)'`: the replacement command must appear with **no bypass flag left**.

> Before v0.51.0 this repository used `sbx create` + `sbx exec` (method A) or fork kits that `extends` the built-in agent (method B). Fork kits no longer load (`"claude" is no longer a built-in agent`); `sbx create --clone --kit ./.sandbox/kit claude .` + `sbx exec` should still work with the v3 kit (unverified), but the environment file replaces it — it also pins clone mode and the kit so they can't be forgotten.

### Relationship to config files

The kit's Codex `config.toml` seed follows the same policy, but **launch flags win**. sbx also plants `"defaultMode": "bypassPermissions"` in the VM's `~/.claude/settings.json`, so do not expect repository-side settings to take precedence — always state the mode with a flag.

In a **codex** sandbox the built-in kit seeds its own `~/.codex/config.toml` first (`approval_policy = "never"`, `sandbox_mode = "danger-full-access"`), so the kit's seed is skipped and `--approve-for-me` (which forces workspace-write + auto-review) is the only guard; a bare `codex` started some other way inside that sandbox runs YOLO. In a claude sandbox the kit's seed is what applies when Claude Code delegates to Codex.

## Kit spec v3

sbx v0.51.0 resolves built-in agent names to published v3 kits, and **v1/v2 kits can no longer be combined with them**. [kit/spec.yaml](/.sandbox/kit/spec.yaml) is a v3 mixin (first line `# syntax=docker/sandbox-kit:3`). Mapping from the old v2 fields:

| v2 | v3 |
|---|---|
| `name` | none (identity is the reference); `displayName` / `description` only |
| `setup.install[]` | `com.docker.sandbox/lifecycle@1` → `install[]` |
| `setup.files[]` (`onlyIfMissing`) | `lifecycle@1` → `files[]` (`overwrite: false`). This kit writes the Codex seed from an install hook instead |
| `${WORKDIR}` | hook `env: [WORKSPACE_DIR]` |
| `permissions.network.allow` | `com.docker.sandbox/network-policy@1` → `install.allow` / `runtime.allow` |
| `credentials[]` | `com.docker.sandbox/credential@1` (`phase: runtime`, `optional: true`) |
| `agentInstructions` | `com.docker.sandbox/agent-context@2` |

What behaves differently in v3:

- **The install phase has its own network allowlist.** `install.allow` is open only while install hooks run and closes before the agent starts. When a hook gains a download source, add it to `install.allow` too.
- **Hook environments are deny-by-default.** Only basics (`PATH`, `HOME`, …) and proxy/certificate settings pass through; anything else is listed in the hook's `env`. Root hooks may not have `/usr/local/bin` first on `PATH`, so the smoke-test hook prepends it.
- **The base image is Docker Hardened Images (Debian 13, not Ubuntu) on 16K memory pages**, with no Node. The kit installs Debian's `nodejs` / `npm` (v20) for the js target; the MoonBit toolchain and `just` run fine on 16K pages.
- **A descriptor-only mixin needs no build step** — the local directory is used as is. Validate with `sbx kit validate ./.sandbox/kit`.
- **The built-in opencode kit still uses `agent-context@1`**, which can't compose with this kit's `@2`.
- Sandboxes created before v0.51.0 stay on the v2 setup; remove and recreate them.

## Day-to-day operation

- `sbx env run` on an existing sandbox reconnects (install steps do not re-run)
- `sbx ls` lists, `sbx stop <name>` stops, `sbx env rm ./.sandbox/claude-auto` removes (**all VM state is lost** — unpushed commits included — along with the sandbox's secrets and its git remote)
- After changing the kit, `sbx env rm` and run again to apply it, then re-register the sandbox's secrets
- The MoonBit toolchain tracks `latest` and is installed once at creation. To pick up a new release, recreate the sandbox (or re-run the installer inside the VM)

## Always use clone mode

The environment files set `clone: true` (`--clone=false` would override it — don't). Direct mode (host filesystem pass-through) has problems that cannot be worked around by convention:

1. `_build/` and `.mooncakes/` would be shared with the host, so platform-specific artifacts (darwin vs. linux native builds, `moon` caches) clash. The host's pre-commit hooks (`language: system`, running the host's `moon`) would then operate on a build directory the VM keeps rewriting
2. virtiofs reports `st_size` 0 for symlinks, so a tracked symlink shows up as a "content deleted" diff and can be committed broken. This repository tracks none today, but nothing would warn you when one appears
3. Build I/O over virtiofs is slow

In clone mode the workspace is an independent git clone inside the VM (not a worktree), so none of this applies.

What changes operationally:

- **Uncommitted changes and gitignored files are not in the clone.** Commit work in progress first. `.env` does not come along either — and is not needed (see "Task secrets")
- **Results come back via push.** `git push` (https) goes through the proxy's header injection, so pushing a branch and opening a PR is the main path
- To take commits to the host without pushing, use the git daemon the sandbox exposes (only while it runs): `git fetch sandbox-<sandbox-name>` — see [`.sandbox/README.md`](/.sandbox/README.md)
- Conversely, commits added on the host after creation are pulled from the read-only bind mount of the host repository: `git fetch /run/sandbox/source` (`origin` points at GitHub and lacks the host's unpushed commits)
- **`sbx env rm` destroys unpushed commits.** Have long unattended runs push frequently

## Giving the agent access to other host folders

Extra host folders are declared in an environment file as `additionalWorkspaces` — always **direct** mounts (not cloned), visible in the VM under the host's absolute path, and applied only at creation. Keep personal paths out of the committed files: put them in the gitignored `.sandbox/local.yaml` and pass it after the base file.

```yaml
# .sandbox/local.yaml — sbx env run ./.sandbox/claude-auto ./.sandbox/local.yaml
schemaVersion: "1"
additionalWorkspaces:
  - path: /Users/me/develop/other-repo   # absolute: `~` is not expanded, and relative
    readOnly: true                       # paths resolve from this file's directory
```

- **Always set `readOnly: true` for reference material** — being direct mounts, the direct-mode problems above apply in full. Do not pass folders containing `_build/` or `node_modules/`
- Pass the overlay on every `sbx env run` so the plan stays the same; adding a folder later means recreating

Other hand-off options: single files with `sbx cp ./config.json <sandbox-name>:/home/agent/` (works both ways), and this repository's latest commits via `/run/sandbox/source`.

## What sbx inherits on its own

Observed with the v0.51.0 claude kit:

- **git identity is not inherited** (v2 copied the host's). Set `user.name` / `user.email` once inside the sandbox before the agent commits; the kit's agent context tells the agent to ask rather than invent one
- a global gitignore is wired up (`core.excludesFile`)
- `~/.claude/skills` is a **read-only** virtiofs mount from the host (v2 mounted it read-write). `sandboxOptions.skills` in an environment file can set `readwrite` or `off`

Not inherited (created fresh in the VM): `~/.claude/settings.json`, `statusline-command.sh`, `~/.claude.json`. Bring personal files in with `sbx cp` (repeat after every recreate); **never mount `~/.claude` wholesale** — `.credentials.json` holds the host's real tokens.

```bash
sbx cp ~/.claude/statusline-command.sh <sandbox-name>:/home/agent/.claude/statusline-command.sh
```

Do not overwrite the VM's `settings.json` (the built-in kit writes it at creation, proxy-managed auth keys included). Copy your settings to a separate file (e.g. `/home/agent/.claude/host-settings.json`, host-home paths rewritten to `/home/agent`) and add `--settings <that file>` to the launch `cmd` in a local overlay instead.

## Auditing the network policy

Outbound traffic is deny-by-default, but **the default allowlist contains broad wildcards**. Review it once with `sbx policy ls`. The kit's `network-policy@1` entries add to the default — they do not trim it (narrowing is done on the host with `sbx policy`; deny beats allow).

When probing from inside the VM, **judge by the body, not the HTTP status**. Allowed domains return 4xx routinely (`claude.ai` answers 403 with a Cloudflare bot challenge, `api.anthropic.com` answers 404 on GET `/`). A denial is a 403 whose body reads `Approval required for <host>:<port>.`

```bash
curl -s https://example.com/ | head -1
# Approval required for example.com:443.
```

MoonBit-specific domains in the kit: `cli.moonbitlang.com` (installer + binaries), `mooncakes.io` (registry index, fetched over git), `download.mooncakes.io` (package archives on older `moon` releases) and `d251robtodj7m8.cloudfront.net` (the CloudFront distribution current `moon` downloads package archives from — allow exactly this host, never `*.cloudfront.net`). The distribution has changed before (`d15l9c1mnzh3r` until 2026-10). If `moon update` or a dependency download is blocked, the denial names the missing host — add it to the kit's `install` and/or `runtime` allowlist and recreate.

## Task secrets

```bash
sbx secret set example --sandbox <sandbox-name>   # the name matches the credential's `service`
```

Adding a `credential@1` entry to the kit (spec.yaml has a commented template) makes the host-side proxy inject the header only on requests to the listed domains; each inject domain must also be in `runtime.allow`. The VM's environment variable holds a sentinel. Kit changes need a recreate, but a sandbox-scoped secret takes effect immediately, even while running. It does **not** survive `sbx env rm` — re-register it after every recreate.

Values live on the host only and never enter the VM; injection is per domain (HTTP header), so a compromised VM leaks nothing and abuse is limited to the allowed domains. Revoke by replacing the secret and revoking at the issuer.

If a tool genuinely needs the real value in an environment variable, decide case by case, knowing the value then enters the VM.

### GitHub PAT scope

The injected `github` credential is whatever PAT you register, so scope it to this repository with a fine-grained PAT. A [prefilled template](https://github.com/settings/personal-access-tokens/new?name=agent-sbx&description=Agent%20sandbox%20baseline&expires_in=90&contents=write&pull_requests=write&issues=write&metadata=read&actions=read&workflows=write) gives the baseline below (90-day expiry); narrow it by editing the URL.

| Operation the agent should perform | Permission |
|---|---|
| Read issues / PRs / repo metadata | `Issues: Read`, `Pull requests: Read`, `Metadata: Read` |
| Comment on / open / close PRs | `+ Pull requests: Write`, `Issues: Write` |
| HTTPS `git push` / commit | `+ Contents: Write` (repo-scoped) |
| GitHub Actions read/dispatch | `+ Actions: Read` (or `Write` if dispatch needed) |
| Edit workflow YAML in `.github/workflows/` | `+ Workflows: Write` |
| Repository creation / settings | `+ Administration: Write` (not in the baseline; add only when needed) |

Fine-grained PATs do not cover every `gh` subcommand — on a 403 / "PAT not supported", fall back to a tightly scoped classic PAT.

### Registering a token without leaving it on screen or in history

The CLI reference itself flags `-t/--token` as "less secure: visible in shell history" — do not use it. Instead:

- **Interactive prompt (default)** — omit `-t` and you are asked for the value; nothing lands on the command line or in history
- **`--ref "op://<vault>/<item>/<field>"`** — supports 1Password references and AWS Secrets Manager ARNs (the matching CLI must be authenticated on the host)
- **`--command '<command that prints the value to stdout>'`** — for managers `--ref` does not support (e.g. Proton Pass via `pass-cli` on the host). `--command 'gh auth token'` works too, but that is your user-wide token, which goes against the scoping policy

`--ref` / `--command` store the source rather than the value and cache it per `--refresh` (default 55m), so rotation only happens at the issuer. `--show-error` can leak the secret into error output; do not use it routinely. Whether the interactive prompt exists depends on the CLI version — if it does not appear, use `--ref` / `--command`.

## Orchestration (several agents in one sandbox)

A sandbox is built from one template image, but the kit installs the delegate alongside, so a claude sandbox works as an orchestration environment with Claude Code as the parent.

- The kit installs the Codex CLI and registers it as a Claude Code plugin (`codex-rescue` + `/codex`); a no-op in a codex sandbox thanks to the `command -v` guard
- The shared Codex config seed keeps delegated runs from stalling on an approval prompt
- The delegate authenticates either by interactive login inside the sandbox (persists until `sbx env rm`) or by proxy injection (`sbx secret set openai --sandbox <sandbox-name>`). With subscription auth, interactive login is the only option

**Cooperation across sandboxes is essentially impossible** (filesystems and networks are isolated, and in clone mode each holds its own clone). Hand-offs would have to go through GitHub, so keep tightly coupled orchestration inside one sandbox.

## Troubleshooting (auth)

There is no dedicated equivalent of `gh auth status`. In practice **`sbx ls` is the auth probe**: a list means auth is alive, an auth error means it is not.

If "cannot prompt the user for password", "store is locked" and similar persist after `sbx login`, `sandboxd` may be holding the auth store's lock. Recovery (macOS):

```bash
pkill sandboxd
rm -f ~/.docker/caches/com.docker.sandboxes/sandboxes/.posixage.lock
rm -f ~/.docker/caches/com.docker.sandboxes-auth/sandboxes-auth/.posixage.lock
rm -rf ~/.docker/caches/com.docker.sandboxes-auth/sandboxes-auth/ZG9ja2VyL2F1dGgvbWV0YWRhdGEvaHViL2RlZmF1bHQ=/
sbx ls && sbx login
```

Do not delete the sandbox data itself (the `com.docker.sandboxes` side).

**SSH / headless sessions:** sbx keeps credentials in the OS keychain, so `sbx login` fails over SSH / headless while the keychain is locked ([#180](https://github.com/docker/sbx-releases/issues/180) / [#186](https://github.com/docker/sbx-releases/issues/186)). Over SSH to macOS, run `security unlock-keychain ~/Library/Keychains/login.keychain-db` in the same shell; failing that, run `sbx login` once from a GUI session. On headless Linux, start a session D-Bus plus `gnome-keyring-daemon --components=secrets` and make sure `DBUS_SESSION_BUS_ADDRESS` is inherited. Auth is under active development upstream, so update `sbx` first.
