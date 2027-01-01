# Open-source issue digest — 2027-01-01

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [networkd: queued requests may stall when processing queues another request](https://github.com/systemd/systemd/issues/45756) — updated 2027-01-01T15:24:48Z
- [tmpfiles: q /srv in home.conf logs an error when /srv is a symlink to var/srv](https://github.com/systemd/systemd/issues/45736) — updated 2027-01-01T11:54:19Z
- [networkd failed to create Generic UDP Encapsulation (GUE) receive ports](https://github.com/systemd/systemd/issues/45674) — updated 2027-01-01T02:51:40Z

## containerd/containerd

- [metadata: bolt open walks every page of meta.db with readahead off, delaying start by minutes on rotational disks](https://github.com/containerd/containerd/issues/14887) — updated 2027-01-01T16:03:35Z
- [Consider polling for memory events instead of inotify](https://github.com/containerd/containerd/issues/14740) — updated 2027-01-01T16:03:31Z
- [[release/2.3] OverlayFS unpack fails on opaque whiteouts in a user namespace with a full UID map](https://github.com/containerd/containerd/issues/14931) — updated 2027-01-01T03:36:09Z

## omacom/omarchy

- [linux-firmware-mediatek 20261224 (edge) breaks MT7925 Wi-Fi A-MPDU aggregation, collapsing speed and spiking latency: hold it back from rc and stable](https://github.com/omacom/omarchy/issues/26202) — updated 2027-01-01T16:13:05Z
- [omarchy-splash: black screen at LUKS unlock on AMD iGPU + NVIDIA dGPU laptops (wlroots fails on the NVIDIA card)](https://github.com/omacom/omarchy/issues/22440) — updated 2027-01-01T16:09:07Z
- [omarchy.agents widget does not show Gemini (agy) or OpenCode after CLI login (Waiting for auth / empty limits)](https://github.com/omacom/omarchy/issues/24644) — updated 2027-01-01T15:26:37Z

## microsoft/vscode

- [RPM download always fails due to connection reset](https://github.com/microsoft/vscode/issues/355383) — updated 2027-01-01T16:38:31Z
- [Wayland software compositor pins one CPU core with hardware acceleration disabled](https://github.com/microsoft/vscode/issues/355380) — updated 2027-01-01T16:08:50Z
- [Multi‑line JSX attributes are not vertically aligned](https://github.com/microsoft/vscode/issues/331937) — updated 2027-01-01T15:56:13Z

## google/googletest

- [[Bug]: DistanceFrom() fails to compile for unsigned integer types](https://github.com/google/googletest/issues/5257) — updated 2027-01-01T15:47:02Z
- [[Bug]: AnyOfArray() and AllOfArray() describe themselves as "()" when empty](https://github.com/google/googletest/issues/5255) — updated 2027-01-01T15:36:42Z
- [MacOS test name generation with INSTATIATE_TEST_SUITE_P not resolving pointers on macos-latest image runner ](https://github.com/google/googletest/issues/4956) — updated 2026-12-30T13:39:27Z

## facebook/react

- [[DevTools] getOpenInEditorURL returns non-string values from localStorage](https://github.com/react/react/issues/39110) — updated 2027-01-01T16:32:05Z
- [[shared] getComponentNameFromType throws on malformed forwardRef and consumer types](https://github.com/react/react/issues/39108) — updated 2027-01-01T16:29:18Z
- [[DevTools] formatDataForPreview throws on class instances without a constructor](https://github.com/react/react/issues/39106) — updated 2027-01-01T16:26:56Z

## openai/openai-python

- [Beta Agents `function_tool` passes internal field names to Pydantic default factories](https://github.com/openai/openai-python/issues/4599) — updated 2027-01-01T07:32:44Z
- [Querystring(array_format="comma") serializes empty and all-None arrays as "a=" instead of omitting the key](https://github.com/openai/openai-python/issues/4600) — updated 2026-12-31T12:37:09Z
- [Realtime speech example overwrites the destination WAV on cancelled responses](https://github.com/openai/openai-python/issues/4598) — updated 2026-12-31T07:36:20Z

## nasa/openmct

- ["Any telemetry is older than" misses a silent object while another one sends](https://github.com/nasa/openmct/issues/8487) — updated 2027-01-01T00:39:50Z
- [Telemetry table column filter ignores return false in forEach](https://github.com/nasa/openmct/issues/8485) — updated 2026-12-31T15:15:44Z
- [BatchingWebSocket never initializes lastBatchReceived](https://github.com/nasa/openmct/issues/8486) — updated 2026-12-30T00:11:57Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [tf.data: Dataset.cache(filename) deletes unrelated files whose names start with <filename>_0](https://github.com/tensorflow/tensorflow/issues/131983) — updated 2027-01-01T07:02:51Z
- [testAllElementwiseOpsAreIncludedInRaggedTensorTestOps falsely fails due to WeakTensor monkey-patching](https://github.com/tensorflow/tensorflow/issues/131982) — updated 2027-01-01T06:46:17Z
- [[segmentation fault]: `tf.raw_ops.SparseCrossHashed` can crash when `dense_inputs` is non-empty](https://github.com/tensorflow/tensorflow/issues/106498) — updated 2027-01-01T04:25:26Z

## rust-lang/rust

- [`cmpxchg16b` does not link without optimization](https://github.com/rust-lang/rust/issues/168449) — updated 2027-01-01T16:31:18Z
- [Dependency Dashboard](https://github.com/rust-lang/rust/issues/134129) — updated 2027-01-01T16:25:24Z
- [Tracking Issue for NEON I8MM intrinsics](https://github.com/rust-lang/rust/issues/117223) — updated 2027-01-01T16:23:59Z

## nodejs/node

- [lib: DOMException with a cause but no name gets the string "undefined" as its name](https://github.com/nodejs/node/issues/68763) — updated 2027-01-01T16:22:26Z
- [wasm: `compileStreaming()` and `instantiateStreaming()` match the `application/wasm` MIME type case-sensitively](https://github.com/nodejs/node/issues/68771) — updated 2027-01-01T16:16:12Z
- [url: URLSearchParams.prototype.forEach fails when a callback has its own call property](https://github.com/nodejs/node/issues/68770) — updated 2027-01-01T15:56:34Z

## golang/go

- [crypto/tls: add a GODEBUG to disable advertising ML-DSA signature algorithms in the ClientHello (Go 1.27 regression against TLS-inspecting middleboxes) [1.27 backport]](https://github.com/golang/go/issues/84081) — updated 2027-01-01T16:35:29Z
- [crypto/tls: omitting ML-DSA from signature_algorithms_cert breaks ML-DSA chains in OpenSSL](https://github.com/golang/go/issues/84037) — updated 2027-01-01T16:35:28Z
- [mime: FormatMediaType accepts attribute names containing '*' and emits parameters ParseMediaType drops](https://github.com/golang/go/issues/84611) — updated 2027-01-01T16:30:51Z

## llvm/llvm-project

- [[fuzzer-found][RISC-V] Trailing-zero count loop emits 11-insn branchy wrapper around ctz(x >> 1) + 1 instead of single ctz](https://github.com/llvm/llvm-project/issues/256759) — updated 2027-01-01T16:40:34Z
- [[X86] Split off int/fp AVX512 comparisons from SchedWriteVecALU/SchedWriteFCmp](https://github.com/llvm/llvm-project/issues/240419) — updated 2027-01-01T16:38:12Z
- [[MLIR] LLVM dialect llround, lround, lrint and llrint accept floating results that fail LLVM IR export](https://github.com/llvm/llvm-project/issues/257958) — updated 2027-01-01T16:30:16Z

## mozilla/gecko-dev

_No qualifying open issues._
