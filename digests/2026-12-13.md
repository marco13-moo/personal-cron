# Open-source issue digest — 2026-12-13

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [units/ldconfig.service: pass -i (--ignore-aux-cache) to prevent stale SONAME corruption on composefs/erofs image upgrades](https://github.com/systemd/systemd/issues/45400) — updated 2026-12-12T22:34:40Z
- [`shutdown` no longer outputs the "wall message"](https://github.com/systemd/systemd/issues/35246) — updated 2026-12-12T20:41:27Z
- [Automatically publishing reverse DNS records for DHCP leases](https://github.com/systemd/systemd/issues/45398) — updated 2026-12-12T18:26:43Z

## containerd/containerd

- [runc shim: restored task has no cgroup, so metrics fail and OOM events are not published](https://github.com/containerd/containerd/issues/14761) — updated 2026-12-12T14:39:38Z
- [CRI port forward: the client's EOF is not passed to the pod, and the forward ends 1 s after either side closes](https://github.com/containerd/containerd/issues/14753) — updated 2026-12-11T22:17:11Z
- [CRI: pauseless pods](https://github.com/containerd/containerd/issues/14106) — updated 2026-12-11T17:34:36Z

## omacom/omarchy

- [Acer Swift Go 14 (SFG14-71): Egis/LighTuning 1c7a:0584 (ETU905A88-E) fails without SDCP (libfprint !547)](https://github.com/omacom/omarchy/issues/21635) — updated 2026-12-13T00:01:50Z
- [Hibernate image not restored with linux-omarchy 7.2.5 on MacBookAir6,2](https://github.com/omacom/omarchy/issues/12466) — updated 2026-12-12T23:58:31Z
- [Universal copy/paste (Super+C/V) does nothing in foot: held Super reaches foot with the Ctrl+Shift chord](https://github.com/omacom/omarchy/issues/14674) — updated 2026-12-12T23:44:50Z

## microsoft/vscode

- [Copilot bypasses mandatory best-practice enforcement in dashboard changes](https://github.com/microsoft/vscode/issues/353361) — updated 2026-12-12T22:39:37Z
- [Snap: system-wide font in /usr/share/fonts not used, falls back to DejaVu Sans Mono](https://github.com/microsoft/vscode/issues/340148) — updated 2026-12-12T22:09:51Z
- [Snap: broken bundled locales (LOCPATH) leave VS Code in the C locale; dropping a file with a non-ASCII name crashes (SIGTRAP)](https://github.com/microsoft/vscode/issues/353018) — updated 2026-12-12T20:38:40Z

## google/googletest

- [[Bug]: Wrong quoted file path with --gtest_output=json:test_results.json option on OSX](https://github.com/google/googletest/issues/5208) — updated 2026-12-12T22:23:52Z
- [Avoid unbraced switch labels in GoogleTest assertion expansions](https://github.com/google/googletest/issues/5200) — updated 2026-12-10T07:35:23Z
- [[FR]: Surface `delete_environment_on_teardown` via flag](https://github.com/google/googletest/issues/4794) — updated 2026-12-08T22:21:47Z

## facebook/react

- [[DevTools Bug]: "The children should not have changed if we pass in the same set." with an unkeyed Server Component next to a conditional sibling](https://github.com/react/react/issues/38735) — updated 2026-12-12T21:47:01Z
- [[Flight] Cyclic references inside Map/Set values are silently corrupted to null on the client](https://github.com/react/react/issues/37619) — updated 2026-12-12T14:07:47Z
- [Bug: hydration mismatch when a suspended <head> (HostSingleton) is replayed — singleton-scope cursor is saved twice](https://github.com/react/react/issues/37551) — updated 2026-12-12T12:02:21Z

## openai/openai-python

- [responses.parse returns None from output_parsed for a valid Pydantic model with length zero](https://github.com/openai/openai-python/issues/4403) — updated 2026-12-12T20:59:01Z
- [Bug: SSE decoder discards the first data field when the stream starts with a UTF-8 BOM](https://github.com/openai/openai-python/issues/4394) — updated 2026-12-12T20:58:59Z
- [Async polling helpers poll without any delay on a negative `openai-poll-after-ms` with anyio < 4.16 (same failure mode as openai-node #3241); sync helpers raise ValueError](https://github.com/openai/openai-python/issues/4397) — updated 2026-12-12T19:13:54Z

## nasa/openmct

- [Plot legend should show latest available value if no plot point is selected](https://github.com/nasa/openmct/issues/8477) — updated 2026-12-05T00:50:25Z
- [Time Conductor should allow a fixed start time in realtime mode](https://github.com/nasa/openmct/issues/8471) — updated 2026-11-28T20:55:44Z
- [Enhance plots when "small"](https://github.com/nasa/openmct/issues/8454) — updated 2026-11-28T14:21:26Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [flatbuffer_translate crashes on debug FileLineColLoc without optional filename](https://github.com/tensorflow/tensorflow/issues/131291) — updated 2026-12-12T17:35:19Z
- [Feature: Add Workflow for Manual Version Bumps](https://github.com/tensorflow/tensorflow/issues/130955) — updated 2026-12-12T17:34:21Z
- [`tf.linalg.svd` under `jit_compile=True` (XLA) returns **wrong singular values and a wrong reconstruction** for a small-scale but **well-conditioned** float32 matrix; standard eager SVD is correct](https://github.com/tensorflow/tensorflow/issues/127974) — updated 2026-12-12T15:15:41Z

## rust-lang/rust

- [[ICE]: `RefCell already borrowed`, in `rustc_hir_typeck/src/fn_ctxt/_impl.rs`'s `FnCtxt::write_ty`](https://github.com/rust-lang/rust/issues/167483) — updated 2026-12-12T23:51:08Z
- [`#[expect]` on a lint does not prevent `long-type` files from being created.](https://github.com/rust-lang/rust/issues/166293) — updated 2026-12-12T23:49:41Z
- [Error message implies I need a const impl, but there is no such thing](https://github.com/rust-lang/rust/issues/106089) — updated 2026-12-12T23:32:07Z

## nodejs/node

- [Nominating Yuya Inoue (@inoway46) as a collaborator](https://github.com/nodejs/node/issues/67879) — updated 2026-12-12T19:16:34Z
- [esm: an error thrown in a dynamically imported module has lost the importer's async stack frames (v26.14.0+)](https://github.com/nodejs/node/issues/68218) — updated 2026-12-12T13:26:35Z
- [RegExp: /[\\p{L}]$/u does not match an astral character on v26 (V8 14.6 regression)](https://github.com/nodejs/node/issues/68197) — updated 2026-12-12T11:48:16Z

## golang/go

- [reflect: js/wasm: "found bad pointer in Go heap" from method code pointers in Type.Method (1.26 and 1.27)](https://github.com/golang/go/issues/84019) — updated 2026-12-12T22:09:54Z
- [x/build: dl.google.com/go/ archives return 404 over IPv6 (200 over IPv4)](https://github.com/golang/go/issues/84016) — updated 2026-12-12T20:16:59Z
- [cmd/compile: amd64 MOVOstore of read-only symbol overflows int32 offset](https://github.com/golang/go/issues/84014) — updated 2026-12-12T19:46:08Z

## llvm/llvm-project

- [[MergeFunctions][WinEH] `-enable-merge-functions` in the LTO backend makes lld-link fail: "symbol '$cppxdata$' is already defined" (x86_64-pc-windows-msvc)](https://github.com/llvm/llvm-project/issues/251951) — updated 2026-12-12T23:10:09Z
- [[SPIR-V] add/sub/mul/shl on widened non-power-of-2 integers aren't masked, so zext, lshr, udiv and icmp read the carry](https://github.com/llvm/llvm-project/issues/251655) — updated 2026-12-12T22:37:09Z
- [[InstCombine] Fold a zero check and an unsigned range check into a signed byte comparison](https://github.com/llvm/llvm-project/issues/249332) — updated 2026-12-12T22:06:50Z

## mozilla/gecko-dev

_No qualifying open issues._
