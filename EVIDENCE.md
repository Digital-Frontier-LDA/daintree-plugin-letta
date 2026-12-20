# EVIDENCE

Static, source-only evidence for `digitalfrontier.letta` v0.1.0. Everything below was obtained by direct reads of a local snapshot of the pinned release; nothing here was produced by running the CLI, by the network, or by a build.

## 1. Published identity and pins

| Fact | Value | Source |
| --- | --- | --- |
| npm package | `@letta-ai/letta-code` | snapshot `letta/package.json:2` |
| Version | `0.34.98` | snapshot `letta/package.json:3` |
| Binary | `letta` → `dist/letta.js` | snapshot `letta/package.json:9-11` |
| Source repository | `https://github.com/letta-ai/letta-code.git` | snapshot `letta/package.json:125-128` |
| Pinned release gitHead | `17026e2fb2f4b04127477230577a0d5ad11e155d` | release metadata supplied with the snapshot |
| Runtime engines | bun `>=1.3.2`, node `^22.23.4 \|\| ^24.22.1 \|\| ^26.12.1` | snapshot `letta/package.json:130-133` |
| Official CLI reference docs | `https://docs.letta.com/platform/cli/reference` | vendor documentation root for this CLI |
| Daintree plugin schema | `https://raw.githubusercontent.com/daintreehq/daintree/65dbea3a71e9cf6dc4f312cea5387f400000689e/schemas/plugin.schema.json` | pinned in `plugin.json` `$schema` (never fetched; the host validator is authoritative) |

The manifest declares `packages.npm = "@letta-ai/letta-code"` — passive discovery only (existence checks against `PATH` and the npm prefix); it installs nothing and adds no install offer.

## 2. Files compared by direct read

