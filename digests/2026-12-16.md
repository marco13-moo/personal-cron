# Open-source issue digest — 2026-12-16

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [Easily Reduce maintenance burden. Un-vendor data in hwdb?](https://github.com/systemd/systemd/issues/44626) — updated 2026-12-16T01:27:46Z
- [[systemd-imds]: add `--stream` to answer many lookups over one connection](https://github.com/systemd/systemd/issues/45453) — updated 2026-12-15T23:45:26Z
- [sysupdate: support manifest verification for regular-file](https://github.com/systemd/systemd/issues/45448) — updated 2026-12-15T17:34:51Z

## containerd/containerd

- [CI: cover some unit tests in UserNS (notably snapshotters, differs, `pkg/archive`, ...)](https://github.com/containerd/containerd/issues/14780) — updated 2026-12-16T03:15:59Z
- [CRI: pauseless pods](https://github.com/containerd/containerd/issues/14106) — updated 2026-12-15T22:57:23Z
- [Implement `aggregated` snapshotter to allow automatically switching snapshotters depending on image types and annotations](https://github.com/containerd/containerd/issues/14714) — updated 2026-12-15T20:54:16Z

## omacom/omarchy

- [HP OmniBook 5 14-he0 (X1P42100): boot hangs on SPSS TPM after switching to Edge (black screen)](https://github.com/omacom/omarchy/issues/23354) — updated 2026-12-16T03:29:06Z
- [4.6.0-rc2: M2 Air J413 selects fw27 device tree on OS firmware 13.5, leaving built-in trackpad unavailable](https://github.com/omacom/omarchy/issues/21139) — updated 2026-12-16T03:11:35Z
- [Agents panel: a new DeepSeek API key is ignored when pi still has one](https://github.com/omacom/omarchy/issues/23404) — updated 2026-12-16T02:47:51Z

## microsoft/vscode

- [VSCode Crashed](https://github.com/microsoft/vscode/issues/315630) — updated 2026-12-16T03:29:21Z
- [Earlier image attachment becomes inaccessible and blocks subsequent text-only messages](https://github.com/microsoft/vscode/issues/353753) — updated 2026-12-16T02:47:30Z
- [Electron 44 now supports system-themed window controls on Linux](https://github.com/microsoft/vscode/issues/337058) — updated 2026-12-16T02:32:27Z

## google/googletest

- [Easily parsable test list](https://github.com/google/googletest/issues/3822) — updated 2026-12-15T05:53:09Z
- [[Bug]: Wrong quoted file path with --gtest_output=json:test_results.json option on OSX](https://github.com/google/googletest/issues/5208) — updated 2026-12-12T22:23:52Z
- [Avoid unbraced switch labels in GoogleTest assertion expansions](https://github.com/google/googletest/issues/5200) — updated 2026-12-10T07:35:23Z

## facebook/react

- [[Compiler Bug]: Rust backend decodes user text that looks like `__SURROGATE_XXXX__` into a lone surrogate](https://github.com/react/react/issues/37647) — updated 2026-12-16T03:08:09Z
- [[Flight] decodeReply, decodeReplyFromBusboy and decodeReplyFromAsyncIterable return different results for the same bytes](https://github.com/react/react/issues/37560) — updated 2026-12-15T20:08:37Z
- [Bug: New Customizable Select: option containing span, Select containing button causes hydration warning](https://github.com/react/react/issues/33038) — updated 2026-12-15T18:12:02Z

## openai/openai-python

- [ChatCompletionStreamState raises AssertionError when a continuation tool_call delta explicitly serializes type=null](https://github.com/openai/openai-python/issues/4406) — updated 2026-12-15T17:07:47Z
- [Async vector store batch uploads stall before the first request with max_concurrency=0](https://github.com/openai/openai-python/issues/4415) — updated 2026-12-15T06:17:02Z
- [Streaming tool calls: a provider that repeats `id` or `function.name` in a later delta gets them concatenated (id becomes "call_scall_s")](https://github.com/openai/openai-python/issues/4420) — updated 2026-12-15T06:15:11Z

## nasa/openmct

- [Plot legend should show latest available value if no plot point is selected](https://github.com/nasa/openmct/issues/8477) — updated 2026-12-05T00:50:25Z
- [Time Conductor should allow a fixed start time in realtime mode](https://github.com/nasa/openmct/issues/8471) — updated 2026-11-28T20:55:44Z
- [Enhance plots when "small"](https://github.com/nasa/openmct/issues/8454) — updated 2026-11-28T14:21:26Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [tf.raw.ops.ResourceApplyGradientDescent aborts with internal CHECK failure on dtype mismatch instead of raising an error](https://github.com/tensorflow/tensorflow/issues/113074) — updated 2026-12-16T01:36:19Z
- [[XLA][GPU] Dynamic Gather produces incorrectly ordered values](https://github.com/tensorflow/tensorflow/issues/128952) — updated 2026-12-16T01:36:01Z
- [XLA GPU CHECK failure in AlgebraicSimplifierVisitor::HandleReduceWindow on TensorFlow 2.22.0](https://github.com/tensorflow/tensorflow/issues/131345) — updated 2026-12-15T18:43:25Z

## rust-lang/rust

- [Merge similar trait impls in rustdoc's sidebar](https://github.com/rust-lang/rust/issues/167580) — updated 2026-12-16T03:09:55Z
- [ICE when method has RTN trait bound *and* there's an RTN bound in an use place](https://github.com/rust-lang/rust/issues/167672) — updated 2026-12-16T03:08:28Z
- [Passing `MaybeUninit<f64>` and similar types to inline asm is highly dubious -- can we forbid it?](https://github.com/rust-lang/rust/issues/167670) — updated 2026-12-16T03:07:56Z

## nodejs/node

- [fs: read, readSync, and FileHandle.read coerce length |= 0 before validation, silently wrapping lengths >= 2^32](https://github.com/nodejs/node/issues/68311) — updated 2026-12-16T02:44:24Z
- [setkeepalive < 1000 silently ignored](https://github.com/nodejs/node/issues/57712) — updated 2026-12-16T01:10:29Z
- [test_runner: backport #64706 to v22.x — non-ASCII test stdout can silently drop a whole test file](https://github.com/nodejs/node/issues/65934) — updated 2026-12-16T01:09:53Z

## golang/go

- [build: aix/ppc64 port is broken](https://github.com/golang/go/issues/83648) — updated 2026-12-16T03:05:31Z
- [x/build: add LUCI aix-ppc64 builder](https://github.com/golang/go/issues/67299) — updated 2026-12-16T03:04:24Z
- [cmd/compile: internal compiler error: panic: nil](https://github.com/golang/go/issues/78296) — updated 2026-12-16T01:50:12Z

## llvm/llvm-project

- [[Clang][SPIR-V] Provide builtin function support for SPIR-V instructions required for SYCL](https://github.com/llvm/llvm-project/issues/223203) — updated 2026-12-16T03:27:53Z
- [[ARM] miscompile for llvm.arm.neon.vld{2,3,4}lane on arm32](https://github.com/llvm/llvm-project/issues/253048) — updated 2026-12-16T03:06:59Z
- [[Hexagon] HVX llvm.minimum and llvm.maximumnum give wrong results for NaN](https://github.com/llvm/llvm-project/issues/252291) — updated 2026-12-16T02:55:05Z

## mozilla/gecko-dev

_No qualifying open issues._
