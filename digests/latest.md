# Open-source issue digest — 2026-11-30

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [Smartcard.target and StopWhenUnneeded does not stop when unneeded.](https://github.com/systemd/systemd/issues/20275) — updated 2026-11-30T19:07:35Z
- [Allow configuring owner of Unix socket’s parent directories](https://github.com/systemd/systemd/issues/4125) — updated 2026-11-30T18:25:37Z
- [networkd can be left at "Lost carrier" when an RTM_GETLINK reply is older than an already-processed notification (kernel >= 7.2)](https://github.com/systemd/systemd/issues/45169) — updated 2026-11-30T16:28:55Z

## containerd/containerd

- [CRI: stop signal dropped when StopContainer follows StartContainer, container runs until timeout](https://github.com/containerd/containerd/issues/14672) — updated 2026-11-29T02:03:17Z
- [Sandbox API: complete support for sandboxer plugins](https://github.com/containerd/containerd/issues/14356) — updated 2026-11-28T14:35:46Z
- [CRI: pauseless pods](https://github.com/containerd/containerd/issues/14106) — updated 2026-11-28T01:37:13Z

## omacom/omarchy

- [Intermittent 'send_key_state: key not found' on Super+V/C/X clipboard shortcuts](https://github.com/omacom/omarchy/issues/7027) — updated 2026-11-30T21:05:07Z
- [omarchy debug, omarchy debug idle, and omarchy upload log are unreachable — packaging relocates them out of the dispatcher's search path](https://github.com/omacom/omarchy/issues/7185) — updated 2026-11-30T21:04:56Z
- [Plugin hot reload re-instantiates stale QML after edits](https://github.com/omacom/omarchy/issues/20986) — updated 2026-11-30T20:41:15Z

## microsoft/vscode

- [Enter key ignored on first chat input submission](https://github.com/microsoft/vscode/issues/351311) — updated 2026-11-30T21:21:12Z
- [Extensions have no storage shared by all windows for non-secret state; in secret storage it is deleted when decryption fails](https://github.com/microsoft/vscode/issues/351320) — updated 2026-11-30T21:20:51Z
- [Agent host: Copilot lists no models (and can't make requests) on Linux distros with only OpenSSL 4, such as Ubuntu 26.10](https://github.com/microsoft/vscode/issues/351315) — updated 2026-11-30T21:09:26Z

## google/googletest

- [[Bug] gtest 1.17.0 Cygwin GH Actions CI build all checks fail - only 4 fail locally](https://github.com/google/googletest/issues/5184) — updated 2026-11-28T21:36:47Z
- [[FR]: Make matcher IsEmpty() also work with types that do not have size()](https://github.com/google/googletest/issues/5180) — updated 2026-11-27T22:41:40Z
- [GCC 11 enum class operator<< overload in a namespace doesn't work in INSTANTIATE_TEST_SUITE_P](https://github.com/google/googletest/issues/4079) — updated 2026-11-24T00:19:47Z

## facebook/react

- [[DevTools Bug]: DevTools v8.0.0 freezes when it can't find sourcemap script resources](https://github.com/react/react/issues/37649) — updated 2026-11-30T20:51:04Z
- [[reconciler] SimpleMemoComponent behind a new lazy wrapper remounts and loses state when lazy identity changes](https://github.com/react/react/issues/38441) — updated 2026-11-30T19:49:49Z
- [[Compiler Bug]: Incorrect JS output when copying and updating global variable with `+=` in `useEffect`](https://github.com/react/react/issues/34899) — updated 2026-11-30T15:38:08Z

## openai/openai-python

- [Improper handling of pydantic `extra="allow"`](https://github.com/openai/openai-python/issues/2740) — updated 2026-11-30T20:58:17Z
- [Allow callers to omit `strict` and `parameters` from `FunctionToolParam`](https://github.com/openai/openai-python/issues/4350) — updated 2026-11-30T19:46:00Z
- [Allow callers to omit `detail` from `ResponseInputImageParam`](https://github.com/openai/openai-python/issues/4349) — updated 2026-11-30T19:45:55Z

## nasa/openmct

- [Time Conductor should allow a fixed start time in realtime mode](https://github.com/nasa/openmct/issues/8471) — updated 2026-11-28T20:55:44Z
- [Enhance plots when "small"](https://github.com/nasa/openmct/issues/8454) — updated 2026-11-28T14:21:26Z
- [Question about the fail-fast setting in your workflow](https://github.com/nasa/openmct/issues/8475) — updated 2026-11-26T09:16:45Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [ResizeNearestNeighborGrad silently corrupts BF16/FP16 gradients due to low-precision CPU accumulation](https://github.com/tensorflow/tensorflow/issues/130837) — updated 2026-11-30T08:39:41Z
- [[XLA] Complex inverse/hyperbolic special values deviate from C99 Annex G](https://github.com/tensorflow/tensorflow/issues/130836) — updated 2026-11-30T07:44:30Z
- [[XLA] tf.math.abs and tf.math.sqrt mishandle complex NaN components](https://github.com/tensorflow/tensorflow/issues/130834) — updated 2026-11-30T07:43:02Z

## rust-lang/rust

- [Tracking Issue for `std::fs::MediaDirs` (`feature(fs_media_dirs)`)](https://github.com/rust-lang/rust/issues/162083) — updated 2026-11-30T20:49:53Z
- [Tracking Issue for `std::fs::HomeDirs` (`feature(fs_home_dirs)`)](https://github.com/rust-lang/rust/issues/162082) — updated 2026-11-30T20:49:40Z
- [32-bit mips target emits 64-bit instructions](https://github.com/rust-lang/rust/issues/104985) — updated 2026-11-30T20:36:29Z

## nodejs/node

- [http: `server.close()` destroys connections that are still writing a response, truncating them](https://github.com/nodejs/node/issues/67910) — updated 2026-11-30T21:18:58Z
- [`require('stream').promises` is an empty object when `stream/promises` is loaded before `stream`](https://github.com/nodejs/node/issues/67909) — updated 2026-11-30T19:44:34Z
- [Outdated definition for `latest` alias under https://nodejs.org/download/release](https://github.com/nodejs/node/issues/67224) — updated 2026-11-30T19:16:29Z

## golang/go

- [runtime: greenteagc segfault on out-of-memory in newSpanSPMC](https://github.com/golang/go/issues/82667) — updated 2026-11-30T21:21:42Z
- [go/constant: MinInt64 / -1 gives a wrong result for constants](https://github.com/golang/go/issues/83522) — updated 2026-11-30T21:15:53Z
- [cmd/go: build cache management](https://github.com/golang/go/issues/81830) — updated 2026-11-30T20:57:45Z

## llvm/llvm-project

- [[flang] Semantic warnings are silently suppressed in separately-compiled submodules](https://github.com/llvm/llvm-project/issues/223457) — updated 2026-11-30T21:22:38Z
- [[KnownFPClass] Add KnownFPClass::fromConstantRange](https://github.com/llvm/llvm-project/issues/247229) — updated 2026-11-30T21:20:54Z
- [[HLSL] Implement system value semantic SV_CullDistance](https://github.com/llvm/llvm-project/issues/136973) — updated 2026-11-30T21:10:32Z

## mozilla/gecko-dev

_No qualifying open issues._
