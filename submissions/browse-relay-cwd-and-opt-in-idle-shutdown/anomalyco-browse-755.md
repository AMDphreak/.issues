---
title: "relay: set current_dir to state dir when spawning browse serve, and add opt-in idle shutdown"
repository: anomalyco/browse
issue_number: 755
url: https://github.com/anomalyco/browse/issues/755
submitted: 2026-12-25
status: submitted
media: none
---

When `browse` spawns its detached `browse serve` relay on demand, it inherits whatever working directory the calling process happened to be in and keeps that directory pinned across restarts (including auto-update restarts). Because PR #330 removed idle self-shutdown, that directory can stay locked indefinitely on Windows and cause local process docks/service managers to attribute `browse.exe` to an unrelated project folder.

## 1. Set `current_dir` when spawning `browse serve`

In `rust/crates/browse/src/relay.rs`, `relay_command()` carefully calls `command.env_clear()` to avoid leaking caller API keys, but it never calls `command.current_dir(...)`.

### Observed impact

On Windows, a relay spawned while working inside a multi-repo org root (`Z:\code\github.com\dev-centr`) kept that directory as its process `cwd` across four consecutive auto-update restarts (`0.4.0` → `0.5.0` → `0.5.1` → `0.5.2`) over nearly two weeks with zero active tabs. That causes two real problems:

- Windows holds a handle on the inherited folder, blocking renames or cleanups of an unrelated directory.
- Local service managers and dev-server docks group `browse.exe` under whichever project happened to spawn it first, instead of treating it as a machine-wide relay.

### Suggested fix

Inside `relay_command()` (and `start_in_scope` on Linux), create and set `command.current_dir(...)` to the relay's state directory (e.g., `paths.state_dir()`, falling back to the user's home directory if creation fails).

### Workaround

Manually `cd` into `~/.local/state/browse` and run `browse restart`.

## 2. Optional opt-in idle shutdown

PR #330 intentionally removed `OPENCODE_BROWSER_IDLE_SHUTDOWN_MS` so running relays stay up for hourly update/active-install checks. That default makes sense for users who want instant reconnection, but some users prefer not to keep an idle background daemon running when no tabs are open and no agent has used the browser for hours or days.

Since `browse` already persists `tabs.json` and transparently restarts the relay on demand, restoring an **opt-in** idle exit (disabled by default — e.g., `OPENCODE_BROWSER_IDLE_SHUTDOWN_MS=<ms>` or `browse set idle-shutdown <duration>`) that shuts down cleanly only when there are zero active tabs, no calls in flight, and no pending handoffs would keep PR #330's default intact while giving users an explicit low-footprint lifecycle option.

## Environment

- `browse` `0.5.2` (Windows x64, paired with Edge extension `0.5.1`)
- Verified against `anomalyco/browse` `dev` branch source (`rust/crates/browse/src/relay.rs`, `rust/crates/browse/src/serve.rs`)
