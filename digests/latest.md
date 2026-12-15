# Open-source issue digest — 2026-12-15

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [systemd-cryptsetup: asks for and tries the TPM2 PIN when the token's PCR policy can't be satisfied](https://github.com/systemd/systemd/issues/44716) — updated 2026-12-15T02:04:15Z
- [`machine_id_commit()`: sync prologue exceeds `TimeoutSec=90s` on slow storage](https://github.com/systemd/systemd/issues/45424) — updated 2026-12-15T01:43:05Z
- [Boot menu should show when an entry has no tries left](https://github.com/systemd/systemd/issues/45428) — updated 2026-12-15T00:36:08Z

## containerd/containerd

- [CRI: pauseless pods](https://github.com/containerd/containerd/issues/14106) — updated 2026-12-15T02:17:31Z
- [Implement `aggregated` snapshotter to allow automatically switching snapshotters depending on image types and annotations](https://github.com/containerd/containerd/issues/14714) — updated 2026-12-15T00:33:10Z
- [devmapper: snapshot creation is serialized by the lost+found cleanup mount](https://github.com/containerd/containerd/issues/14773) — updated 2026-12-14T18:18:22Z

## omacom/omarchy

- [linux-omarchy 7.3.6-11: fatal AMD MCE hard resets (data fabric sync flood)](https://github.com/omacom/omarchy/issues/22380) — updated 2026-12-15T04:53:25Z
- [linux-firmware-amdgpu 20261124 (DMUB 0x09005A00): Apple Studio Display over USB4 flickers, then static, then black on Strix Halo (HP Z2 Mini G1a); 20260810 fixes it](https://github.com/omacom/omarchy/issues/23307) — updated 2026-12-15T04:31:00Z
- [omarchy.audio: bar icon and output label do not update when switching 3.5mm analog ports (Speakers ↔ Headphones)](https://github.com/omacom/omarchy/issues/23298) — updated 2026-12-15T04:26:30Z

## microsoft/vscode

- [Integration w/gitlens or gitkraken for insane speed](https://github.com/microsoft/vscode/issues/353550) — updated 2026-12-15T05:05:17Z
- [Agents window: inconsistent status indicator placement, and reconsider the grey 'done' checkmark adorner](https://github.com/microsoft/vscode/issues/353197) — updated 2026-12-15T05:04:58Z
- [Rendered Markdown diff in Source Control turns tables into raw pipes and dashes](https://github.com/microsoft/vscode/issues/332119) — updated 2026-12-15T05:00:50Z

## google/googletest

- [[Bug]: Wrong quoted file path with --gtest_output=json:test_results.json option on OSX](https://github.com/google/googletest/issues/5208) — updated 2026-12-12T22:23:52Z
- [Avoid unbraced switch labels in GoogleTest assertion expansions](https://github.com/google/googletest/issues/5200) — updated 2026-12-10T07:35:23Z
- [[FR]: Surface `delete_environment_on_teardown` via flag](https://github.com/google/googletest/issues/4794) — updated 2026-12-08T22:21:47Z

## facebook/react

- [[Compiler Bug]: Unexpected lack of memoization of callbacks returned from a custom hook](https://github.com/react/react/issues/38752) — updated 2026-12-15T00:35:03Z
- [Bug: In React 19.2 Suspense renders fallback instead of children if children are too big](https://github.com/react/react/issues/35460) — updated 2026-12-14T16:11:26Z
- [[Compiler Bug]: "Internal error: MethodCall::property must be an unpromoted..." on specific Math.floor, Math.ceil usages](https://github.com/react/react/issues/34072) — updated 2026-12-14T12:51:50Z

## openai/openai-python

- [Async vector store batch uploads stall before the first request with max_concurrency=0](https://github.com/openai/openai-python/issues/4415) — updated 2026-12-14T22:46:14Z
- [Streaming helpers: delegate close()/__exit__ to _raw_stream and expose ResponseStream.response](https://github.com/openai/openai-python/issues/4400) — updated 2026-12-14T14:41:13Z
- [responses.parse returns None from output_parsed for a valid Pydantic model with length zero](https://github.com/openai/openai-python/issues/4403) — updated 2026-12-14T13:00:17Z

## nasa/openmct

- [Plot legend should show latest available value if no plot point is selected](https://github.com/nasa/openmct/issues/8477) — updated 2026-12-05T00:50:25Z
- [Time Conductor should allow a fixed start time in realtime mode](https://github.com/nasa/openmct/issues/8471) — updated 2026-11-28T20:55:44Z
- [Enhance plots when "small"](https://github.com/nasa/openmct/issues/8454) — updated 2026-11-28T14:21:26Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [FPE in oneDNN `MaxPool3D` with Invalid Dimensions](https://github.com/tensorflow/tensorflow/issues/94120) — updated 2026-12-15T04:32:25Z
- [Install tensorboard as an extra](https://github.com/tensorflow/tensorflow/issues/59605) — updated 2026-12-15T01:39:49Z
- [Crash in `ResourceSparseApplyProximalAdagrad`](https://github.com/tensorflow/tensorflow/issues/94117) — updated 2026-12-15T01:39:42Z

## rust-lang/rust

- [Add a volatile form of write_bytes to the language (opsem, lang)](https://github.com/rust-lang/rust/issues/167074) — updated 2026-12-15T04:29:34Z
- [[ICE]: `FIXME(RPITIT): error here` in `check/compare_impl_item.rs`](https://github.com/rust-lang/rust/issues/165167) — updated 2026-12-15T04:23:44Z
- [[ICE]: SIGILL on armv7-unknown-linux-gnueabihf when compiling `llvm.arm.neon.vld2dup.v2i64.p0` coming from llvm's SDAG](https://github.com/rust-lang/rust/issues/167598) — updated 2026-12-15T04:09:55Z

## nodejs/node

- [Security Steward lists - missing entries](https://github.com/nodejs/node/issues/68272) — updated 2026-12-15T03:07:51Z
- [`fsPromise.writeFile` should catch stream's error and reject the promise.](https://github.com/nodejs/node/issues/58742) — updated 2026-12-15T03:04:41Z
- [Dynamic V8 Heap Resizing for Kubernetes In-Place Scaling (--max-old-space-size-percentage)](https://github.com/nodejs/node/issues/65235) — updated 2026-12-15T01:16:12Z

## golang/go

- [x/net: incorrect parsing of rt_msghdr errno on Darwin](https://github.com/golang/go/issues/70593) — updated 2026-12-15T05:02:03Z
- [cmd/compile: stack overflow accessing large return value](https://github.com/golang/go/issues/14028) — updated 2026-12-15T04:45:50Z
- [proposal: container/deque: new package](https://github.com/golang/go/issues/83966) — updated 2026-12-15T04:27:54Z

## llvm/llvm-project

- [[MergedLoadStoreMotion] Merging vector store with scalar integer store via bitcast spreads elementwise poison across defined bytes](https://github.com/llvm/llvm-project/issues/252596) — updated 2026-12-15T04:53:05Z
- [[LoopVectorize] Missing freeze on SelectCond in optimizeFindIVReductions (FindLastIV) causes cross-lane poison miscompile](https://github.com/llvm/llvm-project/issues/252602) — updated 2026-12-15T04:51:38Z
- [[SCEV][LoopDeletion][IndVars] Pre-inc AddRec nuw/nsw flag pollution via UniqueSCEVs deletes non-terminating loop and widens wrapping IV](https://github.com/llvm/llvm-project/issues/252605) — updated 2026-12-15T04:51:37Z

## mozilla/gecko-dev

_No qualifying open issues._
