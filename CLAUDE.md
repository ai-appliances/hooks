# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`@ai-appliances/hooks` — a published npm package (Node ≥18, ESM) that connects **AI Desktop Buddy** (the marketing name for the `the-box` smart-speaker hardware) to a local AI coding tool. It installs hooks into the tool's config so the physical device shows a matching facial expression (thinking/busy/waiting/idle/celebrate) as the assistant works. This is a pure client — all device-side logic (pairing, auth, emotion dispatch) lives in `the-box/firmware/main/http_server.c`.

```bash
npx @ai-appliances/hooks setup   # discover device, pair, install hooks for a tool
npx @ai-appliances/hooks status  # check device connectivity
npx @ai-appliances/hooks reset   # clear pairing + local config
```

No test suite, no linter/formatter configured — match existing style by hand.

## Architecture

- `src/lib/discover.js` — finds the device via mDNS (`aibox.local`), falls back to asking the user for an IP.
- `src/lib/device.js` — thin fetch wrappers around the device's HTTP API: `POST /pair/request`, `POST /pair/verify`, `POST /pair/reset`, `GET /status`. **This is the client side of `the-box`'s pairing flow** — see `the-box/CLAUDE.md`'s "Pairing hardening" section for the security constraints on the other end (5-attempt PIN lockout, etc.) before changing anything here that touches retry/timing behavior.
- `src/lib/config.js` — persists `{ ip, token }` to `~/.ai-appliances/config.json` (not `~/.claude/`, since this tool is meant to support multiple AI tools, not just Claude Code).
- `src/adapters/*.js` — one file per supported AI tool, each exporting a `write<Tool>Hooks(ip, token)` that wires up that tool's native hook/config mechanism to call the device's `POST /emotion` endpoint (`X-AI-Appliances-Token` header) at the right lifecycle events.
  - `claude-code.js` is the only implemented adapter — it merges hook entries into `~/.claude/settings.json` (`UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`), matching on the `X-AI-Appliances-Token` marker or the device IP so re-running setup doesn't duplicate entries. Every hook command is `curl ... || true` — **never let a hook fail the actual tool call** if the device is offline/unreachable.
  - `codex.js`, `opencode.js` are stubs (`throw new Error('... not yet implemented')`) — `bin/setup.js`'s `TOOLS` list marks them "(coming soon)" and refuses to select them.
- `bin/setup.js` — the CLI entry point (`package.json`'s `bin.ai-appliances-hooks`); interactive prompts for tool selection, device discovery/IP entry, and the pairing PIN.

## Cross-repo link: `the-box`

This package is the only consumer of `the-box/firmware/main/http_server.c`'s HTTP API from a developer's machine (as opposed to `voice-backend`, which the device calls, not the other way around). If you change the pairing flow, endpoint paths, request/response shapes, or header names on the `the-box` side, this package breaks silently until updated to match — there's no shared schema or generated client between them, just parallel hand-written HTTP calls. Check both repos' `CLAUDE.md` when touching either side.

## Publishing

`.github/workflows/npm-publish.yml` publishes to npm as `@ai-appliances/hooks` (`publishConfig.access: "public"` in `package.json`). Bump `package.json`'s `version` before tagging/releasing — no changelog automation exists.
