# Open-source issue digest — 2026-12-27

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [nspawn: `--inaccessible=` doesn't work with `--private-users=managed`](https://github.com/systemd/systemd/issues/45649) — updated 2026-12-26T22:47:16Z
- [unprivileged containers (mountfsd + nsresourced) should be rebootable](https://github.com/systemd/systemd/issues/45648) — updated 2026-12-26T22:34:03Z
- [`--oom-score-adjust=` does not work with `--private-users=managed`](https://github.com/systemd/systemd/issues/45645) — updated 2026-12-26T22:13:39Z

## containerd/containerd

- [pkg/timeout: Zero and Negative Timeouts Cause Immediate `context.DeadlineExceeded` in `WithContext`](https://github.com/containerd/containerd/issues/14892) — updated 2026-12-27T09:24:51Z
- [pkg/timeout: Data Race on Unsynchronized Exported Global `DefaultTimeout`](https://github.com/containerd/containerd/issues/14891) — updated 2026-12-27T09:24:49Z
- [docs: replace broken link for passwordless SSH in contrib/ansible/README.md](https://github.com/containerd/containerd/issues/14889) — updated 2026-12-27T04:00:49Z

## omacom/omarchy

- [ASUS Zenbook A16 UX3607OA: keyboard backlight pulses by itself after every suspend until it is switched off and on](https://github.com/omacom/omarchy/issues/25046) — updated 2026-12-27T14:57:54Z
- [omarchy-debug hides Upload log when ICMP is filtered but HTTPS works](https://github.com/omacom/omarchy/issues/25056) — updated 2026-12-27T14:31:58Z
- [omarchy-battery-limit reports unsupported on Framework laptops because cros_charge_control requires probe_with_fwk_charge_control=Y](https://github.com/omacom/omarchy/issues/24952) — updated 2026-12-27T13:33:13Z

## microsoft/vscode

- [Improve visibility of GitHub Actions workflow configuration errors in VS Code](https://github.com/microsoft/vscode/issues/354961) — updated 2026-12-27T15:19:47Z
- [GitHub Copilot troubleshooting and repository context visibility in Visual Studio Code](https://github.com/microsoft/vscode/issues/354962) — updated 2026-12-27T15:12:27Z
- [Feature Request: Command to collapse all File Nesting groups without collapsing folders](https://github.com/microsoft/vscode/issues/354960) — updated 2026-12-27T14:39:22Z

## google/googletest

- [[Bug]: JSON report loses milliseconds in durations of 1000 seconds or more](https://github.com/google/googletest/issues/5229) — updated 2026-12-27T09:40:49Z
- [[Bug]: CMake ignores explicit CMAKE_CXX_EXTENSIONS=ON](https://github.com/google/googletest/issues/5215) — updated 2026-12-26T07:41:56Z
- [MatchesRegEx doesn't seem to work.](https://github.com/google/googletest/issues/3084) — updated 2026-12-26T03:00:15Z

## facebook/react

- [[DevTools] formatDataForPreview emits unbounded previews for long strings and Object(undefined) for iterables without size](https://github.com/react/react/issues/38957) — updated 2026-12-27T06:04:30Z
- [Bug:](https://github.com/react/react/issues/37703) — updated 2026-12-26T22:05:56Z
- [Bug: `useTransition` updates state ~17 seconds after File System API promise resolves](https://github.com/react/react/issues/37697) — updated 2026-12-26T20:06:16Z

## openai/openai-python

- [Chat Completions streaming counts the first token’s logprob twice when a choice arrives in a later chunk](https://github.com/openai/openai-python/issues/4563) — updated 2026-12-27T15:19:37Z
- [Async vector store batch uploads stall before the first request with max_concurrency=0](https://github.com/openai/openai-python/issues/4415) — updated 2026-12-27T13:31:41Z
- [Flaky test: test_async_google_auth_cancellation_stops_waiting_on_trio imports packages inside its 0.3 s limit](https://github.com/openai/openai-python/issues/4562) — updated 2026-12-27T05:58:30Z

## nasa/openmct

- [Replayed samples can hide telemetry rows](https://github.com/nasa/openmct/issues/8483) — updated 2026-12-27T08:58:36Z
- [Telemetry table takes over half a second to open when a provider returns more rows than the size hint](https://github.com/nasa/openmct/issues/8482) — updated 2026-12-20T21:50:53Z
- [Plan views crash when sourceMap names missing data keys](https://github.com/nasa/openmct/issues/8428) — updated 2026-12-19T12:59:40Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [Crash due to CHECK failure in Grappler RemoveIdentityTranspose (Node already exists) for ConjugateTranspose using TensorFlow C++ API on v2.22.0](https://github.com/tensorflow/tensorflow/issues/131792) — updated 2026-12-27T13:20:22Z
- [Crash due to uncaught std::bad_alloc in SparseFillEmptyRows with negative dense_shape using TensorFlow C++ API on v2.22.0](https://github.com/tensorflow/tensorflow/issues/131791) — updated 2026-12-27T12:55:07Z
- [Crash due to FPE (division by zero) in OpLevelCostEstimator::GetOutputSize for Conv2DBackpropFilter with zero strides using TensorFlow C++ API on v2.22.0](https://github.com/tensorflow/tensorflow/issues/131790) — updated 2026-12-27T12:37:39Z

## rust-lang/rust

- [Missed optimization: redundant memcpy when destructuring a struct returned by an if expression](https://github.com/rust-lang/rust/issues/167925) — updated 2026-12-27T14:40:35Z
- [`[unix_socket_ancillary_data]` `SocketAncillary::messages()` narrows provenance via `&libc::cmsghdr` (Stacked Borrows UB)](https://github.com/rust-lang/rust/issues/168237) — updated 2026-12-27T14:20:41Z
- [SocketAncillary doesn't ensure the control buffer is aligned at least as much as cmsghdr](https://github.com/rust-lang/rust/issues/139861) — updated 2026-12-27T14:20:41Z

## nodejs/node

- [test: flaw in internal `test-error-reporter.js` and its tests?](https://github.com/nodejs/node/issues/68647) — updated 2026-12-27T14:30:20Z
- [Support for importing bytes modules with `with { type: 'bytes' }`](https://github.com/nodejs/node/issues/68643) — updated 2026-12-27T10:42:08Z
- [nodejs 26.8.2 fails to build with clang/LLVM](https://github.com/nodejs/node/issues/66076) — updated 2026-12-27T09:53:32Z

## golang/go

- [net: Interfaces() on NetBSD uses a syscall deprecated since 2018](https://github.com/golang/go/issues/84404) — updated 2026-12-27T15:01:06Z
- [proposal: spec: add decimal float types (IEEE 754-2019)](https://github.com/golang/go/issues/19787) — updated 2026-12-27T15:00:24Z
- [runtime: on darwin, released heap pages stay in the footprint after a fork](https://github.com/golang/go/issues/84403) — updated 2026-12-27T13:57:12Z

## llvm/llvm-project

- [llvm.sh script is broken on Debian-based distros](https://github.com/llvm/llvm-project/issues/256616) — updated 2026-12-27T15:18:49Z
- [[MLIR] The LLVM dialect exposes a result for `llvm.intr.coro.end` that fails LLVM IR export when returned](https://github.com/llvm/llvm-project/issues/256617) — updated 2026-12-27T15:10:49Z
- [[mlir][vector] Unify masking in the Vector dialect](https://github.com/llvm/llvm-project/issues/239511) — updated 2026-12-27T15:10:26Z

## mozilla/gecko-dev

_No qualifying open issues._
