# Open-source issue digest — 2026-12-24

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [hwdb: Add ACCEL_MOUNT_MATRIX for Minisforum V3 (SMOCF05 / SMO8B30)](https://github.com/systemd/systemd/issues/45604) — updated 2026-12-24T14:55:29Z
- [Early TPM SRK Setup skipped, unmet condition](https://github.com/systemd/systemd/issues/45599) — updated 2026-12-24T14:06:08Z
- [udev: `TAGS==` fails to match parent device's sticky tags after an intervening event (regression since v253)](https://github.com/systemd/systemd/issues/45597) — updated 2026-12-24T09:45:21Z

## containerd/containerd

- [runc shim: Stats reports the init process's leaf cgroup instead of the container cgroup root](https://github.com/containerd/containerd/issues/14858) — updated 2026-12-24T04:08:41Z
- [CRI: pauseless pods](https://github.com/containerd/containerd/issues/14106) — updated 2026-12-23T21:59:18Z
- [remotes/docker: pushWriter leaks the upload request when Close() runs before the first Write](https://github.com/containerd/containerd/issues/14628) — updated 2026-12-23T21:38:27Z

## omacom/omarchy

- [Intel BE200 (iwlwifi/iwlmld) Wi-Fi dead after s2idle resume on Lenovo Yoga Pro 7 14IAH10 (Yoga Pro 7i Aura Edition)](https://github.com/omacom/omarchy/issues/24320) — updated 2026-12-24T15:32:35Z
- [Shell dock/AppGrid: touchscreen taps and single-finger scrolling broken by preventStealing](https://github.com/omacom/omarchy/issues/24485) — updated 2026-12-24T15:32:15Z
- [IPU7 camera: USB-IO bridge drops out when ov08x40 powers up on Dell XPS 14 DA14260, on every kernel and BIOS 1.12.0](https://github.com/omacom/omarchy/issues/17357) — updated 2026-12-24T15:27:43Z

## microsoft/vscode

- [Remote agent host: fast terminal output over a tunnel closes the whole connection repeatedly (backlogLimitExceeded)](https://github.com/microsoft/vscode/issues/350548) — updated 2026-12-24T15:16:25Z
- [Copilot Autocomplete with local / custom models](https://github.com/microsoft/vscode/issues/263535) — updated 2026-12-24T15:02:07Z
- [Sessions are filtered out of the list in a remote window: working directories are compared without unwrapping their agent-host URIs](https://github.com/microsoft/vscode/issues/330979) — updated 2026-12-24T14:58:38Z

## google/googletest

- [SEH '__try' is not supported on this target](https://github.com/google/googletest/issues/3804) — updated 2026-12-24T08:08:19Z
- [[Bug]: `googletest-output-test` fails](https://github.com/google/googletest/issues/4720) — updated 2026-12-23T20:03:38Z
- [::testing::Test::RecordProperty adding child elements instead of testcase attributes in the output XML](https://github.com/google/googletest/issues/2989) — updated 2026-12-23T13:12:11Z

## facebook/react

- [Bug: useDeferredValue stays on the old value forever when an error retry is thrown away](https://github.com/react/react/issues/38928) — updated 2026-12-24T06:38:03Z
- [[react-compiler-runtime]: dist/index.js ships top-level "use no memo"; directive triggering bundler MODULE_LEVEL_DIRECTIVE warnings](https://github.com/react/react/issues/38691) — updated 2026-12-24T05:08:04Z
- [[Compiler Bug]: output calls `Symbol.for` unguarded, so a module-level binding named `Symbol` breaks every compiled function in that file](https://github.com/react/react/issues/38892) — updated 2026-12-24T05:02:25Z

## openai/openai-python

- [Feature: public serializable pagination checkpoints for resumable batch workflows](https://github.com/openai/openai-python/issues/4392) — updated 2026-12-24T04:27:54Z
- [Add ``__reduce__`` method to Exception types](https://github.com/openai/openai-python/issues/2629) — updated 2026-12-23T17:28:34Z
- [Responses stream event parsing tries all 59 union members per event (~40µs/event, ~80ms CPU per 2k-token response)](https://github.com/openai/openai-python/issues/4445) — updated 2026-12-23T16:42:01Z

## nasa/openmct

- [Telemetry table takes over half a second to open when a provider returns more rows than the size hint](https://github.com/nasa/openmct/issues/8482) — updated 2026-12-20T21:50:53Z
- [Plan views crash when sourceMap names missing data keys](https://github.com/nasa/openmct/issues/8428) — updated 2026-12-19T12:59:40Z
- [Add a "Copy Selected (Tab)" and "Copy Selected (CSV)" right click option for selected rows.](https://github.com/nasa/openmct/issues/8458) — updated 2026-12-19T12:56:38Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [tf.math.erf returns NaN for very large finite float64 inputs instead of saturating to +/-1](https://github.com/tensorflow/tensorflow/issues/124773) — updated 2026-12-24T15:19:56Z
- [tf.raw_ops.Cast(Truncate=True)` from `double` to `complex64` returns a power of two for every input](https://github.com/tensorflow/tensorflow/issues/131655) — updated 2026-12-24T08:50:27Z
- [tf.meshgrid silently corrupts non-bool inputs to bool when the first input is bool](https://github.com/tensorflow/tensorflow/issues/131649) — updated 2026-12-24T02:29:22Z

## rust-lang/rust

- [Incremental ThinLTO doesn't reuse unchanged CGUs originating form upstream crates](https://github.com/rust-lang/rust/issues/158955) — updated 2026-12-24T15:35:16Z
- [asm! needs a `noalignstack` option.](https://github.com/rust-lang/rust/issues/168147) — updated 2026-12-24T15:17:46Z
- [Crate hash changes when only a comment or cfg'd-out code changes](https://github.com/rust-lang/rust/issues/168154) — updated 2026-12-24T15:17:04Z

## nodejs/node

- [ci: intermittent HTTP 429 errors when downloading the nodejs/node archive during job setup](https://github.com/nodejs/node/issues/68398) — updated 2026-12-24T14:58:05Z
- [v24.x: `ArrayBuffer.isView()` returns false for a DataView once optimized by TurboFan (please cherry-pick V8 0a1b49ff47fd)](https://github.com/nodejs/node/issues/68561) — updated 2026-12-24T14:56:25Z
- [`Buffer.concat` and `Buffer.copy` silently produce invalid results when the operation involves indices equal or greater than 2^32](https://github.com/nodejs/node/issues/55422) — updated 2026-12-24T14:54:23Z

## golang/go

- [x/tools/gopls: textDocument/references omits call site when queried on generic method via type alias](https://github.com/golang/go/issues/84340) — updated 2026-12-24T13:58:51Z
- [x/tools/gopls: fails to find references of generic func field](https://github.com/golang/go/issues/75096) — updated 2026-12-24T13:58:50Z
- [cmd/compile: escape analysis miscompiles closure capture by value in switch/select](https://github.com/golang/go/issues/84342) — updated 2026-12-24T13:52:22Z

## llvm/llvm-project

- [[fuzzer-found] [FunctionAttrs] `initializes` is inferred through a caught `invoke`, and DSE deletes a live store](https://github.com/llvm/llvm-project/issues/256076) — updated 2026-12-24T15:35:40Z
- [[fuzzer-found] [LAA] Stores to one invariant address, directly and through a phi, are reported as safe; C program miscompiled at -O2](https://github.com/llvm/llvm-project/issues/256077) — updated 2026-12-24T15:35:38Z
- [[fuzzer-found] [GVN] Scalar PRE reuses the result of a read-only call past a store, C program with strlen miscompiled at -O2](https://github.com/llvm/llvm-project/issues/256075) — updated 2026-12-24T15:35:17Z

## mozilla/gecko-dev

_No qualifying open issues._