All seven files of the pinned source were read directly (repository paths `src/…`; in the local snapshot they sit at the snapshot's `letta/` root): `package.json`, `src/cli-entry.ts` (the 11-line bin wrapper), `src/index.ts` (the CLI entry, read in full), `src/cli/args.ts`, `src/cli/startup-mode.ts`, `src/cli/startup-flag-validation.ts` (both in full), and `src/headless.ts` (the oversized file: full targeted reads of its startup, prompt-handling, exit and turn-end sections, plus whole-file pattern scans).

## 3. Why the prompt projects to `-p TEXT` in both modes

The launch projection in `plugin.json` (`["-p", "{prompt}"]` for both `interactive` and `headless` forms, `caveat: "exits-after-reply"`) is forced by the vendor's parsing stages:

1. **Bin pre-stage** — `src/cli-entry.ts:2-10` (the published `bin` wrapper): `tryRunBrokeredMcpCall(process.argv.slice(2), process.env)` runs before anything else; a recognized brokered-MCP call exits there or rewrites `argv`, otherwise control falls through to the entry.
2. **Headless-sandbox reexec** — `src/index.ts:539`: `maybeReexecHeadlessSandbox(process.argv.slice(2))` can re-execute the process.
3. **Backend extraction** — `src/index.ts:549-554`: `extractBackendFlag` pulls `--backend`/`--backend=…` out before anything else (`src/cli/args.ts:485-514`); `src/index.ts:574-590` resolves an early backend mode for subcommands that need one.
4. **Reserved subcommand router** — `src/index.ts:591-596`: `runSubcommand(subcommandArgs)` — a recognized subcommand (`update`, `memory`, `agents`, `model`, `usage`, `computers`, `teleport`, `messages`, `mcp`, `mods`, `sandbox`, `server`, `connect`, `backend`, `setup`, `install`, `skills`, …, per the vendor help at `src/index.ts:176-224`) runs and exits before TUI/headless startup. Update aliases `upgrade`, `--update`, `--upgrade` are normalized to `update` first (`src/index.ts:103-114`).
5. **Alias preprocessing** — `src/index.ts:597-601`: `preprocessCliArgs` rewrites `--conv` → `--conversation` and `--no-extensions` → `--no-mods` and strips the internal sandbox flag (`src/cli/args.ts:438-451`), only before a `--` separator.
6. **Strict parse** — `src/index.ts:606`: `parseCliArgs(processedArgs, true)` → `node:util` `parseArgs` with `strict: true, allowPositionals: true` (`src/cli/args.ts:453-470`). An unknown option is a hard error (`src/index.ts:609-626`).
7. **Mode decision** — `src/index.ts:770`: `isHeadlessStartup(values, process.stdin.isTTY, command)` (`src/cli/startup-mode.ts:1-15`): headless iff `--prompt`/`--run` is set, or there is no positional and stdin is not a TTY. **A bare first positional forces interactive (TUI) mode** even on a pipe.
8. **Positional rejection** — `src/index.ts:860-864`: in non-headless mode any positional is fatal: `Error: Unknown command or argument "…"` + exit 1. So the TUI rejects an ordinary prompt as a positional.
9. **Headless prompt** — `src/headless.ts:633`: `let prompt = positionals.slice(2).join(" ")`; a blank positional set falls back to drained non-TTY stdin (`src/headless.ts:635-643`); still empty → `Error: No prompt provided`, exit 1 (`src/headless.ts:645-653`).

Because stage 7 sends any positional launch to TUI and stage 8 exits it with an error, the selected documented one-shot form is `letta -p "…"` — the vendor's own help: `src/index.ts:173` ("One-off prompt in headless mode (no TTY UI)") against `src/index.ts:166` (bare `letta`: "Resume last conversation for this project"). The vendor also accepts `--run` as the one-shot boolean flag (`src/cli/args.ts:121`, `src/cli/startup-mode.ts:6-7`); the projection selects `-p` as the help-documented prompt form. `-p` is a boolean headless flag (`src/cli/args.ts:116-120`); the prompt text travels as the positional that the headless handler joins (stage 9).

## 4. The `exits-after-reply` caveat, honestly

The one-shot path answers and exits: `stopReason === "end_turn"` ends the turn (`src/headless.ts:2259`), and the run completes through `exitHeadless(0, "headless_complete")` → `flushAndExit` (`src/headless.ts:2926`, `src/headless.ts:1481-1514`). The caveat is still `exits-after-reply` (not "never exits") rather than stronger wording because a mod can return a `continueMessage` from `emitHeadlessTurnEnd` and loop extra turns (`src/headless.ts:2266-2306`); and the Cloud no-wait receipt path (`--no-wait`) returns the acceptance receipt without the answer (`src/headless.ts:662-671`). Neither path is used by this manifest (no flags are declared), and the caveat field by its definition "changes nothing about the launch".

## 5. Resume, identity and cancel — held

- **`--resume` is interactive-only** and opens the vendor's selector UI (`src/cli/args.ts:41-45`, "Open agent selector UI after loading"; `src/index.ts:168`; selector flow at `src/index.ts:1486-1522`). In headless mode it is a hard error directing the user to `--conversation <id>` (`src/headless.ts:672-684`).
- **`--conversation <id>` is the explicit resume** (`src/cli/args.ts:46`; TUI path `src/index.ts:1456-1484`); it conflicts with `--agent`, `--name`, `--new-agent` and `--resume` (`src/cli/startup-flag-validation.ts:225-247`).
- **Bare default** resolves the local last-used agent (and its conversation if recorded), else pinned/global agent, else a fallback — and can create a default agent on a fresh start (`src/index.ts:1397-1668`); the conversation defaults to `"default"` (`src/index.ts:2074-2081`). It is the vendor's *last-used agent's default conversation*, **not** an exact latest-message or pane-level resume, and nothing in this source-only wave prints a machine-capturable session identity.
- **Cancellation**: the interactive TUI has no stable non-interactive cancel contract in the source read, and headless runs are one-shot.

Consequently the manifest declares **no `resume` block and no Daintree recovery semantics**. The first prompt of a fresh pane is the only hand-off the plugin claims.

## 6. What the manifest refuses to project

| Vendor capability | Source | Manifest decision |
| --- | --- | --- |
| `--new-agent` creates an agent | `src/cli/args.ts:47-51`, `src/index.ts:169` | absent from all argument lists |
| `--agent <id>` / `--name <name>` target an existing agent | `src/cli/args.ts:66-79` | absent |
| `--conversation <id>` recovery | `src/cli/args.ts:46`, `src/index.ts:1456-1484` | absent; no `resume` block |
| `--yolo` and `--permission-mode` mutate approvals | `src/cli/args.ts:134, 156`; applied at `src/index.ts:628-637` and `src/headless.ts:600-610` | **no `permissionBypassArgs`** — no automatic approval |
| `--resume` selector | `src/cli/args.ts:41-45` | absent |
| Output patterns / detection regexes | — | **no `detection` block** |
| Agent MCP / provider endpoints | — | **no `launchMcp`**, no provider settings |

## 7. Effective backend, model, effort and controls

The plugin declares **none** — it adds no flags and no settings, so the vendor's effective configuration applies:

- **Backend**: `--backend` > `LETTA_BASE_URL`/config base URL > saved preference > default cloud (`src/index.ts:789-793`, `815-826`, `src/cli/args.ts:485-514`).
- **Credentials**: headless cloud requires `LETTA_API_KEY` (`src/index.ts:965-978`); interactive cloud without credentials runs the vendor's setup flow (`src/index.ts:980-1005`).
- **Model / effort**: vendor defaults per account tier and saved preferences (e.g. `getDefaultModelForTier` at `src/index.ts:1796-1798`); no model, toolset or reasoning-effort flag is projected.
- **Desktop credential initialization** — `initializeDesktopCredentials()` runs at the top of `main()`, before help/version handling (`src/index.ts:540`); it is a source-observed live check and remains held (section 8).
- **Startup auto-update check** — `src/index.ts:652-653` (`startStartupAutoUpdateCheck`) runs on every launch; `--help` only awaits it under the vendor's test env var (`src/index.ts:657-665`), and `--version` prints `… (Letta Code)` (`src/index.ts:667-671`). This check gates any *live* confirmation of `--help`/`--version` output.

## 8. Held: Linux proof and live validation

This wave is static: every claim above is a source read of the pinned local snapshot (macOS host). **Not yet proven:** any live launch (bare TUI, `-p` one-shot, subcommand exit codes) on Linux, live `--help`/`--version` (gated by the startup auto-update check and network), live desktop-credential initialization on a real machine (`initializeDesktopCredentials()` runs before help/version handling, `src/index.ts:540`), credential-gate behavior on a real account, and `bun`/`node` runtime behavior of the published `dist/letta.js`. The fixture `fixtures/launch-v1.json` records the *projected* argv and the *source-level* expected semantics only; the projection and the schema are data, not execution, and a passing static check is not a passing launch.
