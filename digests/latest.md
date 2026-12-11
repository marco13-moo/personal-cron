# Open-source issue digest — 2026-12-11

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [Easily Reduce maintenance burden. Un-vendor data in hwdb?](https://github.com/systemd/systemd/issues/44626) — updated 2026-12-11T00:34:52Z
- [journalctl: --rotate is dropped when it comes before two or more --vacuum-* options](https://github.com/systemd/systemd/issues/45366) — updated 2026-12-10T20:36:47Z
- [Please add the ability to enable the "ingress" flag in systemd.network "CAKE" sections.](https://github.com/systemd/systemd/issues/45364) — updated 2026-12-10T17:27:05Z

## containerd/containerd

- [Performance Degradation Observed on Containerd After Migrating from 1.7.17 to 2.x](https://github.com/containerd/containerd/issues/11726) — updated 2026-12-11T00:13:58Z
- [CRI: the transfer service reads the default `config_path` list as one directory, so no `hosts.toml` applies](https://github.com/containerd/containerd/issues/14747) — updated 2026-12-10T20:24:31Z
- [containerd keeps an ingest whose digest mismatched at Commit, so the next pull of the blob fails without a request](https://github.com/containerd/containerd/issues/14746) — updated 2026-12-10T16:17:04Z

## omacom/omarchy

- [BCM43602 (MacBookPro11,4): timezone-derived WIRELESS_REGDOM="UA" removes 802.11ac (VHT) at brcmfmac load](https://github.com/omacom/omarchy/issues/14828) — updated 2026-12-11T01:24:59Z
- [HP OmniBook X 14 (Snapdragon X2 / Glymur): multi-CPU hard lockups (rcu_preempt stalls) and qcom-battmgr/ath12k timeouts since linux-omarchy 7.3.6-47 / dtbs 7.3-141](https://github.com/omacom/omarchy/issues/22646) — updated 2026-12-11T01:23:55Z
- [Boot splash's last frame stays frozen on the internal panel when it starts disabled; the external display reaches the desktop normally](https://github.com/omacom/omarchy/issues/22821) — updated 2026-12-11T00:55:24Z

## microsoft/vscode

- [Test: Keep the agent host running for scheduled Automations](https://github.com/microsoft/vscode/issues/353060) — updated 2026-12-11T01:29:51Z
- [Test: Nested status UX in sessions list](https://github.com/microsoft/vscode/issues/352613) — updated 2026-12-11T01:15:59Z
- [Agents window prompts for read access to selected multi-root workspace folders](https://github.com/microsoft/vscode/issues/353006) — updated 2026-12-11T00:53:16Z

## google/googletest

- [Avoid unbraced switch labels in GoogleTest assertion expansions](https://github.com/google/googletest/issues/5200) — updated 2026-12-10T07:35:23Z
- [[FR]: Surface `delete_environment_on_teardown` via flag](https://github.com/google/googletest/issues/4794) — updated 2026-12-08T22:21:47Z
- [[Bug]: EXPECT_THAT matchers Throws and ThrowsMessage are missing from the documentation](https://github.com/google/googletest/issues/4416) — updated 2026-12-06T03:06:46Z

## facebook/react

- [Bug: Flight Node clients leave models pending when a readable closes without end or error](https://github.com/react/react/issues/37596) — updated 2026-12-10T19:07:46Z
- [Bug: Mutating Fragment listener options breaks removal, once and abort cleanup](https://github.com/react/react/issues/37598) — updated 2026-12-10T19:07:44Z
- [Bug: Fragment dispatchEvent invokes listeners removed or aborted earlier in the same dispatch](https://github.com/react/react/issues/37600) — updated 2026-12-10T19:07:42Z

## openai/openai-python

- [Requests fail with "partially initialized module 'httpx'" if another thread is importing httpx at the same time](https://github.com/openai/openai-python/issues/4395) — updated 2026-12-10T06:02:57Z
- [Bug: SSE decoder discards the first data field when the stream starts with a UTF-8 BOM](https://github.com/openai/openai-python/issues/4394) — updated 2026-12-09T13:13:53Z
- [Potential bug: cursor-bearing empty pages stop automatic pagination before next cursor is followed](https://github.com/openai/openai-python/issues/4393) — updated 2026-12-09T13:13:28Z

## nasa/openmct

- [Plot legend should show latest available value if no plot point is selected](https://github.com/nasa/openmct/issues/8477) — updated 2026-12-05T00:50:25Z
- [Time Conductor should allow a fixed start time in realtime mode](https://github.com/nasa/openmct/issues/8471) — updated 2026-11-28T20:55:44Z
- [Enhance plots when "small"](https://github.com/nasa/openmct/issues/8454) — updated 2026-11-28T14:21:26Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [tf.GradientTape.jacobian raises ValueError for tf.einsum with a repeated input label](https://github.com/tensorflow/tensorflow/issues/131172) — updated 2026-12-10T07:53:34Z
- [TFLiteConverter](https://github.com/tensorflow/tensorflow/issues/131186) — updated 2026-12-10T06:04:40Z
- [Segmentation fault when using tf.raw_ops.AsString with large widthvalue](https://github.com/tensorflow/tensorflow/issues/105292) — updated 2026-12-10T01:41:37Z

## rust-lang/rust

- [Dependency Dashboard](https://github.com/rust-lang/rust/issues/134129) — updated 2026-12-11T01:33:08Z
- [`AtomicBool::compare_exchange(_weak)` performs an atomic RMW write on failure under `EMULATE_ATOMIC_BOOL` (riscv/loongarch), causing a data race with concurrent non-atomic reads](https://github.com/rust-lang/rust/issues/166918) — updated 2026-12-11T01:22:44Z
- [Regression: the doc attribute cannot be used on macro calls](https://github.com/rust-lang/rust/issues/167420) — updated 2026-12-11T00:53:49Z

## nodejs/node

- [Debugger.setInstrumentationBreakpoint is broken](https://github.com/nodejs/node/issues/31138) — updated 2026-12-11T01:17:41Z
- [--watch-path restarts on unrelated directory touch when --env-file is set](https://github.com/nodejs/node/issues/61906) — updated 2026-12-11T01:17:27Z
- [Proposal: new `vm` module primitives & loader API for ESM customization](https://github.com/nodejs/node/issues/62720) — updated 2026-12-11T01:17:23Z

## golang/go

- [proposal: container/deque: new package](https://github.com/golang/go/issues/83966) — updated 2026-12-11T01:33:00Z
- [x/sys/unix: ParseOneSocketControlMessage panics on an empty control buffer; ParseOrigDstAddr reads past a short cmsg](https://github.com/golang/go/issues/83959) — updated 2026-12-11T01:27:21Z
- [x/net/html: inHeadNoscriptIM misplaces leading whitespace of mixed text tokens when scripting is disabled](https://github.com/golang/go/issues/83949) — updated 2026-12-11T01:27:20Z

## llvm/llvm-project

- [[mlir][vector] Unroll patterns produce invalid IR for some scalable vectors](https://github.com/llvm/llvm-project/issues/250128) — updated 2026-12-11T01:28:11Z
- [[Flang][OpenMP] Implicit default mappers walk every component of device-resident derived types at each launch](https://github.com/llvm/llvm-project/issues/251283) — updated 2026-12-11T01:21:05Z
- [[Clang][Modules] Template static data member left undefined when its definition is also loaded lazily from a header unit](https://github.com/llvm/llvm-project/issues/251161) — updated 2026-12-11T01:19:20Z

## mozilla/gecko-dev

_No qualifying open issues._
