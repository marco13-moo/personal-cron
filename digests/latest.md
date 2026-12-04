# Open-source issue digest — 2026-12-04

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [Confusing dependency behavior when a oneshot unit finished too quickly](https://github.com/systemd/systemd/issues/45277) — updated 2026-12-04T16:55:45Z
- [resolved does not work on Cross Country WiFi because of EDNS](https://github.com/systemd/systemd/issues/45276) — updated 2026-12-04T16:34:42Z
- [Selectively passing environment variables to user services](https://github.com/systemd/systemd/issues/45220) — updated 2026-12-04T13:28:11Z

## containerd/containerd

- [Implement `aggregated` snapshotter to allow automatically switching snapshotters depending on image types and annotations](https://github.com/containerd/containerd/issues/14714) — updated 2026-12-04T15:40:26Z
- [erofs (snapshotter & differ): support running in user namespaces](https://github.com/containerd/containerd/issues/14712) — updated 2026-12-04T12:56:34Z
- [`RELEASES.md`: patched releases should be auto-updated via GHA workflow](https://github.com/containerd/containerd/issues/14700) — updated 2026-12-04T09:32:25Z

## omacom/omarchy

- [Lock screen (lockscreen app / quickshell) crashes with SIGSEGV when plugging in an external USB-C monitor while locked, leaving session unrecoverable without reboot](https://github.com/omacom/omarchy/issues/21672) — updated 2026-12-04T16:56:56Z
- [SUPER+O (window-pop) opens window larger than screen at non-1x scale](https://github.com/omacom/omarchy/issues/9699) — updated 2026-12-04T16:53:11Z
- [Quickshell SIGSEGV in QIcon::pixmap → QPlatformPixmap::fromFile on QQuickPixmapReader thread when tray items register at login](https://github.com/omacom/omarchy/issues/16176) — updated 2026-12-04T16:50:56Z

## microsoft/vscode

- [Inbox mode: use a date and time picker for custom Snooze](https://github.com/microsoft/vscode/issues/352026) — updated 2026-12-04T16:57:18Z
- [Allow renaming or moving a project folder while persisting history for Copilot chats (re-file of #313970)](https://github.com/microsoft/vscode/issues/332166) — updated 2026-12-04T16:51:19Z
- [Windows remote (tunnel / Remote-SSH): the extension host can never reconnect; it exits or loops every 20 s](https://github.com/microsoft/vscode/issues/352022) — updated 2026-12-04T16:49:08Z

## google/googletest

- [[Bug]: --gtest_flagfile fails on POSIX hosts when the flagfile has CRLF (\\r\\n) line endings](https://github.com/google/googletest/issues/5192) — updated 2026-12-03T11:18:17Z
- [[FR]: Add support for VxWorks 7](https://github.com/google/googletest/issues/5074) — updated 2026-12-02T15:58:45Z
- [[FR]: Please title this feature request](https://github.com/google/googletest/issues/5190) — updated 2026-12-01T23:42:47Z

## facebook/react

- [Proposition about onInput/onChange](https://github.com/react/react/issues/19150) — updated 2026-12-04T00:31:07Z
- [[Compiler Bug]: mutation of a state object's nested member, reached through a shallow copy, is not detected](https://github.com/react/react/issues/37316) — updated 2026-12-03T20:09:48Z
- [Bug: https://github.com/react/react/releases/tag/v19.3.1](https://github.com/react/react/issues/38542) — updated 2026-12-03T18:15:50Z

## openai/openai-python

- [`parse(to=...)` raises AttributeError on endpoints with a post-parser (embeddings, chat.completions.parse)](https://github.com/openai/openai-python/issues/4338) — updated 2026-12-03T08:33:35Z
- [`parse()` / `pydantic_function_tool()` send `name: "Page[Item]"` for a parameterized generic pydantic model, outside the documented name pattern](https://github.com/openai/openai-python/issues/4023) — updated 2026-12-03T02:38:00Z
- [Parsed Chat Completions emit false serialization warnings and fail with `warnings="error"`](https://github.com/openai/openai-python/issues/4287) — updated 2026-12-03T02:37:58Z

## nasa/openmct

- [Time Conductor should allow a fixed start time in realtime mode](https://github.com/nasa/openmct/issues/8471) — updated 2026-11-28T20:55:44Z
- [Enhance plots when "small"](https://github.com/nasa/openmct/issues/8454) — updated 2026-11-28T14:21:26Z
- [Question about the fail-fast setting in your workflow](https://github.com/nasa/openmct/issues/8475) — updated 2026-11-26T09:16:45Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [Feature: Add Workflow for Manual Version Bumps](https://github.com/tensorflow/tensorflow/issues/130955) — updated 2026-12-04T06:49:45Z
- [float32 tf.matmul on rank-3 tensors returns wrong, nondeterministic results on CPU (oneDNN) for batch 2-16 and contraction >= 20000](https://github.com/tensorflow/tensorflow/issues/129498) — updated 2026-12-03T22:11:32Z
- [[Documentation] Clarify supported input dtypes for reduce_logsumexp](https://github.com/tensorflow/tensorflow/issues/130729) — updated 2026-12-03T15:56:29Z

## rust-lang/rust

- [Using -C prefer-dynamic on Apple lipo-able targets results in mismatched libstd load commands](https://github.com/rust-lang/rust/issues/166660) — updated 2026-12-04T16:58:24Z
- [Wrong URL for release notes entry "[MaybeUninit<T>; N]: From<MaybeUninit<[T; N]>>" in Stabilized APIs of 1.95.0](https://github.com/rust-lang/rust/issues/167052) — updated 2026-12-04T16:57:12Z
- [Comparing empty slices calls `memcmp/bcmp` on dangling pointers is ~60x slower on x86-64 glibc >= 2.35 with AVX-512](https://github.com/rust-lang/rust/issues/167068) — updated 2026-12-04T16:52:38Z

## nodejs/node

- [Android arm64 cross-build fails with current main and NDK r29](https://github.com/nodejs/node/issues/65771) — updated 2026-12-04T16:01:39Z
- [node:internal/inspector/network_http: `TypeError: Missing dataLength` in event when response uses `setEncoding()`](https://github.com/nodejs/node/issues/66551) — updated 2026-12-04T15:49:01Z
- [net: listening on a BoundSocket ignores signal](https://github.com/nodejs/node/issues/67855) — updated 2026-12-04T13:58:23Z

## golang/go

- [os: Process.Signal racing Process.Release can call kill(-1, sig) in PID mode](https://github.com/golang/go/issues/83341) — updated 2026-12-04T16:59:47Z
- [cmd/link: findfunctab costs 320 bytes per function on wasm](https://github.com/golang/go/issues/83693) — updated 2026-12-04T16:55:31Z
- [security: fix CVE-2026-97048](https://github.com/golang/go/issues/83243) — updated 2026-12-04T16:51:15Z

## llvm/llvm-project

- [Create a #floating-point-wg Discord channel](https://github.com/llvm/llvm-project/issues/248981) — updated 2026-12-04T16:57:49Z
- [[libc][math][lean4] Verified libc math](https://github.com/llvm/llvm-project/issues/248133) — updated 2026-12-04T16:51:11Z
- [[fuzzer-found] [mlir][linalg] batch_reduce_matmul silently miscompiles cast_unsigned by sign-extending operands](https://github.com/llvm/llvm-project/issues/248974) — updated 2026-12-04T16:45:51Z

## mozilla/gecko-dev

_No qualifying open issues._
