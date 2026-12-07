# Open-source issue digest — 2026-12-07

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [nspawn: `machinectl shell` causes `/dev/pts/*` to be owned by root, which apparently breaks gpg password prompt](https://github.com/systemd/systemd/issues/45308) — updated 2026-12-07T20:39:15Z
- [`TCPRetransmissionTimeoutSec=` has no effect because `networkd` doesn't set it as locked](https://github.com/systemd/systemd/issues/45297) — updated 2026-12-07T19:33:28Z
- [Suspend-then-hibernate sometimes doesn't start hibernation](https://github.com/systemd/systemd/issues/38193) — updated 2026-12-07T19:32:48Z

## containerd/containerd

- [Implement `aggregated` snapshotter to allow automatically switching snapshotters depending on image types and annotations](https://github.com/containerd/containerd/issues/14714) — updated 2026-12-07T04:27:21Z
- [erofs (snapshotter & differ): support running in user namespaces](https://github.com/containerd/containerd/issues/14712) — updated 2026-12-07T04:06:32Z
- [Proposal: promote linux/loong64 to Tier 2 (release artifacts) by moving the release base image to Ubuntu 26.04 LTS](https://github.com/containerd/containerd/issues/14728) — updated 2026-12-07T03:26:53Z

## omacom/omarchy

- [omarchy-boot-switch: HP Envy x360 (Insyde F.14) ignores OS-written BootOrder across reboots after #22162](https://github.com/omacom/omarchy/issues/22317) — updated 2026-12-07T21:50:51Z
- [4.6: Chromium, Chrome and Electron GPU process crashes (SIGILL) on native Wayland with older AMD GPUs (GFX6-8, e.g. Polaris) since Mesa 26.3](https://github.com/omacom/omarchy/issues/21702) — updated 2026-12-07T21:50:41Z
- [occasional failure to shutdown for 21MW (ThinkBook 16 G7 ARP) after 4.6 update](https://github.com/omacom/omarchy/issues/22337) — updated 2026-12-07T21:47:43Z

## microsoft/vscode

- [New Workspace... doesn't warn when a workspace with the same folders already exists](https://github.com/microsoft/vscode/issues/352480) — updated 2026-12-07T21:53:06Z
- [Sandbox Repair opens a new terminal on each run instead of reusing its existing one](https://github.com/microsoft/vscode/issues/352479) — updated 2026-12-07T21:51:11Z
- [Sandbox Repair lists every missing dependency (iproute2, iptables), not just the removed package](https://github.com/microsoft/vscode/issues/352478) — updated 2026-12-07T21:51:08Z

## google/googletest

- [[FR]: Surface `delete_environment_on_teardown` via flag](https://github.com/google/googletest/issues/4794) — updated 2026-12-07T06:02:37Z
- [Avoid unbraced switch labels in GoogleTest assertion expansions](https://github.com/google/googletest/issues/5200) — updated 2026-12-06T10:26:23Z
- [[Bug]: EXPECT_THAT matchers Throws and ThrowsMessage are missing from the documentation](https://github.com/google/googletest/issues/4416) — updated 2026-12-06T03:06:46Z

## facebook/react

- [gh-158901: Rate limit PyMutex handoffs with a per-lock timer](https://github.com/react/react/issues/38665) — updated 2026-12-07T21:10:48Z
- [Support "bpo-" in Misc/NEWS](https://github.com/react/react/issues/38664) — updated 2026-12-07T21:10:26Z
- [fix(pbz): timezone-naive refresh timestamps silently assumed UTC (A-freshness-1)](https://github.com/react/react/issues/38663) — updated 2026-12-07T20:08:31Z

## openai/openai-python

- [`responses.connect()`: a failed WebSocket open raises raw `websockets` / OS errors, not `APIConnectionError` / `APIStatusError`](https://github.com/openai/openai-python/issues/4384) — updated 2026-12-07T20:12:50Z
- [`BaseClient._prepare_url()` corrupts relative endpoint URLs when `base_url` contains query parameters](https://github.com/openai/openai-python/issues/4311) — updated 2026-12-06T05:21:22Z
- [`parse(to=...)` raises AttributeError on endpoints with a post-parser (embeddings, chat.completions.parse)](https://github.com/openai/openai-python/issues/4338) — updated 2026-12-03T08:33:35Z

## nasa/openmct

- [Plot legend should show latest available value if no plot point is selected](https://github.com/nasa/openmct/issues/8477) — updated 2026-12-05T00:50:25Z
- [Time Conductor should allow a fixed start time in realtime mode](https://github.com/nasa/openmct/issues/8471) — updated 2026-11-28T20:55:44Z
- [Enhance plots when "small"](https://github.com/nasa/openmct/issues/8454) — updated 2026-11-28T14:21:26Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [tf.experimental.numpy.squeeze with axis=() squeezes all size-1 dimensions instead of none, unlike NumPy](https://github.com/tensorflow/tensorflow/issues/131090) — updated 2026-12-07T20:27:24Z
- [XLA Compilation Fails Due to Data Type Mismatch in tf.pow Operation with Mixed Integer and Float Arguments](https://github.com/tensorflow/tensorflow/issues/111669) — updated 2026-12-07T18:03:12Z
- [Crash in `ResourceSparseApplyProximalAdagrad`](https://github.com/tensorflow/tensorflow/issues/94117) — updated 2026-12-07T16:23:00Z

## rust-lang/rust

- [[Inquiry] Inconsistent binary size with 'cargo +stable build' vs 'cargo +1.50-x86_64-pc-windows-msvc' ?](https://github.com/rust-lang/rust/issues/82188) — updated 2026-12-07T21:01:54Z
- [`long-type-<N>.txt` file name differs on every run, so diagnostics are not reproducible](https://github.com/rust-lang/rust/issues/167197) — updated 2026-12-07T20:34:29Z
- [`r#` stripped from raw idents in lint and `type annotations needed` error](https://github.com/rust-lang/rust/issues/69052) — updated 2026-12-07T20:10:32Z

## nodejs/node

- [sqlite: excess bound parameters produce an opaque "column index out of range" error](https://github.com/nodejs/node/issues/65163) — updated 2026-12-07T15:14:03Z
- [Deprecations listed in `First commit message adheres to guidelines` logs](https://github.com/nodejs/node/issues/68019) — updated 2026-12-07T14:25:27Z
- [Nominating Marten Richter (@martenrichter) as a collaborator](https://github.com/nodejs/node/issues/67522) — updated 2026-12-07T10:41:26Z

## golang/go

- [x/net/http/httpproxy: misleading error for http requests when proxy URL is misconfigured ](https://github.com/golang/go/issues/64206) — updated 2026-12-07T21:33:04Z
- [cmd/go: with GOENV=off, go test -cover starts go tool covdata with GOENV="", so it reads the user's go env file](https://github.com/golang/go/issues/83779) — updated 2026-12-07T21:30:30Z
- [x/tools/gopls: add CodeLens for implementation counts on interfaces](https://github.com/golang/go/issues/80595) — updated 2026-12-07T21:26:45Z

## llvm/llvm-project

- [[SLPVectorizer] Crash in BoUpSLP::getSpillCost()](https://github.com/llvm/llvm-project/issues/249898) — updated 2026-12-07T21:41:02Z
- [Dependency Dashboard](https://github.com/llvm/llvm-project/issues/160328) — updated 2026-12-07T21:36:24Z
- [[HLSL] Support matrix and vector "shorthand" forms](https://github.com/llvm/llvm-project/issues/249936) — updated 2026-12-07T21:34:47Z

## mozilla/gecko-dev

_No qualifying open issues._
