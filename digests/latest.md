# Open-source issue digest — 2026-12-26

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [Early TPM SRK Setup skipped, unmet condition](https://github.com/systemd/systemd/issues/45599) — updated 2026-12-26T14:47:44Z
- [SocketBindAllow=/SocketBindDeny= silently stop being enforced after daemon-reload](https://github.com/systemd/systemd/issues/45630) — updated 2026-12-25T23:55:36Z
- [Possible regression in systemd 263: UUID-based IMSM RAID mount fails during boot, causing emergency mode](https://github.com/systemd/systemd/issues/45625) — updated 2026-12-25T22:42:38Z

## containerd/containerd

- [[pauseless] Completed/stopped pods keep containerd-shim-sandboxed-runc-v2 alive until RemovePodSandbox (~6 MB PSS and 4 containerd FDs per pod)](https://github.com/containerd/containerd/issues/14883) — updated 2026-12-26T04:51:34Z
- [ci: runsc (gVisor) integration (cgroupfs) flakes in critest.sh cleanup with "Device or resource busy"](https://github.com/containerd/containerd/issues/14881) — updated 2026-12-26T04:02:09Z
- [[pauseless] shim delete logs "failed to read init pid file" warning on every sandbox teardown](https://github.com/containerd/containerd/issues/14879) — updated 2026-12-26T02:52:42Z

## omacom/omarchy

- [ASUS Zenbook 14 UX3480QA: USB-C charger plugged in during deep sleep not detected after resume until replugged](https://github.com/omacom/omarchy/issues/24633) — updated 2026-12-26T14:50:04Z
- [Stable mirror still ships vulkan-intel 26.3.1, which hangs the GPU on Intel Gen9 (26.3.3 holds)](https://github.com/omacom/omarchy/issues/24824) — updated 2026-12-26T14:46:15Z
- [Snapdragon X (Zenbook 14 UX3480QA, X1P-42-100): sustained slowdown in a paced loop with the performance profile's uclamp.min=1024](https://github.com/omacom/omarchy/issues/24396) — updated 2026-12-26T14:45:43Z

## microsoft/vscode

- [[RFC] Remote - WSL: End-to-End Runtime Failure Detection, Diagnostics, Failure Classification, and Safe Recovery](https://github.com/microsoft/vscode/issues/354903) — updated 2026-12-26T14:48:03Z
- [Disable overview ruler entirely](https://github.com/microsoft/vscode/issues/85418) — updated 2026-12-26T14:45:23Z
- [[RFC] Smart Extensions: Context-Aware Project Toolchain Discovery, Provisioning, and Lifecycle Management](https://github.com/microsoft/vscode/issues/354901) — updated 2026-12-26T14:19:43Z

## google/googletest

- [[Bug]: CMake ignores explicit CMAKE_CXX_EXTENSIONS=ON](https://github.com/google/googletest/issues/5215) — updated 2026-12-26T07:41:56Z
- [MatchesRegEx doesn't seem to work.](https://github.com/google/googletest/issues/3084) — updated 2026-12-26T03:00:15Z
- [Easily parsable test list](https://github.com/google/googletest/issues/3822) — updated 2026-12-25T21:48:31Z

## facebook/react

- [[eslint-plugin-react-hooks] rules-of-hooks falsely flags use() inside try/finally without catch (and in finally blocks)](https://github.com/react/react/issues/38951) — updated 2026-12-26T14:24:53Z
- [[React Refresh] Stack overflow or huge redundant fullKey for cyclic custom Hook signatures](https://github.com/react/react/issues/38950) — updated 2026-12-26T14:24:43Z
- [Bug: react-refresh doesn't preserve names of functions defined in an object](https://github.com/react/react/issues/36769) — updated 2026-12-26T14:09:18Z

## openai/openai-python

- [chat.completions.stream() crashes with ValueError: EOF while parsing a value on leading whitespace in strict function tool call arguments](https://github.com/openai/openai-python/issues/4308) — updated 2026-12-25T19:22:34Z
- [Assistants streaming: tool-call created/done lifecycle breaks across run steps; get_final_run_steps() returns stale in_progress steps](https://github.com/openai/openai-python/issues/4542) — updated 2026-12-25T02:12:14Z
- [Streaming tool calls: a provider that repeats `id` or `function.name` in a later delta gets them concatenated (id becomes "call_scall_s")](https://github.com/openai/openai-python/issues/4420) — updated 2026-12-24T18:25:59Z

## nasa/openmct

- [Telemetry table takes over half a second to open when a provider returns more rows than the size hint](https://github.com/nasa/openmct/issues/8482) — updated 2026-12-20T21:50:53Z
- [Plan views crash when sourceMap names missing data keys](https://github.com/nasa/openmct/issues/8428) — updated 2026-12-19T12:59:40Z
- [Add a "Copy Selected (Tab)" and "Copy Selected (CSV)" right click option for selected rows.](https://github.com/nasa/openmct/issues/8458) — updated 2026-12-19T12:56:38Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [DiagPartOp::Compute omits `num_dims > 0` check, silently accepting 0-D scalar in Eager while SetShapeFn/tf.function/XLA reject it](https://github.com/tensorflow/tensorflow/issues/131696) — updated 2026-12-26T12:08:51Z
- [tf.ensure_shape(x, None) succeeds in Eager but crashes inside @tf.function / XLA with `ValueError: Shape must be rank -1`](https://github.com/tensorflow/tensorflow/issues/131695) — updated 2026-12-26T12:03:59Z
- [[XLA] MirrorPad uses TF_RET_CHECK for user padding bounds, raising InternalError instead of InvalidArgumentError](https://github.com/tensorflow/tensorflow/issues/131707) — updated 2026-12-25T08:48:38Z

## rust-lang/rust

- [`warn(path_statements)` triggers when using constants to limit values of `const usize`](https://github.com/rust-lang/rust/issues/98800) — updated 2026-12-26T14:53:40Z
- [Support CGU reuse testing for post-LTO artifacts for incremental ThinLTO](https://github.com/rust-lang/rust/issues/168164) — updated 2026-12-26T14:52:56Z
- [`unreachable_code` detection and/or lint seems broken](https://github.com/rust-lang/rust/issues/126808) — updated 2026-12-26T14:52:50Z

## nodejs/node

- [TLS-PSK client not connecting](https://github.com/nodejs/node/issues/68610) — updated 2026-12-26T13:15:58Z
- [child_process: execFile ignores killSignal when aborted via AbortSignal](https://github.com/nodejs/node/issues/68607) — updated 2026-12-26T12:35:05Z
- [Expose the module syntax detection of ambiguous files (`containsModuleSyntax`)](https://github.com/nodejs/node/issues/68606) — updated 2026-12-26T12:17:35Z

## golang/go

- [compress/zlib: (*Writer).Close panics with nil pointer dereference on a second call](https://github.com/golang/go/issues/84378) — updated 2026-12-26T14:53:20Z
- [math/big: (*Int).SetString is quadratic in the number of decimal digits](https://github.com/golang/go/issues/84375) — updated 2026-12-26T14:47:16Z
- [x/tools/gopls: "Inline variable" on type-switch variable emits v.(type) outside type switch](https://github.com/golang/go/issues/84374) — updated 2026-12-26T13:26:59Z

## llvm/llvm-project

- [AlignConsecutiveAssignments interferes with UseTab: ForIndentation (indents with spaces instead)](https://github.com/llvm/llvm-project/issues/37267) — updated 2026-12-26T14:46:56Z
- [[ValueTracking] Add coverage to make sure `computeKnownFPClass` treats the **inverted** quiet-bit for legacy mips NaN correctly](https://github.com/llvm/llvm-project/issues/256331) — updated 2026-12-26T14:44:28Z
- [Clang-format: wrapping function parameters fails when the last parameter is anonymous](https://github.com/llvm/llvm-project/issues/56115) — updated 2026-12-26T14:40:35Z

## mozilla/gecko-dev

_No qualifying open issues._
