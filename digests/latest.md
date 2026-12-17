# Open-source issue digest — 2026-12-17

Recently updated open GitHub issues, excluding pull requests. Up to three per repository.

> Generated through the GitHub API. This workflow is read-only with respect to the repositories it surveys.

## torvalds/linux

_No qualifying open issues._

## systemd/systemd

- [Suspend-then-hibernate sometimes doesn't start hibernation](https://github.com/systemd/systemd/issues/38193) — updated 2026-12-17T14:26:20Z
- [`shutdown` no longer outputs the "wall message" when compiled without utmp support](https://github.com/systemd/systemd/issues/35246) — updated 2026-12-17T13:44:22Z
- [exec: MemoryDenyWriteExecute=yes via PR_SET_MDWE allows shmat(SHM_RDONLY|SHM_EXEC), regressing seccomp backend and contradicting systemd.exec(5)](https://github.com/systemd/systemd/issues/45482) — updated 2026-12-17T11:59:18Z

## containerd/containerd

- [devmapper: snapshot creation is serialized by the lost+found cleanup mount](https://github.com/containerd/containerd/issues/14773) — updated 2026-12-17T11:01:37Z
- [Mount OCI Artifacts](https://github.com/containerd/containerd/issues/11381) — updated 2026-12-17T08:28:22Z
- [filters.Parse rejects a valid literal U+FFFD in a quoted value but accepts its escape](https://github.com/containerd/containerd/issues/14796) — updated 2026-12-17T06:34:10Z

## omacom/omarchy

- [Agents panel: Antigravity collector misses T3 Code sign-in and transcripts (shows Limits paused / 0 tokens)](https://github.com/omacom/omarchy/issues/19823) — updated 2026-12-17T13:49:34Z
- [ASUS Zenbook 14 UX3480KA: no internal audio on linux-omarchy 7.3.6 (ACP70 link-0 rt721+tas2783 match, tas2783 fw names, rt721 resume -ENODATA)](https://github.com/omacom/omarchy/issues/22972) — updated 2026-12-17T13:39:55Z
- [omarchy-apply-lock fails when run under sudo without $OMARCHY_PATH](https://github.com/omacom/omarchy/issues/23514) — updated 2026-12-17T13:02:10Z

## microsoft/vscode

- [NES hidden behind the refactoring dialog](https://github.com/microsoft/vscode/issues/281871) — updated 2026-12-17T15:03:51Z
- [Layout icons are jammed up against title bar edge on vscode.dev](https://github.com/microsoft/vscode/issues/166046) — updated 2026-12-17T15:02:02Z
- [VS Code Component  Update: Status Icons](https://github.com/microsoft/vscode/issues/269538) — updated 2026-12-17T15:01:22Z

## google/googletest

- [[Bug] gtest 1.17.0 Cygwin GH Actions CI build all checks fail - only 4 fail locally](https://github.com/google/googletest/issues/5184) — updated 2026-12-17T13:00:09Z
- [::testing::Test::RecordProperty adding child elements instead of testcase attributes in the output XML](https://github.com/google/googletest/issues/2989) — updated 2026-12-16T11:51:25Z
- [Easily parsable test list](https://github.com/google/googletest/issues/3822) — updated 2026-12-15T05:53:09Z

## facebook/react

- [taintUniqueValue throws RangeError for large TypedArray values](https://github.com/react/react/issues/38801) — updated 2026-12-17T09:31:59Z
- [[Bug]: Selector attribute escaping misses carriage return and form feed, radio name with CR makes querySelectorAll throw](https://github.com/react/react/issues/38798) — updated 2026-12-17T08:52:32Z
- [[Compiler Bug]: React Compiler changes quoted computed property access to dot notation](https://github.com/react/react/issues/37231) — updated 2026-12-17T08:10:24Z

## openai/openai-python

- [Quote the aiohttp install extra in the README](https://github.com/openai/openai-python/issues/4457) — updated 2026-12-17T15:03:40Z
- [Aborting a streaming Responses API request drops the function_call item, breaking the next turn with 400 "No tool call found for function call output"](https://github.com/openai/openai-python/issues/3561) — updated 2026-12-17T13:37:01Z
- [Responses stream event parsing tries all 59 union members per event (~40µs/event, ~80ms CPU per 2k-token response)](https://github.com/openai/openai-python/issues/4445) — updated 2026-12-17T12:41:50Z

## nasa/openmct

- [CSV export leaves Condition Set string outputs unescaped](https://github.com/nasa/openmct/issues/8459) — updated 2026-12-17T13:00:06Z
- [Corrupt list-view sort-order storage breaks folder list views](https://github.com/nasa/openmct/issues/8434) — updated 2026-12-16T20:58:03Z
- [[Documentation] API.md documents setClock(clock, clockOffsets), but setClock ignores the offsets](https://github.com/nasa/openmct/issues/8455) — updated 2026-12-16T05:34:14Z

## apache/kafka

_No qualifying open issues._

## tensorflow/tensorflow

- [GlobalAveragePooling1D fails with empty inputs and a mask](https://github.com/tensorflow/tensorflow/issues/67023) — updated 2026-12-17T12:19:07Z
- [Image-Scaling Attacks: Discuss threat and mention secure scaling options to prevent attacks](https://github.com/tensorflow/tensorflow/issues/42388) — updated 2026-12-17T11:57:59Z
- [Loss and gradient norm become NaN only with XLA on two CPU workers](https://github.com/tensorflow/tensorflow/issues/131363) — updated 2026-12-17T11:04:10Z

## rust-lang/rust

- [[ICE]: error performing operation: fully_perform when a closure captures a reference with multiple lifetime-dependent trait bounds](https://github.com/rust-lang/rust/issues/167758) — updated 2026-12-17T14:55:19Z
- [Pointer error instead of non-structural type error for constant of structural type wrapping a non-structural one](https://github.com/rust-lang/rust/issues/167711) — updated 2026-12-17T14:40:25Z
- [Dependency Dashboard](https://github.com/rust-lang/rust/issues/134129) — updated 2026-12-17T14:03:31Z

## nodejs/node

- [events.addAbortSignal has an inconsistent `this` value](https://github.com/nodejs/node/issues/68367) — updated 2026-12-17T14:29:19Z
- [`node --run` on Windows: every `%` in a positional argument reaches the script as `^%`](https://github.com/nodejs/node/issues/68360) — updated 2026-12-17T12:19:38Z
- [Startup hangs forever when a V8 platform worker thread can't be created](https://github.com/nodejs/node/issues/68354) — updated 2026-12-17T10:13:41Z

## golang/go

- [os.File: nil-pointer panic on wasipo1](https://github.com/golang/go/issues/84146) — updated 2026-12-17T15:02:59Z
- [go/mod: `go mod download` fails to detect custom lfs server when git config `init.defaultBranch` is set](https://github.com/golang/go/issues/84145) — updated 2026-12-17T14:58:49Z
- [x/tools/gopls: background go mod tidy runs git ls-remote for GOPRIVATE imports](https://github.com/golang/go/issues/84144) — updated 2026-12-17T14:45:47Z

## llvm/llvm-project

- [[LoopFlatten] checkOverflow's CheckGEP omits umul.with.overflow across non-returning calls after the load and zero-sized GEP element types, causing premature loop exit](https://github.com/llvm/llvm-project/issues/253706) — updated 2026-12-17T15:03:14Z
- [[SLP][X86] Packing four bounds checks slows scalar paged reads on Sapphire Rapids](https://github.com/llvm/llvm-project/issues/253702) — updated 2026-12-17T15:02:44Z
- [[SLP][X86] Packing indices for scalar byte loads slows dependent lookups on Ice Lake](https://github.com/llvm/llvm-project/issues/252328) — updated 2026-12-17T14:59:06Z

## mozilla/gecko-dev

_No qualifying open issues._
