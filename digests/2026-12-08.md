# Open-source issue digest — 2026-12-08

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [Allow explicit all weekdays in Calendar Event](https://github.com/systemd/systemd/issues/45328) — updated 2026-12-08T18:28:07Z
- [systemd-tpm2-setup-early.service and systemd-tpm2-setup.service fail after upgrading to v259](https://github.com/systemd/systemd/issues/40159) — updated 2026-12-08T16:20:54Z
- [logind: VT switch back to X hangs indefinitely since v258 (startx, no display manager)](https://github.com/systemd/systemd/issues/43352) — updated 2026-12-08T16:18:20Z

## containerd/containerd

- [[SIG-Node]: KEP-5855 - bindMountOptions (noexec, nosuid, nodev) support for CRI mounts](https://github.com/containerd/containerd/issues/14310) — updated 2026-12-08T18:03:16Z
- [Proposal: promote linux/loong64 to Tier 2 (release artifacts) by moving the release base image to Ubuntu 26.04 LTS](https://github.com/containerd/containerd/issues/14728) — updated 2026-12-08T01:25:04Z
- [Implement `aggregated` snapshotter to allow automatically switching snapshotters depending on image types and annotations](https://github.com/containerd/containerd/issues/14714) — updated 2026-12-07T04:27:21Z

## omacom/omarchy

- [Beelink SER8 / Radeon 780M: system-wide soft lockup after amdgpu/TTM warnings](https://github.com/omacom/omarchy/issues/15452) — updated 2026-12-08T20:25:53Z
- [amdgpu GTT leak: ~9 GiB pinned with no owning GEM BO on linux-omarchy 7.2.8-9 (Renoir iGPU); clean on mainline 7.2.11](https://github.com/omacom/omarchy/issues/17185) — updated 2026-12-08T20:25:10Z
- [ASUS Zenbook 14 UX3480QA: suspend loops and eventually hangs since 7.3.6-16 (dp_hs_phy_2 on a400000.usb wakes it; muting it hard-resets the SoC)](https://github.com/omacom/omarchy/issues/21444) — updated 2026-12-08T20:17:40Z

## microsoft/vscode

- [Agents: reloading the window reconnects an SSH environment I explicitly disconnected](https://github.com/microsoft/vscode/issues/352432) — updated 2026-12-08T20:24:12Z
- [Agents window: SSH remote agent host hangs in host key verification right after VS Code startup, then crashes the shared process SSH client](https://github.com/microsoft/vscode/issues/350582) — updated 2026-12-08T20:23:25Z
- [Don't show again for this repository - apply to all worktrees](https://github.com/microsoft/vscode/issues/352645) — updated 2026-12-08T20:20:13Z

## google/googletest

- [[FR]: Surface `delete_environment_on_teardown` via flag](https://github.com/google/googletest/issues/4794) — updated 2026-12-07T06:02:37Z
- [Avoid unbraced switch labels in GoogleTest assertion expansions](https://github.com/google/googletest/issues/5200) — updated 2026-12-06T10:26:23Z
- [[Bug]: EXPECT_THAT matchers Throws and ThrowsMessage are missing from the documentation](https://github.com/google/googletest/issues/4416) — updated 2026-12-06T03:06:46Z

## facebook/react

- [[React 19] Suspense throttling behavior (`FALLBACK_THROTTLE_MS`) kicks in too often](https://github.com/react/react/issues/31819) — updated 2026-12-08T20:13:26Z
- [`FALLBACK_THROTTLE_MS` slows tests down significantly - could it be configurable?](https://github.com/react/react/issues/30408) — updated 2026-12-08T20:13:26Z
- [Bug:](https://github.com/react/react/issues/38687) — updated 2026-12-08T20:08:19Z

## openai/openai-python

- [`responses.connect()`: a failed WebSocket open raises raw `websockets` / OS errors, not `APIConnectionError` / `APIStatusError`](https://github.com/openai/openai-python/issues/4384) — updated 2026-12-08T11:57:38Z
- [`BaseClient._prepare_url()` corrupts relative endpoint URLs when `base_url` contains query parameters](https://github.com/openai/openai-python/issues/4311) — updated 2026-12-06T05:21:22Z
- [`parse(to=...)` raises AttributeError on endpoints with a post-parser (embeddings, chat.completions.parse)](https://github.com/openai/openai-python/issues/4338) — updated 2026-12-03T08:33:35Z

## nasa/openmct

- [Plot legend should show latest available value if no plot point is selected](https://github.com/nasa/openmct/issues/8477) — updated 2026-12-05T00:50:25Z
- [Time Conductor should allow a fixed start time in realtime mode](https://github.com/nasa/openmct/issues/8471) — updated 2026-11-28T20:55:44Z
- [Enhance plots when "small"](https://github.com/nasa/openmct/issues/8454) — updated 2026-11-28T14:21:26Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [[Documentation] Correct the default batch and channel strides in tf.nn.conv2d_transpose](https://github.com/tensorflow/tensorflow/issues/131030) — updated 2026-12-08T16:10:01Z
- [[Documentation] Correct the degree and coefficient indices in the tf.math.polyval formula](https://github.com/tensorflow/tensorflow/issues/131027) — updated 2026-12-08T16:09:32Z
- [tf.experimental.numpy.squeeze with axis=() squeezes all size-1 dimensions instead of none, unlike NumPy](https://github.com/tensorflow/tensorflow/issues/131090) — updated 2026-12-08T16:05:01Z

## rust-lang/rust

- [`long-type-<N>.txt` file name differs on every run, so diagnostics are not reproducible](https://github.com/rust-lang/rust/issues/167197) — updated 2026-12-08T20:11:52Z
- [Miscompilation/unsoundness: lowering wrapped const raw pointers to LLVM inbounds GEP drops safe bounds checks](https://github.com/rust-lang/rust/issues/167049) — updated 2026-12-08T20:02:24Z
- [Unsoundness: unbounded Flatten::size_hint on &[T; 0] breaks TrustedLen in safe Rust](https://github.com/rust-lang/rust/issues/167048) — updated 2026-12-08T19:52:20Z

## nodejs/node

- [`Fatal process out of memory: Zone` in TurboFan compiling tree-sitter-powershell.wasm on ppc64 with v24.x and v25.x (fixed in v26)](https://github.com/nodejs/node/issues/68104) — updated 2026-12-08T18:39:13Z
- [`styleText()` doesn't work within a worker thread](https://github.com/nodejs/node/issues/65766) — updated 2026-12-08T17:48:20Z
- [test_runner: root after() runs before an async before() finishes when --test-name-pattern matches no test](https://github.com/nodejs/node/issues/68092) — updated 2026-12-08T16:08:39Z

## golang/go

- [proposal: spec: compile-time type and field descriptors via reflect.Descriptor](https://github.com/golang/go/issues/83801) — updated 2026-12-08T20:25:38Z
- [runtime: nonlinear CPU cost under allocation pressure with GOMEMLIMIT=off](https://github.com/golang/go/issues/83854) — updated 2026-12-08T20:20:05Z
- [lib/time: update tzdata before release](https://github.com/golang/go/issues/22487) — updated 2026-12-08T20:07:20Z

## llvm/llvm-project

- [[libc++] `numeric_limits<unsigned _BitInt(1)>` is ill-formed](https://github.com/llvm/llvm-project/issues/250336) — updated 2026-12-08T20:24:35Z
- [[libc++] std::rotl and std::rotr use signed modulo and two branches](https://github.com/llvm/llvm-project/issues/250338) — updated 2026-12-08T20:23:51Z
- [[HLSL] Diagnose incorrect stages for QuadAll](https://github.com/llvm/llvm-project/issues/243266) — updated 2026-12-08T20:18:16Z

## mozilla/gecko-dev

_No qualifying open issues._
