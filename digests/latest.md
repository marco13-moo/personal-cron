# Open-source issue digest — 2026-12-25

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [bus-unit-util / dbus-execute: RestrictNamespaces="" inverted to deny-all, repeated -p bitmask properties overwrite instead of merging, and bus_append_capabilities misses r == 0](https://github.com/systemd/systemd/issues/45610) — updated 2026-12-25T05:56:41Z
- [Specifier for configuration directory root in `tmpfiles.d(5)`](https://github.com/systemd/systemd/issues/45614) — updated 2026-12-25T00:38:13Z
- [When NoNewPrivileges=yes, CAP_SETUID is removed](https://github.com/systemd/systemd/issues/44778) — updated 2026-12-24T23:11:54Z

## containerd/containerd

- [CRI: pauseless pods](https://github.com/containerd/containerd/issues/14106) — updated 2026-12-25T06:40:13Z
- [client: Task.Checkpoint with an image path still builds a checkpoint image for runtimes other than io.containerd.runc.v2](https://github.com/containerd/containerd/issues/14843) — updated 2026-12-25T04:22:11Z
- [runc shim: Stats reports the init process's leaf cgroup instead of the container cgroup root](https://github.com/containerd/containerd/issues/14858) — updated 2026-12-24T04:08:41Z

## omacom/omarchy

- [Plugin hot-reload never picks up changed plugin code (stale QML component cache)](https://github.com/omacom/omarchy/issues/6981) — updated 2026-12-25T15:42:46Z
- [ASUS Zenbook 14 UX3480QA: USB-C charger plugged in during deep sleep not detected after resume until replugged](https://github.com/omacom/omarchy/issues/24633) — updated 2026-12-25T15:40:22Z
- [omarchy webapp remove / tui remove delete any same-named .desktop launcher, even one that is not a web app or TUI](https://github.com/omacom/omarchy/issues/22355) — updated 2026-12-25T15:40:08Z

## microsoft/vscode

- [Chat “Insert into Terminal” executes multiline PowerShell input](https://github.com/microsoft/vscode/issues/354745) — updated 2026-12-25T15:17:41Z
- [Setting to load restored editor tabs on startup (off / most recent N / all)](https://github.com/microsoft/vscode/issues/354857) — updated 2026-12-25T15:03:30Z
- [Open in VS Code from Agents creates a second WSL dev container](https://github.com/microsoft/vscode/issues/349830) — updated 2026-12-25T14:51:52Z

## google/googletest

- [SEH '__try' is not supported on this target](https://github.com/google/googletest/issues/3804) — updated 2026-12-24T08:08:19Z
- [[Bug]: `googletest-output-test` fails](https://github.com/google/googletest/issues/4720) — updated 2026-12-23T20:03:38Z
- [::testing::Test::RecordProperty adding child elements instead of testcase attributes in the output XML](https://github.com/google/googletest/issues/2989) — updated 2026-12-23T13:12:11Z

## facebook/react

- [[React 19] revive `react-test-renderer`](https://github.com/react/react/issues/30551) — updated 2026-12-25T15:06:42Z
- [[Compiler Bug]: Post Increment Assignment Compiling to Pre Increment Assignment](https://github.com/react/react/issues/35205) — updated 2026-12-25T11:06:39Z
- [[DevTools] Inspecting objects with a "hasOwnProperty" key crashes hydrate() in props inspection](https://github.com/react/react/issues/38935) — updated 2026-12-25T07:28:33Z

## openai/openai-python

- [Assistants streaming: tool-call created/done lifecycle breaks across run steps; get_final_run_steps() returns stale in_progress steps](https://github.com/openai/openai-python/issues/4542) — updated 2026-12-25T02:12:14Z
- [Streaming tool calls: a provider that repeats `id` or `function.name` in a later delta gets them concatenated (id becomes "call_scall_s")](https://github.com/openai/openai-python/issues/4420) — updated 2026-12-24T18:25:59Z
- [chat.completions.stream() crashes with ValueError: EOF while parsing a value on leading whitespace in strict function tool call arguments](https://github.com/openai/openai-python/issues/4308) — updated 2026-12-24T18:23:31Z

## nasa/openmct

- [Telemetry table takes over half a second to open when a provider returns more rows than the size hint](https://github.com/nasa/openmct/issues/8482) — updated 2026-12-20T21:50:53Z
- [Plan views crash when sourceMap names missing data keys](https://github.com/nasa/openmct/issues/8428) — updated 2026-12-19T12:59:40Z
- [Add a "Copy Selected (Tab)" and "Copy Selected (CSV)" right click option for selected rows.](https://github.com/nasa/openmct/issues/8458) — updated 2026-12-19T12:56:38Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [[XLA] MirrorPad uses TF_RET_CHECK for user padding bounds, raising InternalError instead of InvalidArgumentError](https://github.com/tensorflow/tensorflow/issues/131707) — updated 2026-12-25T08:48:38Z
- [tf.signal.frame does not validate frame_step > 0 (silently returns empty tensor for negative step, crashes GatherV2 when N < L, emits NumPy RuntimeWarning for step=0)](https://github.com/tensorflow/tensorflow/issues/131706) — updated 2026-12-25T08:47:37Z
- [LinearOperatorTridiag.__init__ raises bare IndexError on empty sequence and fails to validate sequence dtypes and compact shape](https://github.com/tensorflow/tensorflow/issues/131705) — updated 2026-12-25T08:46:37Z

## rust-lang/rust

- [[ICE]: `shouldn't have created a ValTree for pattern_type!(...)`](https://github.com/rust-lang/rust/issues/167478) — updated 2026-12-25T15:36:07Z
- [When a macro is defined in one crate, invoked in 2nd crate to define 2nd macro, which is invoked in 3rd crate, the edition is incorrect.](https://github.com/rust-lang/rust/issues/168204) — updated 2026-12-25T15:21:15Z
- [Support CGU reuse testing for post-LTO artifacts for incremental ThinLTO](https://github.com/rust-lang/rust/issues/168164) — updated 2026-12-25T15:13:04Z

## nodejs/node

- [sqlite: should `Database` close its connection on garbage collection?](https://github.com/nodejs/node/issues/67427) — updated 2026-12-25T10:57:33Z
- [https.Agent and tls.connect silently ignore the blockList option](https://github.com/nodejs/node/issues/68595) — updated 2026-12-25T07:29:30Z
- [build: V8's x64 SIMD code is not compiled in because `-msse3` is missing](https://github.com/nodejs/node/issues/68592) — updated 2026-12-25T03:50:43Z

## golang/go

- [cmd/compile: runtime.Caller reports <autogenerated>:1 for package-level initializers once a package has more than 1000 of them](https://github.com/golang/go/issues/84368) — updated 2026-12-25T14:07:28Z
- [net/url: ResolveReference does not preserve OmitHost from base URL](https://github.com/golang/go/issues/84366) — updated 2026-12-25T14:07:27Z
- [x/pkgsite: package removal request for github.com/juanjiTech/jframe](https://github.com/golang/go/issues/84360) — updated 2026-12-25T12:43:17Z

## llvm/llvm-project

- [Clang Format AlignConsecutiveAssignments breaks based on line length and/or identifier length](https://github.com/llvm/llvm-project/issues/44733) — updated 2026-12-25T15:34:54Z
- [[flang] Section of an assumed-size TYPE(*) array passed as an actual argument: no diagnostic, wrong elements passed](https://github.com/llvm/llvm-project/issues/256298) — updated 2026-12-25T15:29:53Z
- [clang-format formats __declspec(dllimport) weirdly](https://github.com/llvm/llvm-project/issues/28514) — updated 2026-12-25T15:28:05Z

## mozilla/gecko-dev

_No qualifying open issues._
