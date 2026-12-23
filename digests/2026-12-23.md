# Open-source issue digest — 2026-12-23

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [Static multicall build can't mount anything that has mount options](https://github.com/systemd/systemd/issues/45582) — updated 2026-12-23T15:26:15Z
- [OSS-Fuzz issue 599980974](https://github.com/systemd/systemd/issues/45576) — updated 2026-12-23T14:59:48Z
- [sysupdate: UKI installed to a vfat ESP can be 0 bytes after a power loss following a successful update, and a re-run then skips it as "already installed"](https://github.com/systemd/systemd/issues/45507) — updated 2026-12-23T12:47:18Z

## containerd/containerd

- [runc shim: Stats reports the init process's leaf cgroup instead of the container cgroup root](https://github.com/containerd/containerd/issues/14858) — updated 2026-12-23T08:59:35Z
- [CRI: pauseless pods](https://github.com/containerd/containerd/issues/14106) — updated 2026-12-23T02:23:33Z
- [ctr images tag without domain cannot be used crictl with "docker.io/library" prefix](https://github.com/containerd/containerd/issues/8848) — updated 2026-12-22T22:59:56Z

## omacom/omarchy

- [omarchy webapp remove / tui remove delete any same-named .desktop launcher, even one that is not a web app or TUI](https://github.com/omacom/omarchy/issues/22355) — updated 2026-12-23T15:43:36Z
- [A failed AUR build in `omarchy update` leaves its make dependencies installed (6.6 GB of CUDA on an iGPU laptop)](https://github.com/omacom/omarchy/issues/22080) — updated 2026-12-23T15:37:19Z
- [Power profile isn't switched when the charger is plugged in or unplugged while the laptop is asleep](https://github.com/omacom/omarchy/issues/24147) — updated 2026-12-23T15:30:37Z

## microsoft/vscode

- [Proposal: Add built-in language support for OverLang](https://github.com/microsoft/vscode/issues/354665) — updated 2026-12-23T15:23:09Z
- [Proposal: Add a direct view option to maximize the terminal window](https://github.com/microsoft/vscode/issues/354664) — updated 2026-12-23T15:20:16Z
- [Local GithHub Copilot harness does not receive correct tools available](https://github.com/microsoft/vscode/issues/343754) — updated 2026-12-23T15:19:07Z

## google/googletest

- [::testing::Test::RecordProperty adding child elements instead of testcase attributes in the output XML](https://github.com/google/googletest/issues/2989) — updated 2026-12-23T13:12:11Z
- [[Bug]: CMake ignores explicit CMAKE_CXX_EXTENSIONS=ON](https://github.com/google/googletest/issues/5215) — updated 2026-12-23T04:26:24Z
- [[Bug]: EXPECT_FATAL_FAILURE (et al) fail to compile when types have multiple template arguments](https://github.com/google/googletest/issues/4740) — updated 2026-12-19T17:47:05Z

## facebook/react

- [Bug: State update made during render is lost when an earlier same-value setState is still queued at a different priority](https://github.com/react/react/issues/37967) — updated 2026-12-23T15:06:19Z
- [[Compiler Bug]: Invariant on an optional call with arguments, or an optional string key, inside try/catch](https://github.com/react/react/issues/38912) — updated 2026-12-23T12:12:39Z
- [Bug: hydration restart storm — a root that suspends during hydration re-renders thousands of times when `useDeferredValue(value, initialValue)` is mounted](https://github.com/react/react/issues/37682) — updated 2026-12-23T11:06:47Z

## openai/openai-python

- [Blocking I/O in the event loop in `AsyncOpenAI.live.connect()` and `realtime.connect()`](https://github.com/openai/openai-python/issues/4507) — updated 2026-12-22T15:00:54Z
- [Assistants streaming: tool-call created/done lifecycle breaks across run steps; get_final_run_steps() returns stale in_progress steps](https://github.com/openai/openai-python/issues/4542) — updated 2026-12-22T06:15:05Z
- [Allow callers to omit `strict` and `parameters` from `FunctionToolParam`](https://github.com/openai/openai-python/issues/4350) — updated 2026-12-21T21:38:31Z

## nasa/openmct

- [Telemetry table takes over half a second to open when a provider returns more rows than the size hint](https://github.com/nasa/openmct/issues/8482) — updated 2026-12-20T21:50:53Z
- [Plan views crash when sourceMap names missing data keys](https://github.com/nasa/openmct/issues/8428) — updated 2026-12-19T12:59:40Z
- [Add a "Copy Selected (Tab)" and "Copy Selected (CSV)" right click option for selected rows.](https://github.com/nasa/openmct/issues/8458) — updated 2026-12-19T12:56:38Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [After installing miniconda on Ubuntu under WSL2 and using pip to install TensorFlow in the virtual environment, I can't get GPU acceleration to work properly.](https://github.com/tensorflow/tensorflow/issues/117916) — updated 2026-12-23T14:24:04Z
- [tf.image.total_variation` computes differences and sums in the input dtype, returning wrapped (possibly negative) results for `int8`](https://github.com/tensorflow/tensorflow/issues/131634) — updated 2026-12-23T13:26:10Z
- [tf.nn.depthwise_conv2d_backprop_input (and NCHW backprop_filter) accumulate in raw Eigen::half/bfloat16 instead of PseudoHalfType<T>::Type, causing -inf overflow and 39%–92% gradient stagnation on GPU](https://github.com/tensorflow/tensorflow/issues/131628) — updated 2026-12-23T10:16:31Z

## rust-lang/rust

- [rustdoc: ICE on contradicting `*Fn*` bounds on inlined cross-crate re-exported items](https://github.com/rust-lang/rust/issues/168121) — updated 2026-12-23T15:15:50Z
- [GATs: Decide whether to have defaults for `where Self: 'a`](https://github.com/rust-lang/rust/issues/87479) — updated 2026-12-23T15:07:02Z
- [ICE: rustdoc: Cannot turn `UnevaluatedConst` into `AliasTy`](https://github.com/rust-lang/rust/issues/125128) — updated 2026-12-23T15:04:35Z

## nodejs/node

- [fs: glob drops matches when patterns overlap](https://github.com/nodejs/node/issues/68545) — updated 2026-12-23T10:19:36Z
- [Reopen of: Problems with cooperation between http and pipeline/"for await"](https://github.com/nodejs/node/issues/49429) — updated 2026-12-23T02:09:59Z
- [--preserve-symlinks-main not respected when using --require and --inspect-brk together](https://github.com/nodejs/node/issues/44856) — updated 2026-12-23T01:37:51Z

## golang/go

- [go/types, types2: panic on a cycle through a generic type's method signature](https://github.com/golang/go/issues/84303) — updated 2026-12-23T15:46:47Z
- [x/image/tiff: 16-bit paletted image truncates pixel indices before palette bounds check](https://github.com/golang/go/issues/84316) — updated 2026-12-23T15:41:30Z
- [x/image/vector: Rasterizer.LineTo panics with integer divide by zero on wide out-of-bounds coordinates](https://github.com/golang/go/issues/84315) — updated 2026-12-23T15:40:59Z

## llvm/llvm-project

- [Request Triage Access For lin334141-cell](https://github.com/llvm/llvm-project/issues/247731) — updated 2026-12-23T15:47:32Z
- [[PowerPC] Crash in LowerROTL for a variable-amount rotate of `<1 x i128>`](https://github.com/llvm/llvm-project/issues/243709) — updated 2026-12-23T15:44:53Z
- [[AMDGPU] SIPreEmitPeephole removes the execz skip around an MFMA, which ignores EXEC](https://github.com/llvm/llvm-project/issues/255500) — updated 2026-12-23T15:44:12Z

## mozilla/gecko-dev

_No qualifying open issues._
