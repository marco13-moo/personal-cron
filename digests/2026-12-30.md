# Open-source issue digest — 2026-12-30

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [vconsole-setup races with logind and may re-enable the VT keyboard in a graphical session](https://github.com/systemd/systemd/issues/45678) — updated 2026-12-30T14:48:53Z
- [socket: a bare port in ListenStream= also selects the address family, depending on BindIPv6Only= and a sysctl](https://github.com/systemd/systemd/issues/45710) — updated 2026-12-30T10:57:12Z
- [networkd: on-link default routes on point-to-point links are not recognized as default gateways](https://github.com/systemd/systemd/issues/45708) — updated 2026-12-30T09:16:49Z

## containerd/containerd

- [pkg/timeout: Data Race on Unsynchronized Exported Global `DefaultTimeout`](https://github.com/containerd/containerd/issues/14891) — updated 2026-12-30T10:03:28Z
- [Track the KEP-6061 OCI security profile implementation series](https://github.com/containerd/containerd/issues/14915) — updated 2026-12-29T23:43:23Z
- [CRI: dropping a capability written with the `CAP_` prefix is silently ignored](https://github.com/containerd/containerd/issues/14902) — updated 2026-12-29T19:34:35Z

## omacom/omarchy

- [overflowing text when search item too long](https://github.com/omacom/omarchy/issues/7294) — updated 2026-12-30T15:56:53Z
- [SUPER+O does not exit fullscreen/maximized, so pop-out stays screen-sized](https://github.com/omacom/omarchy/issues/18690) — updated 2026-12-30T15:54:41Z
- [Bar toggle reports success when the visibility flag update fails](https://github.com/omacom/omarchy/issues/19710) — updated 2026-12-30T15:51:55Z

## microsoft/vscode

- [Copilot Chat tool search fails with "Error fetching embeddings: 422" (MCP deferred tools can't load)](https://github.com/microsoft/vscode/issues/355172) — updated 2026-12-30T16:03:51Z
- [fcitx5 IME composition underline not visible in 1.107+ (regression from 1.106.3) on Wayland](https://github.com/microsoft/vscode/issues/288027) — updated 2026-12-30T15:07:48Z
- ["Request textDocument/documentColor failed" with NullReferenceException when editing XAML](https://github.com/microsoft/vscode/issues/355171) — updated 2026-12-30T14:58:40Z

## google/googletest

- [MacOS test name generation with INSTATIATE_TEST_SUITE_P not resolving pointers on macos-latest image runner ](https://github.com/google/googletest/issues/4956) — updated 2026-12-30T13:39:27Z
- [[FR]: Support NO_COLOR/CLICOLOR_FORCE/FORCE_COLOR/CLICOLOR environment variables](https://github.com/google/googletest/issues/5244) — updated 2026-12-30T09:36:18Z
- [[Bug]: `--gtest_stream_result_to` kills the test binary with SIGPIPE when the server disconnects mid-run](https://github.com/google/googletest/issues/5245) — updated 2026-12-29T17:06:49Z

## facebook/react

- [Bug: [Fizz] Stream never closes when a SuspenseList row over 500 bytes is next to a sibling that throws](https://github.com/react/react/issues/39019) — updated 2026-12-30T14:01:12Z
- [Bug: [Fizz] Aborting never settles the render when completed content over 500 bytes has a suspended fallback](https://github.com/react/react/issues/39018) — updated 2026-12-30T14:00:06Z
- [Bug: RSC performance track measures negative end time for aborted or errored components](https://github.com/react/react/issues/37561) — updated 2026-12-30T09:08:20Z

## openai/openai-python

- [Uploading a Path reads the whole file into memory](https://github.com/openai/openai-python/issues/4588) — updated 2026-12-30T14:45:23Z
- [Responses WebSocket: a message sent during a reconnect is dropped without an error when the new connection breaks at once](https://github.com/openai/openai-python/issues/4589) — updated 2026-12-30T14:04:43Z
- [Blank JSON body on a 200 raises json.JSONDecodeError, not an openai exception](https://github.com/openai/openai-python/issues/4587) — updated 2026-12-30T14:04:22Z

## nasa/openmct

- [BatchingWebSocket never initializes lastBatchReceived](https://github.com/nasa/openmct/issues/8486) — updated 2026-12-30T00:11:57Z
- [Telemetry table column filter ignores return false in forEach](https://github.com/nasa/openmct/issues/8485) — updated 2026-12-30T00:11:57Z
- [ticks() uses lodash _ without importing it](https://github.com/nasa/openmct/issues/8484) — updated 2026-12-30T00:11:56Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [[XLA] tf.image.convert_image_dtype (float32 -> uint8) produces wrong output under jit_compile=True](https://github.com/tensorflow/tensorflow/issues/131912) — updated 2026-12-30T15:49:18Z
- [pip install tensorflow results in a broken install due to new numpy release](https://github.com/tensorflow/tensorflow/issues/131900) — updated 2026-12-30T15:11:02Z
- [[Documentation] Clarify tridiagonal_matmul shape errors for extra compact rows](https://github.com/tensorflow/tensorflow/issues/130732) — updated 2026-12-30T13:54:13Z

## rust-lang/rust

- [Tracking issue for release notes of #166571: fix `core::ffi::*` types for UEFI targets](https://github.com/rust-lang/rust/issues/168393) — updated 2026-12-30T15:55:00Z
- [Crater runs for 1.102](https://github.com/rust-lang/rust/issues/168016) — updated 2026-12-30T15:23:36Z
- [Instrument coverages missed match guard on an or-pattern](https://github.com/rust-lang/rust/issues/168392) — updated 2026-12-30T14:37:27Z

## nodejs/node

- [SIGILL on a valid instruction in Wasm code called from a worker thread (v26.6.0, macOS arm64)](https://github.com/nodejs/node/issues/67467) — updated 2026-12-30T12:14:40Z
- [Callback in writable.end takes an optional error](https://github.com/nodejs/node/issues/68709) — updated 2026-12-30T12:02:18Z
- [permission: RadixTree::Insert passes an end index as the count to substr](https://github.com/nodejs/node/issues/68721) — updated 2026-12-30T10:55:58Z

## golang/go

- [runtime: timer.Reset to an earlier time can be lost](https://github.com/golang/go/issues/84559) — updated 2026-12-30T15:53:30Z
- [x/tools/cmd/deadcode: report uninstantiated types, and unreferenced fields](https://github.com/golang/go/issues/64945) — updated 2026-12-30T15:06:10Z
- [x/tools/gopls: "could not compute pos to range for %v: %v" bug (reported by telemetry)](https://github.com/golang/go/issues/65960) — updated 2026-12-30T15:04:58Z

## llvm/llvm-project

- [[mlir][Linalg] DropPadUnitDims collides INT64_MIN padding with kDynamic](https://github.com/llvm/llvm-project/issues/257532) — updated 2026-12-30T16:02:17Z
- [[mlir][XeVM] convert-xevm-to-llvm truncates or aborts on >64-bit alloca size](https://github.com/llvm/llvm-project/issues/257528) — updated 2026-12-30T16:00:36Z
- [[mlir][Math] math-expand-ops convertFPowIOp silently miscompiles >64-bit exponents (asserts in Debug), and hangs on i64 INT64_MIN / i65 2^63](https://github.com/llvm/llvm-project/issues/257525) — updated 2026-12-30T16:00:17Z

## mozilla/gecko-dev

_No qualifying open issues._
