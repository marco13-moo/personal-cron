# Open-source issue digest — 2026-12-29

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [[systemd-analyze verify] Stays silent on configuration errors](https://github.com/systemd/systemd/issues/45686) — updated 2026-12-29T11:40:58Z
- [[systemd-analyze verify] warn when StartLimitIntervalSec/StartLimitBurst is unreachable](https://github.com/systemd/systemd/issues/45676) — updated 2026-12-29T10:57:58Z
- [udev: `TAGS==` fails to match parent device's sticky tags after an intervening event (regression since v253)](https://github.com/systemd/systemd/issues/45597) — updated 2026-12-29T10:57:05Z

## containerd/containerd

- [CRI config migration drops `snapshotter` when a v2 config omits the `runtimes` table](https://github.com/containerd/containerd/issues/14911) — updated 2026-12-29T14:27:48Z
- [Proposal: promote linux/loong64 to Tier 2 (release artifacts) by moving the release base image to Ubuntu 26.04 LTS](https://github.com/containerd/containerd/issues/14728) — updated 2026-12-29T12:50:21Z
- [CRI: dropping a capability written with the `CAP_` prefix is silently ignored](https://github.com/containerd/containerd/issues/14902) — updated 2026-12-29T10:07:51Z

## omacom/omarchy

- [Stranded-lock recovery never runs after a shell crash: zombies and the crash reporter count as another locker](https://github.com/omacom/omarchy/issues/17606) — updated 2026-12-29T16:22:25Z
- [4.6.0: splash hold skips NVIDIA, so the displays blank between the boot splash and Hyprland](https://github.com/omacom/omarchy/issues/21918) — updated 2026-12-29T16:14:33Z
- [`omarchy agent look theme` reports stock Starship wallpaper as unreadable on aarch64 (30 s timeout)](https://github.com/omacom/omarchy/issues/24508) — updated 2026-12-29T16:13:53Z

## microsoft/vscode

- [Open Markdown preview in a browser or save as HTML](https://github.com/microsoft/vscode/issues/336575) — updated 2026-12-29T16:29:15Z
- [Copilot subagent fails to provision MySQL instance](https://github.com/microsoft/vscode/issues/354973) — updated 2026-12-29T16:20:54Z
- [OSC52 unsupported in `code serve-web`](https://github.com/microsoft/vscode/issues/318254) — updated 2026-12-29T16:15:55Z

## google/googletest

- [[FR]: Support NO_COLOR/CLICOLOR_FORCE/FORCE_COLOR/CLICOLOR environment variables](https://github.com/google/googletest/issues/5244) — updated 2026-12-29T14:57:21Z
- [[Bug]: Digit grouping in the global C++ locale produces invalid JSON reports](https://github.com/google/googletest/issues/5241) — updated 2026-12-29T07:33:23Z
- [[Bug]: -Wunused-const-variable for kAlternatePathSeparatorString on Windows](https://github.com/google/googletest/issues/5239) — updated 2026-12-28T22:40:37Z

## facebook/react

- [Bug:](https://github.com/react/react/issues/37715) — updated 2026-12-29T07:08:01Z
- [Do i submit security issues here or at meta bug bounty platform?](https://github.com/react/react/issues/38930) — updated 2026-12-29T02:28:12Z
- [[DevTools] formatDataForPreview throws on iterables with a null prototype](https://github.com/react/react/issues/38991) — updated 2026-12-29T01:19:24Z

## openai/openai-python

- [Responses stream event parsing tries all 59 union members per event (~40µs/event, ~80ms CPU per 2k-token response)](https://github.com/openai/openai-python/issues/4445) — updated 2026-12-29T13:12:19Z
- [ChatCompletionStreamState raises AssertionError when a continuation tool_call delta explicitly serializes type=null](https://github.com/openai/openai-python/issues/4406) — updated 2026-12-29T13:10:25Z
- [Blocking I/O in the event loop in `AsyncOpenAI.live.connect()` and `realtime.connect()`](https://github.com/openai/openai-python/issues/4507) — updated 2026-12-29T13:05:12Z

## nasa/openmct

- [[BUG] Security upgrade @cloudant/couchbackup from 2.9.14 to 2.10.2 in - src/plugins/persistence/couch/package.json](https://github.com/nasa/openmct/issues/7844) — updated 2026-12-29T05:07:55Z
- [Replayed samples can hide telemetry rows](https://github.com/nasa/openmct/issues/8483) — updated 2026-12-27T08:58:36Z
- [Telemetry table takes over half a second to open when a provider returns more rows than the size hint](https://github.com/nasa/openmct/issues/8482) — updated 2026-12-20T21:50:53Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [Wheel uploads use quoted Cloud Storage paths and a double slash for nightlies](https://github.com/tensorflow/tensorflow/issues/131565) — updated 2026-12-29T16:17:34Z
- [[XLA] MirrorPad uses TF_RET_CHECK for user padding bounds, raising InternalError instead of InvalidArgumentError](https://github.com/tensorflow/tensorflow/issues/131707) — updated 2026-12-29T16:17:01Z
- [TF_TensorFromProto returns TF_OK for an empty tensor, then TF_TensorByteSize crashes](https://github.com/tensorflow/tensorflow/issues/131280) — updated 2026-12-29T14:33:44Z

## rust-lang/rust

- [[ICE]: var types encountered in structurally_relate_tys](https://github.com/rust-lang/rust/issues/168356) — updated 2026-12-29T15:48:21Z
- [[ICE]: `unsized tail of a valtree must be Slice or Str`](https://github.com/rust-lang/rust/issues/168355) — updated 2026-12-29T15:40:38Z
- [[ICE]: typeinfo: `fn_def_to_fn_ptr_coercible` called with non-fndef Binder { value: fn(), bound_vars: [] }](https://github.com/rust-lang/rust/issues/168354) — updated 2026-12-29T15:38:06Z

## nodejs/node

- [deepStrictEqual diff is unhelpful when prototype mismatches](https://github.com/nodejs/node/issues/50397) — updated 2026-12-29T15:24:14Z
- [`generatedSourceMapCache` is an unbounded strong Map: eval'd code with unique `//# sourceURL` grows the heap without limit under `--enable-source-maps`](https://github.com/nodejs/node/issues/65760) — updated 2026-12-29T14:54:24Z
- [Alpine Linux arm64 Tier 2 support](https://github.com/nodejs/node/issues/66394) — updated 2026-12-29T09:23:41Z

## golang/go

- [cmd/go, go/internal/srcimporter: source-mode importer fails to validate cgo flags and filenames](https://github.com/golang/go/issues/84458) — updated 2026-12-29T16:29:07Z
- [net/http: HTTP/2 client exceeds a lowered MAX_CONCURRENT_STREAMS after acknowledging it](https://github.com/golang/go/issues/84504) — updated 2026-12-29T16:22:10Z
- [cmd/compile: loong64 fails to compile a constant index of 2147483646 or 2147483647](https://github.com/golang/go/issues/84503) — updated 2026-12-29T16:05:15Z

## llvm/llvm-project

- [Funnel shift in 64-bit doesn't get matched to an intrinsic](https://github.com/llvm/llvm-project/issues/138334) — updated 2026-12-29T16:30:38Z
- [[fuzzer-found][mlir] One-shot bufferize rejects tosa.block_scaled tensor element type](https://github.com/llvm/llvm-project/issues/257182) — updated 2026-12-29T16:29:56Z
- [[MLIR] ROCDL `rocdl.workitem.id.z` accepts an i16 range on an i32 result and fails LLVM IR export](https://github.com/llvm/llvm-project/issues/257180) — updated 2026-12-29T16:29:05Z

## mozilla/gecko-dev

_No qualifying open issues._
