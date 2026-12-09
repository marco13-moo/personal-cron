# Open-source issue digest — 2026-12-09

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [resolved does not work on Cross Country WiFi because of EDNS](https://github.com/systemd/systemd/issues/45276) — updated 2026-12-09T22:37:11Z
- [Inconsistent documentation of *.transfer files](https://github.com/systemd/systemd/issues/45323) — updated 2026-12-09T22:11:25Z
- [networkd/networkctl: way to get DNS servers in initrd without systemd-resolved](https://github.com/systemd/systemd/issues/45343) — updated 2026-12-09T20:00:37Z

## containerd/containerd

- [Consider polling for memory events instead of inotify](https://github.com/containerd/containerd/issues/14740) — updated 2026-12-09T18:12:57Z
- [Proposal: promote linux/loong64 to Tier 2 (release artifacts) by moving the release base image to Ubuntu 26.04 LTS](https://github.com/containerd/containerd/issues/14728) — updated 2026-12-09T01:48:27Z
- [[SIG-Node]: KEP-5855 - bindMountOptions (noexec, nosuid, nodev) support for CRI mounts](https://github.com/containerd/containerd/issues/14310) — updated 2026-12-08T18:03:16Z

## omacom/omarchy

- [ASUS Zenbook A14 UX3407QA: fans locked at ~5,600 RPM at idle because EC 0x5b SoC temp (0xc600) stays at 75 °C failsafe without OS thermal reporting](https://github.com/omacom/omarchy/issues/22665) — updated 2026-12-09T23:18:05Z
- [4.6: widget components are deleted with the bar that used them, so a bar switched to at runtime has no widgets](https://github.com/omacom/omarchy/issues/22666) — updated 2026-12-09T23:15:31Z
- [FLUX.2 Klein 4B unusable on 12 GB NVIDIA cards: start-time headroom gate needs 12 GiB *free* VRAM on a 12 GiB card](https://github.com/omacom/omarchy/issues/22459) — updated 2026-12-09T23:14:15Z

## microsoft/vscode

- ["All configured authentication methods failed" via SSH on Agents](https://github.com/microsoft/vscode/issues/352843) — updated 2026-12-09T23:17:04Z
- [Troubleshooting buttons don't actually fix the underlying issue](https://github.com/microsoft/vscode/issues/352845) — updated 2026-12-09T23:15:04Z
- [Codex: remember Full Access permission preference across New Chat](https://github.com/microsoft/vscode/issues/343452) — updated 2026-12-09T23:06:39Z

## google/googletest

- [[FR]: Surface `delete_environment_on_teardown` via flag](https://github.com/google/googletest/issues/4794) — updated 2026-12-08T22:21:47Z
- [Avoid unbraced switch labels in GoogleTest assertion expansions](https://github.com/google/googletest/issues/5200) — updated 2026-12-06T10:26:23Z
- [[Bug]: EXPECT_THAT matchers Throws and ThrowsMessage are missing from the documentation](https://github.com/google/googletest/issues/4416) — updated 2026-12-06T03:06:46Z

## facebook/react

- [Perf: propagateParentContextChanges re-walks the same ancestors for every bailout](https://github.com/react/react/issues/38696) — updated 2026-12-09T18:14:21Z
- [[React 19] Suspense throttling behavior (`FALLBACK_THROTTLE_MS`) kicks in too often](https://github.com/react/react/issues/31819) — updated 2026-12-09T16:18:25Z
- [`FALLBACK_THROTTLE_MS` slows tests down significantly - could it be configurable?](https://github.com/react/react/issues/30408) — updated 2026-12-09T16:18:25Z

## openai/openai-python

- [Requests fail with "partially initialized module 'httpx'" if another thread is importing httpx at the same time](https://github.com/openai/openai-python/issues/4395) — updated 2026-12-09T22:02:07Z
- [Bug: SSE decoder discards the first data field when the stream starts with a UTF-8 BOM](https://github.com/openai/openai-python/issues/4394) — updated 2026-12-09T13:13:53Z
- [Potential bug: cursor-bearing empty pages stop automatic pagination before next cursor is followed](https://github.com/openai/openai-python/issues/4393) — updated 2026-12-09T13:13:28Z

## nasa/openmct

- [Plot legend should show latest available value if no plot point is selected](https://github.com/nasa/openmct/issues/8477) — updated 2026-12-05T00:50:25Z
- [Time Conductor should allow a fixed start time in realtime mode](https://github.com/nasa/openmct/issues/8471) — updated 2026-11-28T20:55:44Z
- [Enhance plots when "small"](https://github.com/nasa/openmct/issues/8454) — updated 2026-11-28T14:21:26Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [CPU XLA silently drops NaN in `reduce_max` / `reduce_min` / `maximum` / `minimum`](https://github.com/tensorflow/tensorflow/issues/116992) — updated 2026-12-09T15:46:32Z
- [tf.GradientTape.jacobian raises ValueError for tf.einsum with a repeated input label](https://github.com/tensorflow/tensorflow/issues/131172) — updated 2026-12-09T15:17:43Z
- [`tf.linalg.svd` under `jit_compile=True` (XLA) returns **wrong singular values and a wrong reconstruction** for a small-scale but **well-conditioned** float32 matrix; standard eager SVD is correct](https://github.com/tensorflow/tensorflow/issues/127974) — updated 2026-12-09T15:13:18Z

## rust-lang/rust

- [Tracking issue for release notes of #166351: Error when `#[export_name]` is used on invalid targets](https://github.com/rust-lang/rust/issues/167362) — updated 2026-12-09T23:20:48Z
- [Tracking Issue for TCP keepalive options (idle time, interval, retries)](https://github.com/rust-lang/rust/issues/167283) — updated 2026-12-09T23:02:13Z
- [Tracking issue for unsupported_calling_conventions (cdecl, stdcall, fastcall)](https://github.com/rust-lang/rust/issues/137018) — updated 2026-12-09T22:38:57Z

## nodejs/node

- [socket.destroySoon causes two EventEmitter memory leaks when repetitively using it on a socket that is trying to connect](https://github.com/nodejs/node/issues/60456) — updated 2026-12-09T21:55:39Z
- [`tls.getCACertificates("default")` always returns an empty list when using `--use-openssl-ca`](https://github.com/nodejs/node/issues/64258) — updated 2026-12-09T19:14:53Z
- [http: requests on reused keep-alive sockets fail with 'socket hang up' on v24.24.0](https://github.com/nodejs/node/issues/68134) — updated 2026-12-09T18:40:09Z

## golang/go

- [archive/zip: quadratic time and memory growth in Reader.initFileList on deep paths](https://github.com/golang/go/issues/83921) — updated 2026-12-09T22:51:35Z
- [x/crypto/ocsp: ParseResponseForCert matches on serial number alone and Response drops the CertID issuer hashes](https://github.com/golang/go/issues/81396) — updated 2026-12-09T22:51:32Z
- [doc: write release notes for Go 1.28](https://github.com/golang/go/issues/80959) — updated 2026-12-09T22:44:12Z

## llvm/llvm-project

- [Adopt address spaces in LLDB for WebAssembly](https://github.com/llvm/llvm-project/issues/250438) — updated 2026-12-09T23:19:50Z
- [[fuzzer-found] [InstCombine] Wrong code at -O1 and above: `x < 0 ? -x : x` feeding `fmax` (`maxnum nsz`) is folded to `fabs`, turning `fmax(-0.0, -1.0)` into +0.0](https://github.com/llvm/llvm-project/issues/250272) — updated 2026-12-09T22:51:19Z
- [[flang] fujitsu 1044_0041 and 1044_0043 tests fail after #249106](https://github.com/llvm/llvm-project/issues/250821) — updated 2026-12-09T22:19:04Z

## mozilla/gecko-dev

_No qualifying open issues._
