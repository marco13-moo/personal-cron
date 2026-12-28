# Open-source issue digest — 2026-12-28

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [[systemd-imdsd] source ports in TIME-WAIT keep services from binding low ports such as 22](https://github.com/systemd/systemd/issues/45675) — updated 2026-12-28T18:22:28Z
- [networkd failed to create Generic UDP Encapsulation (GUE) receive ports](https://github.com/systemd/systemd/issues/45674) — updated 2026-12-28T17:32:51Z
- [kernel-install remove: 90-loaderentry.install deletes loader entries of other kernel versions sharing a prefix](https://github.com/systemd/systemd/issues/45673) — updated 2026-12-28T11:49:25Z

## containerd/containerd

- [Range header set incorrectly when using concurrent_layer_fetch_buffer for chunked downloads?](https://github.com/containerd/containerd/issues/12476) — updated 2026-12-28T17:17:37Z
- [Sandbox API: complete support for sandboxer plugins](https://github.com/containerd/containerd/issues/14356) — updated 2026-12-28T11:28:27Z
- [remotes/docker: pushWriter leaks the upload request when Close() runs before the first Write](https://github.com/containerd/containerd/issues/14628) — updated 2026-12-28T10:18:01Z

## omacom/omarchy

- [MacBook Neo (8 GB): first boot starts zram at half the configured size until reboot](https://github.com/omacom/omarchy/issues/25323) — updated 2026-12-28T18:48:29Z
- [ThinkPad X13s (SC8280XP): s2idle suspend hangs, second USB-C controller intermittently fails to probe, eDP panel LGD 0x0727 unknown](https://github.com/omacom/omarchy/issues/18983) — updated 2026-12-28T17:56:53Z
- [Built-in mic returns silence on M1 MacBook Pro (J293) with 4.5.0-rc3; worked on 4.0.2](https://github.com/omacom/omarchy/issues/17602) — updated 2026-12-28T17:32:36Z

## microsoft/vscode

- [Default color picker loses alpha when converting hex colors to RGBA or HSLA](https://github.com/microsoft/vscode/issues/355027) — updated 2026-12-28T18:45:29Z
- [fcitx5 IME composition underline not visible in 1.107+ (regression from 1.106.3) on Wayland](https://github.com/microsoft/vscode/issues/288027) — updated 2026-12-28T18:23:42Z
- [Allow code to open directories in nautilus file manager](https://github.com/microsoft/vscode/issues/15741) — updated 2026-12-28T17:35:37Z

## google/googletest

- [MatchesRegEx doesn't seem to work.](https://github.com/google/googletest/issues/3084) — updated 2026-12-28T15:27:06Z
- [[Bug]: Test failure googletest-port-test](https://github.com/google/googletest/issues/5014) — updated 2026-12-28T14:55:02Z
- [[Bug]: Tests are reported as completed when GTEST_SKIP is used inside an environment's SetUp](https://github.com/google/googletest/issues/4653) — updated 2026-12-28T14:39:53Z

## facebook/react

- [Bug: Support command event](https://github.com/react/react/issues/32478) — updated 2026-12-28T17:59:23Z
- [Bug: useState with class as initial state throws an error](https://github.com/react/react/issues/21057) — updated 2026-12-28T17:59:07Z
- [Bug: Hydration issue involving __gchrome_uniqueid on iPad Chrome/Edge browser](https://github.com/react/react/issues/33635) — updated 2026-12-28T17:58:57Z

## openai/openai-python

- [Strict response validation rejects completed uploads with a null file byte count](https://github.com/openai/openai-python/issues/4575) — updated 2026-12-28T18:48:12Z
- [`BaseModel.construct()` leaks consumed field aliases into `model_extra`, emitting duplicate JSON keys and shadowing field mutations](https://github.com/openai/openai-python/issues/4310) — updated 2026-12-28T18:22:40Z
- [bug: Batch API result file download fails for large outputs (>200MB) with ConnectionResetError](https://github.com/openai/openai-python/issues/2959) — updated 2026-12-28T17:43:42Z

## nasa/openmct

- [Replayed samples can hide telemetry rows](https://github.com/nasa/openmct/issues/8483) — updated 2026-12-27T08:58:36Z
- [Telemetry table takes over half a second to open when a provider returns more rows than the size hint](https://github.com/nasa/openmct/issues/8482) — updated 2026-12-20T21:50:53Z
- [Plan views crash when sourceMap names missing data keys](https://github.com/nasa/openmct/issues/8428) — updated 2026-12-19T12:59:40Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [`tf.vectorized_map` (`pfor._convert_gather`) unconditionally crashes on `Gather` op with `ValueError: Operation ... has no attr named 'batch_dims'`](https://github.com/tensorflow/tensorflow/issues/131855) — updated 2026-12-28T13:25:39Z
- [`tf.linalg.banded_triangular_solve` CPU kernel validates diagonal invertibility only on batch slice `0`, silently accepting singular matrices in batch slices `1..N-1`](https://github.com/tensorflow/tensorflow/issues/131854) — updated 2026-12-28T13:24:39Z
- [[XLA] `tf.math.floordiv` (`FloorDiv`) accepts unsupported `complex64`/`complex128` inputs, emits invalid complex `LT` comparisons, and silently corrupts outputs via the signed-integer fallback branch](https://github.com/tensorflow/tensorflow/issues/131853) — updated 2026-12-28T13:23:43Z

## rust-lang/rust

- [Suggestion to fix clashing trait and generic names is incorrect when desired trait comes from module](https://github.com/rust-lang/rust/issues/109950) — updated 2026-12-28T18:54:18Z
- [let-chain with missing `let` in the middle causes multiple errors](https://github.com/rust-lang/rust/issues/117977) — updated 2026-12-28T18:47:30Z
- [x86 softfloat target: no way to get LLVM to make local use of the FPU or SIMD registers](https://github.com/rust-lang/rust/issues/136540) — updated 2026-12-28T18:46:43Z

## nodejs/node

- [Redesign of the Node.js API Docs](https://github.com/nodejs/node/issues/52343) — updated 2026-12-28T17:59:53Z
- [regression: child_process stdin pipe close event not emitted](https://github.com/nodejs/node/issues/25131) — updated 2026-12-28T17:59:03Z
- [setkeepalive < 1000 silently ignored](https://github.com/nodejs/node/issues/57712) — updated 2026-12-28T17:58:53Z

## golang/go

- [html/template: script type check ignores character references and split values](https://github.com/golang/go/issues/84460) — updated 2026-12-28T18:54:32Z
- [html/template: script end tag not recognized when followed by a carriage return](https://github.com/golang/go/issues/84459) — updated 2026-12-28T18:53:51Z
- [reflect: can't call methods on StructOf with embedded interface field](https://github.com/golang/go/issues/38783) — updated 2026-12-28T18:34:20Z

## llvm/llvm-project

- [Wrong code at -O1: __builtin_convertvector <2 x i64> -> <2 x i32> -> <2 x i64> truncation is lost](https://github.com/llvm/llvm-project/issues/254794) — updated 2026-12-28T18:56:38Z
- [[AArch64] failed to share masked divrem and unmasked divrem](https://github.com/llvm/llvm-project/issues/256945) — updated 2026-12-28T18:53:37Z
- [[gsoc2024][libc][math][c23] Implement _Float16 higher math functions](https://github.com/llvm/llvm-project/issues/95250) — updated 2026-12-28T18:49:19Z

## mozilla/gecko-dev

_No qualifying open issues._
