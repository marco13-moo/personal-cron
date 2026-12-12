# Open-source issue digest — 2026-12-12

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [Start virtual machine via varlink and make it remote-varlink friendly](https://github.com/systemd/systemd/issues/45386) — updated 2026-12-11T23:38:55Z
- [systemd-sysinstall: support installing after a UEFI HTTP network boot](https://github.com/systemd/systemd/issues/45392) — updated 2026-12-11T22:42:51Z
- [Updatectl: Support --component= to enable Feature of a component](https://github.com/systemd/systemd/issues/45390) — updated 2026-12-11T19:57:34Z

## containerd/containerd

- [CRI port forward: the client's EOF is not passed to the pod, and the forward ends 1 s after either side closes](https://github.com/containerd/containerd/issues/14753) — updated 2026-12-11T22:17:11Z
- [CRI: pauseless pods](https://github.com/containerd/containerd/issues/14106) — updated 2026-12-11T17:34:36Z
- [cri close stdin even though exec process is still running.](https://github.com/containerd/containerd/issues/12734) — updated 2026-12-11T10:41:09Z

## omacom/omarchy

- [Agents panel: adding MiniMax China API key fails with "MiniMax didn't accept that key."](https://github.com/omacom/omarchy/issues/22907) — updated 2026-12-12T01:22:54Z
- [Dell Latitude 5420: battery charge limit reported unsupported and hidden, because UPower samples the battery before the Dell battery extension registers](https://github.com/omacom/omarchy/issues/22635) — updated 2026-12-12T00:51:11Z
- [Apple Silicon (Asahi 7.2): keyboard on Thunderbolt ports dead at LUKS prompt — initramfs missing dwc3-apple & friends](https://github.com/omacom/omarchy/issues/17822) — updated 2026-12-12T00:50:48Z

## microsoft/vscode

- [Automations on remote machine don't come back automatically](https://github.com/microsoft/vscode/issues/353307) — updated 2026-12-12T01:24:21Z
- [Test: Keep the agent host running for scheduled Automations](https://github.com/microsoft/vscode/issues/353060) — updated 2026-12-12T01:20:52Z
- [Clicking on Done on a run session closes the modal](https://github.com/microsoft/vscode/issues/353306) — updated 2026-12-12T01:08:20Z

## google/googletest

- [[Bug]: Wrong quoted file path with --gtest_output=json:test_results.json option on OSX](https://github.com/google/googletest/issues/5208) — updated 2026-12-11T09:06:54Z
- [Avoid unbraced switch labels in GoogleTest assertion expansions](https://github.com/google/googletest/issues/5200) — updated 2026-12-10T07:35:23Z
- [[FR]: Surface `delete_environment_on_teardown` via flag](https://github.com/google/googletest/issues/4794) — updated 2026-12-08T22:21:47Z

## facebook/react

- [Bug:](https://github.com/react/react/issues/37617) — updated 2026-12-12T00:23:40Z
- [[Compiler Bug]: React compiler not working with babel 8 - throws (BuildHIR::lowerAssignment) Expected object property value to be an LVal, got: AssignmentPattern](https://github.com/react/react/issues/36868) — updated 2026-12-12T00:08:39Z
- [[Compiler Bug]: refs false positive: passing obj.prop to a JSX ref attribute makes every other obj.* read a "ref access during render"](https://github.com/react/react/issues/37507) — updated 2026-12-11T20:09:22Z

## openai/openai-python

- [Streaming helpers: delegate close()/__exit__ to _raw_stream and expose ResponseStream.response](https://github.com/openai/openai-python/issues/4400) — updated 2026-12-11T21:24:41Z
- [Async polling helpers poll without any delay on a negative `openai-poll-after-ms` with anyio < 4.16 (same failure mode as openai-node #3241); sync helpers raise ValueError](https://github.com/openai/openai-python/issues/4397) — updated 2026-12-11T07:26:00Z
- [Requests fail with "partially initialized module 'httpx'" if another thread is importing httpx at the same time](https://github.com/openai/openai-python/issues/4395) — updated 2026-12-10T06:02:57Z

## nasa/openmct

- [Plot legend should show latest available value if no plot point is selected](https://github.com/nasa/openmct/issues/8477) — updated 2026-12-05T00:50:25Z
- [Time Conductor should allow a fixed start time in realtime mode](https://github.com/nasa/openmct/issues/8471) — updated 2026-11-28T20:55:44Z
- [Enhance plots when "small"](https://github.com/nasa/openmct/issues/8454) — updated 2026-11-28T14:21:26Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [SIGABRT when using `tf.keras.remat` with zero-width input and `Dense` under `tf.function`](https://github.com/tensorflow/tensorflow/issues/116718) — updated 2026-12-11T11:06:58Z
- [tf.experimental.numpy.squeeze with axis=() squeezes all size-1 dimensions instead of none, unlike NumPy](https://github.com/tensorflow/tensorflow/issues/131090) — updated 2026-12-11T09:28:11Z
- [RuntimeError for `variable -= value` on a tf.Variable suggests `out = variable * value`](https://github.com/tensorflow/tensorflow/issues/131239) — updated 2026-12-11T04:52:50Z

## rust-lang/rust

- [We should prune private items from module_children_reexports](https://github.com/rust-lang/rust/issues/167426) — updated 2026-12-12T01:24:50Z
- [Tracking issue for release notes of #162597: raise ambiguity error on attribute macro that could be tool attribute](https://github.com/rust-lang/rust/issues/164863) — updated 2026-12-11T23:03:58Z
- [Tracking issue for release notes of #165377: Make `no_implicit_prelude` not suppress tool attributes](https://github.com/rust-lang/rust/issues/167462) — updated 2026-12-11T22:56:53Z

## nodejs/node

- [--watch-path restarts on unrelated directory touch when --env-file is set](https://github.com/nodejs/node/issues/61906) — updated 2026-12-12T01:16:16Z
- [quic: emit RFC 9114 stream-closure error codes (H3_REQUEST_CANCELLED, H3_REQUEST_INCOMPLETE)](https://github.com/nodejs/node/issues/65509) — updated 2026-12-12T01:15:48Z
- [`TextEncoder.encodeInto()` underfills the destination for some non-ASCII text](https://github.com/nodejs/node/issues/65994) — updated 2026-12-12T01:15:36Z

## golang/go

- [strings: copying but not using a Builder after first use leads to runtime crash (generates heap -> stack pointer)](https://github.com/golang/go/issues/47276) — updated 2026-12-12T00:55:59Z
- [proposal: cmd/go, runtime: add a qnx/amd64 port for QNX OS 8.0](https://github.com/golang/go/issues/83946) — updated 2026-12-12T00:52:22Z
- [crypto/sha256, crypto/sha1: SHA-NI path not used on CPUs with SHA extensions but no AVX](https://github.com/golang/go/issues/83998) — updated 2026-12-12T00:51:27Z

## llvm/llvm-project

- [Dependency Dashboard](https://github.com/llvm/llvm-project/issues/160328) — updated 2026-12-12T01:28:10Z
- [[VE] Assertion "Value is not an N-bit unsigned value" for negative address offsets](https://github.com/llvm/llvm-project/issues/251758) — updated 2026-12-12T01:26:05Z
- [[X86] LLVM ERROR: Cannot emit physreg copy instruction with avx512bw](https://github.com/llvm/llvm-project/issues/251732) — updated 2026-12-12T01:20:48Z

## mozilla/gecko-dev

_No qualifying open issues._
