# bash-slice

A Pi extension that compresses large `bash` / `powershell` output to **head + interesting lines + tail**, so long build logs and test runs stop eating tokens — while the full text stays on disk.

## The problem

Pi already truncates long output and writes the full text to `details.fullOutputPath`. Two things still go wrong:

- The first N lines usually do not contain the conclusion. The failing assertion is on line 380, which the model never sees, so it re-greps the whole thing.
- `structuredContent.output` keeps a second full copy. Slicing only `content[*].text` saves nothing, because that copy enters the context too.

This extension slices both, and treats "the original is on disk" as a hard floor: when `fullOutputPath` is available the footer states the path.

## Rules (fixed, not data-dependent)

| Item | Value |
|---|---|
| Trigger | more than 120 lines **or** more than 8192 bytes |
| Minimum saving | at least 15%, otherwise the text is returned unchanged |
| Kept | first 40 lines + last 60 lines + up to 40 middle lines matching the error regex |
| Error regex | `error`, `fail(ed\|ure\|ing)?`, `fatal`, `exception`, `panic`, `traceback`, `segfault`, `denied`, `refused`, `unhandled`, `timed? ?out`, `crashed`, `warn(ing)?`, plus the Chinese equivalents 错误 / 失败 / 异常 / 超时 / 警告 / 未找到 / 不存在 |
| Cleaning | ANSI colour and cursor sequences stripped; progress lines with `\r` keep only the last refresh |
| Idempotent | text already carrying the `…[省略 ` marker passes through untouched |

Kept lines are annotated with their original line numbers; the footer reports total lines, bytes, and the saving ratio.

## Install

```bash
pi install git:github.com/QUNIXNG/bash-slice
```

Or copy `bash-slice.ts` into `~/.pi/agent/extensions/` and run `/reload`.

## Commands

| Command | Effect |
|---|---|
| `/slice status` | on/off, triggers this session, bytes saved, last run's stats |
| `/slice on` / `off` | toggle, persisted in the state file |
| `/slice selftest` | checks the pure functions and the hook wiring, lists every failure |

Enabled by default. A silent self-test runs on every `session_start` (microseconds); a notification appears only when it fails **and** the failure signature differs from last time, so upgrading Pi needs no manual check. The marker clears itself once healthy.

State file: `~/.pi/agent/lib/bash-slice/state.json`, override with `BASH_SLICE_STATE`.

## Why a single file

`/reload` only reloads entry files under `extensions/`; anything they `import` from `lib/*.mjs` stays cached by jiti. Measured: the entry reloaded (the `/slice status` counter reset) while an edited footer string in `lib` did not change. Merging everything into one file makes `/reload` sufficient again.

## Requirements

- A Pi / PiDeck extension runtime.
- The `@earendil-works/pi-coding-agent` extension API (`isBashToolResult`, `isPowerShellToolResult`). No other runtime dependency.

## Version

Current `v0.1.2`. See [Releases](https://github.com/QUNIXNG/bash-slice/releases).

## License

No license declared. Open an issue describing your use case before reusing.
