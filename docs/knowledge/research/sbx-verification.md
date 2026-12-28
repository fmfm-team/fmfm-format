---
type: Research
title: sbx kit verification status and open questions
description: What is verified for the kit spec v3 kit and environment files (measured in the project template on sbx v0.51.0, static checks re-run here on v0.55.0), what carried over from the v2 era, what is still untested, plus the host trial checklist
tags: [sandbox, verification]
timestamp: 2026-12-09T00:00:00Z
---

# sbx kit verification status and open questions

Snapshot of what is known about the kit and environment files in `.sandbox/` ([operating procedure](/docs/knowledge/runbooks/agent-sandbox-sbx.md)). The kit follows [kit spec v3](https://github.com/docker/sandbox-kit-spec/blob/main/docs/spec/SPEC-v3.md); the launchers are [environment files](https://docs.docker.com/ai/sandboxes/configuration/environment-files/).

## Checked in this repository on sbx v0.55.0 (2026-12-09, macOS / Apple Silicon)

The kit and environment files were copied unchanged from the project template (`moonbit-template`). Static checks only — no sandbox was created from them here yet:

- **`sbx kit validate ./.sandbox/kit` passes**
- **`sbx env plan` resolves both environment files**: sandboxes `claude-fmfm-format` / `codex-fmfm-format`, clone mode, launch `claude --permission-mode auto` / `codex --approve-for-me`
- **A sandbox created before the migration is adopted, not rebuilt.** `sbx env plan` reports an existing `claude-fmfm-format` (built with the v2 kit) as "present, not recorded as applied"; `sbx env run` would attach to it as-is. Remove it (`sbx rm claude-fmfm-format`, after pushing anything worth keeping) so the next `sbx env run` builds it from the v3 kit

Not yet run here: the install hooks and `just ci-all` inside a sandbox built from the v3 kit (see the checklist at the end).

## Verified in the template on sbx v0.51.0 (2026-11-09, macOS / Apple Silicon)

Throwaway sandboxes created with `sbx env create` from the template's environment files (clone mode), then removed:

- **`sbx kit validate ./.sandbox/kit` passes** and `sbx env plan` resolves both environment files (launch `claude --permission-mode auto` / `codex --approve-for-me`)
- **The base changed from v2**: the built-in claude / codex kits run on Docker Hardened Images (Debian 13 trixie, aarch64, 16K pages) with no Node. Every install hook succeeds on both kits — Debian's `nodejs` / `npm` (v20.19.2) and `build-essential`, `just` 1.58.0, the MoonBit toolchain (`moon` 0.1.20261104) symlinked into `/usr/local/bin`, `moon update`, Codex CLI 0.154.0 (claude kit; bundled in the codex kit), the Codex plugin, and the Codex seed
- **`just ci`, `just ci-all` and `just target=native test` pass** in both sandboxes (the template's 5 tests on js and native)
- **The CloudFront host changed.** Current `moon` downloads package archives straight from `d251robtodj7m8.cloudfront.net` (no redirect through `download.mooncakes.io`, which now answers 404 for those paths); the previous `d15l9c1mnzh3r.cloudfront.net` no longer resolves. Until the kit was updated, `moon info` failed with `403 Forbidden` from the policy proxy (body `Approval required for d251robtodj7m8.cloudfront.net:443.`)
- **The built-in codex kit seeds `~/.codex/config.toml` first** (`approval_policy = "never"`, `sandbox_mode = "danger-full-access"`), so the kit's seed is skipped there and `--approve-for-me` is the only guard
- **git identity is not inherited** (`user.name` unset in the VM)

Measured on the same sbx version in sibling templates (same kit structure): the launch override shows in `ps` with no bypass flag, a secret registered after creation applies immediately, `sbx env rm` removes the sandbox's secrets and git remote, `~/.claude/skills` is a read-only mount, `additionalWorkspaces` does not expand `~`, and the built-in opencode kit (`agent-context@1`) cannot compose with this kit.

## Carried over from the v2 era (2026-10, not re-measured on v3)

- `gh` API calls and HTTPS `git push` go through header injection (`format: "token %s"`). The host's `origin` is mirrored as-is; when it is an SSH URL (`git@github.com:...`) the push fails (no key in the VM), so push to the HTTPS URL instead — in the agent context
- Docker builds (`dev` / `prod` targets) work with the per-sandbox daemon
- The native build prints a `-Wunused-result` warning from `moonbitlang/async`'s C stub; harmless
- `moon` works through a symlink (checked with only `~/.moon/bin/*` symlinks on a minimal `PATH`); the installer only edits the rc file of `$SHELL`, which non-interactive agent shells never read — why the symlink step exists
- Running `pkill -f <pattern>` inside the VM matches the caller's own shell and kills it
- Subscription auth was kept when the agent was launched through `sbx exec`; OAuth tokens in `~/.claude/.credentials.json` are sentinels

## Not verified

Update the kit and this section as these get answered.

1. **Subscription auth through `sbx env run`** — that Claude Max / ChatGPT sessions work with no re-login (the checks above stopped at the launch command)
2. **Real GitHub round-trip on v3** — `gh api user` with a real PAT, and `git push` over HTTPS from the VM
3. **Further host changes** — the CloudFront distribution has changed once; GitHub release assets may also redirect to a host outside the allowlist. A denial names the host — add it to `install` and/or `runtime`
4. **Inside the codex sandbox, paths that start `codex` without `--approve-for-me`** (and so under the codex kit's YOLO seed)

## Host trial checklist

1. `sbx version` (v0.51.0+), `sbx login`
2. `sbx kit validate ./.sandbox/kit`, `sbx env plan ./.sandbox/claude-auto`, `sbx env plan ./.sandbox/codex-approve`
3. `sbx env run ./.sandbox/claude-auto`: starts on subscription auth without asking to log in again. Inside the VM: `git remote -v` and `ls /run/sandbox/source` show clone mode, and `ps -eo args | grep -E '^claude'` shows no bypass flag
4. `sbx secret set github --sandbox <sandbox-name>` then `sbx secret ls` — the scope is the sandbox, not global
5. In the VM: `command -v moon just node cc` all resolve; `moon version --all`; `ls -l /usr/local/bin/moon` points into `/home/agent/.moon/bin`
6. In the VM: `just ci-all` (fmt/info checks, js and native tests). `git status` stays clean afterwards — `_build/` and `.mooncakes/` are gitignored
7. `claude plugin list` shows `codex@openai-codex`; `cat ~/.codex/config.toml` ends with the workspace's `[projects."…"]` entry
8. `gh api user` succeeds while `echo "$GH_TOKEN"` prints a sentinel. Also `git ls-remote` and `git push --dry-run`
9. Audit `sbx policy ls`. `curl` to a domain outside the allowlist returns `Approval required for …`; `moon update` and a cold `moon check` (after `rm -rf .mooncakes`) are not refused
10. Codex the same way as 3 (`sbx env run ./.sandbox/codex-approve` → `codex --approve-for-me`), and whether ChatGPT subscription auth survives
11. Leave and run `sbx env run` again: reconnects without re-running install. `sbx env rm` and run: install runs again
12. Commit in the VM (set the git identity first) and `git push` — it reaches GitHub. From the host, `git fetch sandbox-<sandbox-name>` retrieves it as well

## Criteria for removing agents from the devcontainer (resolved)

Resolved 2026-10: after running in daily use on sbx, the Dev Container was removed entirely (not just shrunk), together with the pass-cli layer. The original criteria, kept for the record:

- The everyday task set (tests on both targets, gh / PR operations, unattended Codex delegation) has run on sbx for 2–4 weeks without falling back to the devcontainer
- Every pass-cli use case (gh, git push, task API keys) is covered by credential injection
- The removal scope is settled: the agent install block in `post-create.sh`, the pass-cli layer in the `Dockerfile`, the auth volumes in `.devcontainer/compose.yaml`, `codex-config.toml`, `pass-relogin`, and the pass-cli documentation
