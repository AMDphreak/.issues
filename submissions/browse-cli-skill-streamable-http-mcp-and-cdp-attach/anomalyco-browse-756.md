---
title: "feat(setup, relay): CLI + SKILL.md install mode, Streamable HTTP /mcp on the relay, and optional Chromium DevToolsActivePort attach"
repository: anomalyco/browse
issue_number: 756
url: https://github.com/anomalyco/browse/issues/756
submitted: 2026-12-25
status: submitted
media: none
---

`browse` already has a very lean native Rust relay (~6.5 MB private RAM on Windows), a full direct CLI, and stateless MCP `2026-07-28` + SEP-2640 `skill://browse/SKILL.md` support. However, `browse install` still configures every coding agent to spawn a persistent stdio `browse mcp` subprocess. Adding a CLI + `SKILL.md` install mode, exposing Streamable HTTP `/mcp` directly on the relay, and supporting optional Chromium `DevToolsActivePort` direct attach would remove stateful stdio proxy overhead and expand session-attachment choices.

## 1. Add a CLI + `SKILL.md` install mode (`browse install --mode skill`)

Shell-capable coding agents (OpenCode, Claude Code, Codex, Cursor, Antigravity, etc.) already discover Agent Skills (`~/.agents/skills/`, `~/.config/opencode/skills/`, `~/.claude/skills/`) and can invoke `browse <tool> --tab <id>` directly against the shared local HTTP relay API.

Right now, `browse install` (`rust/crates/browse/src/install.rs`) only installs stdio `browse mcp` server entries. That exposes host harnesses to stdio MCP subprocess multiplication and leak bugs across sessions/workspaces (for example, `anomalyco/opencode#37844`, `#50363`, and `#71963`), and it incurs upfront MCP schema overhead on clients that haven't adopted SEP-2640 yet.

Since `browse-relay` already maintains `skill-plain.md`, `skill-execute.md`, and `skill-rules.md` and exposes `GET /skill`, adding an install mode such as `browse install --mode skill` (similar to `@playwright/cli install --skills`) could install a concise `SKILL.md` covering CLI usage (`browse navigate`, `browse snapshot`, `browse click`, `browse handoff`, `browse execute`, `browse tabs close`) with zero per-agent MCP child processes.

## 2. Expose stateless Streamable HTTP MCP (`2026-07-28`) directly at `POST /mcp` on the relay

`browse mcp` (`rust/crates/browse/src/mcp.rs`) is already a thin, stateless forwarder over the relay's HTTP endpoints (`/instructions`, `/tools`, `/tools/call`, `/events/handoff`), speaking both `2026-07-28` (`server/discover` + per-request `_meta` envelope) and legacy MCP revisions.

Serving `POST /mcp` (Streamable HTTP) directly in `rust/crates/browse-relay/src/serve.rs` (authenticated with the existing bearer token) would let HTTP-capable MCP clients connect straight to the single shared relay process — eliminating per-session/per-client `browse mcp` stdio proxy processes entirely while keeping the exact same `2026-07-28` contract and optional SSE/event streaming.

## 3. Optional Chromium `DevToolsActivePort` (`chrome://inspect/#remote-debugging`) direct driver

Chrome 144+ supports native user-approved remote debugging via `chrome://inspect/#remote-debugging` (`<UserDataDir>/DevToolsActivePort`), which tools like `chrome-devtools-mcp --autoConnect` and Playwright (`connectOverCDP` / `playwright-cli --cdp-endpoint=chrome`) use to attach to a live, logged-in profile without an extension or always-on WebSocket listener.

`browse-relay` already models direct protocol drivers via `TabTransport::Direct` (used for Firefox WebDriver BiDi and Electron CDP attachment per #484). Adding an optional Chromium `DevToolsActivePort` driver behind that same abstraction would give Chrome 144+ users an extension-free option when desired, while keeping the extension mode as the primary co-op sandbox (isolated agent tab groups, explicit lent-tab boundary, and the `Continue` handoff UX).

## Environment

- `browse` `0.5.2` (Windows x64, paired with Edge extension `0.5.1`)
- Verified against `anomalyco/browse` `dev` branch source (`rust/crates/browse/src/mcp.rs`, `rust/crates/browse/src/install.rs`, `rust/crates/browse-relay/src/serve.rs`)
