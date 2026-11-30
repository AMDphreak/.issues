---
title: "spawnInRegion and spawnMessaging allocate MessageBox, closure, and Thread on caller's private heap"
repository: dlang-supplemental/tgc
issue_number: 10
url: https://github.com/dlang-supplemental/tgc/issues/10
submitted: 2026-11-30
status: submitted
media: none
---

`spawnInRegion` (and therefore `spawnMessaging`) only calls `region.attach()` before calling `std.concurrency.spawn`, rather than entering the region with `auto s = region.enter()`. As a result, the shared `MessageBox`, `Mutex`, `Condition`, closure, and `Thread` allocated by `std.concurrency._spawn` on the calling thread land on the caller's private heap instead of the region.

## Affected code

- `source/tgc/concurrency.d`:
  - Doc example (lines 12–17)
  - `spawnInRegion()` (lines 70–74)
  - `spawnMessaging()` (lines 77–80)

## Failure scenario

1. Following the doc example in `source/tgc/concurrency.d`:
   ```d
   auto tid = spawnMessaging(&worker); // called outside enterMessaging()
   ```
2. Inside Phobos `std.concurrency._spawn`, the **calling** thread allocates `auto spawnTid = Tid(new MessageBox);` (which itself allocates `new Mutex` and `new Condition`), `thisTid`'s `MessageBox` (on first use), the `&exec` delegate closure, and `new Thread(&exec)`.
3. Because `spawnInRegion` did not redirect allocations into `region`, all of these shared objects are allocated on the caller's private heap.
4. If the caller later exits while the spawned thread continues running and receiving messages from a third thread (or drops its reference to `tid` and collects), the caller/main heap does not scan the child thread's TLS (`thisInfo.ident`) or the third thread's stack — freeing the child's live `MessageBox` while it is in use.
5. Existing tests in `test/tgc_regions.d` (lines 316–317, 359–361) masked this because they happened to call `spawnMessaging` inside `auto s = enterMessaging();`.

## Suggested fix

Replace `region.attach();` in `spawnInRegion` with `auto s = region.enter();` so all `std.concurrency._spawn` allocations (`MessageBox`, `Mutex`, `Condition`, closure, `Thread`, and caller `thisTid` mailbox) are placed in `region`.
