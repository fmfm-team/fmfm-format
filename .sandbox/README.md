# .sandbox

Kits for running AI agents inside a microVM with [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) (`sbx`), written to [kit spec v3](https://github.com/docker/sandbox-kit-spec/blob/main/docs/spec/SPEC-v3.md) (sbx v0.51.0+).

- `kit/` — shared mixin (MoonBit toolchain + just + Node + C toolchain, Codex delegation, network / credential rules)
- `claude-auto/` / `codex-approve/` — [environment files](https://docs.docker.com/ai/sandboxes/configuration/environment-files/) (`sbxenv.yaml`): agent + kit + clone mode, with the built-in YOLO launch command replaced

## Usage

**Run these on the host** — there is no `sbx` inside the VM. Sandboxes are named `claude-<directory-name>` / `codex-<directory-name>` after the checkout directory (`sbx ls`).

```bash
# Preview what gets created (sandbox, kit, git remote, launch command)
sbx env plan ./.sandbox/claude-auto

# Create on first run, then attach; later runs re-attach (asks for approval once).
# Always enter this way — `sbx run` / `sbx env exec` start the default YOLO launch.
sbx env run ./.sandbox/claude-auto

# Register a fine-grained GitHub PAT for this sandbox only (the value is prompted for;
# takes effect immediately, no recreate needed)
sbx secret set github --sandbox claude-<directory-name>

# Codex works the same way
sbx env run ./.sandbox/codex-approve

# List / stop / remove (env rm wipes all VM state, including commits that were not
# pushed, plus the sandbox's secrets and its sandbox-<name> git remote)
sbx ls
sbx stop claude-<directory-name>
sbx env rm ./.sandbox/claude-auto
```

Arguments after `--` **replace** the launch arguments, so restate the permission flag: `sbx env run ./.sandbox/claude-auto -- --permission-mode auto --continue`.

After changing the kit, `sbx env rm` and run again to apply it. Personal additions (extra read-only folders and the like) go in the gitignored `.sandbox/local.yaml`, passed after the base file: `sbx env run ./.sandbox/claude-auto ./.sandbox/local.yaml`.

## Reviewing the sandbox's changes on the host

In clone mode, commits made in the sandbox do not reach the host on their own. A running sandbox exposes a git daemon, reachable as the `sandbox-<sandbox-name>` remote.

```bash
# Just look at the changes
git fetch sandbox-<sandbox-name>
git diff HEAD...sandbox-<sandbox-name>/<branch>

# Bring them into a local branch (set the upstream once)
git branch --set-upstream-to=sandbox-<sandbox-name>/<branch> <branch>
git config branch.<branch>.pushRemote origin   # keep pushes going to origin

# From then on, follow with fetch + pull
git fetch sandbox-<sandbox-name>
git pull --ff-only
```

Stopping or removing the sandbox takes the git daemon with it, so push any commit you want to keep to `origin` first.

Details: [docs/knowledge/runbooks/agent-sandbox-sbx.md](../docs/knowledge/runbooks/agent-sandbox-sbx.md) / verification status: [docs/knowledge/research/sbx-verification.md](../docs/knowledge/research/sbx-verification.md)
