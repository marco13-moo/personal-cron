# Open-source issue digest — 2026-11-29

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [Transferring session control between two applications](https://github.com/systemd/systemd/issues/45156) — updated 2026-11-29T11:14:58Z
- [resolved: DNSSEC=yes accepts unsigned wildcard answer in a signed zone as insecure](https://github.com/systemd/systemd/issues/45154) — updated 2026-11-29T02:36:32Z
- [Bisected - 262 regression in systemd-firstboot --hostname=xxx when inside chroot](https://github.com/systemd/systemd/issues/43946) — updated 2026-11-29T01:45:38Z

## containerd/containerd

- [CRI: stop signal dropped when StopContainer follows StartContainer, container runs until timeout](https://github.com/containerd/containerd/issues/14672) — updated 2026-11-29T02:03:17Z
- [Sandbox API: complete support for sandboxer plugins](https://github.com/containerd/containerd/issues/14356) — updated 2026-11-28T14:35:46Z
- [CRI: pauseless pods](https://github.com/containerd/containerd/issues/14106) — updated 2026-11-28T01:37:13Z

## omacom/omarchy

- [Feature request: Plugin guardrails and crash isolation](https://github.com/omacom/omarchy/issues/12262) — updated 2026-11-29T16:40:59Z
- [4.0.3 bar-widget sandbox stops third-party panels handing a bar click to the icon under it](https://github.com/omacom/omarchy/issues/16648) — updated 2026-11-29T16:36:16Z
- [Media widget: selecting a paused player is ignored while another paused player holds an audio stream](https://github.com/omacom/omarchy/issues/17668) — updated 2026-11-29T16:17:36Z

## microsoft/vscode

- [Integrated terminal: Inserting X selections requires precise mouse positioning](https://github.com/microsoft/vscode/issues/157233) — updated 2026-11-29T16:54:06Z
- [Latex rendering not working as expected in Python notebook](https://github.com/microsoft/vscode/issues/243524) — updated 2026-11-29T16:51:38Z
- [Plan file stays attached to unrelated chat sessions and derails them](https://github.com/microsoft/vscode/issues/351033) — updated 2026-11-29T16:49:34Z

## google/googletest

- [[Bug] gtest 1.17.0 Cygwin GH Actions CI build all checks fail - only 4 fail locally](https://github.com/google/googletest/issues/5184) — updated 2026-11-28T21:36:47Z
- [[FR]: Make matcher IsEmpty() also work with types that do not have size()](https://github.com/google/googletest/issues/5180) — updated 2026-11-27T22:41:40Z
- [GCC 11 enum class operator<< overload in a namespace doesn't work in INSTANTIATE_TEST_SUITE_P](https://github.com/google/googletest/issues/4079) — updated 2026-11-24T00:19:47Z

## facebook/react

- [Transition never commits: a Flight chunk's synchronous then() pings from inside the render phase while the root is already suspended-with-delay, and the ping is dropped (React 19.2.8, Next 15.5 same-route navigation)](https://github.com/react/react/issues/37830) — updated 2026-11-29T13:59:18Z
- [[Flight] describeObjectForErrorMessage overflows call stack in production on circular objects or arrays](https://github.com/react/react/issues/38454) — updated 2026-11-29T13:28:32Z
- [[react-server-dom-webpack] Flight client manifest lists empty chunks when a non-JavaScript asset appears first in a chunk](https://github.com/react/react/issues/38453) — updated 2026-11-29T13:28:15Z

## openai/openai-python

- [`parse(to=A | None)` raises "Unsupported type" below Python 3.14 while `Union[A, None]` works](https://github.com/openai/openai-python/issues/4339) — updated 2026-11-27T13:14:43Z
- [`parse(to=...)` raises AttributeError on endpoints with a post-parser (embeddings, chat.completions.parse)](https://github.com/openai/openai-python/issues/4338) — updated 2026-11-27T12:59:21Z
- [`DeprecationWarning` thrown when calling websockets (17.1 and later)](https://github.com/openai/openai-python/issues/4337) — updated 2026-11-27T01:28:45Z

## nasa/openmct

- [Time Conductor should allow a fixed start time in realtime mode](https://github.com/nasa/openmct/issues/8471) — updated 2026-11-28T20:55:44Z
- [Enhance plots when "small"](https://github.com/nasa/openmct/issues/8454) — updated 2026-11-28T14:21:26Z
- [Question about the fail-fast setting in your workflow](https://github.com/nasa/openmct/issues/8475) — updated 2026-11-26T09:16:45Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [`tf.slice` triggers XLA recompilation on each call despite static shape, while `xla.dynamic_slice` does not](https://github.com/tensorflow/tensorflow/issues/76070) — updated 2026-11-29T10:47:18Z
- [`ValueError: Shape must be at most rank 0 but is rank 2 for '{{node BroadcastTo_1}} = BroadcastTo[T=DT_FLOAT, Tidx=DT_INT32](Cast_6, BroadcastTo_1/shape_1)' with input shapes: [?,104], [0].`](https://github.com/tensorflow/tensorflow/issues/103397) — updated 2026-11-29T10:46:10Z
- [float32 tf.matmul on rank-3 tensors returns wrong, nondeterministic results on CPU (oneDNN) for batch 2-16 and contraction >= 20000](https://github.com/tensorflow/tensorflow/issues/129498) — updated 2026-11-29T04:05:49Z

## rust-lang/rust

- [Slower code generation with "-C target-feature=+fma" (i7-12700K, rustc 1.100.1)](https://github.com/rust-lang/rust/issues/166727) — updated 2026-11-29T16:55:29Z
- [Tracking Issue for `#[track_caller]` on closures](https://github.com/rust-lang/rust/issues/87417) — updated 2026-11-29T16:37:50Z
- [Tracking Issue for fmt::Arguments::from_str()](https://github.com/rust-lang/rust/issues/148905) — updated 2026-11-29T16:27:14Z

## nodejs/node

- [fs: document readStream.start and readStream.end](https://github.com/nodejs/node/issues/67848) — updated 2026-11-29T14:52:28Z
- [fs: write a file and its times in a single thread pool request](https://github.com/nodejs/node/issues/67850) — updated 2026-11-29T14:47:51Z
- [sqlite: applyChangeset() keeps part of the changeset when the filter callback throws](https://github.com/nodejs/node/issues/67841) — updated 2026-11-29T13:45:16Z

## golang/go

- [encoding/json/jsontext: invalid JSON from AppendFloat for NaN or Inf](https://github.com/golang/go/issues/83490) — updated 2026-11-29T16:55:12Z
- [syscall: StartProcess overwrites argv[0] in some circumstances on freebsd](https://github.com/golang/go/issues/83489) — updated 2026-11-29T16:39:33Z
- [x/tools/gopls/internal/cmd: tests timing out on plan9 builders](https://github.com/golang/go/issues/83431) — updated 2026-11-29T16:35:22Z

## llvm/llvm-project

- [Highlight lifetimebound function calls part of origin flow chain](https://github.com/llvm/llvm-project/issues/199667) — updated 2026-11-29T16:52:07Z
- [Add details for -Wlifetime-safety-invalidation diags](https://github.com/llvm/llvm-project/issues/200243) — updated 2026-11-29T16:50:27Z
- [P4022R0: Remove `try_append_range` from `inplace_vector` for now](https://github.com/llvm/llvm-project/issues/189608) — updated 2026-11-29T16:42:13Z

## mozilla/gecko-dev

_No qualifying open issues._
