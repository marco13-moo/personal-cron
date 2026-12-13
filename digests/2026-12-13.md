# Open-source issue digest — 2026-12-13

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [resolved: DNS-SD TXT entries with empty value are treated like boolean attributes](https://github.com/systemd/systemd/issues/45414) — updated 2026-12-13T23:30:53Z
- [ZRAM teardown is flaky, causes degradation on multiple soft-reboots](https://github.com/systemd/systemd/issues/43015) — updated 2026-12-13T20:55:47Z
- [When NoNewPrivileges=yes, CAP_SETUID is removed](https://github.com/systemd/systemd/issues/44778) — updated 2026-12-13T16:29:00Z

## containerd/containerd

- [CRI: pauseless pods](https://github.com/containerd/containerd/issues/14106) — updated 2026-12-13T21:57:22Z
- [Remapping rootfs for userns fails on images with hardlinks: "container ID N cannot be mapped to a host ID"](https://github.com/containerd/containerd/issues/14767) — updated 2026-12-13T08:19:59Z
- [runc shim: restored task has no cgroup, so metrics fail and OOM events are not published](https://github.com/containerd/containerd/issues/14761) — updated 2026-12-12T14:39:38Z

## omacom/omarchy

- [Passwordless Login skips locking on suspend but still locks on idle](https://github.com/omacom/omarchy/issues/23125) — updated 2026-12-13T23:42:56Z
- [Login greeter locks the account on empty Enter, then only turns the password box red](https://github.com/omacom/omarchy/issues/23115) — updated 2026-12-13T23:37:23Z
- [linux-omarchy 7.3.6-17: every restart/shutdown hangs on Razer Blade Stealth (Kaby Lake); stock linux 7.3.6 restarts cleanly](https://github.com/omacom/omarchy/issues/23013) — updated 2026-12-13T23:33:44Z

## microsoft/vscode

- [Tab bar scroll out of sync after its editor group was hidden by "Toggle Maximize Editor Group": tabs can't be scrolled left](https://github.com/microsoft/vscode/issues/353410) — updated 2026-12-13T23:33:15Z
- [VS Code Crashes from attempts to sign in](https://github.com/microsoft/vscode/issues/195800) — updated 2026-12-13T23:26:40Z
- [model compare: do not change the model menu when switching between modes](https://github.com/microsoft/vscode/issues/353409) — updated 2026-12-13T23:19:12Z

## google/googletest

- [[Bug]: Wrong quoted file path with --gtest_output=json:test_results.json option on OSX](https://github.com/google/googletest/issues/5208) — updated 2026-12-12T22:23:52Z
- [Avoid unbraced switch labels in GoogleTest assertion expansions](https://github.com/google/googletest/issues/5200) — updated 2026-12-10T07:35:23Z
- [[FR]: Surface `delete_environment_on_teardown` via flag](https://github.com/google/googletest/issues/4794) — updated 2026-12-08T22:21:47Z

## facebook/react

- [Bug: [Flight] Dev async-debug tracking retains unbounded ancestry in pendingOperations (still present, follows #36836)](https://github.com/react/react/issues/38085) — updated 2026-12-13T23:33:14Z
- [Bug: Performance regression due to deferTask not batching](https://github.com/react/react/issues/35125) — updated 2026-12-13T22:08:10Z
- [[Compiler Bug]: TypeScript function overloads cause an exported function from a hook to be `undefined`](https://github.com/react/react/issues/34378) — updated 2026-12-13T21:38:14Z

## openai/openai-python

- [ChatCompletionStreamState raises AssertionError when a continuation tool_call delta explicitly serializes type=null](https://github.com/openai/openai-python/issues/4406) — updated 2026-12-13T23:31:58Z
- [Async polling helpers poll without any delay on a negative `openai-poll-after-ms` with anyio < 4.16 (same failure mode as openai-node #3241); sync helpers raise ValueError](https://github.com/openai/openai-python/issues/4397) — updated 2026-12-13T05:50:09Z
- [responses.parse returns None from output_parsed for a valid Pydantic model with length zero](https://github.com/openai/openai-python/issues/4403) — updated 2026-12-12T20:59:01Z

## nasa/openmct

- [Plot legend should show latest available value if no plot point is selected](https://github.com/nasa/openmct/issues/8477) — updated 2026-12-05T00:50:25Z
- [Time Conductor should allow a fixed start time in realtime mode](https://github.com/nasa/openmct/issues/8471) — updated 2026-11-28T20:55:44Z
- [Enhance plots when "small"](https://github.com/nasa/openmct/issues/8454) — updated 2026-11-28T14:21:26Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [1001](https://github.com/tensorflow/tensorflow/issues/131305) — updated 2026-12-13T14:02:50Z
- [[tf.data] "SEVERE STARVATION" warning is emitted for healthy prefetching and slow consumers](https://github.com/tensorflow/tensorflow/issues/131304) — updated 2026-12-13T11:36:54Z
- [tf.nn.conv2d_transpose aborts on CPU with malformed output_shape while GPU raises InvalidArgumentError](https://github.com/tensorflow/tensorflow/issues/125511) — updated 2026-12-13T06:38:44Z

## rust-lang/rust

- [[ICE]: `entered unreachable code: unexpected upvar types tuple: FutureResult<...>`](https://github.com/rust-lang/rust/issues/167502) — updated 2026-12-13T23:20:26Z
- [Flaky failure in query feeding on the parallel compiler: `caller raced calls to put()`](https://github.com/rust-lang/rust/issues/162316) — updated 2026-12-13T23:18:17Z
- [diagnostics could combine a failure of `Trait + Send + Sync` into one error](https://github.com/rust-lang/rust/issues/167520) — updated 2026-12-13T22:56:19Z

## nodejs/node

- [zlib: gzipSync() and crc32() intermittently return wrong CRC-32 values (gunzipSync fails with Z_DATA_ERROR) on Linux x64 — v26.15.0, zlib 1.4-02826db](https://github.com/nodejs/node/issues/68261) — updated 2026-12-13T22:25:45Z
- [child_process.spawnSync blocks until stdio EOF even after the child is reaped — please document (detached descendant can hold it open forever)](https://github.com/nodejs/node/issues/67197) — updated 2026-12-13T14:59:39Z
- [http2: client session destroyed without emitting 'close'/'error' after 26.15.0 (possible regression from CVE-2026-144283 fix)](https://github.com/nodejs/node/issues/68249) — updated 2026-12-13T11:13:27Z

## golang/go

- [cmd/internal/obj/x86: CRC32B with SI, DI or BP reads DH, BH or CH without an error](https://github.com/golang/go/issues/84040) — updated 2026-12-13T23:15:39Z
- [runtime: windows/amd64 exception recovery can write below a goroutine stack and corrupt the Go heap](https://github.com/golang/go/issues/81238) — updated 2026-12-13T23:04:16Z
- [cmd/go: go list -compiled returns cached cgo output whose //line names a deleted directory](https://github.com/golang/go/issues/84038) — updated 2026-12-13T22:30:11Z

## llvm/llvm-project

- [[MSP430] Zero-sized byval argument: "Cannot allocate zero size fixed stack objects!"](https://github.com/llvm/llvm-project/issues/252109) — updated 2026-12-13T23:42:09Z
- [[MSP430] Calls to __mspabi_fixful, __mspabi_fixfull and __mulosi4 do not link against libgcc](https://github.com/llvm/llvm-project/issues/252113) — updated 2026-12-13T23:41:09Z
- [Dependency Dashboard](https://github.com/llvm/llvm-project/issues/160328) — updated 2026-12-13T23:39:33Z

## mozilla/gecko-dev

_No qualifying open issues._
