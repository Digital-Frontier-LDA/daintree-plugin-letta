# Letta (Daintree plugin)

Registers the [Letta Code CLI](https://github.com/letta-ai/letta-code) (`@letta-ai/letta-code`) as the named agent **Letta Code** in Daintree. It is a static, user-scope plugin: one `agent:register` contribution, a monochrome icon, and no compiled entry point.

## What it does

The agent launches the `letta` binary from `PATH` (falling back to the npm prefix that `@letta-ai/letta-code` installs to). Two launch shapes:

- **Bare** — `letta`. The interactive TUI. The vendor's own help describes this as "Resume last conversation for this project" (`src/index.ts:166` of the pinned source): it opens the last-used agent for the project directory, or the vendor's selector / fresh-start flow. The plugin does **not** declare Daintree session recovery for this launch: `--resume` opens the vendor's interactive selector (`src/cli/args.ts:41-45`) and no reliable machine-readable session identity is captured from this source-only wave.
- **With a prompt** — `letta -p <prompt>`. The one-shot headless mode ("One-off prompt in headless mode", `src/index.ts:173`): it answers and exits. Both Daintree prompt forms project this, because a bare positional argument is rejected in non-headless mode — `if (command && !isHeadless)` errors out with `Unknown command or argument` (`src/index.ts:860-864`), while a positional with `-p` is consumed as the prompt (`src/headless.ts:633-643`). `-p` is the selected documented one-shot form for the prompt; `--run` is also accepted by the vendor as the one-shot boolean flag (`src/cli/args.ts:121`, `src/cli/startup-mode.ts:6-7`) but is not projected.

## What it deliberately does not declare

- **No `resume` block** — Daintree recovery is not declared until the CLI's identity capture is verified; the bare default is the vendor's last-used agent's default conversation, never an exact pane-level resume.
- **No `detection` block** — no output-pattern regexes are claimed.
- **No `permissionBypassArgs`** — the vendor's `--yolo` (`src/cli/args.ts:156`) exists but is a permission-mutating flag; nothing here auto-approves.
- **No agent-creating flags** — `--new-agent` (`src/cli/args.ts:47-51`), `--agent` (`src/cli/args.ts:66-70`) and `--conversation` (`src/cli/args.ts:46`) are absent from every argument list.
- **No install, provider, MCP or settings declarations** — `packages.npm` is passive discovery only (existence checks; never installs or updates).

## Repository layout

| Path | Purpose |
| --- | --- |
| `plugin.json` | The manifest (user scope — no `scope` key). |
| `icons/letta.svg` | Original monochrome 24×24 agent icon (custom SVG, plugin-local). |
| `README.md` | This file; kept in the proposed source archive for attribution. |
| `EVIDENCE.md` | Source pins and line-level evidence for every claim in the manifest. Excluded from the archive surface. |
| `fixtures/launch-v1.json` | Inert `schemaVersion 1` data separating the manifest projection, the native source semantics, and offline-held inputs. Excluded from the archive surface. |
| `.dntrignore` | Keeps `EVIDENCE.md` and `fixtures/` out of the proposed archive surface. |

## Building and validating

This draft wave is static-only: no archive is produced, and the manifest was authored against the pinned Daintree plugin schema (`plugin.json` `$schema`, commit `65dbea3a…`) and the pinned Letta Code source (`EVIDENCE.md`, `@letta-ai/letta-code@0.34.98`). Validate with the Daintree `plugin.validate` command against disposable user-scope copies of the manifest and SVG; never load or activate this draft. There is no build step and no `main`.

Live behavior (startup auto-update check, credential gates, backend selection) is recorded in `EVIDENCE.md` as held pending live verification.
